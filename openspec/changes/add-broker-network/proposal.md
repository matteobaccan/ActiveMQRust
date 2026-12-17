## Why

One ActiveMQRust process serves every client that can reach it, and nothing else. Applications that run in more than one site or network segment, or that want to spread load over several machines, need brokers that pass messages to each other: a producer connected to one node reaches a consumer connected to another. ActiveMQ Classic does this with a *network of brokers*: a `networkConnector` opens an OpenWire connection to another broker, learns through advisory messages which consumers exist there, and forwards only the messages those consumers want ("store and forward", driven by demand). Applications and operators coming from ActiveMQ expect the same model, and the OpenWire pieces it needs (`BrokerInfo`, `brokerPath`, advisory topics) are already partly present in the broker.

The other meaning of "nodes" in ActiveMQ, master/slave failover, hands the message store over to a standby broker. ActiveMQRust keeps messages in RAM only, so a standby would have nothing to take over; that stays out of scope until storage exists (`add-message-storage`).

## What Changes

- New `[[network]]` entries in the configuration file: each one is a static connector from this node to one remote node (`tcp://` or `ssl://`), with credentials, the destinations it covers, the network TTL, conduit subscriptions, duplex mode, prefetch and reconnection delays.
- Demand forwarding as in ActiveMQ: the connector subscribes to the remote node's consumer advisories; for each remote consumer it creates a local *network subscription* on the same destination and forwards the messages that subscription receives. Queues and topics are both covered; a remote queue consumer competes in round-robin with local consumers.
- The broker publishes consumer advisories (`ActiveMQ.Advisory.Consumer.Queue.<name>`, `ActiveMQ.Advisory.Consumer.Topic.<name>`), replaying the existing consumers to a new advisory subscriber, as ActiveMQ does. Today only the temporary destination advisories are published.
- Loop and duplicate protection: every forwarded message and every network subscription carries the `brokerPath` of the nodes it crossed; a node never forwards to a node already in the path, and `network_ttl` (default 1, as in ActiveMQ) limits the number of hops. Forwarded messages keep their `MessageId`, so the receiving node's duplicate detection drops a copy resent after a reconnection.
- Temporary destinations are bridged (request/reply across nodes works): a node learns the remote temporary destinations from the temporary destination advisories and accepts messages sent to them.
- Duplex connectors: one connection carries forwarding in both directions, so only one side needs to reach the other through a firewall. The accepting node allows duplex only for the users listed in `[network_accept] duplex_users` (ActiveMQ allows any authenticated client).
- A network subscription is never created on a local temporary destination, so a peer cannot take a share of another connection's replies.
- Reliable hand-over: the connector sends every forwarded message synchronously and acknowledges it on the local node only after the remote node accepted it. A refusal by the remote memory limit pauses that subscription and retries; it does not lose the message or count as a delivery failure.
- Admin console: a new **Network** page and `/api/network` (connectors, state, remote broker, network subscriptions, forwarded counts, last error); network connections and network consumers are marked on the existing pages.
- Interoperability with ActiveMQ Classic 5.19.x and 6.x: the wire exchange follows ActiveMQ's own network bridge, so an ActiveMQRust node and an ActiveMQ node can bridge each other in both directions.
- Not included, as stated in the design: multicast or other discovery, master/slave, networked durable subscriptions, `replayWhenNoConsumers`, consumer priorities, virtual destinations.

## Capabilities

### New Capabilities

- `broker-network`: network connectors, demand forwarding, `brokerPath` and TTL rules, conduit subscriptions, temporary destinations across nodes, duplex connections, hand-over and reconnection, configuration, console and logs.

### Modified Capabilities

- `openwire-transport`: "Advisory topics" also publishes consumer advisories and accepts network connections announced by `BrokerInfo`.
- `topic-delivery`: "Temporary topics" accepts messages for a temporary topic owned by a remote node. The same rule for temporary queues is part of `broker-network`.
- `admin-console`: "Connections page" marks network connections with the remote broker name.

## Impact

- Code: new `src/network/` (connector task, client-side OpenWire negotiation, demand subscriptions, duplex bridge on inbound connections), `src/broker/` (consumer advisories, network subscriptions with `brokerPath` filtering, remote temporary destinations), `src/connection.rs` (`BrokerInfo` with `networkConnection`, `brokerPath` on `ConsumerInfo` and messages), `src/config.rs` and the template, `src/tls.rs` (client side), admin pages and API.
- No new crates: the client side reuses the OpenWire codec, tokio and tokio-rustls.
- Tests: in-process multi-node Rust tests, Java integration across two and three nodes, and an interoperability run against ActiveMQ Classic.
- Release: not yet placed in the roadmap. It does not depend on storage and can follow 0.5.0.
