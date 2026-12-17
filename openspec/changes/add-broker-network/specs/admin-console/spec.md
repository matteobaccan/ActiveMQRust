## MODIFIED Requirements

### Requirement: Connections page
`/connections` SHALL list every open OpenWire connection with: ConnectionId, username, remote IP and port, negotiated OpenWire version, connection time, and the number of sessions, consumers and producers. A network connection from another broker SHALL be marked as such, with the remote broker name, and outgoing connector connections SHALL be listed on the Network page instead.

#### Scenario: One client
- **WHEN** a Java 6.x client connects as `app1` and opens one session with one consumer and one producer
- **THEN** `/connections` lists its ConnectionId, `app1`, its remote address, OpenWire version 12, its connection time, 1 session, 1 consumer and 1 producer

#### Scenario: Closed connection disappears
- **WHEN** that client closes its connection
- **THEN** the connection is no longer listed

#### Scenario: Network connection marked
- **WHEN** node A's connector is connected to node B
- **THEN** B's `/connections` lists that connection marked as a network connection from A's broker name
