# Burst Rider cbBTC Bot

![make.fun bounty](https://make.fun/badge/btc-race-24h-20261130-0200.svg)
![rank](https://make.fun/badge/btc-race-24h-20261130-0200/Yogii123-qw/btc-race-24h-20261130-0200/rank.svg)
![reward](https://make.fun/badge/btc-race-24h-20261130-0200/Yogii123-qw/btc-race-24h-20261130-0200/reward.svg)

A long-only trading bot for the [make.fun bounty: Race a BTC trading bot live for 24 hours](https://make.fun/bounty/btc-race-24h-20261130-0200). It trades cbBTC against USDC on 1-minute bars from the Orca Whirlpool.

The bot waits flat until the 22-bar return clears +45 bps while price holds above its 120-bar EMA, buys full size, then rides the move with a wide 100 bps trailing stop and no fade exit, so a burst is not sold for noise. There is no take profit and no max hold: the trail alone decides the exit, and a 5-bar cooldown keeps the bot from re-entering on the same noise. Every decision uses exact integer arithmetic, so repeated runs on the same data agree byte for byte.

Run locally against the dev window with the kit grader:

```sh
node cli/makefun.mjs grade-local --kit . --bot /path/to/btc-race-24h-20261130-0200 --driver process
```

Or run the bot directly (it speaks newline-delimited JSON on stdin/stdout):

```sh
node main.ts
```

Built for [make.fun](https://make.fun/r/wdh6z73q).
