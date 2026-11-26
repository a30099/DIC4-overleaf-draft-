## Why
Current AQI displays do not answer personalized future activity questions. AirWise separates LLM interpretation from forecast and official-rule decisions.

## What Changes
- Expose data, prediction and knowledge tools through MCP.
- Produce deterministic recommendations and evidence-bound explanations.
- Evaluate forecasts, recommendation quality and preliminary user preference.

## Capabilities
### New Capabilities
- `air-quality-data`: station observations and weather/history provenance.
- `aqi-forecast`: 1–24 hour predictions and uncertainty.
- `health-guidance`: official rules and conservative decisions.
- `agent-orchestration`: MCP tools, clarification and evidence checks.
- `evaluation`: reproducible E1–E3 studies.

### Modified Capabilities
None assumed; existing repository contents have not been inspected.

## Impact
Proposed Python modules under src/airwise, knowledge YAML, evaluation fixtures and Streamlit UI. Requires MOENV and CWA API credentials; never commit secrets. No clinical diagnosis or safety guarantees.
