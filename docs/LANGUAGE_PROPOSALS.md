# Language proposals (not implemented)

Two features were evaluated for v1.0 and left out. Each would need the owner's go-ahead and the design
below before any code.

## A. Arrays

**Use:** keep a list of recent pivots, custom rolling statistics, simple ranking.

| Aspect | Proposal |
| --- | --- |
| Syntax | `a = array.new(0)`, `array.push(a, x)`, `array.get(a, i)`, `array.set(a, i, x)`, `array.size(a)`, `array.shift(a)` |
| Types | one element type per array (number, bool or text), fixed at creation |
| Scoping | an array lives in a variable like any other; `var a = array.new(0)` keeps it across bars |
| History | `a[1]` is **not** allowed (copying an array every bar is costly and confusing); read values instead |
| Limits | at most 10 000 elements per array and 100 000 elements per script; every array call counts as steps |
| No look-ahead | arrays only hold values the script computed on this or earlier bars |
| Risks | memory growth, step cost of large loops, aliasing (two names, one array) |

**Why not now:** it adds a mutable reference type to a language whose values are all plain today; aliasing
and per-bar history need careful rules and many tests.

## B. Data from another symbol in one script

**Use:** relative strength (`close / nifty_close`), pair ideas, market filters.

| Aspect | Proposal |
| --- | --- |
| Syntax | `other = sym.close("NIFTY")`, `sym.open/high/low/volume("…")` |
| Data | the caller passes the extra symbols' bars with the run; the engine never fetches data |
| Alignment | by date; on a date the other symbol has no bar, its last known value is used (never a later one) |
| Limits | at most 5 other symbols per script; names must be literal text so they are known before running |
| No look-ahead | the other symbol's bar for the same date is used only once that date's bar exists |
| Licence | data for other symbols follows the same data-licence rules as the main symbol |

**Why not now:** it changes the run API (several bar sets), needs date alignment rules agreed with the
owner, and depends on licensed data for the extra symbols.
