# Session Report - 2026-04-15

## Summary

This session created the initial `vostok` repository as a separate project on the Desktop and pushed the first documentation-first blueprint to GitHub.

Repository:

- Local: `C:\Users\lenovo\Desktop\vostok`
- Remote: `https://github.com/japanvora/vostok.git`

Branch state:

- current branch: `main`
- remote tracking configured: `origin/main`

Initial commit:

- `bd0aabd` - `Initial Vostok project blueprint`

## What Was Decided

Vostok will be a modular strategy research and deployment platform with two major goals:

1. A reusable plug-and-play trading infrastructure layer for Python projects.
2. An agent-driven research lab that can generate, validate, backtest, train, rank, and shortlist strategy batches.

The intended system shape is:

- `trading_core`: broker, market data, instruments, storage, indicators, strategy spec, backtest, execution
- `research_core`: batch experiments, ranking, model training, reporting
- `vostok_studio`: web application for strategy design, research, and promotion
- `mcp_server`: controlled tool surface for agent workflows

## What Was Created

### Top-level files

- `README.md`
- `.gitignore`

### Documentation

- `docs/PROJECT_EXPECTATIONS.md`
- `docs/PRODUCT_REQUIREMENTS.md`
- `docs/ARCHITECTURE.md`
- `docs/IMPLEMENTATION_PLAN.md`
- `docs/MCP_INTEGRATION.md`
- `docs/STRATEGY_RESEARCH_LOOP.md`
- `docs/REPO_STRUCTURE.md`

### Schema drafts

- `schemas/strategy_spec.schema.json`
- `schemas/research_batch.schema.json`

### Empty structure scaffolding

- `apps/`
- `packages/`
- `artifacts/`

## Key Product Direction Captured

The documentation now reflects these decisions:

- broker login, instrument sync, historical fetch, and live feed must be reusable across projects
- strategies should be represented as structured specs instead of ad hoc Python per experiment
- the research loop should support agent-generated batches of 10 strategies
- all 10 should be stored and evaluated, then top 2-3 shortlisted
- model training should be treated as a first-class workflow layered on top of rule-based strategy definitions
- MCP should expose safe, validated research operations rather than unrestricted internal access

## Important Session Constraints and Notes

- The user explicitly requested that `orion` should not be modified further for this work.
- A separate `vostok` repo was therefore created on the Desktop.
- During an earlier interrupted step, a `vostok` skeleton may also exist inside the `orion` workspace. It was not used for the final result and should be ignored unless the user later wants it deleted.
- GitHub CLI is not installed on this machine, but normal `git` push over HTTPS worked successfully.

## Current Repo State

The repository is documentation-first only. No application code, package code, or service code has been implemented yet.

The repository currently serves as a blueprint and planning baseline.

## Recommended Next Session Starting Point

The next session should move from planning to executable design artifacts in this order:

1. Define the package boundaries in detail.
2. Draft the core Python interfaces and domain models.
3. Design the metadata database schema.
4. Expand the strategy spec into a real executable contract.
5. Define the MCP tool contracts.
6. Create the first implementation skeleton for `trading_core` and `research_core`.

## Concrete Next Tasks

### Task 1: Domain models

Create a document or code module defining:

- `BrokerSession`
- `Instrument`
- `Bar`
- `IndicatorDefinition`
- `StrategySpec`
- `Signal`
- `BacktestRun`
- `ResearchBatch`
- `ModelRun`
- `PerformanceReport`

### Task 2: Database schema draft

Add a new document describing tables for:

- broker connections
- instrument catalog
- datasets
- strategy specs
- research batches
- backtest runs
- model runs
- rankings
- promotions

### Task 3: MCP tool contract draft

Add a document that defines:

- `create_research_batch`
- `submit_strategy_spec`
- `validate_strategy_spec`
- `run_batch_backtest`
- `train_strategy_model`
- `get_batch_results`
- `compare_strategies`
- `shortlist_strategies`
- `promote_to_paper`

### Task 4: First code skeleton

Create package scaffolding for:

- `packages/trading_core/`
- `packages/research_core/`
- `apps/research_api/`
- `apps/mcp_server/`

with placeholder modules and README files.

## Resume Prompt for Next Session

Use this prompt next time to continue cleanly:

`Continue Vostok from the Desktop repo. Start by drafting the core package interfaces, database schema, and MCP tool contracts based on the existing docs, without touching Orion.`

## Git Reference

Remote:

- `origin -> https://github.com/japanvora/vostok.git`

Suggested next commit scope:

- domain model draft
- database schema draft
- MCP tool contract draft
- package skeleton
