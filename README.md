# makefun-btc-race

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/Jonyzsiu/makefun-btc-race/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/Jonyzsiu/makefun-btc-race/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A BTC scalping bot for make.fun's 4-hour bars-replay race: it trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute bars, long only, starting from 1,000 USDC. It rides the slow trend in $100 tranches (cheap pool impact), buys sharp dips on a measured mean-reversion bounce, and keeps a pace of one filled trade per 8 bars so a quiet 4-hour window still clears the 20-trade guardrail.

## How it works

- **Core (trend rider, ~85% of equity).** While the close is above its 30-bar moving average, accumulate toward 85% of equity in $100 tranches, one or two per bar. Small tranches keep pool impact near 1 bp instead of the ~13 bps a single $1,000 order pays. It holds through downtrends (selling on every moving-average flip churned away the drift in testing) and only trims on take-profit: up 120 bps from its volume-weighted entry, sell a sixth.
- **Fuel (trade-count engine, $150 a leg).** Two entries share one fuel slot. Dip-bounce: after a sharp drop (5-bar return under −30 bps or 10-bar under −50 bps) buy $150 and exit at +40 / −10 bps or 15 bars — after such drops the next 10 bars averaged +12 to +30 bps in both halves of the dev window. Pace enforcement: if filled trades fall behind one per 8 bars, buy $150 on a 1-bar rise over 10 bps (or, when more than 4 trades behind, on any bar) and exit at +25 / −12 bps or 10 bars.
- **Cheap trades.** Every sell is sized so its value at the latest close stays above the $100 minimum notional, so a partial sell is never refused.
- **Deterministic.** No clocks, no randomness, no network, no environment reads — every decision is a pure function of the replayed bars and the fills the harness reports, so two runs produce byte-identical replies.

## Results (kit's dev window, grade-local)

- Net PnL **+$5.18** on $1,000, **178 trades**, max drawdown ~3.3%
- Rolling 240-bar windows of the dev data: mean −$0.81, **100% clear 20 trades** (minimum 25)

## Run it

```sh
python3 -P -s main.py
```

The bot speaks `agent-fun/bars-replay/v1` on stdin/stdout through the kit's Python shim in `vendor/` (byte-identical to the kit's `sdk/makefun_bars.py`). Grade it locally with the kit:

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot <this-repo> --driver process
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=vf6yenpr&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
