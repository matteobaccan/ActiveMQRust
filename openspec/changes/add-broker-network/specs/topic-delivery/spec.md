## MODIFIED Requirements

### Requirement: Temporary topics
A temporary topic SHALL deliver messages with the same rules as a topic. As for every temporary destination: it SHALL be created by `DestinationInfo` ADD from its owning connection; only the owning connection SHALL create consumers on it, others receiving `javax.jms.InvalidDestinationException`; any authenticated connection SHALL be able to publish to it; it SHALL be deleted, with its subscriptions and messages, when the owning connection closes; a synchronous publish to a temporary topic that does not exist SHALL receive `javax.jms.InvalidDestinationException`, and an asynchronous one SHALL be discarded with a debug log entry. A temporary topic owned by a remote node and learnt through a network connector SHALL count as existing, as defined in `broker-network` "Temporary destinations across nodes".

#### Scenario: Reply on a temporary topic
- **WHEN** client A creates a temporary topic and a consumer on it, sends a request with `JMSReplyTo` set to it, and client B publishes a reply there
- **THEN** client A's consumer receives the reply

#### Scenario: Foreign subscriber refused
- **WHEN** client B creates a consumer on a temporary topic owned by client A
- **THEN** client B receives `InvalidDestinationException`

#### Scenario: Owner closes
- **WHEN** the connection that owns a temporary topic closes and client B then publishes to it synchronously
- **THEN** client B receives `InvalidDestinationException`

#### Scenario: Temporary topic of a remote node
- **WHEN** a client on node B owns a temporary topic with a subscriber, node A has learnt it through its connector to B, and a client on A publishes to it synchronously
- **THEN** the publish succeeds and B's subscriber receives the message
