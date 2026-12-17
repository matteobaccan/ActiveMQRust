## 1. Reference and protocol

- [ ] 1.1 Record a real ActiveMQ 6.x bridge between two ActiveMQ brokers (both directions, duplex and not) and keep the frames as golden files: `BrokerInfo` with `networkProperties`, the bridge's `ConnectionInfo`, its advisory `ConsumerInfo`, consumer advisory messages, demand `ConsumerInfo` with `brokerPath`, forwarded messages
- [ ] 1.2 Write down in `design.md` the field values taken from `DemandForwardingBridgeSupport` and `AdvisoryBroker` (client ID of the bridge connection, `ProducerId` of forwarded messages, advisory message properties), and confirm that duplicate detection keys on the producer and sequence of the `MessageId`
- [ ] 1.3 Codec: `brokerPath`, `networkSubscription`, `networkConnection`, `duplexConnection`, `networkProperties` round-trip against the golden frames
- [ ] 1.4 Client-side OpenWire negotiation (`WireFormatInfo`, `BrokerInfo`, `ConnectionInfo`, responses) over plain TCP and TLS

## 2. Broker

- [ ] 2.1 Consumer advisories: add and remove, replay of existing consumers, `consumerCount`, wildcard advisory consumers, built only while subscribed
- [ ] 2.2 Network subscriptions on destinations: `brokerPath` and TTL filtering at creation and at dispatch, round-robin on queues, prefetch, marked as network
- [ ] 2.3 `brokerPath` appended to forwarded messages; `MessageId`, headers, properties and compressed bodies kept
- [ ] 2.4 Remote temporary destinations: learn from advisories, accept sends, refuse consumers, forget on REMOVE or disconnect; never a network subscription on a local temporary destination
- [ ] 2.5 Returns of a network subscription never count as poison and never reach `ActiveMQ.DLQ`

## 3. Connectors

- [ ] 3.1 Connector task per `[[network]]` entry: connect, announce `BrokerInfo`, subscribe to consumer and temporary destination advisories, build demand subscriptions from include and exclude filters
- [ ] 3.2 Conduit subscriptions with the shared-selector rule; one subscription per consumer when disabled
- [ ] 3.3 Pipelined synchronous forwarding with local ack after the remote `Response`; pause and retry on `ResourceAllocationException`; failed counter for other exceptions
- [ ] 3.4 Reconnection with doubling delay and reset, state-change logging, connector-to-itself detection, shutdown before the listeners
- [ ] 3.5 Duplex: `networkProperties` from the dialing side, validated, mirror bridge on the accepting side, `[network_accept] duplex_users`
- [ ] 3.6 Inbound network connections: authentication and bans as clients, remote broker name and ID recorded
- [ ] 3.7 TLS client side: `tls_ca`, host name check, optional client certificate, `tls.min_version`

## 4. Configuration and console

- [ ] 4.1 `[[network]]` and `[network_accept]` keys, validation naming each key, `check-config`, template and `mqrust.example.toml` kept identical
- [ ] 4.2 Network page and `/api/network`; network connections on the Connections page; network subscriptions marked in consumer lists; styles in `style.css`

## 5. Tests

- [ ] 5.1 Rust tests with two and three nodes in one process for every scenario of the specs (queues, topics, conduit, TTL, loops, temporary destinations, duplex, memory limit, connection loss, reconnection, connector to itself)
- [ ] 5.2 Fuzz: forwarded-message and advisory shapes added to `fuzz/seeds/decode_frame`
- [ ] 5.3 Java integration (`tests/java-it`, clients 5.19.11 and 6.3.2): producer and consumer on different nodes, request/reply over a temporary queue across nodes, topic fan-out across nodes
- [ ] 5.4 Interoperability: ActiveMQ 6.x and 5.19.x as remote node and as dialing node, queues and topics in both directions

## 6. Documentation

- [ ] 6.1 README: network of brokers, configuration example, TTL and full mesh, stranded messages, plain-text password, differences from ActiveMQ
- [ ] 6.2 CHANGELOG entry under Unreleased
- [ ] 6.3 `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test --release`
