# Independent validation protocol

Please prioritize tests that could **disprove** the apparent advantage.

1. **Baseline provenance.** Record build version, test environment, clean configuration hash, tested EX5 identity, broker feed, instruments, timeframe and contract specifications. Do not disclose private credentials.
2. **Repeatability.** Repeat the baseline with frozen parameters, compare *all trades*, not only aggregate P&L.
3. **Out-of-sample design.** Specify which data were used for strategy development/selection and which remain genuinely untouched. Use walk-forward tests where feasible.
4. **Execution stress.** Increase spread, slippage, commissions, latency and swap assumptions; model gaps, margin pressure, missed fills and instrument specification changes.
5. **Cross-environment checks.** Run on independent broker feeds and MT5 terminal builds; investigate differences, including mixed-instrument trade histories.
6. **Statistical robustness.** Evaluate block-bootstrap drawdowns, parameter sensitivity, year-by-year returns, concentration, and the effective number of independent observations.
7. **Forward observation.** If a clean reproducible version becomes available, test on demo/paper trading and compare against tester predictions.

## Proposed issue template

**Hypothesis:** what could go wrong?

**Setup:** build, broker/data source, dates, instruments, clean settings hash.

**Procedure:** exact reproducible steps.

**Metrics:** number of trades, net P&L, costs, profit factor, equity drawdown, deviations from reference.

**Outcome:** positive or negative; both are welcome.

Do not attach raw tester exports, log files or trading-account details without careful review and redaction.
