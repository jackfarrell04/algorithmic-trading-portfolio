# AI-Assisted Algorithmic Trading System
**Jack Farrell | Finance student, University of Alabama | December 2026 – present**

An ongoing independent learning project exploring how financial market data, Python, rule-based decision-making, and automated paper trading fit together. I use AI-assisted development to build, understand, and refine research tools while learning the fundamentals of systematic investing.

## Project overview

- **Market research:** stock and ETF data, opening-range breakout signals, and trend-following experiments.
- **Simulation:** Alpaca paper-trading API for simulated order execution; research and backtesting modules for comparing strategy behavior.
- **Risk controls:** position limits, duplicate-order safeguards, defined exits, and an emphasis on avoiding leverage and short selling.
- **Monitoring:** portfolio dashboards, trade tracking, and scheduled research runs.

## Workflow

Market data → data validation → strategy signal → risk checks → paper execution → trade log → strategy review

## Offline demonstration

This simplified, AI-assisted educational example illustrates one concept explored in the project: comparing the latest price with a moving average. It uses synthetic prices, requires no external packages or credentials, and does not place orders. It is intentionally not the private bot's source code.

```python
from statistics import mean
from math import isfinite

def trend_signal(prices):
    if len(prices) < 5 or any(not isfinite(p) or p <= 0 for p in prices):
        raise ValueError('Five valid positive prices are required')
    moving_average = mean(prices[-5:])
    return 'ABOVE_AVERAGE' if prices[-1] > moving_average else 'AT_OR_BELOW_AVERAGE'

# Synthetic prices, for illustration only
print(trend_signal([100.0, 101.0, 99.0, 102.0, 103.0]))
```

Expected example output: `ABOVE_AVERAGE`.

## Evaluation and limitations

I am learning to evaluate strategies using simulated trade logs, return and drawdown, win rate, and comparisons with simple benchmarks. Paper-trading fills and historical backtests may differ from real execution because of slippage, fees, liquidity, and overfitting. Verified performance statistics have not been published here; no profitability claim is made.

## What I am learning

Python fundamentals, API integration, financial markets, data validation, systematic strategy testing, risk awareness, and how to communicate results responsibly.

The operational bot, brokerage credentials, account data, and server configuration are intentionally private. This repository is a standalone portfolio overview and demonstration, not a trading service or investment recommendation.
