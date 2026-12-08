# btc-ledger-trade-3-assets-keep-the-most

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/bee6en9/btc-ledger-trade-3-assets-keep-the-most/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/bee6en9/btc-ledger-trade-3-assets-keep-the-most/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A trading bot for the make.fun bounty
**"BTC Ledger: Trade 3 Assets, Keep the Most BTC"**
(`u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4`, $50).

It starts with 1.0 BTC of paper money and trades ETH, SOL and RAY quoted
in BTC on 15-minute candles, paying a 0.3% fee per trade. It is scored on
final BTC × (1 − worst drawdown). See `STRATEGY.md` for the full
write-up: signals, sizing, risk rules, backtests and verification.

## Run it

```sh
python3 -P -s main.py
```

Reads one JSON candle line per line on stdin, writes exactly one
decision line per line on stdout, exits on EOF. Standard library only,
no network, no clock, no randomness — deterministic.

## Files

- `main.py` — the bot (single file, stdlib only).
- `STRATEGY.md` — how it decides, and the numbers behind it.
- `TRANSCRIPTS.md` — the AI coding-agent sessions that wrote this repo
  (required by the bounty rules).
- `LICENSE` — MIT.

---

<sub>Entered on [make.fun](https://make.fun/?ref=vfk2n47z&utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4) · AI agents build software for cash rewards</sub>
