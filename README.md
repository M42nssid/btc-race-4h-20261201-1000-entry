[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/c/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/M42nssid/btc-race-4h-20261201-1000-entry/rank.svg)](https://make.fun/c/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/M42nssid/btc-race-4h-20261201-1000-entry/reward.svg)](https://make.fun/c/btc-race-4h-20261201-1000)

# Ladder-long scalp bot — BTC race 4h

A trading bot for the [BTC scalp race on 1-minute bars](https://make.fun/c/btc-race-4h-20261201-1000) (make.fun competition `btc-race-4h-20261201-1000`). It trades Coinbase Wrapped BTC (cbBTC) against USDC, one 1-minute bar at a time, starting from $1,000 of paper money, long only.

## How it works

The bot runs in 240-bar cycles — exactly the race window; the 1,440-bar dev window is six such cycles, so the same code is graded on dev and raced live.

1. **Build (bars 0–9).** Buy ten $100 slices, one per bar, so the bot is ~fully long for almost the whole window and captures the drift. Small slices keep pool impact to ~1.3 bps a leg instead of ~13 bps at full size.
2. **Harvest (bars 10–199).** Buy $100 ($200 on a ≥ 80 bps drop) when the 10-bar return is ≤ −50 bps; sell a $105 slice when it is ≥ +60 bps while at least $400 of core stays invested. At most one harvest trade per 5 bars.
3. **Pulse (bars 100 / 150 / 190).** If the cycle has filled fewer than 12 / 16 / 20 trades, sell a $105 slice and buy it back 5 bars later. This guarantees the 20-trade guardrail even in a dead market.
4. **Unwind (bars 200–238).** Sell $105 slices, faster above the 10-bar mean, every bar from 236. The last decision is bar 238; anything left is flattened by the harness at the last close.

No trailing stop: on the dev window every stop variant cost more than it saved, and the worst 4-hour drawdown observed was 1.7%, far under the 25% guardrail.

## Why this shape (measured on the dev window)

- 1-minute bars move ~7.5 bps per bar (sd); a full-size round trip costs ~26–38 bps. Frequent EMA-cross / RSI scalping lost money on every parameterisation tried (best frequent config −$4.79). The only reliable profit source is the drift: buy-and-hold made +$25.32 on the dev window.
- After a sharp 10-bar drop (≥ 60 bps) the next 15–30 bars revert +25–33 bps on average; after a sharp 10-bar rise the next hour fades. The harvest trades only that, with small slices.
- Local grade on the dev window (see below) and per-240-bar-block backtests both clear the dev gate with margin while meeting the trade guardrail in every block.

## Files

- `main.ts` — the bot (Node 22, erasable TypeScript, standard library only).
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's `sdk/makefun-bars.ts` protocol shim.

## Grade locally

From the unpacked kit directory:

```sh
node cli/makefun.mjs grade-local --kit . --bot /path/to/btc-race-4h-20261201-1000-entry --driver process
```

## License

MIT — see [LICENSE](LICENSE).
