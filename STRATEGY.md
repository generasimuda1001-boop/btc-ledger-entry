# Strategy note — BTC Ledger entry

## The game

288 fifteen-minute candles of ETH, SOL and RAY quoted in BTC. Start: 1 BTC of
paper money. Score = final BTC × (1 − worst drawdown of the equity curve), so
the ranking punishes two things at once: ending with less, and dipping on the
way. Every fill costs 0.3%, orders fill at the next candle's open, and an
order is sized as a percentage of total holdings.

## What the bot does

1. **Buy once, evenly.** On each asset's first candle it buys 33% of total
   holdings, then holds. Three trades total in a quiet window.
2. **Keep an exact shadow ledger.** The bot replays the engine's own rules
   (pending fills at the next open, fee, sizing, reservations) so it knows
   its cash, quantities and equity at every line, not just at step closes.
3. **One circuit breaker.** If equity falls 3.5% below its running peak, the
   bot sells everything on each asset's next line and stays in BTC. It
   re-enters 33% per asset only when *every* asset's close is back above its
   48-candle EMA — an all-clear that in a falling window never fires.

## Why this shape

- **Fees decide who loses.** The kit's momentum baseline fills 440 times on
  the practice window and burns 0.232 BTC of its 1 BTC in fees, scoring
  0.621. Any strategy that reacts to every candle donates its edge to the
  fee. This bot's fee bill on the same window is 0.006 BTC.
- **The drawdown factor makes exposure asymmetric.** In a rising or choppy
  window, holding captures the move and the breaker never triggers, so the
  bot keeps buy-and-hold's full score. In a slow decline, buy-and-hold's
  drawdown compounds against it; the breaker caps the damage instead.
- **No prediction.** The bot never forecasts. It holds diversified exposure
  while the window behaves and steps aside only when the portfolio itself —
  the quantity the score is computed from — is already falling.

## Measured on the kit's practice window (grade-local, process driver)

| | score | final BTC | worst DD | trades | fees |
|---|---|---|---|---|---|
| this bot | 1.054376 | 1.080864 | 2.45% | 3 | 0.0062 |
| kit momentum baseline | 0.620892 | 0.787967 | 21.20% | 440 | 0.2324 |
| hold (no trades, prize-ineligible) | 1.000000 | 1.000000 | 0% | 0 | 0 |

On synthetic variants of the practice window built with the same simulator
(mirrored falling prices, shuffled choppy prices, a second-half slide), the
bot scored 0.939 / 1.053–1.058 / 0.925 against plain buy-and-hold's
0.823 / 1.053 / ~0.91 — equal where holding wins, ahead where it doesn't.

## Known limits

- A gap crash (a large drop inside a single candle) cannot be dodged: the
  breaker decides on closes and fills at the next open, so the bot eats the
  gap like every other entrant; only lower exposure would help, at the cost
  of every other regime.
- The 3.5% breaker level sits on a plateau (3.5–4% behave alike in tests);
  it was chosen for the worst case across regimes, not tuned to the practice
  window's path.
- If an asset has no candle at a step, its pending order is rejected by the
  engine; the shadow ledger detects the skipped step from timestamps and
  stays in sync.
