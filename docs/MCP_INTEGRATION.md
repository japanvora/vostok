# MCP Integration

## Why MCP Exists in Vostok

The agent layer should not bypass the platform and manipulate internal files or code arbitrarily. MCP provides a clean, auditable tool layer for strategy research operations.

## Design Goal

The agent should operate through stable, validated tools such as:

- listing datasets
- creating research batches
- submitting strategy specs
- running backtests
- training models
- comparing results
- promoting strategies

## Example Tool Surface

- `list_datasets`
- `load_dataset`
- `search_instruments`
- `create_research_batch`
- `submit_strategy_spec`
- `validate_strategy_spec`
- `run_batch_backtest`
- `train_strategy_model`
- `get_batch_results`
- `compare_strategies`
- `shortlist_strategies`
- `promote_to_paper`

## Rules for Agent Safety

- strategy generation should produce structured specs, not arbitrary Python
- every tool call must validate inputs
- research results must be persisted before being exposed as final decisions
- promotion to live must always require explicit approval gates

## MCP Deployment Pattern

Recommended shape:

- `research_api`: internal application API
- `mcp_server`: thin wrapper exposing selected capabilities to agents

This keeps business logic in the main service layer while MCP remains an interface layer rather than the core runtime.
