# Data and charge assumptions

Every backtest report has an `assumptions` block stating these two points.

## Charge rates

- The engine has one set of NSE rates (STT, exchange, SEBI, GST, stamp duty), copied from ChartNiti's
  `rates.json`, **verified on 12 Dec 2026**, with the NSE circulars listed in `src/backtest/charges.js`.
- These rates are applied to **every date** in a backtest. Trades in earlier years paid somewhat different
  rates (for example STT changed from 1 Apr 2026).
- Brokerage (₹0 delivery; 0.03% capped at ₹20 intraday) and the DP charge (₹15.93 per delivery sell) are
  typical plan values, not exchange rates.
- A dated history of rates is **not** in the engine, because no authoritative dated schedule is in the
  repository. Adding one needs the owner to supply the rates with their sources and effective dates.

## Bars

- The engine checks the shape of bars (see the language reference) but cannot tell whether prices are
  adjusted for splits and bonuses. **Callers must supply adjusted bars.** On unadjusted bars a split looks
  like a price crash and can trigger stops, signals and false P&L.
- The engine never fetches or changes market data.
