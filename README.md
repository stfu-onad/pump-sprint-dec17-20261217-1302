# Pump.fun 6H Paper Sprint bot

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/stfu-onad/pump-sprint-dec17-20261217-1302/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/stfu-onad/pump-sprint-dec17-20261217-1302/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)

Deterministic paper-trading bot for make.fun's `pumpfun-replay` template
(10 SOL paper money, 6-hour pump.fun window, ranked by net PnL). Paper only;
no real funds.

## Strategy

- **Selective scout entries**: only coins with real SOL reserve in the curve,
  many distinct buyers, fresh net buy flow with breadth, and price rising
  over the last minutes without going parabolic. Creator/whale dumps block
  entry. Small scout size (the order cap is 1% of real reserve anyway);
  pyramid only into positions already winning with buy flow intact.
- **Fee-aware scalp exits**: round-trip fees are ~2.5%, and pump.fun winners
  reverse hard, so profits are taken early — 60% off at +18% mark, 60% of
  the rest at +40%, tight trailing stops, -12% hard stop, flow-decay and
  dump exits, a short time stop for flat positions, and a forced flatten
  near the end of the window.
- **Guardrail pacing**: the minimum bar needs round trips of at least
  0.01 SOL on at least 20 coins. If distinct coins traded fall behind pace,
  entry thresholds relax in steps at smaller size (young-coin filler only as
  a late rescue) instead of missing the bar.

## Local evidence

Replayed against the kit's dev dataset (own simulator: 2-slot latency,
125 bps/side fees, tx fees, position/order caps) in four 6-hour windows:
distinct coins 26/27/27/31, net PnL -0.008/+0.019/+0.110/+0.119 SOL,
max drawdown at most 1.3%. Deterministic: no clock, no randomness, no
network — decisions depend only on batch contents.

## Layout

- `main.py` — the bot (Python 3.13, standard library only)
- `vendor/makefun_bot.py` — the kit's `agent-fun/replay/v2` Python shim
