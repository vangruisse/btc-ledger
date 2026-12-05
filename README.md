# BTC Ledger

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![make.fun · rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/vangruisse/btc-ledger/rank.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![make.fun · reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/vangruisse/btc-ledger/reward.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A slow EMA trend-following bot for the make.fun **BTC Ledger** bounty: it
starts with 1 BTC of paper money and trades ETH, SOL and RAY against BTC
on 15-minute candles, judged on final BTC × (1 − worst drawdown).

## Strategy

- Fast EMA (48 candles, 12 h) vs slow EMA (192 candles, 48 h) per asset.
- Buy 20% when the fast EMA is 0.5% above the slow one; sell 100% on a
  cross-down or a 5% trailing stop from the position's peak close.
- Eligibility probe at step 216 if no trade has filled yet, so the entry
  always clears the one-trade bar.
- No new buys in the last 12 steps.

Full reasoning in [STRATEGY.md](STRATEGY.md).

## Practice result (official `grade-local`, dev window 1–4 Dec 2026)

- **Score 1.0208 BTC** (final 1.0334 BTC, worst drawdown 1.22%)
- 3 trades (ETH 1, SOL 1, RAY 1), 0 rejected decisions
- House momentum baseline on the same window: 0.621

## Run

`main.ts` reads newline-delimited JSON candle lines on stdin and writes one
JSON decision per line, per the `agent-fun/btc-ledger/v1` protocol. Node 22,
no dependencies, deterministic.

---

Entered on [make.fun](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4).
