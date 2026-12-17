## ADDED Requirements

### Requirement: Network connectors
The configuration file SHALL accept `[[network]]` entries with `name` (required, unique), `uri` (required, `tcp://host:port` or `ssl://host:port`), `username`, `password`, `include` (list of destination filters, default `[">"]`), `exclude` (default empty), `duplex` (default `false`), `network_ttl` (1–255, default 1), `conduit_subscriptions` (default `true`), `bridge_temp_destinations` (default `true`), `prefetch` (1–32767, default 1000), `reconnect_delay_ms` (default 1000), `max_reconnect_delay_ms` (default 30000, not below `reconnect_delay_ms`), and for `ssl://` URIs `tls_ca` (required), `tls_cert` and `tls_key` (both or neither). A destination filter SHALL be `queue:<pattern>`, `topic:<pattern>` or `<pattern>` for both kinds, where `*` matches one `.`-separated segment and `>` matches the remaining segments; an exclusion SHALL win over an inclusion, and advisory destinations SHALL never be forwarded. An invalid entry SHALL be reported with its key, such as `network[2].uri`, with exit code 2, at startup and by `check-config`. For each entry the broker SHALL open an OpenWire connection to the remote node and announce itself with a `BrokerInfo` carrying its `BrokerId`, `broker.name`, `networkConnection=true` and, for a duplex entry, `duplexConnection=true`.

#### Scenario: Two nodes connected
- **WHEN** node A has a `[[network]]` entry `name = "b"`, `uri = "tcp://127.0.0.1:61626"` with valid credentials and node B listens on port 61626
- **THEN** A logs that connector `b` is connected to the broker named by B's `broker.name`, and B lists a network connection from A

#### Scenario: Invalid URI
- **WHEN** the second `[[network]]` entry has `uri = "http://east:61616"`
- **THEN** startup and `check-config` report `network[2].uri` and exit with code 2

#### Scenario: Duplicate name
- **WHEN** two `[[network]]` entries have `name = "east"`
- **THEN** the broker reports the duplicate connector name and exits with code 2

#### Scenario: ssl:// without a CA
- **WHEN** an entry has `uri = "ssl://east:61617"` and no `tls_ca`
- **THEN** the broker reports `network[1].tls_ca` and exits with code 2

### Requirement: Consumer demand drives forwarding
A connector SHALL subscribe to the remote node's consumer advisories and, for each remote consumer on an included destination that the `brokerPath` rules allow, SHALL hold a network subscription on the same local destination. Messages dispatched to that network subscription SHALL be sent to the remote node on the same destination and delivered there by the remote node's own rules. When the remote consumer goes away, its network subscription SHALL be removed (or updated, for a conduit subscription that still has other remote consumers). A connector SHALL forward nothing for a destination without remote consumers. On a queue, a network subscription SHALL take part in the round-robin with the local consumers, with the connector's `prefetch`. On a topic, it SHALL receive the messages published after it was created, like any subscriber.

#### Scenario: Queue message reaches a remote consumer
- **WHEN** nodes A and B are connected both ways, a consumer on B listens on queue `ORDERS`, and a producer on A sends 10 messages to `ORDERS`
- **THEN** the consumer on B receives the 10 messages, in the order they were sent

#### Scenario: Local and remote consumers share a queue
- **WHEN** queue `ORDERS` on A has one local consumer and one network subscription for a consumer on B, both with free prefetch, and 100 messages are sent to A
- **THEN** each message is delivered exactly once, to the local consumer or to B, alternating as the round-robin assigns them

#### Scenario: No demand, no forwarding
- **WHEN** node B has no consumer on topic `PRICES` and a producer on A publishes 50 messages to `PRICES`
- **THEN** A sends none of them to B, and B's `PRICES` statistics show no enqueued messages

#### Scenario: Excluded destination
- **WHEN** A's connector to B has `exclude = ["queue:INTERNAL.>"]` and a consumer on B listens on `INTERNAL.AUDIT`
- **THEN** A creates no network subscription for it and messages sent to `INTERNAL.AUDIT` on A stay on A

### Requirement: Broker path and network TTL
A network subscription SHALL carry the remote consumer's `brokerPath` followed by the remote `BrokerId`, and every forwarded message SHALL carry its previous `brokerPath` followed by the forwarding node's `BrokerId`. A node SHALL NOT create a network subscription from a remote consumer whose `brokerPath` contains its own `BrokerId` or has `network_ttl` or more entries, and SHALL NOT dispatch to a network subscription a message whose `brokerPath` contains that subscription's remote `BrokerId` or has `network_ttl` or more entries. With the default `network_ttl = 1` a message SHALL cross at most one link.

#### Scenario: No loop between two nodes
- **WHEN** A and B are connected both ways, both have a consumer on topic `EVENTS`, and a producer on A publishes one message
- **THEN** each consumer receives the message exactly once, and B does not send it back to A

#### Scenario: TTL 1 in a chain
- **WHEN** A connects to B, B connects to C, all with `network_ttl = 1`, a consumer on C listens on queue `Q` and a producer on A sends to `Q`
- **THEN** the message stays on A (no consumer reachable within one hop) and the consumer on C receives nothing

#### Scenario: TTL 2 in a chain
- **WHEN** the same chain uses `network_ttl = 2` on every connector
- **THEN** the consumer on C receives the message, after crossing B

### Requirement: Conduit subscriptions
With `conduit_subscriptions = true`, all remote consumers of one remote node on the same destination SHALL share one network subscription. Its selector SHALL be the remote consumers' selector when they all have the same one, and no selector otherwise; the remote node SHALL apply each consumer's own selector on delivery. With `conduit_subscriptions = false`, each remote consumer SHALL have its own network subscription with its own selector.

#### Scenario: One copy for many remote subscribers
- **WHEN** node B has 5 subscribers on topic `EVENTS`, A's connector uses conduit subscriptions, and a producer on A publishes one message
- **THEN** A sends the message to B once, and each of B's 5 subscribers receives it once

#### Scenario: Different selectors
- **WHEN** B has two subscribers on topic `EVENTS` with selectors `type = 'a'` and `type = 'b'`, and A publishes messages of type `a`, `b` and `c`
- **THEN** A forwards all three, the first subscriber receives only `a`, the second only `b`

### Requirement: Hand-over between nodes
A connector SHALL send every forwarded message with `responseRequired=true` and SHALL acknowledge it on the local node only after the remote node's `Response`. Sends SHALL be pipelined up to the subscription's `prefetch`. A forwarded message SHALL keep its `MessageId`, headers, properties and body; a compressed body SHALL be forwarded compressed. A remote `ResourceAllocationException` SHALL keep the message in flight, pause that network subscription and retry it after a delay doubling from 100 ms to 5 s, without affecting other subscriptions. Any other remote exception SHALL be logged with the message ID and counted as failed, and the message SHALL be acknowledged locally. When the connection drops, the messages not yet acknowledged SHALL return to pending on the local node; this return SHALL NOT count as a poison acknowledgement and SHALL NOT move a message to `ActiveMQ.DLQ`. A message forwarded again after a reconnection and already stored by the remote node SHALL be discarded there by duplicate detection.

#### Scenario: Remote memory full
- **WHEN** node B is in the memory-limited state and A has 20 queue messages to forward to B
- **THEN** A keeps the 20 messages, its network subscription is shown as paused, and once B's memory falls below its limit the 20 messages reach B, none lost and none duplicated

#### Scenario: Connection lost while forwarding
- **WHEN** A has sent 50 messages to B, B has answered 30 of them, and the connection drops
- **THEN** the 20 unanswered messages return to A's queue, none goes to `ActiveMQ.DLQ`, and after reconnection B's consumer has received each of the 50 messages exactly once

#### Scenario: Message identity kept
- **WHEN** a producer on A sends a message with `JMSMessageID` `ID:h-1-2-1:1:1:1:7` and properties `k=v` to a queue whose consumer is on B
- **THEN** the consumer on B receives `JMSMessageID` `ID:h-1-2-1:1:1:1:7` with property `k=v` and the same body

### Requirement: Temporary destinations across nodes
With `bridge_temp_destinations = true`, a connector SHALL subscribe to the remote node's temporary destination advisories and the node SHALL keep the remote temporary destinations it learns. A message sent to a remote temporary destination SHALL be accepted and dispatched only to the network subscription for it; a consumer on it SHALL be refused with `javax.jms.InvalidDestinationException`. A network subscription SHALL NOT be created on a local temporary destination: a consumer advisory naming one SHALL be ignored. A remote temporary destination SHALL be forgotten when its REMOVE advisory arrives or its connector disconnects, after which sends to it SHALL be handled as sends to a temporary destination that does not exist.

#### Scenario: Request and reply across nodes
- **WHEN** A and B are connected both ways, a client on B creates a temporary queue, sends a request with `JMSReplyTo` set to it to queue `REQ`, a client on A consumes `REQ` and sends the reply to `JMSReplyTo`
- **THEN** the client on B receives the reply on its temporary queue

#### Scenario: Forged advisory for a local temporary queue
- **WHEN** a client on A owns a temporary queue and A receives from a peer a consumer advisory naming that queue
- **THEN** A creates no network subscription on it, and every message sent to the queue reaches only its owner

#### Scenario: Remote temporary queue deleted
- **WHEN** the client on B closes the connection that owns the temporary queue and a client on A then sends to it synchronously
- **THEN** the client on A receives `InvalidDestinationException`

### Requirement: Duplex connectors
With `duplex = true`, the accepting node SHALL forward messages to the dialing node over the same connection, using the connector settings sent in the `networkProperties` of the dialing node's `BrokerInfo`, validated with the ranges of the `[[network]]` keys. A duplex connection SHALL be accepted only when it authenticated as a user listed in `[network_accept] duplex_users` (default empty); any other duplex connection, or one whose `networkProperties` hold an invalid value, SHALL be closed with a warning log entry naming the user and the remote broker. This is a deliberate difference from ActiveMQ, which accepts duplex connections from any authenticated client.

#### Scenario: Only one side dials
- **WHEN** A has a duplex connector to B as user `bridge`, B has `[network_accept] duplex_users = ["bridge"]` and no connector to A, a consumer on A listens on queue `Q` and a producer on B sends to `Q`
- **THEN** the consumer on A receives the message

#### Scenario: Duplex refused
- **WHEN** B has `[network_accept] duplex_users = ["bridge"]` and A opens a duplex connector to B as user `app1`
- **THEN** B closes the connection, logs a warning naming A, and A keeps retrying with its reconnection delay

### Requirement: Inbound network connections
A node SHALL accept network connections on its OpenWire and TLS listeners. A network connection SHALL authenticate with a `[[users]]` entry and SHALL be subject to bans, like a client connection. The node SHALL record the remote broker name and `BrokerId` from the connection's `BrokerInfo`.

#### Scenario: Wrong credentials
- **WHEN** A's connector to B uses a password B does not accept
- **THEN** B refuses the connection as for a client, A logs a warning for connector `b` once, and keeps retrying with its reconnection delay

### Requirement: Connector reconnection and shutdown
A connector that cannot connect, or whose connection drops, SHALL retry after a delay starting at `reconnect_delay_ms` and doubling up to `max_reconnect_delay_ms`, reset after a connection that stayed up for 30 seconds. Each state change SHALL be logged once at info level (connected, disconnected with the reason, waiting with the next delay); repeated failed attempts SHALL NOT log a line each. Network subscriptions SHALL be removed when the connection drops and rebuilt from the advisories received after reconnection. A connector whose remote node has the local `BrokerId` or `broker.name` SHALL be closed with an error log and not retried. On shutdown, connectors SHALL close before the listeners.

#### Scenario: Remote node starts later
- **WHEN** A starts with a connector to B while B is down, and B starts 5 seconds later
- **THEN** A connects to B within `max_reconnect_delay_ms` after B starts, and A's log holds one "waiting" line, not one line per attempt

#### Scenario: Connector to itself
- **WHEN** A's connector points to A's own port
- **THEN** A logs an error for that connector, closes it and does not retry

### Requirement: Network page and API
The admin console SHALL have a **Network** page and `/api/network` listing: each connector with name, URI, state (connecting, connected, waiting with the time of the next attempt, closed), remote broker name and `BrokerId`, connected since, last error, and forwarded, in-flight and failed counts; its network subscriptions with destination, number of remote consumers merged, selector, forwarded and in-flight counts, and whether it is paused; the inbound network connections with remote broker name and address; and the remote temporary destinations known. The consumer lists of queue and topic pages SHALL mark network subscriptions. The page SHALL follow the console rules: no JavaScript, styles only from `style.css`.

#### Scenario: Connector shown
- **WHEN** A's connector `b` is connected and forwards to one consumer on B's queue `ORDERS`
- **THEN** A's Network page shows `b` as connected with B's broker name, and a network subscription on `ORDERS` with 1 remote consumer

#### Scenario: Waiting connector
- **WHEN** B is down
- **THEN** A's Network page shows `b` as waiting, with the time of the next attempt and the last error

### Requirement: Interoperability with ActiveMQ Classic
The bridge exchange SHALL follow ActiveMQ Classic's network bridge so that a connector from ActiveMQRust to ActiveMQ 5.19.x or 6.x, and a `networkConnector` from ActiveMQ to ActiveMQRust, forward queue and topic messages in both directions as between two ActiveMQRust nodes.

#### Scenario: ActiveMQ to ActiveMQRust
- **WHEN** an ActiveMQ 6.x broker has a `networkConnector` with `uri="static:(tcp://127.0.0.1:61616)"` to ActiveMQRust, a consumer on ActiveMQRust listens on queue `Q`, and a producer on ActiveMQ sends to `Q`
- **THEN** the consumer on ActiveMQRust receives the message

#### Scenario: ActiveMQRust to ActiveMQ
- **WHEN** ActiveMQRust has a connector to an ActiveMQ 5.19.x broker, a subscriber on ActiveMQ listens on topic `T`, and a producer on ActiveMQRust publishes to `T`
- **THEN** the subscriber on ActiveMQ receives the message once

### Requirement: Deliberate differences from ActiveMQ networks
Connectors SHALL be static: discovery (`multicast://`, `masterslave:`, dynamic discovery agents) SHALL NOT be supported. `replayWhenNoConsumers`, `decreaseNetworkConsumerPriority`, `staticallyIncludedDestinations`, networked durable subscriptions and virtual destinations SHALL NOT be supported. Non-persistent messages SHALL be forwarded synchronously like persistent ones. Duplex connections SHALL be accepted only from the users listed in `[network_accept] duplex_users`. A message forwarded to a node whose consumer has gone SHALL stay on that node until a consumer appears there or the message expires.

#### Scenario: Stranded message
- **WHEN** A forwards a message to B for B's only consumer on queue `Q`, and that consumer closes before receiving it
- **THEN** the message stays in B's queue `Q` and is not returned to A
