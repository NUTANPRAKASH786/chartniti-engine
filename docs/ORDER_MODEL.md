# Backtest order model

The exact rules the backtest broker (`src/backtest/broker.js`) follows. Every rule below is covered by a test in
the engine's test suite. These are simulation rules for daily bars; they are not
broker, exchange or margin rules.

## 1. Timing

- The script runs once per bar, after that bar's orders have been filled.
- An order made on bar *i* can fill from bar *i + 1*. Nothing fills on the bar that made it.
- **One market order per bar.** `strategy.entry` and `strategy.close` each replace any market order made
  earlier on the same bar; the last call in the script wins.
- Bars before `tradeFrom` (warm-up) cannot make orders.
- A bar with no range (`high == low`) fills nothing; a waiting market order waits for the next bar with a
  range. Stops, targets and trailing stops are not checked on such a bar.

## 2. Order of events on one bar

```mermaid
flowchart TD
    A["Bar i starts"] --> B{"No range?"}
    B -->|yes| Z["Nothing fills"]
    B -->|no| C["Fill the waiting market order at the open<br/>(reverse = close all, then open)"]
    C --> D["Check the exit on this bar's range:<br/>stop / trailing stop first, then target"]
    D --> E["Script runs on bar i<br/>(may make orders for bar i+1)"]
    E --> F["Update the trailing reference with bar i's high/low"]
    F --> G["Equity at the close"]
```

## 3. Market orders

| Order | Fills at | Effect |
| --- | --- | --- |
| `strategy.entry(id, "long"/"short", when, qty)` while flat | next open ± slippage | opens a position |
| same direction, position open, fewer than `pyramiding` entries | next open ± slippage | adds to the position (see 5) |
| same direction, `pyramiding` entries already made | — | ignored |
| opposite direction | next open ± slippage | closes the whole position (reason `reverse`), then opens the new one |
| `strategy.close(when)` | next open ± slippage | closes the whole position |
| `strategy.close(when, qty=q)` | next open ± slippage | closes `min(q, held)` shares |
| `strategy.close(when, qty_pct=p)` | next open ± slippage | closes `floor(held × p / 100)` shares; 0 shares does nothing |

Slippage moves every market and stop fill against the trader by `slippage_bps`. Targets have no slippage.

## 4. Sizing and cash

- With `qty`, that many whole shares (rounded down).
- Without `qty`: `size_pct` % of equity at the open, divided by `fill price × 1.003` (room for charges),
  rounded down. For a long, the budget is also limited to the cash available.
- A long entry or add whose cost plus charges is more than the cash is **skipped whole** (no partial fill).
- Shorts have no cash, margin, borrowing or size check; any backtest with a short carries a warning.

## 5. Adding to a position (pyramiding)

- `strategy("…", pyramiding=N)` allows up to `N` entries in one direction (default 1: no adding).
- Each add fills at its own price. The position's average price is the share-weighted average of all
  fill prices (charges are not added to the price).
- Entry charges of every add are kept with the position and charged to its trades when shares are closed.
- The position keeps the bar of its first entry; the trade record counts the adds.
- With `size_pct=100` an add usually finds no cash left; use a smaller `size_pct` when adding.

## 6. Partial exits

- Closing part of a position uses the position's average price; the average does not change.
- The entry charges still held by the position are split pro rata: closing `q` of `Q` shares takes
  `q / Q` of them. Exit charges are those of the closing leg.
- Every partial close is its own trade record with `partial: true` (`false` for the close that ends the
  position).

## 7. Exits: stop, target, trailing stop

`strategy.exit(id, stop, limit, trail_pct, when=true)` sets the exit for the whole open position; the
latest call wins. Without an open or waiting position it does nothing.

**Trailing stop (`trail_pct`).**

- Reference price: the highest high (long) or lowest low (short) of the bars since the position was
  opened, **including the bar it was opened on**, updated at the end of each bar.
- Level: reference × (1 − `trail_pct`/100) for a long, × (1 + `trail_pct`/100) for a short.
- Works from the bar after the position opened, because the reference is updated at the end of a bar.
- Adding to a position does not reset the reference.

**Which level counts.** For a long the effective stop is the higher of `stop` and the trailing level; for a
short, the lower. Then, on each bar:

1. Stop: open beyond it (gap) → exit at the open; else the range touches it → exit at the stop; slippage
   applies. Reason `stop` or `trail` (whichever level was in force).
2. Otherwise target: open beyond it → exit at the open; else the range touches it → exit at the target.
3. If one bar touches both, the stop is assumed first.

**A stop on the wrong side.** The engine does not check which side of the price a stop is on. A stop that
is already beyond the open — for example a short's stop below its fill price — counts as a gap and closes
the position at the open of the bar it is checked on, which can be the fill bar itself. When that happens on the
fill bar, the report's `warnings` says how many stops were already past the fill price.

## 8. Reports

- Wins and losses are judged on P&L after charges.
- `grossPnl` (per trade) and `grossProfit` / `grossLoss` are price move × shares, before charges.
- `netWinningPnl`, `netLosingPnl` and `profitFactor` are after charges.
- The open position at the end is valued at the last close and not closed.
