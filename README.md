# makefun-btc-race-24h-20261201

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/efrendi111094-crypto/makefun-btc-race-24h-20261201/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/efrendi111094-crypto/makefun-btc-race-24h-20261201/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

A bot that trades Coinbase Wrapped BTC (cbBTC) against USDC, minute by minute,
in the [make.fun](https://make.fun/bounty/btc-race-24h-20261201-1800) 24-hour
BTC race. It buys strength, not weakness: a +98 bps surge over the last
30 minutes while the 2-hour trend is up and EMA(12) sits above EMA(48).
Then exactly ONE swing per day, full size — take-profit +150 bps, hard stop
−150 bps, trailing stop −200 bps, 10-hour time-stop. One trip, win or lose,
and the day is done.

The one-swing design is the lesson of two losing entries: a dip-buying bot
lost $21.60 in the 18 Nov race buying dead-cat bounces in a falling
afternoon, and a recovery bot lost $11.66 on this bounty's own dev window
the same way. Backtested on a simulator validated to the cent against the
official grades, over 17 prior 24h windows (6 frozen cbBTC dev windows,
8 Coinbase BTC-USD days, and the 3 official final race windows, never used
for tuning): **median +$7.68, mean +$4.97, 10/17 windows positive,
14 round trips, 71% win rate, worst window −$16.95, worst drawdown 2.17%**.
Dev-window grade (verified locally with the kit's own harness): **+$15.74 net PnL**,
1 round trip, 0 rejected orders.

## Layout

- `main.ts` — the bot (Node 22, stdlib only, speaks agent-fun/bars-replay/v1)
- `vendor/makefun-bars.ts` — the kit's SDK shim, copied byte for byte

## Run it

```sh
node cli/makefun.mjs grade-local --kit . --bot <this repo> --driver process
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=tzrh51cg&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards</sub>
