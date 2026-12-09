<sub>[Strategies](../README.md) › [📊 Equities](README.md)</sub>

# Accrual anomaly

> **Earnings backed by cash beat earnings made of accounting accruals.**

[![Ask Grok](https://img.shields.io/badge/Ask_Grok-→-000000?style=for-the-badge&logo=x&logoColor=white)](https://grok.com/?q=Read%20https%3A%2F%2Fgithub.com%2F51bodila%2Fawesome-grokbot-trading%2Fblob%2Fmain%2Fstrategies%2Fequities%2Faccrual-anomaly.md%20and%20teach%20me%20the%20%22Accrual%20anomaly%22%20trading%20strategy%20like%20I%27m%20a%20smart%2015-year-old.%20Use%20one%20concrete%20numeric%20example%2C%20explain%20why%20it%20might%20work%20and%20how%20it%20fails%2C%20then%20quiz%20me%20with%203%20questions%20one%20at%20a%20time%20and%20wait%20for%20my%20answers.)

| Level | Holding period | Markets | Runnable code |
|---|---|---|---|
| 🟡 Intermediate | Annual | Stocks | Ask Grok Bot to build it ↓ |

## 💡 The idea in plain English

Profit is made of cash flow plus accruals (non-cash accounting adjustments). Companies whose earnings lean heavily on accruals tend to see those earnings fall back later, and their stocks underperform. Firms with cash-backed earnings do better.

## 🤔 Why might it work?

- Investors fixate on the headline earnings number and don't separate the cash part from the accrual part.

## 📐 The rules

1. Accruals ≈ (net income − operating cash flow) / average total assets.
2. Long the lowest-accrual 10–20%, short the highest-accrual 10–20%, rebalance yearly after filings.

## 🗂️ Data you need

- Income statement and cash-flow statement, point-in-time

## ⚠️ How it fails (read this twice)

- The effect has weakened since it was published and is widely known.
- Watch out for sector concentration (growth companies naturally have higher accruals).

## 🚀 Run it with Grok Bot

Send this message to Grok Bot. It runs the test on its own cloud computer:

```text
Open https://github.com/51bodila/awesome-grokbot-trading and backtest the "Accrual anomaly" strategy described in strategies/equities/accrual-anomaly.md on your cloud computer, using code/qtlib.py. Run it with --synthetic first (a real edge should NOT shine on random data), then on real data if that looks sane. Report CAGR, Sharpe, max drawdown and turnover. Then scan X for what people are saying about this strategy right now and list it as opinion, not as a signal. Paper trading only.
```

## 🤖 Learn it with Grok: one click each

| What you want | Click |
|---|---|
| Explain it simply + quiz me | [▶ Ask Grok](https://grok.com/?q=Read%20https%3A%2F%2Fgithub.com%2F51bodila%2Fawesome-grokbot-trading%2Fblob%2Fmain%2Fstrategies%2Fequities%2Faccrual-anomaly.md%20and%20teach%20me%20the%20%22Accrual%20anomaly%22%20trading%20strategy%20like%20I%27m%20a%20smart%2015-year-old.%20Use%20one%20concrete%20numeric%20example%2C%20explain%20why%20it%20might%20work%20and%20how%20it%20fails%2C%20then%20quiz%20me%20with%203%20questions%20one%20at%20a%20time%20and%20wait%20for%20my%20answers.) |
| Write the full Python backtest | [▶ Ask Grok](https://grok.com/?q=Using%20https%3A%2F%2Fgithub.com%2F51bodila%2Fawesome-grokbot-trading%2Fblob%2Fmain%2Fstrategies%2Fequities%2Faccrual-anomaly.md%20as%20the%20spec%2C%20write%20a%20complete%2C%20runnable%20Python%20backtest%20of%20%22Accrual%20anomaly%22%20with%20pandas%20and%20yfinance.%20Rules%3A%20signals%20use%20only%20past%20data%2C%20trades%20execute%20next%20bar%2C%20include%2010%20bps%20costs%2C%20report%20CAGR%2C%20Sharpe%2C%20max%20drawdown%20and%20turnover%20for%20the%20full%20sample%20and%20an%20untouched%20last-30%25%20hold-out.%20Explain%20each%20block%20of%20code.) |
| Tear it apart like a skeptical PM | [▶ Ask Grok](https://grok.com/?q=Act%20as%20a%20skeptical%20quant%20reviewer.%20For%20the%20%22Accrual%20anomaly%22%20strategy%20described%20at%20https%3A%2F%2Fgithub.com%2F51bodila%2Fawesome-grokbot-trading%2Fblob%2Fmain%2Fstrategies%2Fequities%2Faccrual-anomaly.md%3A%20list%20the%207%20most%20likely%20reasons%20a%20backtest%20of%20it%20would%20look%20better%20than%20reality%20%28look-ahead%2C%20survivorship%2C%20costs%2C%20capacity%2C%20data-mining%2C%20regime%20change%2C%20crowding%29%20and%20give%20me%20a%20concrete%20test%20for%20each.) |
| Research variations worth testing | [▶ Ask Grok](https://grok.com/?q=Give%20me%205%20sensible%20research%20variations%20of%20the%20%22Accrual%20anomaly%22%20strategy%20%28https%3A%2F%2Fgithub.com%2F51bodila%2Fawesome-grokbot-trading%2Fblob%2Fmain%2Fstrategies%2Fequities%2Faccrual-anomaly.md%29%20that%20I%20could%20test%2C%20ranked%20by%20how%20likely%20they%20are%20to%20be%20robust%20rather%20than%20overfit%2C%20and%20say%20what%20result%20would%20make%20me%20reject%20each%20one.) |

## 📘 Learn the maths behind it (ask Grok)

- Regression: [▶ Ask Grok](https://grok.com/?q=Teach%20me%20Regression%20for%20a%20quant%20trading%20beginner%3A%20the%20formula%20in%20plain%20words%2C%20one%20small%20numeric%20example%2C%20why%20it%20matters%20for%20the%20%22Accrual%20anomaly%22%20strategy%2C%20and%20one%20common%20mistake.%20Then%20ask%20me%20one%20check%20question%20and%20wait%20for%20my%20answer.)
- Econometrics: [▶ Ask Grok](https://grok.com/?q=Teach%20me%20Econometrics%20for%20a%20quant%20trading%20beginner%3A%20the%20formula%20in%20plain%20words%2C%20one%20small%20numeric%20example%2C%20why%20it%20matters%20for%20the%20%22Accrual%20anomaly%22%20strategy%2C%20and%20one%20common%20mistake.%20Then%20ask%20me%20one%20check%20question%20and%20wait%20for%20my%20answer.)

## 📄 Original research

Sloan, R. G. (1996). *Do Stock Prices Fully Reflect Information in Accruals and Cash Flows about Future Earnings?* The Accounting Review, 71(3).

<sub>Search the title on Google Scholar or SSRN for a free version. Ask Grok Bot to summarise it with the [paper-to-rules workflow](../../grokbot/workflows.md#2-paper--rules).</sub>

## 🔗 Related strategies

[Cross-sectional momentum](cross-sectional-momentum.md) · [Short-term reversal](short-term-reversal.md) · [Value (book-to-market)](value-book-to-market.md) · [Size (small-cap premium)](size-small-caps.md) · [Low-volatility anomaly](low-volatility.md) · [Betting against beta](betting-against-beta.md) · [Quality / gross profitability](quality-profitability.md) · [Piotroski F-score](piotroski-f-score.md) · [Asset-growth effect](asset-growth.md) · [52-week-high momentum](52-week-high.md) · [Post-earnings announcement drift (PEAD)](post-earnings-drift.md) · [Earnings-announcement premium](earnings-announcement-premium.md) · [Residual momentum](residual-momentum.md) · [Industry / sector momentum](industry-momentum.md) · [Turn-of-the-month effect](turn-of-the-month.md) · [Overnight vs intraday returns](overnight-vs-intraday.md) · [Pairs trading](pairs-trading.md) · [Statistical arbitrage with PCA](pca-statistical-arbitrage.md) · [Short-interest signal](short-interest.md)

> [!CAUTION]
> Educational content, not financial advice. Past performance in papers and backtests does not guarantee future results. Paper-trade first.

---

<div align="center">

**[🗺️ Learning map](../../learning-map/README.md)** · **[🏠 Home](../../README.md)** · **[📈 Strategies](../../strategies/README.md)** · **[🤖 Grok Bot for trading](../../grokbot/README.md)**

[![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Made by <a href="https://x.com/51bodila">@51bodila</a> · educational only, not financial advice</sub>

</div>
