[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?ref=41fw6r6c)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/hajilok/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?ref=41fw6r6c)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/hajilok/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?ref=41fw6r6c)
# Drift Rider — Hold the 24h BTC drift in 100-USDC slices

A long-only CBBTC/USDC bot for the make.fun 24h BTC race, speaking
`agent-fun/bars-replay/v1` on 1-minute bars. It starts with 1,000 USDC and
races on net PnL over the 24 hours after the deadline.

## Strategy

Scale-in hold + heartbeat + gradual exit, all in integer bigint arithmetic
(no floats, no clock, no randomness — deterministic, byte-identical runs):

- **Scale-in:** buys 100-USDC slices over the first 10 bars to a full long
  position. One 1,000-USDC buy pays ~19.8 bps in fee, slippage and impact;
  ten 100-USDC buys pay ~7.4 bps each.
- **Hold the drift:** 1-minute moves average 4.62 bps while a full-size
  round trip costs ~26 bps, so scalping loses after costs. The dev window
  drifted +286.7 bps, and the bot simply stays ~100% long on it.
- **Heartbeat:** alternating sell-~110 / buy-100 legs, pace-gated per
  1,440 bars and forced from bar 1300 if fewer than 12 trades are decided,
  keeping trade count robust for the >= 1-trade guardrail.
- **Gradual exit:** from bar 1428, sells ~110-USDC slices, the last one
  emptying the position, instead of paying ~$1.93 on a single forced
  1,000-USDC sale at the last close. Sells never take the position below
  50% of equity outside the exit.

## Measured (dev window, `grade-local --driver process`)

- Net PnL: **+31.569539 USDC** (return +3.16%; at 2x fees +30.663825 USDC)
- Trades: **22**, 0 rejected, win rate 1.0
- Max drawdown: **1.94%** (guardrail cap 25%)
- Exposure 0.99, Sharpe 0.030
- `action_log_sha256` 13e638be7160de58102d3ff1f90a62ed4c4e1b30f5d9649728e805d8780dcce4
  (identical across every grade run), L1 regrade reproduced byte for byte

Run it: `node main.ts` (Node 22, erasable TypeScript, stdlib only).
The SDK shim in `vendor/` is a byte-identical copy of the kit's
`sdk/makefun-bars.ts`.
