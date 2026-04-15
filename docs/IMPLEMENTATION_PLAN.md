# Implementation Plan

## Phase 0: Repo Foundation

Deliverables:

- repository structure
- initial documentation
- schema drafts
- package boundaries

Status:

- planned and documented in this repo

## Phase 1: Core Interfaces and Domain Models

Build:

- broker interfaces
- market-data interfaces
- instrument interfaces
- storage interfaces
- strategy and signal models

Exit criteria:

- all core abstractions compile cleanly
- no project-specific assumptions embedded in interfaces

## Phase 2: Data and Instrument Services

Build:

- Zerodha historical data adapter
- Zerodha live WebSocket adapter
- Kotak instrument adapter
- normalized instrument catalog
- historical dataset persistence

Exit criteria:

- fetch/store/query OHLCV for a stock universe
- search instruments through a normalized interface

## Phase 3: Strategy Spec and Compiler

Build:

- JSON schema for `StrategySpec`
- server-side validation
- compiler from strategy spec to executable rule graph
- indicator dependency resolution

Exit criteria:

- strategy specs can be validated and executed without handwritten per-strategy code

## Phase 4: Backtest Engine

Build:

- event-driven backtest engine
- cost and slippage models
- multi-symbol runs
- metrics and trade reports

Exit criteria:

- stable backtest API for both manual and agent-generated strategies

## Phase 5: Research Batch Engine

Build:

- batch creation
- batch strategy storage
- experiment runners
- ranking engine
- top-2-or-3 shortlisting workflow

Exit criteria:

- submit 10 strategies, run them, rank them, shortlist them

## Phase 6: Model Training

Build:

- feature extraction from strategy events
- train/validation/test pipelines
- model artifact tracking
- result comparison against pure rules

Exit criteria:

- rule-plus-model evaluation works as a first-class workflow

## Phase 7: MCP Tooling

Build:

- MCP server
- tool contracts for batch and research operations
- safe action boundaries for agents

Exit criteria:

- agent can generate strategies and run research without arbitrary code execution

## Phase 8: Web Application

Build:

- strategy builder pages
- dataset pages
- batch execution dashboard
- results comparison pages
- shortlist and promotion pages

Exit criteria:

- full research loop is usable from a browser

## Phase 9: Paper and Live Promotion

Build:

- paper deployment
- runtime monitoring
- operator approvals
- live promotion gates

Exit criteria:

- selected strategies can move into supervised runtime environments

## Suggested Early Technical Stack

- FastAPI
- PostgreSQL
- DuckDB or Parquet
- background worker queue
- React or Next.js
- Pydantic models
- MCP server layer for agent access
