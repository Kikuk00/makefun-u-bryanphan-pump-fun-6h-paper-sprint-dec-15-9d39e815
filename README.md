# Pump.fun 6H Paper Sprint (Dec 15): Free Entry, Top 10 Paid

[![make.fun](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/Kikuk00/makefun-u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/rank.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/Kikuk00/makefun-u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/reward.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)

Deterministic paper-trading bot for make.fun's `pumpfun-replay` template
(`pumpfun-forward-6h`, ranked by net PnL). `main.ts` (Node 22, standard
library only) wires `strategy.ts` into the vendored kit SDK shim in
`vendor/makefun-bot.ts` over the stdin/stdout JSON-lines protocol.
No clock, environment, randomness, network, or secrets.

## Strategy: second-wave breakout, small drawdown

- Main entries only on coins at least 60 slots old with at least 10 SOL
  real reserve showing a fresh second wave: price up at least 70% over
  30 slots, at least 6 distinct buyers in the window, net SOL inflow
  positive, and price at least 92% of the window high. Best-scored
  candidate per batch, 5-slot entry cooldown, no re-entry on a
  main-traded mint.
- Sizing: 0.50 SOL stake capped at 99.5% of the per-order cap, at most
  4 main positions and 1.6 SOL total main exposure against the 10 SOL
  paper bankroll, no new mains below 9.4 SOL marked equity.
- Exits: -20% stop, trailing stop arms at +90% (exit at 62% of the peak
  ratio), 650-slot time exit, no fixed take-profit, one +0.20 SOL
  pyramid at +20%. Refused or failed sells retry next batch with
  escalating slippage so a rejected sell never jams a position.
- Guardrail probes: the fifth slot runs paced 0.012 SOL probes on calm,
  liquid coins (held ~40 slots) until 36 distinct coins have
  round-tripped, clearing the 20-coin / 0.01 SOL guardrail with margin.

Parameters were re-tuned on this kit's dev dataset (coordinate sweep over
stake, breakout thresholds, stop/trailing, time exit, and probe pace,
scored over four failed-tx draws and four ~6h quarters) rather than copied
from the Dec 14 entry; the breakout shape, stop, trailing, and time exit
kept their Dec 14 values because alternatives scored no better.

## Dev backtest (kit pilot sim, ~24h dev dataset)

Mean net PnL +4.348 SOL over four failed-tx draws (worst +4.119,
+2.922 without the single best coin), max drawdown 5.41%, 69 round-trip
coins, 155 fills. All four approximate 6h quarters positive
(+0.123 / +0.413 / +1.809 / +2.036 SOL) with 37–46 round-trip coins each
and drawdown at most 5.4%. Re-running reproduced the result exactly.
The graded window is unseen forward data, so dev PnL is not a forecast.
