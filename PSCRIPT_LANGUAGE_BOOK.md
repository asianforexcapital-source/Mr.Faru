# PScript Language Book (v1.1 — MarketView Independent Trading Language)

> **PScript (`//@pscript=1.1`)** is MarketView's independent, brace-scoped, quant-and-SMC trading scripting language. Every `//@pscript=1.1` / `//@pscript=1` / `script(...)` indicator and strategy compiles directly in MarketView's native compiler & Web Worker runtime — completely insulated from future TradingView Pine Script breaking changes.

---

## 1. Why PScript Is Different From & More Useful Than Pine Script

1. **Zero Indentation Fragility:** Explicit `{ ... }` blocks (`if`, `else`, `for`, `while`, `switch`, `fn`, `struct`, `enum`) plus `/* ... */` multi-line block comments.
2. **True Structs & Method Chaining:** Mutable `struct Name { ... }`, `new Name { field: val }` or `Name(...)`, field updates `ob.top := val`, direct drawing calls on struct fields (`ob.zone.set_right(bar_index)`), and fluent series chaining (`close.ema(9).crossover(close.ema(21))`).
3. **Real Control Flow (`fn` + `return` + `for x in arr`):** Write `fn f(x) { if ... { return a } return b }`, return multi-value tuples `[a, b]`, and iterate arrays or `box.all` / `line.all` / `label.all` cleanly with `for b in box.all { ... }`.
4. **Native SMC & ICT Engine (`smc.*`):** Built-in 1-line deterministic, rollback-safe Smart Money primitives (`smc.fvg`, `smc.swing_high`, `smc.swing_low`, `smc.bos`, `smc.choch`, `smc.order_block`, `smc.liquidity`, `smc.session_range`).
5. **1-Word Non-Repainting MTF Tuples (`mtf`):** `[h4H, h4L, h4C] = mtf("4H", [high, low, close])` replaces verbose `request.security` boilerplate and defaults strictly to non-repainting (`lookahead_off`, session-aligned).
6. **Better Strategy Risk Tools & Account Introspection:** Built-in `strategy.breakeven(...)`, `strategy.trail(...)`, live `account.equity` / `account.winrate` / `account.drawdown_pct` / `strategy.position_size`, and `zone.rr(...)` risk/reward chart visualizer.
7. **String Interpolation & Script Console:** Backtick templates `` `Close: ${close.round(2)}` `` plus `log.info(...)` / `log.warn(...)` / `log.error(...)`.

---

## 2. Quick Rules for Developers & AI Models (PScript vs Pine)

- **Always start with:** `//@pscript=1.1` followed by `script("Name", overlay=true)` (also accepts `pscript(...)`, `indicator(...)`, `strategy(...)`).
- **Use `{ ... }` braces** around every block body (`if cond { ... }`, `for x in arr { ... }`, `fn name(x) { ... }`).
- **Use `state` (`var`) and `tickstate` (`varip`)** for persistent series/array/struct state across bars and live intrabar ticks (`let` or bare `x = ...` for per-bar locals; `:=` for mutation).
- **Use `fn name(params) { ... }` with explicit `return`** (or `name(params) => { ... }`). Multi-value returns (`return [a, b]`) destructure directly via `[a, b] = name(x)`.
- **Use static namespaces OR dot methods:** both `array.push(arr, v)` and `arr.push(v)`, `box.set_right(b, x)` and `b.set_right(x)`, `ta.ema(close, 20)` and `close.ema(20)` work cleanly.
- **No TradingView `import user/lib/1`** external community imports — define reusable `fn` and `struct` blocks directly in the script.

---

## 3. Formal Grammar (PScript v1.1)

```ebnf
program     = { stmt } EOF ;
stmt        = metaDecl | structDecl | enumDecl | fnDecl | varDecl | tupleDecl
            | assign | fieldAssign | ifStmt | forStmt | forInStmt | whileStmt
            | switchStmt | returnStmt | "break" | "continue" | exprStmt ;
block       = "{" { stmt } "}" ;

metaDecl    = ( "script" | "pscript" | "indicator" | "study" | "strategy" ) "(" argList ")" ;
structDecl  = "struct" IDENT "{" { [ typeHint ] IDENT [ ("=" | ":") expr ] } "}" ;
enumDecl    = "enum" IDENT "{" { IDENT } "}" ;
fnDecl      = [ "export" ] "fn" IDENT "(" [ paramList ] ")" block
            | IDENT "(" [ paramList ] ")" "=>" block ;
varDecl     = [ "state" | "tickstate" | "let" | "var" | "varip" | "const" ] [ typeHint ] IDENT "=" expr ;
tupleDecl   = "[" IDENT { "," IDENT } "]" "=" expr ;
assign      = IDENT ( ":=" | "+=" | "-=" | "*=" | "/=" | "%=" ) expr ;
fieldAssign = postfixExpr "." IDENT ( ":=" | "+=" | "-=" | "*=" | "/=" | "%=" ) expr ;
ifStmt      = "if" expr block [ "else" ( ifStmt | block ) ] ;
forStmt     = "for" IDENT "=" expr "to" expr [ "by" expr ] block ;
forInStmt   = "for" ( IDENT | "[" IDENT "," IDENT "]" ) "in" expr block ;
whileStmt   = "while" expr block ;
switchStmt  = "switch" [ expr ] "{" { [ expr ] "=>" block } "}" ;
returnStmt  = "return" [ expr ] ;
```

---

## 4. Standard Library Reference

### Series & Time Built-ins
- **Price & Bar:** `open`, `high`, `low`, `close`, `volume`, `hl2`, `hlc3`, `ohlc4`, `hlcc4`, `bar_index`, `last_bar_index`, `time`, `time_close`, `timenow`, `last_bar_time`
- **Calendar (`syminfo.timezone`):** `year`, `month`, `dayofmonth`, `dayofweek` (`1=Sun .. 7=Sat`, constants `dayofweek.sunday`..`dayofweek.saturday`), `hour`, `minute`, `second`, `timestamp(y, m, d, h, min, s)`, `time(tf, session, tz?)`
- **Symbol & Timeframe:** `syminfo.mintick`, `syminfo.pointvalue`, `syminfo.ticker`, `syminfo.tickerid`, `syminfo.prefix`, `syminfo.currency`, `syminfo.basecurrency`, `syminfo.type`, `syminfo.timezone`, `syminfo.session`, `timeframe.period`, `timeframe.multiplier`, `timeframe.isseconds`, `timeframe.isminutes`, `timeframe.isintraday`, `timeframe.isdwm`, `timeframe.isdaily`, `timeframe.isweekly`, `timeframe.ismonthly`, `timeframe.change(tf)`, `timeframe.in_seconds(tf?)`
- **Sessions & Barstate:** `session.in(sessionStr, tz?)`, `session.ismarket`, `session.isfirstbar`, `session.islastbar`, `barstate.isfirst`, `barstate.islast`, `barstate.ishistory`, `barstate.isrealtime`, `barstate.isconfirmed`, `barstate.isnew`, `barstate.islastconfirmedhistory`

### Inputs
- `input.int`, `input.float`, `input.bool`, `input.string`, `input.source`, `input.color`, `input.timeframe`, `input.session`, `input.symbol`, `input.text_area`

### Technical Analysis (`ta.*`)
- **Moving Averages & Trend:** `ta.sma`, `ta.ema`, `ta.rma`, `ta.wma`, `ta.vwma`, `ta.hma`, `ta.swma`, `ta.alma`, `ta.vwap` (timezone session reset), `ta.vwap_bands(src?, mult?)`, `ta.supertrend(factor, atrPeriod)`, `ta.sar(start, inc, max)`, `ta.dmi(diLen, adxSmooth)`, `ta.pivot_point_levels()` (`[P, R1, S1, R2, S2, R3, S3]`)
- **Momentum & Statistical:** `ta.rsi`, `ta.macd`, `ta.stoch`, `ta.cci`, `ta.mfi`, `ta.obv`, `ta.mom`, `ta.roc`, `ta.wpr`, `ta.cmo`, `ta.tsi`, `ta.linreg`, `ta.correlation`, `ta.dev`, `ta.median`, `ta.range`, `ta.percentrank`, `ta.zscore`
- **Volatility & Channels:** `ta.atr`, `ta.tr`, `ta.bb`, `ta.bbw`, `ta.kc`, `ta.kcw`, `ta.stdev`, `ta.variance`
- **Extremes, Pivots & Signals:** `ta.highest`, `ta.lowest`, `ta.highestbars`, `ta.lowestbars`, `ta.pivothigh`, `ta.pivotlow`, `ta.crossover`, `ta.crossunder`, `ta.cross`, `ta.change`, `ta.cum`, `ta.rising`, `ta.falling`, `ta.barssince`, `ta.valuewhen`

### Native Smart Money & ICT (`smc.*`) — PScript Exclusive
- `smc.fvg(minAtrMult?)` -> `[bullTop, bullBot, bearTop, bearBot]`
- `smc.swing_high(left, right?)` -> `[price, pivotBar]`
- `smc.swing_low(left, right?)` -> `[price, pivotBar]`
- `smc.bos(left, right?)` -> `[dir (+1/-1/0), brokenLevel, pivotBar]`
- `smc.choch(left, right?)` -> `[dir (+1/-1/0), brokenLevel, pivotBar]`
- `smc.order_block(left, right?)` -> `[dir (+1/-1/0), top, bottom, candleBar]`
- `smc.liquidity(left, right?, tolAtr?)` -> `[eqhLevel, eqlLevel]`
- `smc.session_range(sessionStr, tz?)` -> `[sessHigh, sessLow, inSession]`

### Multi-Timeframe (`mtf` & `request.*`)
- `mtf(tf, expr[, gaps, lookahead])` — 1-word non-repainting HTF scalar OR tuple `[e1, e2, ...]`
- `request.security(symbol, tf, expr[, gaps, lookahead])` — scalar or tuple
- `request.security_lower_tf(symbol, tf, expr)` — returns LTF array ID of sub-bar evaluations

### Math, Arrays, Strings & Colors
- **`math.*`:** `abs`, `sqrt`, `round(x, p?)`, `round_to_mintick(x)`, `floor`, `ceil`, `log`, `log10`, `exp`, `pow`, `min`, `max`, `avg`, `sum`, `sign`, `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `todegrees`, `toradians`, `random(min?, max?)`, `clamp(x, min, max)`, `lerp(a, b, t)`
- **`array.*` (and dot methods `arr.method(...)`):** `new_float`, `new_int`, `new_bool`, `new_string`, `new_box`, `new_line`, `new_label`, `new_table`, `new_polyline`, `new_linefill`, `new_point`, `new<T>(size?, init?)`, `from`, literals `[a, b, c]`, `push`, `pop`, `shift`, `unshift`, `get`, `set`, `insert`, `remove`, `clear`, `copy`, `slice`, `join`, `size`, `includes`, `indexof`, `reverse`, `sort`, `sum`, `avg`, `min`, `max`, `stdev`, `first`, `last`
- **`str.*` (and template `` `${expr}` ``):** `tostring`, `tonumber`, `length`, `contains`, `startswith`, `endswith`, `lower`, `upper`, `replace`, `replace_all`, `substring`, `format`
- **`color.*`:** `color.new`, `color.rgb`, `#RRGGBB`/`#RRGGBBAA`, standard named colors

### Plotting, Drawings & Console
- **Series Output:** `plot(..., offset?)`, `hline`, `fill(p1, p2, color)`, `bgcolor(..., offset?)`, `barcolor(..., offset?)`, `plotshape(..., offset?)`, `plotchar(..., offset?)`, `plotarrow(..., offset?)`, `plotcandle(o, h, l, c, title?, color?, wickcolor?, bordercolor?)`
- **Drawing Objects (`.all`, `.copy()`, and dot-method chaining supported):**
  - `box.new/delete/copy/all/get_*/set_*`
  - `line.new/delete/copy/all/get_*/get_price/set_*`
  - `label.new/delete/copy/all/get_*/set_*`
  - `table.new/cell/clear/delete/all/set_*`
  - `chart.point.from_index/from_time/now` & `polyline.new/delete/all`
  - `linefill.new/delete/all/set_color`
  - `zone.rr(left, entry, sl, tp, right, label?)` (PScript Risk/Reward shaded boxes + R:R ratio)
- **Console & Alerts:** `log.info(...)`, `log.warn(...)`, `log.error(...)`, `alert(...)`, `alertcondition(...)`

### Strategy Engine (`strategy.*` & `account.*`)
- **Orders & Exits:** `strategy(...)`, `strategy.entry(..., qty?, limit?, stop?, when?)`, `strategy.order(...)`, `strategy.exit(..., stop?, limit?, profit?, loss?, trail_price?, trail_points?, trail_offset?, qty_percent?, when?)`, `strategy.close`, `strategy.close_all`, `strategy.cancel`, `strategy.cancel_all`
- **PScript Exclusive Risk Automation:** `strategy.breakeven(fromEntry, triggerPrice, offsetTicks?)`, `strategy.trail(fromEntry, trailPoints, offsetPoints?)`
- **Live Read Properties:** `strategy.position_size`, `strategy.position_avg_price`, `strategy.equity`, `strategy.netprofit`, `strategy.openprofit`, `strategy.opentrades`, `strategy.closedtrades`, `strategy.wintrades`, `strategy.losstrades`, `strategy.opentrades.entry_price(i)`, `strategy.opentrades.size(i)`, `strategy.opentrades.entry_bar_index(i)`, `account.equity`, `account.balance`, `account.drawdown`, `account.drawdown_pct`, `account.winrate`, `account.profit_factor`, `account.open_trades`, `account.closed_trades`, `account.position`, `account.avg_price`
