<sub>[Foundations](README.md)</sub>

# 📊 Statistics for traders

Statistics tells you whether your edge is real or luck, and how much data you need to know.

---

## Law of large numbers and the CLT

**Law of large numbers:** the average of many independent bets converges to the expected value. One great month tells you almost nothing; hundreds of trades start to.

**Central limit theorem:** averages of many random things are roughly normally distributed, which lets us build confidence intervals around a strategy's mean return.

[▶ Ask Grok](https://grok.com/?q=Teach%20me%20Law%20of%20large%20numbers%20and%20the%20CLT%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%2C%20a%20short%20Python%20snippet%2C%20and%20a%203-question%20quiz%20at%20the%20end.) to learn this topic step by step.

---

## Confidence intervals and t-statistics

The standard error of a mean shrinks with √n: SE = σ / √n.

For a strategy measured in years, a handy rule:

> **t-stat ≈ Sharpe ratio × √(number of years)**

| Annual Sharpe | Years for t = 2 | What that means |
|---|---|---|
| 2.0 | 1 | Strong edges show up fast |
| 1.0 | 4 | A good strategy needs years of evidence |
| 0.5 | 16 | Most published factors live here |
| 0.3 | 44 | You may never prove it from data alone |

So the time to “prove” an edge is roughly **(2 / Sharpe)² years**. A t-stat of 2 is the bare minimum, and after testing many ideas you need **more** (see multiple testing below).

[▶ Ask Grok](https://grok.com/?q=Teach%20me%20Confidence%20intervals%20and%20t-statistics%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%2C%20a%20short%20Python%20snippet%2C%20and%20a%203-question%20quiz%20at%20the%20end.) to learn this topic step by step.

[▶ Ask Grok](https://grok.com/?q=My%20strategy%20has%20an%20annualised%20Sharpe%20of%200.8%20over%206%20years%20of%20daily%20data.%20Compute%20its%20approximate%20t-stat%2C%20a%2095%25%20confidence%20interval%20for%20the%20Sharpe%2C%20and%20explain%20whether%20I%20should%20trust%20it.%20Then%20explain%20how%20the%20answer%20changes%20if%20I%20tested%2050%20variations%20before%20picking%20this%20one.)

---

## Multiple testing (the silent killer)

Test 20 random strategies and, on average, one will look “significant at 5%” by pure luck. Test 1,000 parameter combinations and the best will look brilliant. This is **data snooping**, and it's the #1 reason backtests fail live.

Defences:
- Decide the hypothesis **before** looking at results; write it down.
- Keep an untouched **hold-out** period; look at it once.
- Raise the bar: many researchers argue a new factor needs t > 3, not t > 2.
- Count every variation you tried and report it.

More: [backtesting pitfalls](../backtesting/pitfalls.md#5-data-snooping--p-hacking)

---

## Regression

**Intuition:** find the straight line that best explains Y from X. In trading, used to estimate beta, hedge ratios, factor exposures and alpha.

y = α + β·x + ε

- **β (beta):** sensitivity. Stock beta to the market, hedge ratio in pairs trading.
- **α (alpha):** what's left after accounting for exposures. A real “edge” shows up as positive α with a decent t-stat.
- **R²:** fraction of variance explained.

[▶ Ask Grok](https://grok.com/?q=Teach%20me%20Regression%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%2C%20a%20short%20Python%20snippet%2C%20and%20a%203-question%20quiz%20at%20the%20end.) to learn this topic step by step.

[▶ Ask Grok](https://grok.com/?q=Write%20Python%20that%20regresses%20my%20strategy%27s%20daily%20returns%20on%20the%20S%26P%20500%20%28SPY%29%20returns%20using%20statsmodels%2C%20reports%20alpha%20%28annualised%29%2C%20beta%2C%20their%20t-stats%20and%20R%C2%B2%2C%20and%20explains%20in%20plain%20English%20whether%20the%20strategy%20has%20real%20alpha%20or%20is%20just%20leveraged%20market%20exposure.)

---

**Next:** [⏱️ Time series →](time-series.md)


<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Grok Bot for trading](../grokbot/README.md)**

[![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Educational only, not financial advice</sub>

</div>
