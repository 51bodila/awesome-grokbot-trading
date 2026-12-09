# 🧮 Foundations

The maths behind every strategy in this repo, explained for traders, not mathematicians. Each page gives you the **intuition**, the **one formula that matters**, **why a trader cares**, and an **▶ Ask Grok** button that teaches the topic step by step.

| Page | Covers | Learn it with Grok |
|---|---|---|
| [🎲 Probability](probability.md) | Bayes, expected value, variance, fat tails, correlation | [▶ Ask Grok](https://grok.com/?q=Teach%20me%20probability%20for%20quant%20trading%3A%20Bayes%2C%20expected%20value%2C%20variance%2C%20fat%20tails%20and%20correlation.%20Use%20one%20worked%20example%20each%20and%20quiz%20me%20at%20the%20end.) |
| [📊 Statistics](statistics.md) | LLN & CLT, confidence intervals, t-stats, regression, multiple testing | [▶ Ask Grok](https://grok.com/?q=Teach%20me%20statistics%20for%20quant%20trading%3A%20LLN%20and%20CLT%2C%20confidence%20intervals%2C%20t-stats%2C%20regression%20and%20multiple%20testing.%20Use%20one%20worked%20example%20each%20and%20quiz%20me%20at%20the%20end.) |
| [⏱️ Time series](time-series.md) | Returns, autocorrelation, mean reversion, volatility clustering, GARCH | [▶ Ask Grok](https://grok.com/?q=Teach%20me%20time%20series%20for%20quant%20trading%3A%20returns%2C%20autocorrelation%2C%20mean%20reversion%2C%20volatility%20clustering%20and%20GARCH.%20Use%20one%20worked%20example%20each%20and%20quiz%20me%20at%20the%20end.) |
| [🤖 Machine learning](machine-learning.md) | Overfitting, bias–variance, regularisation, PCA, proper validation | [▶ Ask Grok](https://grok.com/?q=Teach%20me%20machine%20learning%20for%20quant%20trading%3A%20overfitting%2C%20bias-variance%2C%20regularisation%2C%20PCA%20and%20proper%20validation.%20Use%20one%20worked%20example%20each%20and%20quiz%20me%20at%20the%20end.) |
| [🎢 Options maths](options-math.md) | Payoffs, Black–Scholes, Greeks, implied volatility | [▶ Ask Grok](https://grok.com/?q=Teach%20me%20options%20maths%3A%20payoffs%2C%20Black-Scholes%2C%20the%20Greeks%20and%20implied%20volatility.%20Use%20one%20worked%20example%20each%20and%20quiz%20me%20at%20the%20end.) |

> [!TIP]
> Prefer reading books? See the [reading path](../learn/books.md), then ask Grok to quiz you on each chapter.

[▶ Ask Grok](https://grok.com/?q=I%20want%20to%20learn%20the%20maths%20for%20quantitative%20trading.%20Ask%20me%205%20diagnostic%20questions%20%28one%20at%20a%20time%29%20covering%20algebra%2C%20probability%2C%20statistics%2C%20linear%20algebra%20and%20calculus.%20Based%20on%20my%20answers%20tell%20me%20exactly%20which%20topics%20I%20can%20skip%20and%20which%20I%20must%20study%20first%2C%20with%20a%203-week%20plan.)

## The cheat sheet

| Idea | Formula | One-line meaning |
|---|---|---|
| Expected value | E[X] = Σ pᵢ·xᵢ | Average outcome if you repeat the bet forever |
| Variance | Var(X) = E[(X − μ)²] | How spread out outcomes are |
| Volatility scaling | σ_T = σ_daily · √T | Risk grows with the square root of time |
| Sharpe ratio | (mean return − risk-free) / volatility | Return per unit of risk |
| t-stat of a strategy | ≈ Sharpe × √years | How sure you can be the edge isn't luck |
| Correlation | ρ = Cov(X,Y) / (σₓσᵧ) | Do two things move together? (−1 to +1) |
| Portfolio variance (2 assets) | w₁²σ₁² + w₂²σ₂² + 2w₁w₂ρσ₁σ₂ | Why diversification works |
| Beta | Cov(stock, market) / Var(market) | Sensitivity to the market |
| Kelly fraction | f* = edge / odds = p − q/b | Growth-optimal bet size (use half) |
| Loss recovery | gain needed = 1/(1 − loss) − 1 | −50% needs +100% to recover |

Want any row explained with numbers? Ask Grok: [▶ Ask Grok](https://grok.com/?q=Explain%20each%20row%20of%20this%20quant%20cheat%20sheet%20with%20a%20small%20numeric%20example%3A%20expected%20value%2C%20variance%2C%20volatility%20scaling%2C%20Sharpe%20ratio%2C%20t-stat%2C%20correlation%2C%20portfolio%20variance%2C%20beta%2C%20Kelly%20fraction%20and%20loss%20recovery.)


<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Grok Bot for trading](../grokbot/README.md)**

[![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Educational only, not financial advice</sub>

</div>
