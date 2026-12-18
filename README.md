# CNSL — ChartNiti Script Language

**CNSL** is the scripting language behind [ChartNiti](https://chartniti.in)'s chart engine: a small, safe
language for writing your own indicators, BUY/SELL signal rules and strategy backtests on Indian
equities.

> Status: **under development (beta)**. This public repository holds the language reference, examples and
> architecture. The open-core source (lexer, parser, checker, runtime, basic indicators) will be published
> here as it is separated from the full engine. Output of CNSL scripts is calculation only — not
> investment advice.

```mermaid
flowchart LR
    A["✍️ Write a script"] --> B["🔎 Checked first<br/>clear errors + hints"]
    B --> C["⚙️ Runs bar by bar<br/>no look-ahead"]
    C --> D["📈 Lines on the chart"]
    C --> E["🟢 BUY / 🔴 SELL markers"]
    C --> F["🔔 Alerts"]
    C --> G["🧪 Backtest (ChartNiti)"]
```

## Why CNSL

| | |
| --- | --- |
| **Simple** | an EMA crossover with markers takes about 10 lines |
| **Customisable** | every length, level, source and colour is an input the user can change |
| **Friendly** | every error names the line and column, with "did you mean…?" hints |
| **Fast** | years of daily candles in milliseconds |
| **Safe by design** | scripts are never run as JavaScript; strict limits on steps, loops, time and output |
| **Made for India** | NSE charges in backtests, weekly/monthly values from daily bars |
| **Real order rules** | next-bar fills, stop-loss, target, trailing stop, partial exits, adding to a position, slippage ([order model](docs/ORDER_MODEL.md)) |
| **Many stocks** | one script on many stocks, or a shared-capital portfolio from one pool of cash ([portfolio](docs/PORTFOLIO.md)) |

## A taste

```
indicator("EMA crossover", overlay=true)
fastLen = input.int(9, "Fast length", min=1)
slowLen = input.int(21, "Slow length", min=1)
fast = ta.ema(close, fastLen)
slow = ta.ema(close, slowLen)
plot(fast, "Fast EMA", color="#2563eb")
plot(slow, "Slow EMA", color="#d97706")
signal.buy(ta.crossover(fast, slow), "Fast above slow")
signal.sell(ta.crossunder(fast, slow), "Fast below slow")
```

Your own functions and several values at once:

```
band(src, n, k) => {
  mid = ta.ema(src, n)
  width = ta.atr(n) * k
  [mid + width, mid - width]
}
[upper, lower] = band(close, 20, 2)
[basis, bbUp, bbDn] = ta.bb(close, 20, 2)
lastWeek = tf.close("W", 1)
```

## How a script runs

```mermaid
sequenceDiagram
    participant S as Your script
    participant E as CNSL engine
    participant C as Chart
    S->>E: text
    E->>E: read → check (stops here if there is a mistake)
    loop every daily bar, oldest first
        E->>E: run the script on this bar only
    end
    E->>C: lines, levels, BUY/SELL markers, alerts
```

## What's in the language

```mermaid
mindmap
  root((CNSL))
    Basics
      variables and var
      if else and for loops
      history of any value
      na handling
    Indicators
      45 ta studies
      several values at once
      weekly and monthly values
    Your code
      own functions
      inputs int float bool source
      text for alerts
    Output
      plot and hline
      BUY and SELL markers
      alerts
    Strategies
      entry exit close
      stop target trailing stop
      partial exits and adding
      NSE charges and slippage
      backtest report
      shared-capital portfolio
```

## Documentation

- **[Language reference](docs/CNSL_SPEC.md)** — every keyword, operator, built-in and error code
- **[Architecture](docs/ARCHITECTURE.md)** — how the engine works, with diagrams
- **[Order model](docs/ORDER_MODEL.md)** — exactly how backtest orders fill, exit and are charged
- **[Portfolio](docs/PORTFOLIO.md)** — several stocks from one pool of cash
- **[Data and charges](docs/DATA_AND_CHARGES.md)** — the assumptions behind every backtest
- **[Migration notes](docs/MIGRATION.md)** — what changed between versions for script writers
- **[Language proposals](docs/LANGUAGE_PROPOSALS.md)** — features considered and left out for now
- **[Examples](examples/)** — 7 ready scripts: EMA cross, RSI levels, Bollinger squeeze, breakout, loops,
  weekly band, EMA-cross strategy

## Roadmap

```mermaid
timeline
    title CNSL engine
    v0.1–0.3 : Language, checker, interpreter : 45 indicators
    v0.4–0.6 : Own functions, tuples, weekly/monthly : Backtests with NSE charges : Optimizer + many stocks
    v0.7–0.9 : Speed, Web Worker, isolation : Editor support : Final testing + external audit fixes (139 tests)
    v0.9.x : Trailing stops, partial exits, adding to positions : Shared-capital portfolio : Clearer reports and warnings (172 tests)
    Next : Open-core source here : Script editor inside ChartNiti
```

## Contributing

Issues and ideas are welcome. Pull requests are not accepted yet.

## Licence

Copyright (C) 2026 Anish@TerraTraverse. Licensed under the GNU Affero General Public License v3.0 only
([LICENSE](LICENSE)). If you run a modified version for users over a network, the AGPL requires you to
offer them its source code.
