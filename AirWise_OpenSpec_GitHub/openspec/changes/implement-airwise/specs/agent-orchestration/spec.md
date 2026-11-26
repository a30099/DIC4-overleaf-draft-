## ADDED Requirements

### Requirement: Clarification
The planner SHALL request missing required context before personalized decisions.

#### Scenario: Missing location
- **GIVEN** no location is provided
- **WHEN** the query is parsed
- **THEN** the agent asks for location

### Requirement: MCP evidence
The agent SHALL obtain relevant tool evidence through MCP before making numerical claims.

#### Scenario: Future activity
- **GIVEN** a valid future query is supplied
- **WHEN** the planner invokes tools
- **THEN** the decision receives forecast and rule evidence

### Requirement: Evidence validation
The system SHALL reject unsupported numeric claims and rule overrides.

#### Scenario: Unsupported explanation
- **GIVEN** the generated explanation contradicts the evidence
- **WHEN** validation runs
- **THEN** a deterministic template replaces it
