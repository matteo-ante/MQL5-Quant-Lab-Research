# Reported historical backtest — preliminary evidence

This page summarizes an MT5 tester export supplied by the maintainer. The original report and trading history are **not posted** because they require data sanitation and source/binary/tester provenance checks.

| Field | Reported figure |
| --- | ---: |
| Date range | 2020–2026 |
| Initial deposit | EUR 10,000 |
| Net profit | EUR 56,452.71 |
| Ending test balance | EUR 66,452.71 |
| Total profit/deposit | +564.53% |
| MT5 profit factor | 6.29 |
| MT5 tester Sharpe ratio | 5.28 |
| MT5 relative equity drawdown | 19.21% |
| Total closed trades | 139 |
| Real-tick quality | Tester-reported 100% |

**Definitions matter:** MT5 relative equity drawdown is not necessarily the same as maximum absolute equity drawdown. The tester Sharpe metric is not necessarily directly comparable to a Sharpe ratio computed from a portfolio's daily returns.

## Limitations and open questions

- No independent replication, external audit, or audited live track record has been established.
- Only 139 completed trades: uncertainty around performance estimates needs explicit analysis.
- Historical parameter selection and strategy development may introduce data-snooping bias.
- Verify the exact tested EX5 version, corresponding source, instrument list and configuration.
- Validate spreads, execution costs, swap, slippage, terminal build, margin, and broker-feed assumptions.
- Validate risk protections separately; availability of a protective function in code does not prove it was active or effective in the reported run.
- Distinguish in-sample experiments from untouched, out-of-sample evidence.

**Reproduction criterion:** publish a *sanitized*, independently generated tester setup and a trade-by-trade comparison before treating these statistics as validated.
