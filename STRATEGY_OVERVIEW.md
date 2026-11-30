# Strategy overview — architecture, not source disclosure

This document describes the **general research architecture** of a privately maintained MetaTrader 5 Expert Advisor, to enable more informed technical feedback without publishing proprietary thresholds or code. It is not a complete specification from which every trade can be reproduced.

## Strategy type and market context

- **Rule-based, multi-instrument index strategy**, with daily-timeframe signals and intraday execution windows.
- The underlying idea combines **short-term mean reversion / exhaustion** with **long-term directional and market-regime filters**.
- The privately maintained source includes a configurable instrument basket, per-instrument trading sessions and directional permissions. Exact live/test basket settings need to be verified against the final clean tester configuration.

## Signal architecture

**Entry candidates**
- A short-lookback **RSI(2)** checks whether price action is at an extreme.
- **Internal Bar Strength (IBS)** evaluates where the price sits within its daily high–low range. The implementation can evaluate the current forming bar depending on configuration; this is a reproducibility concern, not a guarantee of closed-bar signals.
- Long and short signals have distinct thresholds and directional conditions.

**Context / trade filters**
- The **200-period simple moving average (SMA200)** is used for directional slope and slope-strength checks.
- **Global and instrument-local trend/macro confirmation** can further restrict eligible trades.
- Additional fixed regime, range/volatility and price-dislocation safeguards may reject an entry (including Keltner-style and ATR-based checks).
- Session/time rules, position-state checks and risk settings can also prevent entry, even when signal conditions pass.

These conditions operate together. The description **does not imply that RSI and IBS alone generate executable trades**.

## Position management and execution

The EA has configurable sizing, time-based exit handling, trend-dependent trade management, and optional risk/exposure guards. Some controls are off in the reported historical configuration, and code existence does not demonstrate they were exercised. Platform behavior, symbol specifications, spreads, swaps, fills and bar/tick timing all require independent testing.

## Input count: an important distinction

The MQL5 source declares **69 inputs**, but these are **not 69 optimized trading-signal thresholds**. Many cover instrument configuration, position sizing, execution, optional protections, diagnostics and external notifications. The maintainer identifies **eight principal numeric entry-related settings** and reports that the core signal settings were unchanged from the first version, without systematic numerical optimization. This is a maintainer account, **not independently verified optimization-history evidence**.

Importantly, the number of *inputs* is not the same as the number of *degrees of freedom* across all decisions made while developing the EA. Manual changes to exits, filters, risk or execution after reviewing historical performance could still create selection bias.

## Evidence and limits

The current [backtest summary](BACKTEST.md) reports a 2020–2026 simulation with 139 closed trades and a profit factor of approximately 6.29. These results **have not been independently reproduced** and do not demonstrate live or future profitability. The tester's real-tick label is not a substitute for execution-cost testing, independent market data or genuinely untouched out-of-sample results.

The immediate research program includes:
1. Source / compiled-build / tester-settings provenance and trade-by-trade replication.
2. One-at-a-time **entry-parameter sensitivity testing**, without choosing a new best historical configuration.
3. Cross-broker tick-data, session/bar-timing, commission/slippage and multi-instrument risk tests.
4. Out-of-sample design and subsequent demo forward observation.

See [TESTING.md](TESTING.md) and [open research issues](../../issues) for practical test proposals.

## Questions where independent review would help

- Are mean-reversion signals with trend filtering especially exposed to regime shifts or volatility jumps?
- What bar/tick and look-ahead issues commonly arise in multi-symbol MT5 daily-signal EAs?
- How would you quantify uncertainty from only 139 completed trades and test the sensitivity of profit factor to a few unusually large winners?
- How should one evaluate parameter robustness without treating repeatedly observed historical years as untouched out-of-sample data?
- Which broker contract, session and transaction-cost assumptions would you stress first?

**Source code, exact signal thresholds, proprietary implementation and raw tester files remain private.** Technical criticism is welcome without access to them; complete signal-level review would require approved private access.

*Research discussion only. Not financial advice or an offer of trading services.*
