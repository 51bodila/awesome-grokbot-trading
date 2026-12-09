<sub>[Foundations](README.md)</sub>

# 🎢 Options maths for traders

Options let you trade volatility, not just direction. You need a handful of ideas, not the full stochastic calculus.

---

## Payoffs

- **Call:** right to buy at strike K → payoff max(S − K, 0)
- **Put:** right to sell at K → payoff max(K − S, 0)
- Buyers have limited loss (the premium); sellers have limited gain and potentially large loss.

[▶ Ask Grok](https://grok.com/?q=Teach%20me%20option%20payoffs%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%2C%20a%20short%20Python%20snippet%2C%20and%20a%203-question%20quiz%20at%20the%20end.) to learn this topic step by step.

## Put–call parity

C − P = S − K·e^(−rT) (European options, no dividends). If this breaks, there's an arbitrage. It also means a call is a put plus stock, minus a bond.

[▶ Ask Grok](https://grok.com/?q=Teach%20me%20Put%E2%80%93call%20parity%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%2C%20a%20short%20Python%20snippet%2C%20and%20a%203-question%20quiz%20at%20the%20end.) to learn this topic step by step.

## Black–Scholes in one paragraph

Assume the stock follows geometric Brownian motion with constant volatility σ. Then an option can be perfectly hedged by continuously trading the stock, so its price doesn't depend on expected return, only on S, K, T, r and σ. The only unobservable input is **σ**.

[▶ Ask Grok](https://grok.com/?q=Teach%20me%20Black%E2%80%93Scholes%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%2C%20a%20short%20Python%20snippet%2C%20and%20a%203-question%20quiz%20at%20the%20end.) to learn this topic step by step.

## Implied volatility

Plug the market price into Black–Scholes and solve for σ: that's implied volatility (IV), the market's forecast of future volatility plus a risk premium. Comparing IV with realised volatility is the basis of the [volatility risk premium](../strategies/options-volatility/volatility-risk-premium.md).

[▶ Ask Grok](https://grok.com/?q=Teach%20me%20Implied%20volatility%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%2C%20a%20short%20Python%20snippet%2C%20and%20a%203-question%20quiz%20at%20the%20end.) to learn this topic step by step.

## The Greeks

| Greek | Sensitivity to | Trader's meaning |
|---|---|---|
| Delta | Underlying price | Equivalent shares held; hedge ratio |
| Gamma | Change in delta | How fast your hedge goes stale; long gamma loves big moves |
| Vega | Implied volatility | Your volatility bet |
| Theta | Time passing | Daily rent paid by option buyers to sellers |
| Rho | Interest rates | Usually minor for short-dated options |

**Gamma vs theta** is the central trade-off: long options = long gamma, pay theta; short options = collect theta, short gamma. Gamma scalping shows how delta-hedging turns realised volatility into P&L.

[▶ Ask Grok](https://grok.com/?q=Explain%20options%20Greeks%20to%20me%20using%20one%20running%20example%3A%20a%2030-day%20at-the-money%20call%20on%20a%20%24100%20stock%20with%2020%25%20implied%20volatility.%20Show%20approximate%20delta%2C%20gamma%2C%20vega%20and%20theta%20values%2C%20what%20happens%20to%20my%20P%26L%20if%20the%20stock%20moves%205%25%20tomorrow%20vs%20stays%20flat%20for%20a%20week%2C%20and%20why%20option%20sellers%20are%20%22short%20gamma%22.%20Then%20quiz%20me.)

## Grok Bot tools for options

- On its cloud computer, Grok Bot can install and run open-source options libraries and compute Greeks, spreads and payoff tables for you (paper analysis only).
- Alpha Vantage offers options data with Greeks via a free key: [alphavantage.co](https://www.alphavantage.co/)

---

Back to [🧮 Foundations](README.md) · On to [📈 Strategies](../strategies/README.md)


<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Grok Bot for trading](../grokbot/README.md)**

[![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Educational only, not financial advice</sub>

</div>
