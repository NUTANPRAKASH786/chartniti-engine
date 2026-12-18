# ChartNiti Engine — architecture

How a CNSL script becomes lines, signals and a backtest, and what keeps every run safe. Diagrams are
[Mermaid](https://mermaid.js.org/) and render on GitHub.

## 1. The big picture

```mermaid
flowchart LR
    U["User writes a CNSL script<br/>in the editor"] --> C
    subgraph Engine["ChartNiti Engine (one package, browser + server)"]
        direction LR
        C["compile()"] --> R["run()"]
        R --> O["optimize()"]
        R --> M["runMany()"]
        R --> PF["runPortfolio()"]
    end
    B[("Daily bars<br/>open / high / low / close / volume")] --> R
    R --> P["Plots and levels<br/>on the chart"]
    R --> S["BUY / SELL markers<br/>and alerts"]
    R --> T["Backtest report<br/>trades, P&L, drawdown"]
    O --> OS["Best settings<br/>+ out-of-sample check"]
    M --> MS["Many stocks<br/>today's signals, per-stock totals"]
    PF --> PS["Shared-capital portfolio<br/>one cash pool, reconciled"]
```

## 2. Inside `compile()` and `run()`

A script is never turned into JavaScript. It is read into a tree, checked, and then walked by an
interpreter that can only call the functions in the built-in table.

```mermaid
flowchart TD
    SRC["Script text"] --> LEX["Lexer (Chevrotain)<br/>tokens · size, token and nesting limits"]
    LEX --> PAR["Parser (Chevrotain)<br/>grammar → syntax tree"]
    PAR --> AST["AST<br/>plain data with line and column"]
    AST --> CHK["Checker<br/>names · types · arguments · fixed-per-bar values<br/>function and output rules"]
    CHK -->|errors| ERR["Errors with line, column and a hint<br/>(script is NOT run)"]
    CHK -->|ok| INT["Interpreter<br/>runs once per bar, oldest first"]
    REG[("Read-only built-in table<br/>52 ta.* · math · input · tf · str · strategy")] --> CHK
    REG --> INT
    INT --> TA["ta.* state per call site"]
    INT --> BRK["Broker (strategy scripts)"]
    INT --> OUT["Output: plots · hlines · signals · alerts · backtest"]
```

| Part | File | Job |
| --- | --- | --- |
| Lexer | `src/lexer.js` | Text → tokens; 64 KB, 20 000 tokens, 64 nesting levels |
| Parser | `src/parser.js` | Tokens → syntax tree (Chevrotain, no generated code) |
| AST | `src/ast.js` | Syntax tree → plain objects with positions |
| Checker | `src/check.js` | Finds every mistake before anything runs |
| Built-ins | `src/builtins/registry.js` | The only names a script can use (read-only, deep-frozen) |
| Interpreter | `src/runtime/interpreter.js` | Walks the tree bar by bar within limits |
| Indicators | `src/runtime/ta.js` | 45 studies, one state object per call site |
| Broker | `src/backtest/broker.js` | Fills, exits, trailing stops, adds, partial closes, report ([ORDER_MODEL.md](ORDER_MODEL.md)) |
| Charges | `src/backtest/charges.js` | NSE delivery / intraday charges per leg |
| Optimizer | `src/optimize.js` | Many settings, many separate stocks |
| Portfolio | `src/portfolio.js` | Several stocks stepped date by date from one pool of cash |
| Editor data | `src/editor.js` | Colouring, completion, help, error markers |
| Isolation | `src/worker.browser.js`, `src/node/isolated.js` | Off the main thread / own worker thread |

## 3. One bar, step by step

```mermaid
sequenceDiagram
    autonumber
    participant L as Bar loop
    participant B as Broker
    participant I as Interpreter
    participant T as ta.* states
    L->>B: beginBar(i): fill orders from bar i-1 at the open
    B->>B: check stop / target on bar i's range
    L->>I: run the script on bar i
    I->>T: step every ta.* call once
    T-->>I: values for bar i (na until a full window)
    I->>B: strategy.entry / close / exit → orders for bar i+1
    I-->>L: plots, signals, alerts for bar i
    L->>B: endBar(i): equity at the close
```

Rules that follow from this order:

- A value on bar *i* uses only bars 0…*i*. Nothing reads the future.
- An order made on bar *i* fills on bar *i+1* or later, never on bar *i*.
- Both sides of `and`, `or` and `? :` are always worked out, so every `ta.*` call sees every bar.

## 4. Backtest fills

```mermaid
flowchart LR
    A["Bar i: condition true<br/>strategy.entry()"] --> B["Bar i+1 open:<br/>market fill + slippage"]
    B --> C{"Stop or target<br/>touched on this bar?"}
    C -->|"gap through stop"| D["Exit at the open"]
    C -->|"range touches stop"| E["Exit at the stop<br/>(stop first if both)"]
    C -->|"range touches target"| F["Exit at the target"]
    C -->|no| G["Hold; mark equity at close"]
    G --> C
```

Charges on every leg: STT, exchange, SEBI, GST, stamp duty and DP (delivery sells), at the NSE rates
ChartNiti checked on 12 Dec 2026. A bar with no range (a circuit) fills nothing. Shorts have no margin,
borrowing or size limit; any backtest with a short carries a warning.

**Out-of-sample check.** The optimizer ranks settings on the first part of the bars. Each top setting is
then run over all bars with trading allowed only from the split (`tradeFrom`): indicators are warmed up by
the earlier history, while capital, equity and the report start at the split.

## 5. Safety layers

```mermaid
flowchart TD
    S["Untrusted script"] --> L1["1 · Grammar<br/>no way to name globals, objects, files or network"]
    L1 --> L2["2 · Checker<br/>unknown names and wrong types stop here"]
    L2 --> L3["3 · Interpreter<br/>only built-ins from a frozen table · no eval / new Function"]
    L3 --> L4["4 · Budgets<br/>20 M steps · 100 k loop turns per bar · 3 s · 1 000-char text · output caps"]
    L4 --> L5["5 · Isolation<br/>browser: Web Worker · server: worker thread with memory cap + hard timeout"]
    L5 --> OK["Plain-data result"]
```

Tested with hostile scripts (prototype names, runaway loops, giant text, deep nesting), 3 000 random
token scripts, 300 random valid scripts, and a scan that no `eval` or `new Function` exists in the
engine or in Chevrotain.

## 6. Two repositories

```mermaid
flowchart LR
    subgraph PUB["chartniti-engine · PUBLIC · AGPL-3.0"]
        P1["CNSL language reference"]
        P2["Example scripts"]
        P3["Open core: lexer, parser, checker,<br/>runtime, basic indicators (coming)"]
    end
    subgraph PRO["chartniti-engine-pro · PRIVATE"]
        Q1["Everything in public"]
        Q2["Backtest + Indian charges"]
        Q3["Optimizer + many stocks"]
        Q4["Advanced indicators"]
    end
    PUB -- "git pull upstream" --> PRO
    PRO -- "pinned version" --> APP["ChartNiti app<br/>chartniti.in"]
```

- Work on the language starts in the public repository; the private one pulls it in as `upstream`.
- Pro-only features live only in the private repository and never flow back.
- ChartNiti installs the private repository at a fixed version tag.

## 7. Speed

Node 22, one core, 20 000 daily bars:

| Script | Time |
| --- | --- |
| RSI with levels and an alert | ~55 ms |
| EMA crossover strategy with stop and target | ~120 ms |
| Weekly band with own function, tuples and `tf.*` | ~240 ms |
| 8 indicators + strategy (final test) | well under the 3 s limit |
| One indicator with a 5 000-bar window | about 50–450 ms |
| Six 5 000-bar-window indicators together (worst case tried) | about 2–2.5 s (limit 3 s) |
| Portfolio: 100 stocks × 1 000 bars, trailing stop, partial exits, pyramiding | about 0.9 s |

The engine is 186 KB minified (54 KB gzip) and loads only on pages that run scripts.
