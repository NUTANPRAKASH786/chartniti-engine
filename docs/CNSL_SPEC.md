# CNSL v0.9 — ChartNiti Script Language

CNSL is a small language for writing chart indicators and trading-signal rules. A script runs once per
bar (candle), oldest bar first.

CNSL scripts produce calculations and markers on a chart. They do not give investment advice and cannot
place real orders.

## A first script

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

More examples are in [`examples/`](../examples).

## Lines and comments

- One statement per line. A `;` also ends a statement.
- Inside `( )` and `[ ]` a line may break freely, so long calls can span lines.
- Inside `{ }` each line is a statement.
- `//` starts a comment that runs to the end of the line.

## The header

The first statement must say what the script is, exactly once:

| Header | Meaning |
| --- | --- |
| `indicator(title, overlay=false)` | Draws lines and markers. `overlay=true` draws on the price pane. |
| `strategy(title, overlay=false, capital=100000, size_pct=100, charges="delivery", slippage_bps=5, pyramiding=1)` | Same, plus a backtest (see Strategies). |

The title must be written as text directly, for example `indicator("My RSI")`.

## Values and types

| Type | Examples |
| --- | --- |
| number | `14`, `2.5`, `.5`, `1e3`, `-3` |
| true/false | `true`, `false` |
| text | `"Buy"`, `'Sell'`; escapes `\"`, `\'`, `\\`, `\n`, `\t` |
| na | `na` — no value yet (for example the SMA of the first bars) |

`na` fits anywhere a value is expected. Arithmetic with `na` gives `na`; use `nz(x)` to turn it into 0 and
`is_na(x)` to test for it.

## Variables

```
x = close - open        // create a variable (once per scope)
x := x * 2              // change an existing variable
var count = 0           // keeps its value from one bar to the next
count := count + 1
```

- A name is declared once in its scope. Declaring it again is an error; use `:=` to change it.
- Names are letters, digits and `_`, not starting with a digit. Built-in names (`close`, `plot`, `ta` …)
  and keywords cannot be used as variable names.
- A variable keeps one type. A variable created as `na` takes the type of its first real value.
- Variables created inside `if` or `for` exist only inside that block.

## Your own functions

```
sq(x) => x * x                      // one line

band(src, n, k) => {                // a block: the last line is the value given back
    mid = ta.ema(src, n)
    width = ta.atr(n) * k
    [mid + width, mid - width]      // several values: a list in [ ]
}

[upper, lower] = band(close, 20, 2)
```

- Define functions at the top level. A function can call functions defined above it (so no recursion).
- A function sees only its parameters and the built-ins, not the script's variables.
- Arguments are given in order, without names.
- Inside a function: no `plot`, `hline`, `signal.*`, `alert`, `input.*`, header or `var`.
- `ta.*` calls inside a function keep separate state for each place the function is called, so
  `f(close)` and `f(open)` do not mix. A function that uses `ta.*` must itself be called at the top level.
- A length passed in must still be fixed per bar where the function uses it as a length.

## Strategies and backtests

A `strategy("…")` script places simulated orders and gets a backtest report.

```
strategy("EMA cross", capital=100000, charges="delivery", slippage_bps=5)
fast = ta.ema(close, 10)
slow = ta.ema(close, 30)
strategy.entry("Long", "long", ta.crossover(fast, slow))
strategy.close(ta.crossunder(fast, slow))
strategy.exit("Risk", stop=strategy.position_avg_price * 0.95, limit=strategy.position_avg_price * 1.15)
```

| Order | Effect |
| --- | --- |
| `strategy.entry(id, "long" \| "short", when, qty)` | opens a position at the next bar's open; an opposite position is closed first; no adding to an open position |
| `strategy.close(when, qty, qty_pct)` | closes the position at the next bar's open: all of it, `qty` shares, or `qty_pct` % (rounded down) |
| `strategy.exit(id, stop, limit, when=true, trail_pct)` | stop-loss, target and/or trailing stop (`trail_pct` % from the best price since entry) for the open position; the latest call wins |

Header option `pyramiding=N` allows up to `N` entries in one direction (default 1). The exact rules —
timing, one market order per bar, average price, partial closes, trailing stops — are in
[ORDER_MODEL.md](ORDER_MODEL.md).

| Value | Meaning |
| --- | --- |
| `strategy.position_size` | shares held: + long, − short, 0 flat |
| `strategy.position_avg_price` | entry price, `na` when flat |
| `strategy.equity` | cash plus the open position at this close |
| `strategy.netprofit` | profit of closed trades after charges |

**Fill rules (daily bars, no look-ahead).** An order made on a bar fills from the next bar. Market orders fill
at the next open, with `slippage_bps` against the trader. A stop fills at the stop when the bar's range
touches it, or at the open if the price gaps through it; a target likewise, without slippage. If one bar
touches both, the stop is assumed first. A bar with no range (a circuit) fills nothing. Whole shares only.
Without `qty`, a long uses `size_pct` of equity (limited by cash); a short uses `size_pct` of equity.

**Shorts are simplified.** No margin, borrowing or position-size limit is modelled, and an explicit `qty`
is not capped. Any backtest with a short adds a warning to `warnings`; such results do not show whether
the short could be opened or held in live trading.

**Assumptions.** Every report has `assumptions`: the charge rates used (NSE rates verified on 12 Dec 2026,
applied to every date) and that bars must already be adjusted for splits and bonuses. See
[DATA_AND_CHARGES.md](DATA_AND_CHARGES.md). Several stocks sharing one pool of cash (long only; header
`capital` and `size_pct` are replaced by the portfolio's settings): [PORTFOLIO.md](PORTFOLIO.md).

**Charges.** `"delivery"` and `"intraday"` apply NSE charges (STT, exchange, SEBI, GST, stamp duty, DP on
delivery sells; brokerage ₹0 for delivery, 0.03% capped at ₹20 for intraday) at the rates ChartNiti checked
on 12 Dec 2026, to every leg. `"none"` turns them off. Past trades are charged at today's rates.

**Report** (`output.backtest`): settings; `summary`; `warnings`; every closed trade (entry, exit, reason,
charges, `grossPnl` before charges, `pnl` after charges); the open trade valued at the last close; and the
equity at every close from the first tradable bar.

| Summary field | Meaning |
| --- | --- |
| `netProfit`, `returnPct`, `endEquity` | after all charges, open trade valued at the last close |
| `wins`, `losses`, `winRatePct` | a win is a trade with `pnl` > 0 after charges |
| `netWinningPnl`, `netLosingPnl` | sums of winning / losing trades' P&L **after** charges |
| `profitFactor` | `netWinningPnl / netLosingPnl` (after charges) |
| `grossProfit`, `grossLoss` | sums of positive / negative price-move P&L **before** charges |
| `totalCharges` | all charges paid |
| `maxDrawdown`, `maxDrawdownPct` | largest fall of equity from a previous high |
| `exposurePct` | share of tested bars with a position open |
| `buyHoldReturnPct` | close-to-close change over the tested bars |
| `shortTrades` | number of short trades (including an open one) |
| `firstTradableBar`, `barsTested` | where trading and the report start, and how many bars that covers |

Backtests are calculations on past data. They are not advice and do not predict future results.

## Several values at once

Some functions give several values. Store them with `[a, b, …] = …` on a line of its own:

```
[basis, upper, lower] = ta.bb(close, 20, 2)
[line, signal, hist]  = ta.macd3(close, 12, 26, 9)
```

The number of names must match. A several-value result cannot be used directly in an expression.

## Bar data

| Name | Value |
| --- | --- |
| `open`, `high`, `low`, `close`, `volume` | The current bar |
| `hl2`, `hlc3`, `ohlc4` | (high+low)/2, (high+low+close)/3, (open+high+low+close)/4 |
| `bar_index` | 0 for the first bar, then 1, 2, … |

## Looking back: history

`x[n]` is the value of `x` `n` bars ago: `close[1]` is the previous close. `n` must be a whole number from
0 to 5000. History works on any value, including calls: `ta.highest(high, 20)[1]`.

## Operators

From lowest to highest precedence:

| Operators | Meaning |
| --- | --- |
| `a ? b : c` | b if a is true, else c (right-associative) |
| `or` | either is true |
| `and` | both are true |
| `not` | opposite |
| `==` `!=` `<` `<=` `>` `>=` | comparison (one per expression; use `and` to combine) |
| `+` `-` | add, subtract; `+` also joins text |
| `*` `/` `%` | multiply, divide, remainder |
| `-x` | minus |
| `x[n]` | history |

Conditions (`if`, `? :`, `and`, `or`, `not`) need true/false. `if close { }` is an error; write
`if close > 0 { }`.

## if and for

```
if ta.crossover(fast, slow) {
    trend := 1
} else if ta.crossunder(fast, slow) {
    trend := -1
} else {
    trend := trend
}

total = 0.0
for i = 0 to n - 1 {        // i takes 0, 1, …, n-1 inclusive of both ends
    total := total + close[i]
}
for i = 10 to 0 by -2 { }   // optional step; 0 is not allowed
```

The loop counter cannot be changed inside the loop. Loops run a limited number of steps per bar (set by
the runtime).

## Inputs

Inputs are settings the user can change without editing the script. Their values stay fixed for a whole
run.

| Function | Gives |
| --- | --- |
| `input.int(default, title, min, max)` | whole number |
| `input.float(default, title, min, max, step)` | number |
| `input.bool(default, title)` | true/false |
| `input.source(default, title)` | a price series such as `close` or `hl2` |

## Fixed-per-bar arguments

Some arguments must stay the same on every bar: indicator lengths, `hline` prices, the history depth of an
indicator. They accept a number written directly, an input, or arithmetic on those:

```
n = input.int(14)
a = ta.sma(close, n * 2)      // fine
b = ta.sma(close, volume)     // error: volume changes every bar
```

Titles and colours of `plot`, `hline` and the header must be text that does not change from bar to bar.

## Calling functions

Arguments are given in order, or by name, or both — named ones last:

```
ta.sma(close, 14)
ta.sma(source=close, length=14)
plot(close, "Close", color="#2563eb", width=2)
```

## Built-in functions

### Technical analysis (`ta.`)

| Function | Returns |
| --- | --- |
| `ta.sma(source, length)` | simple moving average |
| `ta.ema(source, length)` | exponential moving average, seeded with the SMA |
| `ta.wma(source, length)` | weighted moving average |
| `ta.rsi(source, length)` | RSI with Wilder's smoothing |
| `ta.atr(length)` | Average True Range with Wilder's smoothing |
| `ta.stdev(source, length)` | population standard deviation |
| `ta.highest(source, length)` / `ta.lowest(source, length)` | highest / lowest of the last `length` bars |
| `ta.change(source, bars)` | `source - source[bars]` |
| `ta.roc(source, length)` | rate of change, % |
| `ta.bb_upper(source, length, mult)` / `ta.bb_lower(…)` | Bollinger bands |
| `ta.macd(source, fast, slow)` | MACD line |
| `ta.macd_signal(source, fast, slow, signal)` | MACD signal line |
| `ta.supertrend(factor, atr_length)` | Supertrend line |
| `ta.macd_hist(source, fast, slow, signal)` | MACD histogram |
| `ta.tr()` / `ta.rma(source, length)` | true range / Wilder's moving average |
| `ta.dema`, `ta.tema`, `ta.hma`, `ta.vwma` `(source, length)` | double / triple EMA, Hull, volume-weighted MA |
| `ta.stoch_k(length, smooth)` / `ta.stoch_d(length, smooth, d)` | Stochastic %K / %D |
| `ta.adx(length)`, `ta.plus_di(length)`, `ta.minus_di(length)` | ADX, +DI, -DI (Wilder) |
| `ta.cci(source, length)` | Commodity Channel Index (classic form: source `hlc3`) |
| `ta.williams_r(length)` / `ta.mfi(length)` | Williams %R / Money Flow Index |
| `ta.obv()` | On-balance volume |
| `ta.psar(step, max)` | Parabolic SAR |
| `ta.donchian_upper/lower/basis(length)` | Donchian channel |
| `ta.keltner_basis(length)`, `ta.keltner_upper/lower(length, mult)` | Keltner channel (EMA ± mult × ATR) |
| `ta.ichi_conversion(length)`, `ta.ichi_base(length)`, `ta.ichi_span_a(conversion, base)`, `ta.ichi_span_b(length)` | Ichimoku lines; spans drawn on the bar that computes them |
| `ta.crossover(a, b)` / `ta.crossunder(a, b)` / `ta.cross(a, b)` | true on the crossing bar |

Formulas match ChartNiti's indicator definitions. The tests compare SMA, EMA, RSI, ATR, Bollinger, MACD,
Supertrend, Stochastic, ADX/DI, Donchian, Keltner, Ichimoku, Parabolic SAR and OBV value by value with
ChartNiti's own indicator functions; the others are tested against their textbook formulas.

### Several values

| Function | Gives |
| --- | --- |
| `ta.bb(source, length, mult)` | `[basis, upper, lower]` |
| `ta.macd3(source, fast, slow, signal)` | `[line, signal, histogram]` |
| `ta.stoch(length, smooth, d)` | `[k, d]` |
| `ta.dmi(length)` | `[plus_di, minus_di, adx]` |
| `ta.donchian(length)` | `[upper, basis, lower]` |
| `ta.keltner(length, mult)` | `[basis, upper, lower]` |
| `ta.ichimoku(conversion, base, span)` | `[conversion, base, span_a, span_b]` |

### Weekly and monthly values (`tf.`)

`tf.open`, `tf.high`, `tf.low`, `tf.close`, `tf.volume` `(timeframe, back=0)` with timeframe `"W"` (Monday to
Sunday) or `"M"` (calendar month), built from the daily bars:

- `back=0`: the week or month so far, up to and including this bar.
- `back=1`: the last completed week or month; `back=2` the one before, up to 100.

No value ever comes from a later bar. Bars need dates (`"YYYY-MM-DD"` or epoch seconds/milliseconds).

### Text

`str.tostring(value, decimals=2)` gives a number as text (`na` gives `"na"`). Use it with `+` to build alert
messages: `alert(cond, "RSI " + str.tostring(r, 1))`.

### Maths and values

`math.abs(x)`, `math.max(a, b)`, `math.min(a, b)`, `math.round(x, digits)`, `math.floor(x)`,
`math.ceil(x)`, `math.sqrt(x)`, `math.log(x)`, `math.pow(base, exponent)`, `nz(x, replacement=0)`,
`is_na(x)`.

### Output

These are statements: each goes on its own line at the top level of the script, never inside `if` or
`for`. Put the condition in the arguments instead.

| Function | Draws |
| --- | --- |
| `plot(series, title, color, width)` | a line |
| `hline(price, title, color)` | a horizontal level |
| `signal.buy(when, text)` | a BUY marker below the bar where `when` is true |
| `signal.sell(when, text)` | a SELL marker above the bar where `when` is true |
| `alert(when, message)` | an alert where `when` is true; the message may change per bar |

BUY and SELL markers show where a rule's condition is met. They are calculations, not advice.

## How a script runs

- The whole script runs once for every bar, oldest first.
- `x = …` is worked out again on every bar. `var x = …` is worked out on its first bar only; after that `x`
  keeps whatever value it was last given.
- `x[n]` is the value `x` had at the end of the bar `n` bars ago, or `na` if there was none.
- Arithmetic with `na` gives `na`. Dividing by 0 gives `na`. Comparisons with `na` are false; `==` with
  `na` is false too, so use `is_na(x)`.
- Both sides of `and`, `or` and `? :` are always worked out, so every `ta.*` call sees every bar.
- `ta.*` and `input.*` calls must be at the top level, not inside `if` or `for`: a `ta.*` call keeps its own
  running state from bar to bar, and an input is read once per run. Calculate the value above the block and
  use the variable inside.

### Limits

A run stops with an error, and gives no output, when it goes past any of these:

| Limit | Value |
| --- | --- |
| Bars per run | 20 000 |
| Evaluation steps per run | 20 000 000 |
| `for` iterations per bar (all loops together) | 100 000 |
| Run time | 3 seconds |
| Length of text a script builds | 1 000 characters |
| Plots / levels | 64 / 32 |
| Signals and alerts together | 50 000 |
| Indicator length or history offset | 5 000 |

## Bars a run accepts

Bars are oldest first. Every bar needs `open`, `high`, `low`, `close` above 0 with `low ≤ open, close ≤
high`; `volume` is optional and at least 0. When every bar's `time` is a number, or every bar's `time`
starts with a `YYYY-MM-DD` date, times must strictly increase. Other time formats are not checked. A bar
that breaks a rule stops the run with `E_BARS` naming the bar.

## Errors

The checker reports every problem it finds, sorted by position, each with a code, a plain message, the
line, the column and the length of the text to underline.

| Code | Meaning |
| --- | --- |
| `E_SOURCE`, `E_TOO_LONG` | not text, or over 64 KB / 20 000 tokens |
| `E_CHAR` | a character CNSL does not use |
| `E_BRACKET`, `E_NESTING` | brackets that do not pair, or nested deeper than 64; more than 32 `-`/`not` in a row |
| `E_SYNTAX` | the line does not follow the grammar (only the first is reported) |
| `E_TOO_COMPLEX` | nested too deeply to read or check |
| `E_HEADER` | missing, misplaced or repeated header |
| `E_UNKNOWN_NAME`, `E_UNKNOWN_FUNCTION` | a name that does not exist; near misses get a suggestion |
| `E_NOT_VALUE`, `E_NOT_FUNCTION` | a function used without `( )`, or a value called like a function |
| `E_RESERVED`, `E_REDECLARE`, `E_UNDECLARED`, `E_READONLY` | variable naming and changing rules |
| `E_TYPE` | a value of the wrong kind |
| `E_ARGS` | missing, extra, unknown, repeated or misordered arguments |
| `E_QUAL` | a fixed-per-bar argument that changes every bar, or text that must be written directly |
| `E_VALUE` | a value out of range (length below 1, step 0, history offset outside 0–5000) |
| `E_STATEMENT_ONLY`, `E_GLOBAL_ONLY` | an output call used as a value, or an output, `ta.*` or `input.*` call inside `if`/`for` |
| `E_FUNC` | a function rule is broken (defined inside a block, calls a later function, has no final value, uses an output, input or `var`, or its value is unused) |
| `E_UNUSED` | a line that computes a value and does nothing with it |
| `E_STRATEGY` | a `strategy.*` order or value used in an `indicator` script |
| `E_UNSUPPORTED` | a short entry in a shared-capital portfolio (`runPortfolio()`) |
| `E_BARS` | the bars given to a run are missing or not valid prices |
| `E_INPUT` | an input value outside its kind, minimum or maximum |
| `E_RUNTIME` | a problem found while running, such as a loop step of 0 or MACD fast ≥ slow |
| `E_LIMIT` | the run went past one of the limits above |

Runtime errors also carry `bar`, the number of the bar where the run stopped.

## Safety

A script cannot reach anything outside CNSL: no globals, objects, files, network or JavaScript. The engine
never turns a script into JavaScript; it parses it into a tree, checks it, and walks the tree with an
interpreter that only calls the functions listed here, within the limits above.

## Grammar

```
program        := (statement (NL statement)*)? NL?
statement      := funcDef | destructure | ifStmt | forStmt | 'var' NAME '=' expr | NAME ':=' expr | NAME '=' expr | expr
funcDef        := NAME '(' (NAME (',' NAME)*)? ')' '=>' (block | expr)
destructure    := '[' NAME (',' NAME)* ']' '=' expr
ifStmt         := 'if' expr block (NL? 'else' (ifStmt | block))?
forStmt        := 'for' NAME '=' expr 'to' expr ('by' expr)? block
block          := '{' (statement (NL statement)*)? NL? '}'
expr           := orExpr ('?' expr ':' expr)?
orExpr         := andExpr ('or' andExpr)*
andExpr        := notExpr ('and' notExpr)*
notExpr        := 'not' notExpr | compare
compare        := additive (('=='|'!='|'<'|'<='|'>'|'>=') additive)?
additive       := multiplicative (('+'|'-') multiplicative)*
multiplicative := unary (('*'|'/'|'%') unary)*
unary          := '-' unary | postfix
postfix        := primary ('[' expr ']')*
primary        := NUMBER | STRING | 'true' | 'false' | 'na' | '(' expr ')' | '[' expr (',' expr)* ']' | name ('(' args? ')')?
name           := NAME ('.' NAME)*
args           := arg (',' arg)*
arg            := NAME '=' expr | expr
```

Keywords: `var if else for to by and or not true false na`.
