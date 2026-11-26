## ADDED Requirements

### Requirement: Future forecast
The system SHALL produce a forecast for supported horizons up to 24 hours with issuance time and model version.

#### Scenario: Future request
- **GIVEN** valid history and required features exist
- **WHEN** a six-hour forecast is requested
- **THEN** the result includes estimate and uncertainty interval

### Requirement: Temporal integrity
The system SHALL exclude features unavailable at forecast issuance.

#### Scenario: Held-out evaluation
- **GIVEN** 2025 observations are held out
- **WHEN** features are generated
- **THEN** no future observations enter the inputs
