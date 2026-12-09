<sub>[Strategies](../README.md) › [⚡ Market microstructure & HFT](README.md)</sub>

# Prediction-market mispricing

> **Prices are probabilities: trade when your probability is better.**

[![Ask Grok](https://img.shields.io/badge/Ask_Grok-→-000000?style=for-the-badge&logo=x&logoColor=white)](https://grok.com/?q=Read%20https%3A%2F%2Fgithub.com%2F51bodila%2Fawesome-grokbot-trading%2Fblob%2Fmain%2Fstrategies%2Fmarket-microstructure%2Fprediction-market-mispricing.md%20and%20teach%20me%20the%20%22Prediction-market%20mispricing%22%20trading%20strategy%20like%20I%27m%20a%20smart%2015-year-old.%20Use%20one%20concrete%20numeric%20example%2C%20explain%20why%20it%20might%20work%20and%20how%20it%20fails%2C%20then%20quiz%20me%20with%203%20questions%20one%20at%20a%20time%20and%20wait%20for%20my%20answers.)

| Level | Holding period | Markets | Runnable code |
|---|---|---|---|
| 🟡 Intermediate | Event-driven | Polymarket, Kalshi | Ask Grok to build it ↓ |

## 💡 The idea in plain English

In a prediction market a contract paying $1 if an event happens trades at the crowd's implied probability. If your well-calibrated estimate differs enough to beat fees and spread, there's expected value. Cross-venue price gaps on the same event are another, purer form of arbitrage.

## 🤔 Why might it work?

- Markets with retail participants show biases (favourite–longshot bias, slow updating to new data).

## 📐 The rules

1. Write your probability before you look at the market price.
2. Edge = your p − market price; trade only if edge > fees + spread + a safety margin.
3. Size with fractional Kelly; track calibration of all past forecasts.

## 🗂️ Data you need

- Market prices via official APIs
- Base rates, polls, models for your own estimate

## ⚠️ How it fails (read this twice)

- Overconfidence, which is the trap; measure your calibration honestly.
- Resolution and platform rules differ, so read them.

## 🚀 Run it with Grok Bot

```text
Open https://github.com/51bodila/awesome-grokbot-trading. Backtest the "Prediction-market mispricing" strategy (strategies/market-microstructure/prediction-market-mispricing.md) on your cloud computer using code/qtlib.py, with --synthetic data first. Then search X for current chatter about this strategy and label everything you find as opinion, not a signal.
```

## 🤖 Learn it with Grok: one click each

| What you want | Click |
|---|---|
| Explain it simply + quiz me | [▶ Ask Grok](https://grok.com/?q=Read%20https%3A%2F%2Fgithub.com%2F51bodila%2Fawesome-grokbot-trading%2Fblob%2Fmain%2Fstrategies%2Fmarket-microstructure%2Fprediction-market-mispricing.md%20and%20teach%20me%20the%20%22Prediction-market%20mispricing%22%20trading%20strategy%20like%20I%27m%20a%20smart%2015-year-old.%20Use%20one%20concrete%20numeric%20example%2C%20explain%20why%20it%20might%20work%20and%20how%20it%20fails%2C%20then%20quiz%20me%20with%203%20questions%20one%20at%20a%20time%20and%20wait%20for%20my%20answers.) |
| Write the full Python backtest | [▶ Ask Grok](https://grok.com/?q=Using%20https%3A%2F%2Fgithub.com%2F51bodila%2Fawesome-grokbot-trading%2Fblob%2Fmain%2Fstrategies%2Fmarket-microstructure%2Fprediction-market-mispricing.md%20as%20the%20spec%2C%20write%20a%20complete%2C%20runnable%20Python%20backtest%20of%20%22Prediction-market%20mispricing%22%20with%20pandas%20and%20yfinance.%20Rules%3A%20signals%20use%20only%20past%20data%2C%20trades%20execute%20next%20bar%2C%20include%2010%20bps%20costs%2C%20report%20CAGR%2C%20Sharpe%2C%20max%20drawdown%20and%20turnover%20for%20the%20full%20sample%20and%20an%20untouched%20last-30%25%20hold-out.%20Explain%20each%20block%20of%20code.) |
| Tear it apart like a skeptical PM | [▶ Ask Grok](https://grok.com/?q=Act%20as%20a%20skeptical%20quant%20reviewer.%20For%20the%20%22Prediction-market%20mispricing%22%20strategy%20described%20at%20https%3A%2F%2Fgithub.com%2F51bodila%2Fawesome-grokbot-trading%2Fblob%2Fmain%2Fstrategies%2Fmarket-microstructure%2Fprediction-market-mispricing.md%3A%20list%20the%207%20most%20likely%20reasons%20a%20backtest%20of%20it%20would%20look%20better%20than%20reality%20%28look-ahead%2C%20survivorship%2C%20costs%2C%20capacity%2C%20data-mining%2C%20regime%20change%2C%20crowding%29%20and%20give%20me%20a%20concrete%20test%20for%20each.) |
| Research variations worth testing | [▶ Ask Grok](https://grok.com/?q=Give%20me%205%20sensible%20research%20variations%20of%20the%20%22Prediction-market%20mispricing%22%20strategy%20%28https%3A%2F%2Fgithub.com%2F51bodila%2Fawesome-grokbot-trading%2Fblob%2Fmain%2Fstrategies%2Fmarket-microstructure%2Fprediction-market-mispricing.md%29%20that%20I%20could%20test%2C%20ranked%20by%20how%20likely%20they%20are%20to%20be%20robust%20rather%20than%20overfit%2C%20and%20say%20what%20result%20would%20make%20me%20reject%20each%20one.) |

## 📘 Learn the maths behind it

| Topic | Click |
|---|---|
| Lesson 01 · Bayes' theorem | [▶ Ask Grok](https://grok.com/?q=Teach%20me%20%22Bayes%27%20theorem%22%20like%20I%27m%20a%20smart%2015-year-old%3A%20write%20the%20formula%20or%20idea%2C%20explain%20every%20symbol%20in%20plain%20words%2C%20work%20one%20concrete%20numeric%20example%2C%20and%20show%20how%20it%20is%20used%20in%20the%20%22Prediction-market%20mispricing%22%20strategy.%20Then%20quiz%20me%20with%203%20questions%20one%20at%20a%20time%20and%20wait%20for%20my%20answers.) |
| Lesson 02 · Expected value | [▶ Ask Grok](https://grok.com/?q=Teach%20me%20%22Expected%20value%22%20like%20I%27m%20a%20smart%2015-year-old%3A%20write%20the%20formula%20or%20idea%2C%20explain%20every%20symbol%20in%20plain%20words%2C%20work%20one%20concrete%20numeric%20example%2C%20and%20show%20how%20it%20is%20used%20in%20the%20%22Prediction-market%20mispricing%22%20strategy.%20Then%20quiz%20me%20with%203%20questions%20one%20at%20a%20time%20and%20wait%20for%20my%20answers.) |
| Lesson 20 · Kelly criterion | [▶ Ask Grok](https://grok.com/?q=Teach%20me%20%22Kelly%20criterion%22%20like%20I%27m%20a%20smart%2015-year-old%3A%20write%20the%20formula%20or%20idea%2C%20explain%20every%20symbol%20in%20plain%20words%2C%20work%20one%20concrete%20numeric%20example%2C%20and%20show%20how%20it%20is%20used%20in%20the%20%22Prediction-market%20mispricing%22%20strategy.%20Then%20quiz%20me%20with%203%20questions%20one%20at%20a%20time%20and%20wait%20for%20my%20answers.) |

## 📄 Original research

Wolfers, J. & Zitzewitz, E. (2004). *Prediction Markets.* Journal of Economic Perspectives, 18(2).

<sub>Search the title on Google Scholar or SSRN for a free version. Ask Grok Bot to summarise it with the [paper-to-rules workflow](../../grokbot/workflows.md).</sub>

## 🔗 Related strategies

[Market making (Avellaneda–Stoikov)](market-making.md) · [Order-flow / order-book imbalance](order-book-imbalance.md) · [Optimal execution (VWAP / implementation shortfall)](optimal-execution.md)

> [!CAUTION]
> Educational content, not financial advice. Past performance in papers and backtests does not guarantee future results. Paper-trade first.

---

<div align="center">

**[🗺️ Learning map](../../learning-map/README.md)** · **[🏠 Home](../../README.md)** · **[📈 Strategies](../../strategies/README.md)** · **[🤖 Grok Bot for trading](../../grokbot/README.md)**

[![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Made by <a href="https://x.com/51bodila">@51bodila</a> · educational only, not financial advice</sub>

</div>
