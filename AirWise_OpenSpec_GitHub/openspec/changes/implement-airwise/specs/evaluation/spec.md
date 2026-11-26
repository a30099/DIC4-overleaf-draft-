## ADDED Requirements

### Requirement: Forecast evaluation
The system SHALL report MAE, RMSE, category accuracy and macro-F1 at 1, 6, 12 and 24 hours.

#### Scenario: Chronological split
- **GIVEN** 2023–2024 training and 2025 test data exist
- **WHEN** E1 runs
- **THEN** persistence and daily baselines are compared with learned models

### Requirement: Scenario evaluation
The study SHALL compare three systems on 50 scenarios including 10 failure or missing-information cases.

#### Scenario: Independent scoring
- **GIVEN** two raters have labeled responses
- **WHEN** E2 is summarized
- **THEN** agreement, hallucination, citation and clarification rates and Cohen’s kappa are reported

### Requirement: User survey
The study SHALL target at least 20 voluntary respondents across five randomized paired scenarios.

#### Scenario: Survey summary
- **GIVEN** paired responses are collected
- **WHEN** E3 is summarized
- **THEN** preference, confidence and clarity are reported descriptively
