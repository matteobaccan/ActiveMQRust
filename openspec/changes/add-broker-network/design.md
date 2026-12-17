## Context

Each ActiveMQRust process is a standalone broker: OpenWire on 61616 (and TLS on 61617), messages in RAM, strict FIFO per destination, round-robin across the consumers of a queue. It sends a `BrokerInfo` with a `BrokerId` and `broker.name` after negotiation, publishes temporary destination advisories, keeps a duplicate detection window per producer, and refuses new messages when its memory limit is reached. It has no notion of another broker.

ActiveMQ Classic connects brokers with network connectors (`DemandForwardingBridge`). The dialing broker opens an OpenWire connection, announces itself with a `BrokerInfo` that has `networkConnection=true`, subscribes to the remote broker's consumer advisories, and for every remote consumer creates a local subscription that forwards what it receives. `brokerPath` on consumers and messages, and `networkTTL`, keep messages from looping. This is the model applications and operators know, and the one this change reproduces.

## Goals / Non-Goals

**Goals:**
- Static network connectors between ActiveMQRust nodes, for queues, topics and temporary destinations, with ActiveMQ's demand-forwarding semantics.
- No message lost by the bridge while both nodes run: a message leaves a node only once the next node accepted it.
- Wire compatibility with ActiveMQ Classic 5.19.x and 6.x as either end of a connector.
- No cost for a broker that has no connectors and receives no network connections.

**Non-Goals:**
- Discovery (`multicast://`, `masterslave:`, `dynamic` discovery agents): connectors are static.
- Master/slave or any failover of the broker itself: it needs a message store to hand over; reconsidered after `add-message-storage`.
- Networked durable subscriptions, virtual destinations, `replayWhenNoConsumers`, `decreaseNetworkConsumerPriority`, `staticallyIncludedDestinations`.
- Global FIFO across nodes: order is kept per node and along one path, as in ActiveMQ.
- Messages surviving a restart of either node: the broker stays in RAM.

## Decisions

### D1. Follow ActiveMQ's bridge protocol instead of a private one
The connector speaks OpenWire exactly as ActiveMQ's bridge does: `BrokerInfo` with `networkConnection` (and `duplexConnection`), consumers on `ActiveMQ.Advisory.Consumer.>`, `ConsumerInfo` with `brokerPath` and `networkSubscription`, forwarded messages with `brokerPath`. The broker's existing codec already marshals these fields. Following ActiveMQ makes an ActiveMQRust node and an ActiveMQ node bridgeable, which helps migrations (move one site at a time), and lets the interoperability test against ActiveMQ check the implementation.
*Alternatives*: a private protocol over a dedicated port, designed for RAM-only brokers (fewer messages, no advisories). Rejected: no interoperability, a second protocol to secure and fuzz, and no reference to test against. HTTP or gRPC between nodes: rejected for the same reasons and for the extra crates.

The exact field values (client ID of the bridge connection, `ProducerId` of forwarded messages, properties of advisory messages, `networkProperties` of a duplex `BrokerInfo`) are taken from ActiveMQ's `DemandForwardingBridgeSupport` and `AdvisoryBroker` and recorded as golden frames from a real ActiveMQ bridge, as `codec_golden` does for the client.

### D2. The local side is in process
A connector's local half registers network subscriptions directly on the destinations, as consumers of a special kind, and receives dispatches through the same path as a client consumer. Only the remote half is a network connection.
*Alternative*: a loopback OpenWire connection to the node's own port, like ActiveMQ's `vm://` transport. Rejected: it would need credentials for the node itself, double the encoding work for every forwarded message, and make memory accounting count each message twice.

### D3. Demand from consumer advisories
The broker publishes a consumer advisory for every consumer added or removed on a non-advisory destination: an `ActiveMQMessage` on `ActiveMQ.Advisory.Consumer.Queue.<name>` or `ActiveMQ.Advisory.Consumer.Topic.<name>` carrying the `ConsumerInfo` (add) or a `RemoveInfo` (remove), with the `consumerCount` property, as ActiveMQ's `AdvisoryBroker` does. A new subscriber on a consumer advisory topic first receives one advisory per existing consumer. The connector subscribes to the advisories of the remote node, and for each remote consumer whose destination is included and whose `brokerPath` allows it (D4), creates or updates a local network subscription.
Advisories are built only while someone is subscribed to the matching advisory topic, so a node without network connections pays nothing.
*Alternative*: a periodic exchange of the full consumer list. Rejected: slower to react, and not what ActiveMQ sends.

### D4. `brokerPath` and TTL
A network subscription carries the remote consumer's `brokerPath` plus the remote `BrokerId`. A forwarded message gets the local `BrokerId` appended to its `brokerPath`. A node SHALL NOT:
- create a network subscription from a remote consumer whose `brokerPath` contains its own `BrokerId`, or whose `brokerPath` length has reached `network_ttl`;
- dispatch to a network subscription a message whose `brokerPath` contains the subscription's remote `BrokerId`, or whose `brokerPath` length has reached `network_ttl`.

`network_ttl` defaults to 1, as in ActiveMQ: messages cross one hop, so three nodes need a full mesh, and a message can never return to where it came from.
*Alternative*: separate `message_ttl` and `consumer_ttl`, as in recent ActiveMQ versions. Deferred: one value covers the common setups; both keys can be added without breaking the configuration.

### D5. Conduit subscriptions
With `conduit_subscriptions = true` (default, as in ActiveMQ), all remote consumers on the same destination share one local network subscription, so a topic message crosses the link once however many remote subscribers there are; the remote node then fans it out. The shared subscription carries the selector of the remote consumers when they all have the same one, and no selector otherwise (the remote node filters on delivery). With `false`, every remote consumer gets its own network subscription, which keeps per-consumer selectors at the cost of one copy per consumer for topics.
*Alternative*: combine different selectors with `OR`. Rejected: the selector grammar allows it, but the combined expression grows without bound and no-local and other flags do not combine.

### D6. Queues: round-robin, no priority
A network subscription on a queue is one more consumer in the round-robin, with the connector's `prefetch` (default 1000, as ActiveMQ's network prefetch). This matches ActiveMQ's default (`decreaseNetworkConsumerPriority=false`). Consumer priorities are excluded by the strict FIFO rule of `queue-delivery`, so preferring local consumers is not offered.
A message forwarded to a node whose consumer then disappears stays on that node until a consumer appears there or the message expires; ActiveMQ's `replayWhenNoConsumers` is not reproduced. The console shows such messages in the queue of that node.
*Alternative*: forward only when no local consumer has prefetch space. Rejected for this change: it needs a dispatch policy the queue does not have and is not ActiveMQ's default; it can come later behind an option.

### D7. Hand-over: synchronous send, local acknowledgement after the remote response
The connector sends every forwarded message with `responseRequired=true`, persistent and non-persistent alike, and acknowledges it on the local node (standard ack) only when the remote `Response` arrives. Sends are pipelined up to the subscription's prefetch, so the link is not limited by the round trip, and TCP keeps their order.
- A remote `ResourceAllocationException` (memory limit) keeps the message in flight and pauses that network subscription; it retries after a delay that doubles from 100 ms up to 5 s. Other subscriptions keep flowing.
- Any other remote exception is logged with the message ID; the message is acknowledged locally and dropped, and counted in the connector's `failed` counter, so a poison message cannot block the link.
- If the connection drops, the unacknowledged messages return to pending on the local node as for any closing consumer. These returns are not POISON acks and never send a message to `ActiveMQ.DLQ`. When the connector reconnects they are forwarded again; a copy the remote node had already stored is discarded by its duplicate detection, because the forwarded message keeps its original `MessageId` (D1 records which `ProducerId` ActiveMQ puts on the forwarded message; the duplicate window of `message-identity` is keyed by the producer and sequence of the `MessageId`).

*Alternatives*: asynchronous sends for non-persistent messages, as ActiveMQ does by default. Rejected: a full remote node would drop them silently, which contradicts the goal of no loss while both nodes run; the pipeline keeps the throughput. Acknowledging before sending: rejected for the same reason.

### D8. Temporary destinations
With `bridge_temp_destinations = true` (default, as in ActiveMQ), the connector also subscribes to `ActiveMQ.Advisory.TempQueue,ActiveMQ.Advisory.TempTopic` on the remote node. A node keeps a set of *remote temporary destinations* learnt that way: a producer may send to one, and the message is dispatched only to the network subscription for it (created from the consumer advisory of the remote owner). Consumers on a remote temporary destination are refused with `InvalidDestinationException`, as for a foreign temporary destination today. A network subscription is never created on a *local* temporary destination: its owner consumes it directly, and request/reply only needs the subscription on the node that sends the reply, where the destination is remote. A consumer advisory naming a local temporary destination is ignored, so a peer cannot use a forged advisory to take a share of another connection's replies. The entry is removed when the REMOVE advisory arrives or the connector disconnects; sends after that are refused as for an unknown temporary destination.
This is what makes request/reply work across nodes, the main use case of the broker.
*Alternative*: create a real local temporary destination on demand. Rejected: it would accept consumers and hold messages nobody can ever read.

### D9. Duplex
With `duplex = true`, the dialing node announces `duplexConnection=true` in its `BrokerInfo`, and the accepting node starts a mirror bridge on the same connection: it subscribes to the dialing node's advisories and forwards in the other direction. The accepting side reads the connector settings (`network_ttl`, `conduit_subscriptions`, include and exclude lists, `bridge_temp_destinations`, `prefetch`) from the `networkProperties` of the `BrokerInfo`, as ActiveMQ does. A duplex connection makes the accepting node build network subscriptions from advisories and settings that the dialing node controls, so it is accepted only from the users listed in `[network_accept] duplex_users` (default empty: every duplex connection is refused, closed with a warning). Any other authenticated user can still open a non-duplex network connection, which only acts as a client. The settings read from `networkProperties` are validated with the ranges of the configuration file, and a connection carrying an invalid value is closed. This is a deliberate difference from ActiveMQ, which accepts duplex connections from any authenticated client.
*Alternatives*: configure the reverse direction on the accepting node. Rejected: it would require the accepting node to reach the dialing one, which duplex exists to avoid. Accept duplex from any authenticated user, as ActiveMQ does: rejected, since an ordinary client account could then make the node forward any destination to it.

### D10. Inbound network connections are clients
A node accepts network connections on its normal listeners. The connection authenticates with a `[[users]]` entry like any client, and is subject to bans like any client. A non-duplex inbound network connection needs nothing else: it only consumes advisories, creates consumers and sends messages. The broker records the remote broker name and ID from its `BrokerInfo` for the console and the logs.
*Alternative*: a separate listener or a separate user list for nodes. Rejected: TLS, bans and authentication already cover it; the console makes network connections visible.

### D11. Connector lifecycle
Each `[[network]]` entry runs one task. It connects at startup; on failure, or when an established connection drops, it waits and retries with a delay that starts at `reconnect_delay_ms` (default 1000) and doubles up to `max_reconnect_delay_ms` (default 30000), and resets after a connection that lasted 30 s. State changes are logged at info level once (not every attempt), authentication failures at warn level. Network subscriptions are removed when the connection drops and rebuilt from the advisories replayed on reconnection. A connector to the node itself (the remote `BrokerId` equals the local one, or the remote `brokerName` equals `broker.name`) is closed with an error log and not retried.
Shutdown closes connectors before the listeners, so the in-flight messages return to pending before the process exits.

### D12. TLS on the client side
An `ssl://` URI connects with the same rustls provider as the listener (`tls::provider()`), verifying the remote certificate against `tls_ca` (PEM, required for `ssl://`) and the host name of the URI. `tls_cert` and `tls_key` (PEM) give a client certificate when the remote node requires one. The minimum version follows `tls.min_version`.
*Alternative*: the operating system's trust store. Rejected: it needs a new crate on each platform, and node-to-node links normally use a private CA.

### D13. Configuration
```toml
[[network]]
name = "east"                 # unique; used in logs and in the console
uri = "ssl://east.example:61617"
username = "bridge"
password = "<password>"       # plain text: the remote node needs it; protect the file
include = [">"]               # destination filters, see below
exclude = []
duplex = false
network_ttl = 1
conduit_subscriptions = true
bridge_temp_destinations = true
prefetch = 1000
reconnect_delay_ms = 1000
max_reconnect_delay_ms = 30000
tls_ca = "certs/ca.pem"       # ssl:// only
tls_cert = "certs/node.pem"   # optional client certificate
tls_key = "certs/node.key"

[network_accept]
duplex_users = ["bridge"]  # users allowed to open duplex connections; default none
```
A destination filter is `queue:<pattern>`, `topic:<pattern>` or a bare `<pattern>` for both, where the pattern uses ActiveMQ's wildcards on `.`-separated names (`*` one segment, `>` the rest). Exclusions win over inclusions. Advisory destinations are never forwarded. These wildcards apply to connector filters only; wildcard consumers stay refused, as `destination-management` requires. Validation names the key (`network[1].uri`), as for every configuration error, and `check-config` performs it.
*Alternative*: ActiveMQ's URI options (`static:(tcp://a,tcp://b)?networkTTL=2`). Rejected: one entry per remote is clearer in TOML and validates per key; `static:(a,b)` is two entries.

### D14. Console
A **Network** page lists each connector (name, URI, state with the time of the next attempt, remote broker name and ID, connected since, last error, forwarded, in flight, failed), its network subscriptions (destination, remote consumers merged, selector, forwarded, in flight, paused), the inbound network connections, and the known remote temporary destinations. `/api/network` returns the same as JSON. The Connections page marks network connections with the remote broker name, and the consumer lists mark network subscriptions. The page follows the console rules: no JavaScript, styles in `style.css`.

## Risks / Trade-offs

- [ActiveMQ details not reproduced exactly break interoperability] → golden frames from a real ActiveMQ bridge, and an interoperability test in both directions in `tests/java-it`.
- [Messages stranded on a node whose consumer left] → documented, visible in the console, removed by expiry; `replayWhenNoConsumers` can follow if needed.
- [A peer forges consumer advisories] → network subscriptions are never created on local temporary destinations, duplex is accepted only from listed users, and every other destination is already readable by any authenticated user (`client-authentication` "Uniform destination access").
- [Plain-text password for the remote node in the configuration] → documented; the file needs the same protection as the TLS key. An environment variable source can be added later without breaking the format.
- [A slow remote node holds memory on the local one] → the prefetch bounds what is in flight per subscription; queue messages wait in the local queue, where the memory limit already applies; topic messages for a slow network subscription are bounded by `topic_max_pending_per_consumer` like any subscriber.
- [Order across nodes] → per node and per path only, as in ActiveMQ; a reconnection can redeliver earlier messages after later ones, as a consumer failover does today.
- [Advisory volume with many consumers] → advisories are built only while subscribed, and conduit subscriptions collapse them into one network subscription per destination.
