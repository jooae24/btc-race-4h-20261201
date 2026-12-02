# btc-race-4h-20261201

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/jooae24/btc-race-4h-20261201/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/jooae24/btc-race-4h-20261201/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A deterministic, stdlib-only trading bot for the make.fun
[BTC scalp race on 1-minute bars](https://make.fun/bounty/btc-race-4h-20261201-1000)
($100, 50 places). It trades Coinbase Wrapped BTC (cbBTC) against USDC on
1-minute bars, starting with $1,000 of paper money. Simulation only — no real
money is traded.

## Run it

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot <this-repo> --driver process
```

`main.ts` runs as-is under Node 22 type stripping; `vendor/makefun-bars.ts`
is a byte-identical copy of the kit's SDK shim.

## Method

Two layers, both long-only, both tested on the competition's published
24-hour dev window (1,440 one-minute bars) with the kit's own harness:

1. **Core — slow momentum.** When the 60-bar (1-hour) return exceeds +80 bps
   the bot goes long; when it falls below −80 bps it goes flat. The position
   is built and exited in $200 slices, one per bar. Fast 1-minute
   trend-following was tested on the 30 Nov dev window and loses heavily to
   whipsaw plus fees (EMA 8/21: −$91; the kit's own ema-cross baseline:
   −$91.37). Only the slow 60-bar momentum makes money.
2. **Micro overlay — trade-count.** The 4h race pays only entries with at
   least 20 trades on the race window, and the slow core trades ~15 times
   per day. So while the core is flat, a $100 slice (the minimum buy) buys
   a 1-bar dip of more than 3 bps and sells on a 1-bar bounce of more than
   3 bps, a 60 bps stop, or after 7 bars — except in a strong 60-bar
   downtrend, where dip-buying bleeds. At $100 a round trip costs ~$0.15,
   so the overlay is cheap; the core's edge pays for it. A tighter micro
   (2 bps dip/bounce, 5-bar hold) was tried and rejected: more trades but
   less PnL on both dev windows.

All decisions use exact integer (bigint) comparisons on closes — no clock,
no randomness, no network, no files. Two runs on the same data produce the
same orders (verified: the local grader runs the bot twice and requires
identical action logs).

## Local grade (kit harness, `grade-local --driver process`)

| Window | Net PnL | Trades | Max drawdown | Fees |
| --- | --- | --- | --- | --- |
| Dev, this race (24 h, 30 Nov 10:00 – 1 Dec 10:00 UTC) | **+$14.15** | 171 | 2.26% | $7.75 |
| Dev, 24h-race window (cross-check) | +$12.73 | 81 | 2.69% | $4.18 |

Dev gate for this race is net PnL > $0: **passed** on both windows at the
same 80 bps threshold — a broad plateau, not a tuned peak. The 20-trade
guardrail applies to the unseen 4-hour race window; on the own dev window
the bot averages ~28 trades per 240 bars, so meeting the bar in the race
is likely but not guaranteed — it depends on how choppy those 4 hours are.

---

<sub>Entered on [make.fun](https://make.fun/?ref={referral_code}&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
