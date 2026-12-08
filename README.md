# SignalCheckerHQ TradingView scripts

Free, open-source TradingView indicators and a strategy template (Pine Script v6). Each one shows the **real result after fees** next to the number traders usually see: a call's "+50%", a grid bot's "grid profit", a DCA bot's closed deals, a backtest run with zero fees.

Same scripts as on TradingView (search "SignalCheckerHQ"), same code, so anyone can read exactly how every number is counted.

| Script | What it answers | TradingView | Free web version |
|---|---|---|---|
| [Call Checker](scripts/call-checker.pine) | A trade call (entry, stop, targets): did it fill, which came first, stop or target, and what was the result after fees on the margin used? | [open](https://www.tradingview.com/script/1YqJuSvg-Call-Checker-Real-Result-After-Fees/) | [Signal Checker demo](https://signalcheckerhq.org/signal-checker-demo/) |
| [Liquidation vs Stop](scripts/liquidation-vs-stop.pine) | At this leverage, does liquidation come before your stop? What's the highest leverage that keeps the stop safe? | [open](https://www.tradingview.com/script/o4j1Ke3E-Liquidation-vs-Stop-Leverage-Check/) | [Liquidation calculator](https://signalcheckerhq.org/liquidation-calculator/) |
| [Grid Bot Reality Check](scripts/grid-bot-reality-check.pine) | A grid bot's reported "grid profit" next to the real account result, with the open position and fees included | [open](https://www.tradingview.com/script/wQCQr5Im-Grid-Bot-Reality-Check-Bot-Profit-vs-Real-Result/) | [Bot Lab](https://signalcheckerhq.org/bot-lab/) |
| [DCA Bot Reality Check](scripts/dca-bot-reality-check.pine) | Closed-deal profit vs the real result with the open deal, next to simply holding | [open](https://www.tradingview.com/script/wTaHVdqR-DCA-Bot-Reality-Check-Deal-Profit-vs-Real-Result/) | [Bot profit calculator](https://signalcheckerhq.org/bot-profit-calculator/) |
| [Honest Backtest](scripts/honest-backtest.pine) (strategy) | A strategy test with realistic costs (0.1% commission, slippage, no leverage, 10% per trade), next to holding the same amount. Swap in your own rules; the costs and the table stay | [open](https://www.tradingview.com/script/DGL5Cr0H-Honest-Backtest-Fees-Slippage-and-Buy-and-Hold/) | [23 strategies tested after fees](https://signalcheckerhq.org/guides/trading-strategies-tested-after-fees/) |
| [TP/SL Reality](scripts/tp-sl-reality.pine) | How often a fixed take profit and stop actually won on a coin's own candles, next to the win rate that payoff needs after fees | [open](https://www.tradingview.com/script/kyhAz4n5-TP-SL-Reality-Win-Rate-vs-Payoff/) | [Break-even win rate](https://signalcheckerhq.org/break-even-win-rate-calculator/) |
| [Robustness Lab](scripts/robustness-lab.pine) | Tests a grid of 33 EMA-crossover settings at once with fees, picks the best on the first 60% of the chart and shows what it did on the 40% it never saw, plus a shuffled-trade drawdown range | [open](https://www.tradingview.com/script/0HD7knKK-Robustness-Lab-Out-of-Sample-and-Shuffle-Test/) | – |
| [Stop vs Noise Check](scripts/stop-vs-noise-check.pine) | How often a stop of your size would have been hit by normal price swings: every closed bar tested as an entry, plus the stop sizes 50/80/90% of entries survived and your stop vs ATR | [open](https://www.tradingview.com/script/v7GXaQcU-Stop-vs-Noise-Check-Is-Your-Stop-Inside-Normal-Swings/) | – |
| [Leverage Survival Check](scripts/leverage-survival-check.pine) | Which leverage would have survived this coin's normal swings: every closed bar tested as an entry, the share liquidated at 2x to 100x within N bars, and the highest leverage 90/99/100% of entries survived | [open](https://www.tradingview.com/script/T7VejdSZ-Leverage-Survival-Check-Which-Leverage-Survived-the-Swings/) | [Leverage survival check](https://signalcheckerhq.org/leverage-survival-calculator/) |
| [Edge vs Random](scripts/edge-vs-random.pine) | Did an entry signal (RSI, MA crossover, breakout, or another indicator's plot) beat random entries with the same trade count, hold and fees? 500 random sets, closed bars only | [open](https://www.tradingview.com/script/0X6DIdf6-Edge-vs-Random-Does-Your-Entry-Signal-Beat-Random-Entries/) | [RSI strategy backtest](https://signalcheckerhq.org/rsi-strategy-backtest/) |

## How to use

1. Open TradingView, then **Pine Editor**.
2. Paste the code of a script and click **Add to chart**. Or add the published version from the links above.
3. Set the inputs (entry, stop, targets, bot range, take profit and stop %, fees). Every input has a tooltip.

## Rules the scripts follow

- **Fees always count.** Default 0.1% per fill (a typical spot taker fee). Change it to match your exchange.
- **When the order inside a candle is unclear, the worse outcome counts** (the stop before the target).
- **No repainting.** Results use closed candles.
- Leveraged results are measured on the margin actually used, and liquidation is checked before the stop.

The full rules for every SignalCheckerHQ tool are on [how we count](https://signalcheckerhq.org/how-we-count/).

## Limits

These are analysis tools for past prices. They don't place trades, don't connect to exchanges and never need API keys. Results depend on the chart's data and timeframe; a lower timeframe gives a more exact replay. **Nothing here is financial advice.**

## Free browser tools

The same checks, without TradingView, run free in the browser at [signalcheckerhq.org/tools](https://signalcheckerhq.org/tools/).

New to the tools? Each one has a short screen-recorded walkthrough (under a minute): [signalcheckerhq.org/tutorials](https://signalcheckerhq.org/tutorials/). Live prices and the highest leverage that survived today's range: [signalcheckerhq.org/markets](https://signalcheckerhq.org/markets/).

Which leverage survived the latest crypto drop on 12 coins, updated twice a day: [Crash Check](https://signalcheckerhq.org/crash-check/). Run a signal channel? [Verified Calls](https://signalcheckerhq.org/verified/) keeps a verified track record of every call you post, checked like Call Checker does.

## License

[Mozilla Public License 2.0](LICENSE), the default license for open-source scripts on TradingView. © SignalCheckerHQ.

Found a bug or a wrong number? Open an issue. Every reported mistake gets checked and, if it's real, fixed in both places.
