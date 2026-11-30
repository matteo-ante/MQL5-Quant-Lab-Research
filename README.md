# MQL5 Quant Lab — Independent Research

**Seeking quantitative researchers, MQL5 developers, and independent strategy reviewers.**

This repository is the **public research and collaboration space** for a privately maintained MetaTrader 5 Expert Advisor. The goal is to rigorously test apparent historical performance, identify weaknesses, and improve reproducibility and risk management. **It is not a trading signal service, EA sales page, or investment solicitation.**

## Historical simulation snapshot

A maintainer-supplied MetaTrader 5 Strategy Tester report for **2020–2026** presents the following results. These values are *reported simulations*, not independently reproduced, audited or live trading results.

| Reported metric | Value |
| --- | ---: |
| Initial test capital | EUR 10,000 |
| Net simulated profit | EUR 56,452.71 |
| Ending test balance | EUR 66,452.71 |
| Total simulated return | +564.53% |
| Profit factor | 6.29 |
| MetaTrader 5 tester Sharpe ratio | 5.28 |
| MT5 relative equity drawdown | 19.21% |
| Closed trades | 139 |
| Tester-reported data quality | 100% real ticks |
| Reported date range | 2020–2026 |

**Critical caveats:** The model has not yet been independently reproduced. The tester Sharpe ratio should not be assumed to be an annualized portfolio Sharpe. The sample contains only 139 completed trades; overfitting, data quality, changing instrument specifications, costs, risk-controls, execution and cross-broker portability require investigation. These results are **not evidence of future returns**.

## What we are looking for

- **Statistical review:** model-selection bias, overfitting risk, walk-forward and strictly out-of-sample protocols.
- **MQL5 expertise:** MT5 Strategy Tester accuracy, multi-symbol execution, fill models and risk-control logic.
- **Stress testing:** cross-broker tick data, spreads, commissions, slippage, contract specifications and overnight costs.
- **Risk research:** bootstrap/Monte Carlo drawdown, concentration and overlapping positions.
- **Reproducibility:** comparison of full trade lists across independent, sanitized runs.

## Hands-on contribution

**Want to inspect and improve the actual MQL5 source?** See [COLLABORATION.md](COLLABORATION.md) and introduce yourself in [Issue #4](../../issues/4). Approved collaborators may receive access to a separate private source repository to work through branches and pull requests. Access is selective and source code is not publicly licensed.

## Get involved today

**[Start or join a discussion in Issues](../../issues)** — propose a test, flag a statistical concern, or describe your experience with MQL5 validation. Read [STRATEGY_OVERVIEW.md](STRATEGY_OVERVIEW.md), [BACKTEST.md](BACKTEST.md), [TESTING.md](TESTING.md), [CONTRIBUTING.md](CONTRIBUTING.md) and [ROADMAP.md](ROADMAP.md).

We welcome constructive criticism **especially when a hypothesis would falsify the reported result**. Interested collaborators can introduce themselves in an issue. The maintainer may invite selected developers to a separate private code repository; submitting an issue does **not** imply source access.

## Security and intellectual property

The original source, binary and tester files are **not hosted publicly**. Original tester exports may include personal or integration configuration and are not suitable for posting without review. Do not include credentials, broker account numbers, private logs or identifying details in issues. No EA source-code license is offered here.

## Disclaimer

Research and educational discussion only, not financial advice. Historical/backtested performance is simulated and may not reflect real execution or future market behavior.
