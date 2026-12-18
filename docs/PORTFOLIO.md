# Shared-capital portfolio backtests

`runPortfolio(source, barsBySymbol, { capital, maxPositions, allocationPct, inputs })` runs one strategy
script on several stocks that all trade from **one pool of cash**. Long positions only. This is different from `runMany()`,
which runs each stock separately with its own capital.

```mermaid
flowchart LR
    subgraph D["Each date, oldest first"]
        direction TB
        A["Stocks in alphabetical order"] --> B["Fill that stock's orders at its open<br/>(sized from portfolio equity, limited by cash and slots)"]
        B --> C["Check its stop / target / trailing stop"]
        C --> E["Run the script on that stock's bar"]
    end
    D --> F["Portfolio equity = cash + positions at latest closes"]
```

| Rule | Detail |
| --- | --- |
| Dates | union of all stocks' bar dates, oldest first; a stock takes part only on dates where it has a bar |
| Time format | all bar times numbers, or all `YYYY-MM-DD` dates, so dates line up |
| Order within a date | alphabetical by symbol — earlier symbols get cash and slots first (fixed tie-break) |
| Positions | **long only.** A script containing `strategy.entry(…, "short", …)` is refused before it runs (see below) |
| Cash | one pool; a long that does not fit in the cash is skipped whole |
| Equity | cash + every open position at its stock's latest known close; no later value is used |
| Orders | every stock follows [ORDER_MODEL.md](ORDER_MODEL.md) |

## Settings, defaults and limits

| Option | Default | Allowed |
| --- | --- | --- |
| `capital` | 100 000 | above 0 |
| `maxPositions` (open at once) | number of stocks given | whole number ≥ 1 |
| `allocationPct` (size of each new entry or add, % of portfolio equity) | 100 / `maxPositions` | above 0, at most 100 |
| `inputs` | script defaults | same as `run()` |
| Stocks per run | — | at most 100 |
| Time per run | — | 30 seconds in all; each stock's script also has the usual step and loop limits |

**What is taken from the script header.** `charges`, `slippage_bps` and `pyramiding` are used as written.
`capital` and `size_pct` in `strategy(…)` are **ignored**: the portfolio's `capital` and `allocationPct`
replace them, and the result's `warnings` says so. `settings` in the result shows the values actually used.

## Short entries are not supported

Any script with `strategy.entry(…, "short", …)` returns `ok: false` with error `E_UNSUPPORTED`, before any
bar runs, even if the short's condition would never be true. Reason: the margin and borrowing model for
shorts is an open decision of the project owner. Without it, money from a short sale
would enter the shared cash and pay for long purchases, letting the portfolio hold more than its capital.
Single-stock `run()` still simulates shorts, with a warning.

## Result

`ok`, `errors`, `settings` (values actually used, plus `fillOrder`), `assumptions`, `summary`,
`reconciliation` (capital + closed P&L + open P&L vs final equity; the difference is 0 up to rounding),
`warnings`, `perSymbol` (trades, realized and unrealized P&L, charges per stock), `openTrades`, every
`trade` with its `symbol`, `equity` and `cash` on every date, and `ms`.

**Not returned:** plots, levels, BUY/SELL signals and alerts from the scripts. A portfolio run is a
backtest only; use `run()` or `runMany()` for chart output and signals.
