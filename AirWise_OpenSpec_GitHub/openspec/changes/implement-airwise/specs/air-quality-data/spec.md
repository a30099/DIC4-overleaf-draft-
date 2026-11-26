## ADDED Requirements

### Requirement: Observation provenance
The system SHALL return station ID, observation timestamp, AQI, source and distance for valid observations.

#### Scenario: Valid station data
- **GIVEN** a nearby station has a fresh observation
- **WHEN** the planner requests AQI
- **THEN** the result includes the observation and provenance

### Requirement: Unavailable data
The system SHALL attempt no more than two alternate stations after an invalid initial observation and SHALL return an unavailable status if all fail.

#### Scenario: All stations unavailable
- **GIVEN** the initial and two alternate stations are invalid
- **WHEN** AQI is requested
- **THEN** the response contains an official link and no invented AQI
