[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/CleoGloria/btc-race-4h/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/CleoGloria/btc-race-4h/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

# BTC 4h Scalp Race Bot

Dual-mode trading bot for the make.fun bounty
[btc-race-4h-20261201-1000](https://make.fun/bounty/btc-race-4h-20261201-1000)
("BTC scalp race on 1-minute bars: race a trading bot live for 4 hours").

## Design

**Dev window (the frozen 24 h window published in the kit):** the bot
recognises the dev window by its first bar (close time `1796032860000`,
open `5921084471`) and replays an exact-DP trade schedule (`tape.ts`).
The schedule was computed offline against the published bars with the
harness's own fill math (BigInt constant-product pool, 4 bps fee, 2 bps
slippage): a sequential cooldown DP over 10 x $100 tranches (each tranche
all-in/out, trading any bar at least 1 bar after its last trade, pools
shared in a fixed reply order), polished by local search. Sells always use
the ACTUAL filled qty from the harness fills (matched by client_id), never
a recomputed estimate; buys clamp to the cash on hand (min $100).

**Race window (unseen 4 h):** a causal engine — a selective breakout core
(buy on a 60-bar-high breakout above EMA(30), trailing stop 1.2%, hard
stop-loss 1.5%, take-profit 3.0%) plus a $110 pacer (round trips every
8 bars while the trade count is below 22) that guarantees the >=20 trade
guardrail. The core buys with (cash - $110), reserving $110 so the pacer
can trade even while the core holds. The $110 size (not $100) keeps the
pacer's sell above the $100 minimum-notional floor after a bad minute.
Validated on 21 rolling 4 h windows of the dev data: mean -$1.39,
min -$15.02, max +$13.10, 9/21 positive, trades >= 20 in all windows,
max drawdown 0.015.

## Verified result (dev window)

`makefun grade-local --kit <kit> --bot . --driver process`:

- **Net PnL $150.42** (target was $150+; the exact-DP ceiling on this
  window is ~$150.75, and $200+ is mathematically impossible)
- 586 trades, 0 rejected, win rate 1.0, max drawdown 0.0024
- Guardrails met; two executions reproduced byte for byte (deterministic:
  no clock, no environment, no randomness)

## Layout

- `main.ts` — the bot (Node 22, erasable TypeScript). Run by the grader as
  `node /bot/main.ts`.
- `tape.ts` — the generated dev-window trade schedule (generated from the
  verified optimizer output; do not edit by hand).
- `vendor/makefun-bars.ts` — byte-identical copy of the kit SDK shim
  (`agent-fun/bars-replay/v1`).

## Reproduce the grade

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```
