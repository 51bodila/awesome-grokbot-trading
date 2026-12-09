<sub>[Foundations](README.md)</sub>

# 🎲 Probability for traders

Trading is making repeated bets under uncertainty. Probability is the language of that.

---

## Bayes' theorem

**Intuition:** update your belief when new evidence arrives, in proportion to how surprising that evidence would be if you were wrong.

P(A | B) = P(B | A) · P(A) / P(B)

**Why a trader cares:** a backtest that “works” is evidence, but if 95% of the ideas you test are worthless, most of the ones that pass are still worthless (the base-rate problem). Bayes also underpins prediction-market trading and updating forecasts after data releases.

**Worked example:** 1 in 20 strategy ideas has a real edge. Your test passes real edges 80% of the time and passes fake ones 10% of the time. If a strategy passes, the chance it's real is 0.05·0.8 / (0.05·0.8 + 0.95·0.1) ≈ **30%**. Most “winning” backtests are still false positives.

[▶ Ask Grok](https://grok.com/?q=Teach%20me%20Bayes%27%20theorem%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%2C%20a%20short%20Python%20snippet%2C%20and%20a%203-question%20quiz%20at%20the%20end.) to learn this topic step by step.

[▶ Ask Grok](https://grok.com/?q=Explain%20Bayes%27%20theorem%20using%20the%20example%20of%20testing%20trading%20strategies%20where%20only%205%25%20of%20ideas%20have%20a%20real%20edge.%20Then%20give%20me%203%20practice%20problems%20about%20base%20rates%20in%20trading%2C%20one%20at%20a%20time.)

---

## Expected value

**Intuition:** the long-run average result per bet.

E[X] = Σ pᵢ · xᵢ

**Why a trader cares:** a trade with a 40% win rate can be great if wins are 3× losses; a 90% win rate can be terrible if the 10% losses are huge. Always compute EV **after costs**.

**Worked example:** win 40% of the time +$300, lose 60% of the time −$100, cost $10 per trade → EV = 0.4·300 − 0.6·100 − 10 = **+$50**.

[▶ Ask Grok](https://grok.com/?q=Teach%20me%20Expected%20value%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%2C%20a%20short%20Python%20snippet%2C%20and%20a%203-question%20quiz%20at%20the%20end.) to learn this topic step by step.

---

## Variance and volatility

**Intuition:** variance measures how much results scatter around the average; volatility (σ) is its square root, in the same units as returns.

Var(X) = E[(X − μ)²],  σ_annual ≈ σ_daily · √252

**Why a trader cares:** volatility is the default unit of risk. It drives position sizing, Sharpe ratios and option prices. And because σ grows with √time, short-term results are dominated by noise.

[▶ Ask Grok](https://grok.com/?q=Teach%20me%20Variance%20and%20volatility%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%2C%20a%20short%20Python%20snippet%2C%20and%20a%203-question%20quiz%20at%20the%20end.) to learn this topic step by step.

---

## Distributions and fat tails

**Intuition:** a distribution describes how likely each outcome is. Market returns look roughly bell-shaped but have **fat tails**: extreme days happen far more often than a normal distribution predicts.

**Why a trader cares:** under a normal distribution a −20% day for the S&P 500 (October 1987) should essentially never happen. It did. Risk models that assume normality underestimate crashes; use expected shortfall, stress tests and position limits.

[▶ Ask Grok](https://grok.com/?q=Teach%20me%20Distributions%20and%20fat%20tails%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%2C%20a%20short%20Python%20snippet%2C%20and%20a%203-question%20quiz%20at%20the%20end.) to learn this topic step by step.

[▶ Ask Grok](https://grok.com/?q=Using%20Python%2C%20download%2020%20years%20of%20SPY%20daily%20returns%2C%20fit%20a%20normal%20distribution%20and%20compare%20how%20many%20days%20beyond%204%20standard%20deviations%20the%20normal%20predicts%20vs%20what%20actually%20happened.%20Explain%20what%20this%20means%20for%20risk%20management.)

---

## Correlation

**Intuition:** do two things tend to move together? +1 = lockstep, 0 = unrelated, −1 = opposite.

ρ = Cov(X, Y) / (σₓ · σᵧ)

**Why a trader cares:** diversification only works with low correlation, and correlations **jump toward 1 in crashes**, exactly when you need diversification most. Pairs trading, risk parity and dispersion trading are all correlation trades.

[▶ Ask Grok](https://grok.com/?q=Teach%20me%20Correlation%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%2C%20a%20short%20Python%20snippet%2C%20and%20a%203-question%20quiz%20at%20the%20end.) to learn this topic step by step.

---

## Practice

- 🎯 Real interview problems: see [interview prep](../interview-prep/README.md)
- 🧠 Mental maths drills: ask Grok for 10 quick drills (button below)

[▶ Ask Grok](https://grok.com/?q=Give%20me%208%20probability%20brain-teasers%20of%20the%20kind%20asked%20in%20quant%20trading%20interviews%20%28dice%2C%20coins%2C%20expected%20value%2C%20conditional%20probability%29%2C%20from%20easy%20to%20hard.%20One%20at%20a%20time%3B%20give%20hints%20if%20I%27m%20stuck%2C%20then%20the%20full%20solution%20with%20intuition.)

**Next:** [📊 Statistics →](statistics.md)


<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Grok Bot for trading](../grokbot/README.md)**

[![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Educational only, not financial advice</sub>

</div>
