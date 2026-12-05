# STRATEGY.md — BTC Ledger bot

## The game

Start with 1 BTC of paper money. Trade ETH, SOL and RAY against BTC on
15-minute candles. Every trade costs 0.3% and must be 20–100% of total
holdings. Score = final BTC × (1 − worst drawdown). An entry with no filled
trade of its own takes no prize, however good its score looks.

## The decision

One slow trend per asset, nothing else:

- **Trend:** fast EMA of 48 fifteen-minute candles (12 h) vs slow EMA of
  192 candles (48 h), both of the asset's BTC-quoted closes.
- **Buy 20%** of total holdings when the fast EMA is 0.5% above the slow
  EMA, the slow EMA has warmed up (192 closes seen), the bot holds none of
  that asset, and the step is not in the last 12 of 288.
- **Sell 100%** when the fast EMA drops below the slow EMA, or when the
  close falls 5% under the position's peak close (trailing stop, peak
  marked at closes).
- **Eligibility probe:** if no trade has filled by step 216, buy 20% of the
  asset with the strongest fast/slow ratio (provided it is not in freefall,
  ratio ≥ 0.995), so the entry always clears the one-trade bar.
- **No new buys** in the last 12 steps: an order there could never fill.

## Why this shape

The score multiplies final BTC by (1 − drawdown), so churn is doubly
expensive: each fill costs 0.3%, and every dip a held position rides
through carves the multiplier. The practice window (1–4 Dec 2026) had all
three alts gaining 7–10% against BTC; the house momentum baseline (buy 20%
on every up candle, sell 100% on every down candle) made 440 trades, lost
21% to drawdown and scored 0.621. This bot made 3 trades and scored
**1.021** (final 1.033 BTC, worst drawdown 1.22%) on the official
`grade-local`. On the same window inverted — a synthetic alt bleed — it
scored 0.984 with 2 trades and 0.88% drawdown. The 0.5% entry gate keeps
marginal crossovers out, the 5% trailing stop caps the damage of any one
position, and 20% sizing keeps total equity drawdown shallow in both
directions. Bigger sizes (30–40%) were tested and rejected: they gained
~1% in the rally and lost ~4% in the bleed.

## Bookkeeping the bot does itself

The harness never tells the bot its balance or positions, so the bot tracks
them from its own decisions: an order decided on an asset's line fills at
the open of that asset's next candle (t + 15 min). When the asset's next
line closes at exactly t + 15 min the order filled; a later line means it
was rejected (no candle) and nothing changed. Prices are compared as exact
integers (BigInt); the EMAs are float64 averages used only for trend
direction. A duplicate or out-of-order line for an asset is answered hold
without touching any state. The bot is fully deterministic — no clock, no
randomness, no network — so its two grading runs always agree.

## What it does not do

No leverage, no shorting (the protocol has none), no volume signal (the
recordings carry none), no look-ahead (each decision uses only closes seen
so far), and no trading in the final 12 steps.
