## Context
Original proposal: eight modules (user, query/profile, planner, acquisition, analytics, knowledge, decision, output). MCP is a DIC4 extension of tool calling.

## Goals / Non-Goals
Ground recommendations in observations, forecasts and versioned official guidance. No diagnosis, medication advice, or uncalibrated micro-sensor integration.

## Decisions
Planner acts as MCP client; Python MCP server exposes tools below. Deterministic decision and evidence checks remain application-controlled. All timestamps include timezone; use Asia/Taipei for display.

| Tool | Inputs | Outputs |
|---|---|---|
| get_aqi | location | station_id, distance_km, observed_at, aqi, pollutant, source, status |
| get_weather | location, target_time | forecast values, issued_at, source, status |
| get_history | station_id, hours=72 | hourly records, source, status |
| forecast_aqi | station_id, target_time | estimate, lower, upper, model_version, issued_at, status |
| lookup_rule | category, group, intensity | rule_id, action, source_version, source |
| retrieve_guidance | topic, top_k=3 | passages, document IDs, source URLs |

Proposed freshness threshold: 2 hours, configurable and subject to data cadence review. Up to two alternate stations after initial failure. Future requests require forecast evidence; no silent substitution of current AQI. XGBoost primary, persistence and previous-day baselines; LSTM optional. Use chronological validation residuals to calibrate intervals. Sensitive users use upper-bound category when it crosses a boundary. Missing rule or evidence returns official guidance without a personalized assurance. RAG text is untrusted data. Final evidence contains station, time, forecast interval, rule ID and documents; deterministic template on failed checks.

## Risks / Trade-offs
Station distance limits representativeness; weather archive availability limits retrospective testing. Rule versioning and manual review are necessary. User profile data should be minimized. No experimental results yet.

## Open Questions
Confirm official guidance revision, station freshness policy, author names and target conference; inspect existing repo before integration.
