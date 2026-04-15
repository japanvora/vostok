# Strategy Research Loop

## Core Use Case

The primary research workflow is:

1. Ask the agent to propose 10 institutional-grade strategy candidates.
2. Convert each candidate into a validated `StrategySpec`.
3. Save all 10 as a research batch.
4. Run backtests across a selected stock universe.
5. Train models where applicable.
6. Score and rank all candidates.
7. Select the best 2-3.
8. Archive the rest with metrics and diagnostics.
9. Request another 10 candidates informed by prior winners.

## Research Discipline Requirements

To keep this loop credible:

- use time-based train/validation/test separation
- avoid future leakage
- test across multiple stocks, not one symbol
- include costs and slippage assumptions
- track strategy stability across periods
- track trade count and exposure

## Ranking Framework

The ranking engine should not optimize on one metric only.

Recommended metrics:

- annualized return
- Sharpe ratio
- Sortino ratio
- max drawdown
- Calmar ratio
- profit factor
- win rate
- average trade expectancy
- turnover
- stability across symbols
- stability across train/test segments

## Strategy Categories the Agent Can Explore

Examples:

- trend continuation
- momentum breakout
- mean reversion
- volatility compression and expansion
- gap continuation
- swing pullback
- intraday range breakout
- sector-relative strength
- cross-sectional momentum
- rule-based entries with model-based filters

## Important Guardrail

The agent must generate candidates within a bounded grammar and indicator library. Otherwise the system will drift toward unmaintainable and overfit designs.
