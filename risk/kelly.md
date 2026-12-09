<sub>[Risk](README.md)</sub>

# 🎯 The Kelly criterion

How much of your bankroll should you bet when you have an edge? Too little and you grow slowly; too much and you go broke even with an edge. Kelly is the size that maximises long-run growth.

## The formula

For a bet that wins b× your stake with probability p and loses your stake with probability q = 1 − p:

> **f\* = p − q / b**

For continuous returns with mean excess return μ and volatility σ:

> **f\* ≈ μ / σ²**   (and the growth-optimal portfolio's Sharpe-based version: leverage ≈ Sharpe / σ)

## Worked example

Win probability 55%, wins pay 1:1 (b = 1) → f\* = 0.55 − 0.45 / 1 = **10% of bankroll per bet**.

Strategy with 8% excess return and 16% volatility → f\* ≈ 0.08 / 0.16² = **3.1× leverage**. That number is exactly why full Kelly is dangerous.

## Why practitioners use half-Kelly (or less)

- **Your edge estimate is wrong.** Overestimate it and Kelly over-bets, which can be catastrophic. Under-betting only costs a bit of growth.
- **Drawdowns are huge.** At full Kelly there's roughly a 50% chance of halving your bankroll at some point.
- **Half-Kelly** keeps ~75% of the growth rate with far smaller drawdowns.

| Fraction of Kelly | Growth rate (vs full) | Volatility (vs full) |
|---|---|---|
| 0.25 | ~44% | 25% |
| 0.5 | ~75% | 50% |
| 1.0 | 100% | 100% |
| 2.0 | **0%** (growth gone) | 200% |

Betting **twice** Kelly gives zero long-run growth; beyond that, you go broke with certainty even with a positive edge.

📘 Learn the maths: [▶ Ask Grok: Kelly criterion](https://grok.com/?q=Teach%20me%20Kelly%20criterion%20for%20trading%3A%20the%20intuition%20first%2C%20then%20the%20maths%20step%20by%20step%20with%20a%20worked%20numeric%20example%2C%20and%20a%20short%20Python%20snippet.%20Keep%20it%20under%20400%20words.%20This%20is%20education%2C%20not%20financial%20advice.) · [▶ Ask Grok: Kelly formula](https://grok.com/?q=Teach%20me%20the%20Kelly%20formula%20formula%20in%20plain%20English%3A%20what%20it%20measures%2C%20the%20exact%20equation%2C%20a%20worked%20numeric%20example%2C%20one%20common%20mistake%2C%20and%20a%20short%20Python%20snippet.%20Keep%20it%20under%20300%20words.%20This%20is%20education%2C%20not%20financial%20advice.) · [▶ Ask Grok: Risk of ruin](https://grok.com/?q=Teach%20me%20the%20Risk%20of%20ruin%20formula%20in%20plain%20English%3A%20what%20it%20measures%2C%20the%20exact%20equation%2C%20a%20worked%20numeric%20example%2C%20one%20common%20mistake%2C%20and%20a%20short%20Python%20snippet.%20Keep%20it%20under%20300%20words.%20This%20is%20education%2C%20not%20financial%20advice.)

[▶ Ask Grok](https://grok.com/?q=Simulate%20the%20Kelly%20criterion%20for%20me%20in%20Python%3A%20a%20bet%20with%2055%25%20win%20probability%20at%20even%20odds%2C%201%2C000%20bets%2C%202%2C000%20simulated%20paths%2C%20for%20bet%20fractions%20of%200.25x%2C%200.5x%2C%201x%20and%202x%20Kelly.%20Plot%20median%20and%205th-percentile%20wealth%2C%20report%20the%20probability%20of%20a%2050%25%20drawdown%20for%20each%2C%20and%20explain%20the%20results%20in%20plain%20English.)

## Where it shows up

- Sizing in [prediction markets](../onchain/prediction-markets.md) (fractional Kelly on your probability edge)
- Leverage decisions in [risk parity](../strategies/multi-asset/risk-parity.md)
- Interview classics: Kelly and expected-value questions show up in quant interviews. [▶ Ask Grok: Kelly interview questions](https://grok.com/?q=Give%20me%205%20classic%20quant%20interview%20questions%20about%20the%20Kelly%20criterion%20and%20expected%20value%2C%20with%20the%20full%20solution%20to%20each.%20This%20is%20education%2C%20not%20financial%20advice.)

---

<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Grok Bot for trading](../grokbot/README.md)**

[![Follow @51bodila](https://img.shields.io/badge/Follow-@51bodila-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=51bodila) [![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Made by <a href="https://x.com/51bodila">@51bodila</a> · educational only, not financial advice</sub>

</div>
