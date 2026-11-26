## ADDED Requirements

### Requirement: Official rules
The system SHALL select a versioned rule using AQI category, population and activity intensity.

#### Scenario: Sensitive population
- **GIVEN** a sensitive user has a predicted AQI of 98 with upper bound 113
- **WHEN** the decision is computed
- **THEN** the orange category is used and the precautionary policy is disclosed

### Requirement: Missing rule
The system SHALL withhold personalized assurances when no reviewed rule matches.

#### Scenario: No matching rule
- **GIVEN** a rule is missing
- **WHEN** a recommendation is requested
- **THEN** official guidance is returned without invented advice
