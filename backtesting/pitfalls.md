<sub>[Backtesting](README.md)</sub>

# ⚠️ The 12 backtesting pitfalls

Each one has made a strategy look brilliant on paper and lose money live. For each: **what it is**, **how to spot it**, **the fix**.

---

## 1. Look-ahead bias

**What:** using information that wasn't available yet: today's close to trade at today's close, a full-sample average to normalise a signal, earnings before they were published.

**Spot it:** suspiciously smooth equity curves; performance collapses when you add a one-day delay.

**Fix:** shift signals by one bar (`weights.shift(1)`), compute every statistic with rolling/expanding windows, lag fundamentals by their reporting delay. Ask Grok Bot to scan your code for any line that can see the future before you trust a result.

## 2. Survivorship bias

**What:** testing only on assets that exist *today*. You silently drop every company that went bankrupt or was delisted, and every coin that went to zero.

**Spot it:** your universe is “current S&P 500 members” or “today's top 100 coins”.

**Fix:** use point-in-time constituent lists and data that includes dead assets. If you can't, at least know your result is optimistic and by roughly how much.

## 3. Ignoring transaction costs

**What:** assuming you trade for free at the closing price.

**Fix:** charge commissions + half the bid–ask spread + slippage on every trade; add borrow fees for shorts and funding for leverage/perps. Then **double** your cost estimate and see if the edge survives. High-turnover strategies ([reversal](../strategies/equities/short-term-reversal.md)) live or die here.

## 4. Unrealistic fills and capacity

**What:** assuming you can trade any size at the quoted price, fill limit orders whenever price touches them, or trade illiquid stocks freely.

**Fix:** cap trade size at a small % of daily volume, model [▶ Ask Grok: market impact](https://grok.com/?q=Teach%20me%20the%20market%20impact%20formula%20in%20plain%20English%3A%20what%20it%20measures%2C%20the%20exact%20equation%2C%20a%20worked%20numeric%20example%2C%20one%20common%20mistake%2C%20and%20a%20short%20Python%20snippet.%20Keep%20it%20under%20300%20words.%20This%20is%20education%2C%20not%20financial%20advice.), assume limit orders fill only when price trades *through* them.

## 5. Data snooping / p-hacking

**What:** trying many variations (lookbacks, thresholds, universes) and reporting the best. With enough tries, noise always produces a winner.

**Spot it:** the strategy has oddly specific parameters (a 37-day lookback, an RSI of 23).

**Fix:** write the hypothesis down first, count every variant tried, require t > 3 rather than t > 2, and prefer round/default parameters. See [multiple testing](../foundations/statistics.md#multiple-testing-the-silent-killer).

## 6. Overfitting

**What:** a model so flexible it learns the noise in your specific sample. The close cousin of data snooping.

**Fix:** fewer parameters, regularisation, walk-forward testing (parameters chosen on the past only), and checking performance across neighbouring parameter values (a robust edge forms a plateau, not a spike). 📘 [▶ Ask Grok: Bias–variance lesson](https://grok.com/?q=Teach%20me%20Bias%E2%80%93variance%20lesson%20for%20trading%3A%20the%20intuition%20first%2C%20then%20the%20maths%20step%20by%20step%20with%20a%20worked%20numeric%20example%2C%20and%20a%20short%20Python%20snippet.%20Keep%20it%20under%20400%20words.%20This%20is%20education%2C%20not%20financial%20advice.)

## 7. No out-of-sample test

**What:** tuning and evaluating on the same data.

**Fix:** split into train → validation → **untouched hold-out**. Look at the hold-out once. The scripts in this repo print hold-out stats automatically.

## 8. Too-short or one-regime samples

**What:** five years of a bull market tell you how a strategy does in bull markets.

**Fix:** include at least one crash and one sideways period; check sub-period stats; remember t ≈ Sharpe × √years.

## 9. Bad data

**What:** unadjusted splits, missing days, stale prices, bad ticks, timezone mismatches between assets.

**Fix:** plot your raw data; check for jumps > 30% that reverse next day; align timestamps; use adjusted prices for returns.

## 10. Ignoring risk

**What:** judging by total return only. A strategy that made 30%/yr with a −70% drawdown is not one you would have held.

**Fix:** look at [▶ Ask Grok: max drawdown](https://grok.com/?q=Teach%20me%20the%20max%20drawdown%20formula%20in%20plain%20English%3A%20what%20it%20measures%2C%20the%20exact%20equation%2C%20a%20worked%20numeric%20example%2C%20one%20common%20mistake%2C%20and%20a%20short%20Python%20snippet.%20Keep%20it%20under%20300%20words.%20This%20is%20education%2C%20not%20financial%20advice.), worst month, time under water, and [▶ Ask Grok: expected shortfall](https://grok.com/?q=Teach%20me%20the%20expected%20shortfall%20formula%20in%20plain%20English%3A%20what%20it%20measures%2C%20the%20exact%20equation%2C%20a%20worked%20numeric%20example%2C%20one%20common%20mistake%2C%20and%20a%20short%20Python%20snippet.%20Keep%20it%20under%20300%20words.%20This%20is%20education%2C%20not%20financial%20advice.). See [metrics](metrics.md).

## 11. Hidden leverage and beta

**What:** a “market-neutral” strategy that's secretly long the market, or a great-looking strategy that's just 2× leveraged index exposure.

**Fix:** regress strategy returns on the market and common factors; report [alpha and beta](../foundations/statistics.md#regression).

## 12. Assuming the past repeats

**What:** edges decay after publication, get crowded, or vanish when market structure changes.

**Fix:** have an economic story for *why* the edge exists and *who* is on the other side; set kill-switch rules before going live; expect live performance below the backtest.

---

## The fastest sanity test

Run your strategy on **random data**. Every script in this repo supports `--synthetic`. If it looks amazing on noise, your backtest has a bug (usually #1).

[▶ Ask Grok](https://grok.com/?q=Here%20is%20a%20list%20of%2012%20backtesting%20pitfalls%3A%20look-ahead%20bias%2C%20survivorship%20bias%2C%20missing%20costs%2C%20unrealistic%20fills%2C%20data%20snooping%2C%20overfitting%2C%20no%20out-of-sample%20test%2C%20short%20samples%2C%20bad%20data%2C%20ignoring%20risk%2C%20hidden%20leverage%2C%20assuming%20the%20past%20repeats.%20For%20each%2C%20write%20a%203-line%20Python%20check%20or%20test%20I%20can%20add%20to%20a%20pandas%20backtest%20to%20detect%20it.%20Keep%20it%20practical.)

---

<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Grok Bot for trading](../grokbot/README.md)**

[![Follow @51bodila](https://img.shields.io/badge/Follow-@51bodila-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=51bodila) [![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Made by <a href="https://x.com/51bodila">@51bodila</a> · educational only, not financial advice</sub>

</div>
