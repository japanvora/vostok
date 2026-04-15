# Project Expectations

## Objective

Vostok is expected to become a reusable strategy platform rather than a one-off trading codebase. It should support both human-driven and agent-driven research workflows, and it should be able to serve as the foundation for multiple Python trading projects.

## What Success Looks Like

Success means a user can:

1. Connect a broker and validate credentials.
2. Sync and search instruments.
3. Fetch and store historical OHLCV data for a stock universe.
4. Define strategies using a stable spec.
5. Run batch backtests across many stocks and time ranges.
6. Train models on strategy outputs where applicable.
7. Rank the strategies using robust metrics.
8. Select the best 2-3 from each generated batch.
9. Repeat the cycle with another candidate batch.
10. Promote shortlisted strategies into paper and eventually live environments.

## Non-Negotiable Expectations

- Broker adapters must be swappable.
- Strategy definitions must be portable and versioned.
- Historical and live data access must be exposed through interfaces, not hardcoded implementations.
- Research batches must be reproducible.
- Results must be stored with enough metadata to explain how a strategy was generated, tested, trained, and selected.
- Agent-generated strategies must be constrained by schema and validation rules.
- The platform must support web-based interaction without requiring direct code edits for every experiment.

## Expected User Types

- Solo quant researcher
- Discretionary trader using a systematic research assistant
- Engineering operator managing data and deployment
- Agent workflow orchestrator

## Expected Modes of Operation

- Manual strategy design
- Agent-generated strategy batches
- Batch backtest and model training
- Paper-trading review
- Live deployment after approval

## Constraints

- Avoid coupling strategy logic to a single broker.
- Avoid coupling the research engine to a single instrument or strategy style.
- Avoid arbitrary code generation for strategies when a structured spec is sufficient.
- Keep the first release architecture simple enough to implement, but robust enough to avoid a rewrite.

## Quality Bar

Institutional-grade in this context means:

- no future leakage
- clear train/validation/test boundaries
- walk-forward capable design
- reproducible experiment metadata
- consistent performance reporting
- auditability of strategy promotion decisions
