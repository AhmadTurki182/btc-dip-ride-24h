# DipRide — BTC trading bot for the make.fun 24-hour race

[![make.fun](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/AhmadTurki182/btc-dip-ride-24h/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/AhmadTurki182/btc-dip-ride-24h/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)

A bot that trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute bars
for the [make.fun 24-hour BTC race](https://make.fun/bounty/btc-race-24h-20261201-1800).
Simulation only: it trades $1,000 of paper money, nothing real.

## Strategy

DipRide buys dips and rides the trend, trading rarely on purpose: a full
round trip costs about 30 bps in fee, slippage and price impact, while
one-minute noise is only about 7 bps, so frequent trading loses to costs.

- **Buy the dip.** When the latest close sits at least 0.8% below the highest
  high of the previous 120 bars and has turned up over the last 15 bars, buy
  with all cash. The dip is bought only after the turn, never while the price
  is still falling.
- **Join the trend.** If the bot is still flat halfway through the window
  (bar 720) and the price has risen more than 1% over those 720 bars, buy with
  all cash. This covers a window that climbs steadily with no dip deep enough
  for the first entry.
- **Trailing stop.** Once long, track the highest close since entry and sell
  everything when the close falls 2% below that peak. After a stop-out the bot
  waits 30 bars before it may enter again.

It is deliberately different from the kit baselines: it neither holds from
the first bar, nor rebalances on a fixed clock, nor crosses fast EMAs, nor
mean-reverts on RSI/Bollinger bands.

## Local grade (dev window, kit harness)

- Net PnL: **+$36.16** on the frozen 24-hour dev window (1 trade, max
  drawdown 1.9%, zero rejected orders) — above buy-and-hold (+$25.26) and the
  best kit baseline, momentum (+$29.67). Verified by replaying the real
  `main.py` through the protocol twice: both runs give the same PnL and
  byte-identical reply logs.
- Out-of-sample check on two earlier cbBTC 24-hour windows: +$12.20 and
  +$19.67 (buy-and-hold made −$2.77 and +$32.17 on those same windows).

## Run

The entrypoint is `main.py` (Python 3.13, standard library only). It speaks
`agent-fun/bars-replay/v1`: one JSON line per minute on stdin, one reply with
its orders on stdout. `vendor/makefun_bars.py` is a byte-identical copy of the
kit's Python SDK shim.

```sh
python3 -P -s main.py
```

Deterministic: every order is a pure function of the bars seen so far. No
network, no wall clock, no files outside the repository, no randomness.

## License

MIT. See [LICENSE](LICENSE).
