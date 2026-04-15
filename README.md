# Vostok

Vostok is a modular strategy research and deployment platform for Python-based trading systems.

It is designed to separate broker and market-data infrastructure from strategy research, model training, backtesting, and web-based orchestration. The goal is to make the platform reusable across projects rather than tied to a single instrument, broker, or strategy family.

## Purpose

Vostok exists to solve two related problems:

1. Build a plug-and-play trading infrastructure layer that can be reused in any Python trading project.
2. Build an agent-driven research lab that can generate, test, rank, and promote strategy batches at scale.

## Product Scope

Vostok is intended to support:

- Broker login and session handling
- Instrument master sync
- Historical data fetching and storage
- Live WebSocket market-data subscriptions
- Indicator computation
- Strategy definition through a structured spec
- Backtesting and validation
- Model training on top of strategy candidates
- Batch experimentation across a stock universe
- Ranking and shortlisting of high-quality strategies
- Paper-trading and live deployment pathways
- Web-based research and operations UI
- MCP-compatible tool surfaces for agent orchestration

## High-Level Vision

Vostok should evolve into a strategy operating system with three primary layers:

- `trading_core`: reusable infrastructure
- `research_core`: experiment, batch, ranking, and model workflows
- `vostok_studio`: web application for human and agent interaction

## Initial Repo Layout

```text
vostok/
  README.md
  .gitignore
  docs/
    PROJECT_EXPECTATIONS.md
    PRODUCT_REQUIREMENTS.md
    ARCHITECTURE.md
    IMPLEMENTATION_PLAN.md
    MCP_INTEGRATION.md
    STRATEGY_RESEARCH_LOOP.md
    REPO_STRUCTURE.md
  schemas/
    strategy_spec.schema.json
    research_batch.schema.json
  apps/
  packages/
  artifacts/
```

## Core Principles

- Infrastructure must be reusable across projects.
- Strategy logic must be declarative where possible.
- Broker-specific details must remain behind adapters.
- Research runs must be reproducible and auditable.
- Agent actions must be constrained by stable tool interfaces.
- No-code or low-code strategy building should compile to the same internal strategy spec used by code-first workflows.
- Promotion from research to paper to live must use the same strategy definition with different runtime environments.

## First Deliverable

The first deliverable in this repository is not a trading engine. It is a clear blueprint that defines:

- what Vostok is expected to do
- how the system should be structured
- how experiments should be run
- how MCP should be integrated
- how implementation should be phased

## Immediate Next Steps

1. Finalize package boundaries and interfaces.
2. Implement the strategy spec compiler and validator.
3. Build the historical data and instrument services.
4. Build the batch research engine.
5. Add MCP tools on top of the research API.
6. Build the web UI for strategy creation, experimentation, and selection.
