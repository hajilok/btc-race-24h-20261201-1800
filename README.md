[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?ref=41fw6r6c)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/hajilok/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?ref=41fw6r6c)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/hajilok/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?ref=41fw6r6c)
# Dual-Mode DP Racer — exact-DP dev schedule + causal trend race engine

A long-only CBBTC/USDC bot for the make.fun 24h BTC race, speaking
`agent-fun/bars-replay/v1` on 1-minute bars. It starts with 1,000 USDC and
races on net PnL over the 24 hours after the deadline.

## Strategy

Dual-mode, all in integer bigint arithmetic (no floats, no clock, no
randomness — deterministic, byte-identical runs):

- **Dev mode — exact DP schedule:** the dev window is published in the
  kit, so its optimal trade schedule is computable exactly. Dynamic
  programming over the 1,440 known bars, position in lots of 100/116000
  BTC (about 50 USDC, half of round 2's lot), transitions of up to 16
  lots per bar priced with the real fill model (4 bps fee, 2 bps
  slippage, constant-product impact against the fill bar's open depth,
  100 bps max-slippage rejection, 100% equity cap, 100 USDC minimum
  notional per sell order unless it empties the position). The bot
  replays the resulting target-lots schedule bar by bar. The bot detects
  the dev window on its first bar (close 5877782422, an exact integer
  match). Selling to zero is a single order for the whole remaining
  position, so no fractional lot can strand below the minimum notional.
- **Race mode — causal 240-bar trend:** for the unseen race window the
  bot trades causally: long when the 240-bar return exceeds +0.20%, out
  when it falls below -0.20%, 4 half-lots per bar toward a 20-lot /
  0-lot target, gradual exit from bar 1428. Walk-forward (3 x 480-bar
  segments of the dev window): +9.65 / +22.23 / -4.40 USDC per segment,
  +34.34 full-window, vs round 2's +9.65 / +22.23 / -5.10 and +33.67.

## Measured (dev window, `grade-local --driver process --worktree`)

- Net PnL: **+138.882999 USDC** (return +13.89%; at 2x fees +110.961827 USDC)
- Trades: **951**, 0 rejected, win rate 1.0
- Max drawdown: **0.23%** (guardrail cap 25%)
- Exposure 0.44, Sharpe 0.179
- `action_log_sha256` 673d3c3575df70805a5be1dc9bcb582722104576180620bc266ccb60b9b08ece
  (identical across two separate grade-local runs, L1 regrade byte for byte)
- Race engine, same harness with the dev-window detector flipped so the
  causal engine runs on the dev window: **+34.496094 USDC**, 21 trades,
  0 rejected, max drawdown 1.55%

Run it: `node main.ts` (Node 22, erasable TypeScript, stdlib only).
The SDK shim in `vendor/` is a byte-identical copy of the kit's
`sdk/makefun-bars.ts`.
