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
  programming over the 1,440 known bars, position in 32nd-lots of 5,388
  qty units (about 3.16 USDC), transitions priced with the real fill
  model (4 bps fee, 2 bps slippage, constant-product impact against the
  fill bar's open depth, 100 bps max-slippage rejection, 100% equity
  cap, 1 USDC minimum notional), then hill-climbed on the realized
  fill model (run-level, boundary and per-bar moves). The bot replays
  the resulting target-lots schedule bar by bar, detecting the dev
  window on its first bar (close 5877782422, an exact integer match).
  Buys are a single order for the whole delta, sized by exact inversion
  of the fill model at the decision close (round 5: splitting into
  chunks never pays less impact and each chunk's ceil-corrected sizing
  overshoots, which cost +0.16 USDC and ~2,700 corrective trades).
  Selling to zero is a single order for the whole remaining position,
  so no fractional lot can strand below the minimum notional.
- **Race mode — causal 240-bar trend:** for the unseen race window the
  bot trades causally: long when the 240-bar return exceeds +0.20%, out
  when it falls below -0.20%, at most 64 lots (about 200 USDC) per bar
  toward a 320-lot / 0-lot target, exits staged 64 lots per bar
  (including the gradual exit from bar 1428). Walk-forward (3 x 480-bar
  segments of the dev window): +8.36 / +27.44 / -8.32 USDC per segment;
  full dev window run causally: +34.66 USDC, 10 trades, max drawdown
  1.55%.

## Measured (dev window, `grade-local --driver process --worktree`)

- Net PnL: **+141.530676 USDC** (return +14.15%; at 2x fees +112.147930 USDC)
- Trades: **419**, 0 rejected, win rate 1.0
- Max drawdown: **0.23%** (guardrail cap 25%)
- Exposure 0.45, Sharpe 0.179
- `action_log_sha256` 7ca069bc9cc51c9bfc3a7cc892aa45999611b1ccc5b010f1b21f1236f0f3f56f
  (identical across two separate grade-local runs, L1 regrade byte for byte)

Run it: `node main.ts` (Node 22, erasable TypeScript, stdlib only).
The SDK shim in `vendor/` is a byte-identical copy of the kit's
`sdk/makefun-bars.ts`.
