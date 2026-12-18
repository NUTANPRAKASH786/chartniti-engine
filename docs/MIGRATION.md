# Migration notes

## 0.9.1 → branch `engine-roadmap-work` (unreleased)

Everything below is **additive** except one new value that code may need to know: the exit reason
`trail`. Scripts written for 0.9.1 give the same trades as before.

### Script language (all optional, additive)

| Change | Before (0.9.1) | After |
| --- | --- | --- |
| `strategy()` header | no `pyramiding` | `pyramiding=N`: up to N entries in one direction (default 1 = old behaviour) |
| `strategy.close` | `strategy.close(when)` closes all | also `strategy.close(when, qty=40)` or `strategy.close(when, qty_pct=50)`; without them it still closes all |
| `strategy.exit` | `strategy.exit(id, stop, limit, when)` | also `trail_pct=8`: trailing stop from the best price since entry |

```
// 0.9.1
strategy("x")
strategy.entry("L", "long", buy)
strategy.close(sell)

// now (optional)
strategy("x", pyramiding=2)
strategy.entry("L", "long", buy)                   // a second signal adds to the position
strategy.close(takeSome, qty_pct=50)               // sell half
strategy.exit("R", stop=sl, trail_pct=8)           // fixed stop or 8% trailing, whichever is tighter
```

### Results

| Field | Before | After | Kind |
| --- | --- | --- | --- |
| `backtest.trades[].reason` | `close`, `reverse`, `stop`, `target` | also **`trail`** (trailing stop) | **new value** — code that lists reasons must accept it |
| `backtest.trades[].entries` | — | number of entries (1, or more with pyramiding) | additive |
| `backtest.trades[].partial` | — | `true` when shares remain open after this close | additive |
| `backtest.trades[]` per close | one record per position | one record per close, so a partly closed position has several records | additive (single closes unchanged) |
| `backtest.assumptions` | — | `{ chargeRates, barAdjustment }` | additive |

```js
// 0.9.1: one trade for one position
{ qty: 100, reason: 'close', pnl: 2000 }
// now, with strategy.close(…, qty=40) then a full close:
{ qty: 40, reason: 'close', partial: true, entries: 1, pnl: 800 }
{ qty: 60, reason: 'close', partial: false, entries: 1, pnl: 1200 }
```

### New API

| Function | Before | After |
| --- | --- | --- |
| `runPortfolio(source, barsBySymbol, { capital, maxPositions, allocationPct, inputs })` | — | shared-capital portfolio of long positions; see [PORTFOLIO.md](PORTFOLIO.md). Scripts with short entries are refused with `E_UNSUPPORTED`. |
| `PORTFOLIO_SHORT_MESSAGE`, `PORTFOLIO_LIMITS` | — | exported constants |
| `interpret(…, opts)` | `inputs`, `tradeFrom` | also internal options `stepper`, `account`, `timeMs`, `capital`, `sizePct`, `noShorts`, used by `runPortfolio()`; not meant for other callers |

```js
// 0.9.1: separate runs, each with its own capital
runMany(src, { TCS, INFY })            // → aggregate of independent runs
// now: one pool of cash
runPortfolio(src, { TCS, INFY }, { capital: 500000, maxPositions: 2 })
```

## 0.9.0 → 0.9.1

Two result fields changed meaning or name. Scripts do not change; only code that reads results does.

| Where | 0.9.0 | 0.9.1 | What to do |
| --- | --- | --- | --- |
| `runMany()` result | `portfolio` | `aggregate` | Read `aggregate`. It sums and averages separate per-stock backtests, each with its own capital; it is not a shared-capital portfolio. |
| `runMany().aggregate` | `totalNetProfit` | `sumNetProfit` | Rename. New: `basis`, `capitalPerStock`, `medianReturnPct`. |
| `backtest.summary` | `grossProfit`, `grossLoss` = sums of trade P&L **after** charges | same names = price move × qty **before** charges | For the old numbers read `netWinningPnl` / `netLosingPnl`. `profitFactor` is unchanged in meaning (after charges). |
| `backtest` | — | `warnings`, `summary.shortTrades`, `summary.firstTradableBar`, `summary.barsTested`, `trades[].grossPnl` | New, additive. |
| `optimize()` with `split` | out-of-sample = cold start on the later bars | warm start: indicators see all earlier bars, trading starts at the split | Out-of-sample numbers change; `outOfSampleModel` describes the model. |
| `run()` bars | finite OHLC only | also prices > 0, low ≤ open/close ≤ high, volume ≥ 0, increasing numeric / ISO-date times | Fix the data, or expect `E_BARS`. |
| `BUILTINS`, `NAMESPACES`, `RESERVED` | mutable `Map` / `Set` | read-only, deep-frozen | Read them only; writing throws. |
