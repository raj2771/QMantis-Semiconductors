# QMantis-Semiconductors
Zero-look-ahead pre-market shadow audit and classical benchmarks for 28 liquid US semiconductor equities (QMantis Step-1 Regime Gate).

---

## Operational & Audit Exception Log
* **2026-12-23 — No-Trade / Upstream Data-Outage Skip:** Upstream Yahoo Finance (`yfinance`) daily OHLC feed returned `NaN` for the `2026-12-22` close across tickers prior to the `2026-12-23` 09:30 ET open. Session skipped (`0.00%` PnL; excluded from active session count) to preserve strict pre-market freeze integrity and unmodified audit code.
