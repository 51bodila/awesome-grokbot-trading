<sub>[Foundations](README.md)</sub>

# ⏱️ Time series for traders

Prices are a sequence in time, and almost every quant concept is about how today relates to yesterday.

---

## Returns: simple vs log

- Simple return: rₜ = Pₜ / Pₜ₋₁ − 1 (adds across **assets** in a portfolio)
- Log return: ln(Pₜ / Pₜ₋₁) (adds across **time**)

Use simple returns for portfolio maths, log returns for compounding/statistics. Always use **adjusted** prices (splits, dividends).

[▶ Ask Grok](https://grok.com/?q=Teach%20me%20Returns%3A%20simple%20vs%20log%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%2C%20a%20short%20Python%20snippet%2C%20and%20a%203-question%20quiz%20at%20the%20end.) to learn this topic step by step.

## Random walks

If prices are a pure random walk, past moves say nothing about future moves, and most trading rules are noise. Every strategy is a claim that prices are **not** a perfect random walk in some specific way.

[▶ Ask Grok](https://grok.com/?q=Teach%20me%20Random%20walks%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%2C%20a%20short%20Python%20snippet%2C%20and%20a%203-question%20quiz%20at%20the%20end.) to learn this topic step by step.

## Autocorrelation: momentum vs mean reversion

Autocorrelation = correlation of a series with its own past.

- **Positive** autocorrelation at some horizon → trends persist → [momentum](../strategies/multi-asset/time-series-momentum.md)
- **Negative** autocorrelation → moves reverse → [reversal](../strategies/equities/short-term-reversal.md), [pairs](../strategies/equities/pairs-trading.md)

[▶ Ask Grok](https://grok.com/?q=Teach%20me%20Autocorrelation%3A%20momentum%20vs%20mean%20reversion%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%2C%20a%20short%20Python%20snippet%2C%20and%20a%203-question%20quiz%20at%20the%20end.) to learn this topic step by step.

## Mean reversion and half-life

For a spread that follows sₜ = φ·sₜ₋₁ + ε, the **half-life** (time for a gap to close halfway) is ln(0.5) / ln(φ). It tells you how long a pairs trade should take; if the half-life is longer than you can hold, don't trade it.

[▶ Ask Grok](https://grok.com/?q=Teach%20me%20Mean%20reversion%20and%20half-life%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%2C%20a%20short%20Python%20snippet%2C%20and%20a%203-question%20quiz%20at%20the%20end.) to learn this topic step by step.

[▶ Ask Grok](https://grok.com/?q=Write%20Python%20that%20takes%20two%20price%20series%2C%20builds%20a%20log-price%20spread%20with%20a%20rolling%20hedge%20ratio%2C%20tests%20it%20for%20stationarity%20with%20an%20ADF%20test%2C%20estimates%20the%20AR%281%29%20coefficient%20and%20half-life%2C%20and%20tells%20me%20in%20plain%20English%20whether%20it%27s%20tradeable%20as%20a%20pair.)

## Volatility clustering

Calm periods follow calm, wild follow wild. That's why recent volatility predicts near-future volatility, the basis of [volatility targeting](../strategies/multi-asset/volatility-targeting.md) and most position sizing.

- **EWMA volatility:** σ²ₜ = λ·σ²ₜ₋₁ + (1 − λ)·r²ₜ₋₁ (RiskMetrics used λ = 0.94)
- **GARCH(1,1):** adds a long-run average volatility the estimate reverts toward

[▶ Ask Grok](https://grok.com/?q=Teach%20me%20Volatility%20clustering%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%2C%20a%20short%20Python%20snippet%2C%20and%20a%203-question%20quiz%20at%20the%20end.) to learn this topic step by step.

## Stationarity

Most statistics assume the process doesn't change over time. Prices aren't stationary; returns roughly are; spreads may or may not be. Markets also change **regimes** (low-rate vs high-rate eras, pre/post decimalisation). Results from one regime may not carry over.

[▶ Ask Grok](https://grok.com/?q=Explain%20stationarity%2C%20regimes%20and%20structural%20breaks%20to%20me%20as%20a%20trader%2C%20with%203%20historical%20examples%20where%20a%20strategy%20stopped%20working%20because%20the%20regime%20changed.%20Then%20show%20me%20Python%20to%20detect%20a%20structural%20break%20in%20a%20strategy%27s%20returns.)

---

**Next:** [🤖 Machine learning →](machine-learning.md)


<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Grok Bot for trading](../grokbot/README.md)**

[![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Educational only, not financial advice</sub>

</div>
