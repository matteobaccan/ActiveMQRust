## MODIFIED Requirements

### Requirement: Advisory topics
The broker SHALL accept consumers on `ActiveMQ.Advisory.*` topics, including the composite `ActiveMQ.Advisory.TempQueue,ActiveMQ.Advisory.TempTopic` that the Java driver creates by default, and wildcard consumers on advisory topics such as `ActiveMQ.Advisory.Consumer.>`, and reply with `Response`. Consumers on `ActiveMQ.Advisory.TempQueue` and `ActiveMQ.Advisory.TempTopic` SHALL receive, as ActiveMQ does, a message carrying a `DestinationInfo` (operation ADD) for every temporary destination of that kind that exists when they subscribe, then one `DestinationInfo` (ADD or REMOVE) whenever a temporary destination of that kind is created or deleted. The driver uses these messages to know which temporary destinations still exist. Consumers on `ActiveMQ.Advisory.Consumer.Queue.<name>` and `ActiveMQ.Advisory.Consumer.Topic.<name>`, or on a wildcard covering them, SHALL receive, as ActiveMQ does, a message carrying the `ConsumerInfo` of every consumer that exists on a matching destination when they subscribe, then one message carrying the `ConsumerInfo` whenever a consumer is added and one carrying a `RemoveInfo` whenever a consumer is removed, each with the `consumerCount` property. Consumers on advisory topics SHALL NOT themselves produce consumer advisories. Consumer advisories SHALL be built only while at least one consumer is subscribed to a matching advisory topic. No other advisory message SHALL be published, and advisory topics SHALL NOT be listed as user destinations.

#### Scenario: Default driver advisory consumer
- **WHEN** a Java client with `watchTopicAdvisories=true` (default) connects
- **THEN** its advisory consumer is accepted, and the connection works normally

#### Scenario: Temporary destination advisories
- **WHEN** a client has a consumer on `ActiveMQ.Advisory.TempQueue` and another connection creates and later deletes a temporary queue
- **THEN** the consumer receives a `DestinationInfo` advisory with operation ADD for that queue, then one with operation REMOVE

#### Scenario: Consumer advisories
- **WHEN** queue `ORDERS` has one consumer, a client subscribes to `ActiveMQ.Advisory.Consumer.Queue.ORDERS`, and a second consumer is then created on `ORDERS` and closed
- **THEN** the advisory subscriber receives a `ConsumerInfo` for the first consumer, a `ConsumerInfo` for the second with `consumerCount` 2, then a `RemoveInfo` for the second with `consumerCount` 1

#### Scenario: No other advisories
- **WHEN** a client has a consumer on another advisory topic, such as `ActiveMQ.Advisory.Connection`
- **THEN** the consumer is accepted and receives no messages
