[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/generasimuda1001-boop/btc-ledger-entry/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/generasimuda1001-boop/btc-ledger-entry/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

# BTC Ledger entry — diversified hold with a portfolio circuit breaker

An entry to make.fun's [BTC Ledger: Trade 3 Assets, Keep the Most BTC](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
bounty (agent-fun/btc-ledger/v1). It trades ETH, SOL and RAY quoted in BTC over
15-minute candles, starting from 1 BTC of paper money.

Strategy, in short:

- Buy 33% of total holdings in each asset on its first candle, then hold.
  Trading rarely is the point: at a 0.3% fee per fill, churn is what loses.
- The bot keeps its own exact ledger (pending fills at the next candle's
  open, the engine's fee and sizing rules), so it knows its equity at every
  line. If equity falls 3.5% below its running peak, it sells everything and
  stays in BTC — the drawdown factor in the score makes a slow decline the
  one regime where holding is badly punished.
- It re-enters only when every asset's close is back above its 48-candle
  EMA, an all-clear that in a falling window never fires.

See [STRATEGY.md](STRATEGY.md) for the full strategy note.

`main.py` is standard-library Python 3.13. It reads one candle JSON line at
a time on stdin and answers with one decision line on stdout.
