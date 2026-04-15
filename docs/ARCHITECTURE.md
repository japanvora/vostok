# Architecture

## Overview

Vostok should be split into distinct logical layers so the system remains reusable, testable, and safe for agent-driven workflows.

## Layer 1: Trading Core

`trading_core` contains reusable market and execution infrastructure.

Responsibilities:

- broker adapters
- market data providers
- instrument providers
- storage interfaces
- shared domain models
- indicator registry
- strategy spec compiler
- backtest engine
- paper/live execution abstractions

This layer must not contain strategy batch generation logic or web-UI concerns.

## Layer 2: Research Core

`research_core` contains experimentation and evaluation workflows.

Responsibilities:

- research batch lifecycle
- strategy candidate storage
- experiment execution orchestration
- model training jobs
- ranking logic
- reporting
- shortlist decisions

This layer consumes `trading_core` but does not own broker-specific implementation details.

## Layer 3: Studio Web App

`vostok_studio` is the web-based application.

Responsibilities:

- user authentication
- broker connection pages
- dataset pages
- strategy builder pages
- batch execution pages
- results dashboards
- promotion workflows

This layer should talk to service APIs, not directly to low-level broker logic.

## Layer 4: MCP / Agent Tools

`agent_tools` exposes safe tool surfaces.

Responsibilities:

- expose allowed actions for strategy generation and research execution
- constrain agent operations to validated workflows
- provide auditable entry points

## Canonical Domain Objects

Core models should include:

- `BrokerSession`
- `Instrument`
- `Tick`
- `Bar`
- `IndicatorDefinition`
- `StrategySpec`
- `Signal`
- `OrderIntent`
- `BacktestRun`
- `ResearchBatch`
- `ModelRun`
- `PerformanceReport`

## Recommended Storage Split

- PostgreSQL: metadata, batches, strategies, sessions, runs, rankings
- DuckDB or Parquet: large OHLCV research datasets
- filesystem/object storage: model artifacts and generated reports

## Runtime Separation

Even if the first implementation is a monolith, the architecture should treat these as separate services:

- broker service
- market-data service
- research service
- model-training worker
- web app
- MCP server

## Guiding Rule

The same `StrategySpec` must flow through:

- manual web creation
- agent generation
- backtest execution
- paper-trading deployment
- live deployment

That is the main architectural anchor.
