# Product Requirements

## 1. Broker and Session Layer

The system must support:

- broker login
- session validation
- session refresh when supported
- credential storage abstraction
- broker capability discovery

Initial target integrations:

- Zerodha for historical and live market data
- Kotak for execution and instrument integration

## 2. Instrument Layer

The system must support:

- instrument sync from brokers
- normalized instrument catalog
- search by symbol, exchange, expiry, strike, option type
- versioning or timestamping of instrument sync runs

## 3. Historical Data Layer

The system must support:

- historical OHLCV fetch jobs
- persistent storage
- querying by symbol, timeframe, date range
- health checks for missing bars and duplicates

## 4. Indicator Layer

The system must support:

- a registry of indicators
- deterministic calculations
- reuse of indicators across strategies
- caching or materialization where practical

## 5. Strategy Layer

The system must support:

- a schema-based strategy definition
- entry rules
- exit rules
- risk and sizing rules
- optional model-based filters
- versioning of strategy specs

## 6. Backtest Layer

The system must support:

- multi-symbol testing
- configurable date ranges
- realistic transaction cost assumptions
- slippage model support
- strategy comparison
- result persistence

## 7. Research Batch Layer

The system must support:

- creating a batch of 10 candidate strategies
- validating and storing all candidates
- executing a full research batch
- ranking each candidate
- shortlisting top 2-3
- preserving rejected candidates for analysis

## 8. Model Training Layer

The system must support:

- training models on strategy-derived datasets
- tracking features, labels, and train windows
- persisting model artifacts and metadata
- comparing rule-only vs rule-plus-model performance

## 9. Web Application

The system must support:

- broker connection management
- dataset management
- strategy builder
- research batch creation
- results inspection
- shortlist promotion

## 10. Agent and MCP Layer

The system must support:

- agent-safe tools for dataset access
- strategy batch submission
- backtest execution
- model training execution
- results retrieval
- strategy comparison
- shortlist promotion
