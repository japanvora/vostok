# Repo Structure

## Planned Structure

```text
vostok/
  apps/
    studio_web/
    research_api/
    mcp_server/
  packages/
    trading_core/
      brokers/
      market_data/
      instruments/
      storage/
      indicators/
      strategy_spec/
      backtest/
      execution/
    research_core/
      batches/
      ranking/
      training/
      reporting/
  docs/
  schemas/
  artifacts/
```

## Short Description

- `apps/studio_web`: human-facing web application
- `apps/research_api`: application API for research and orchestration
- `apps/mcp_server`: MCP adapter layer for agent interactions
- `packages/trading_core`: reusable trading infrastructure
- `packages/research_core`: experiment execution and evaluation logic
- `artifacts`: generated outputs and local artifacts

## Rule

No application-specific logic should leak into the reusable package boundaries without explicit justification.
