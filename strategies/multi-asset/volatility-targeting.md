<sub>[Strategies](../README.md) › [🌍 Multi-asset](README.md)</sub>

# Volatility-managed portfolios

> **Take less risk when markets are wild, more when they're calm.**

[![Ask Grok](https://img.shields.io/badge/Ask_Grok-→-000000?style=for-the-badge&logo=x&logoColor=white)](https://grok.com/?q=Read%20https%3A%2F%2Fgithub.com%2F51bodila%2Fawesome-grokbot-trading%2Fblob%2Fmain%2Fstrategies%2Fmulti-asset%2Fvolatility-targeting.md%20and%20teach%20me%20the%20%22Volatility-managed%20portfolios%22%20trading%20strategy%20like%20I%27m%20a%20smart%2015-year-old.%20Use%20one%20concrete%20numeric%20example%2C%20explain%20why%20it%20might%20work%20and%20how%20it%20fails%2C%20then%20quiz%20me%20with%203%20questions%20one%20at%20a%20time%20and%20wait%20for%20my%20answers.)

| Level | Holding period | Markets | Runnable code |
|---|---|---|---|
| 🟢 Beginner | Daily to monthly | Any | [`code/strategies/volatility_targeting.py`](../../code/strategies/volatility_targeting.py) |

## 💡 The idea in plain English

Volatility clusters: wild days follow wild days. Scale your exposure down when recent volatility is high and up when it's low, so your risk stays roughly constant. This has historically improved Sharpe ratios for equity and factor portfolios.

## 🤔 Why might it work?

- Volatility is predictable in the short run; expected returns don't rise as fast as volatility in stressed markets.

## 📐 The rules

1. Estimate recent volatility (e.g. 20-day EWMA).
2. Exposure = target vol / estimated vol, capped (e.g. max 1.5×).
3. Rebalance daily or monthly; check how costs change with the rebalance frequency.

## 🗂️ Data you need

- Daily prices

## ⚠️ How it fails (read this twice)

- Sudden crashes from calm markets (low vol, high exposure) hurt.
- Leverage caps and costs reduce the benefit in practice.

## 🧪 Run it yourself

```bash
git clone https://github.com/51bodila/awesome-grokbot-trading && cd awesome-grokbot-trading
pip install -r code/requirements.txt
python code/strategies/volatility_targeting.py            # real data from Yahoo Finance
python code/strategies/volatility_targeting.py --synthetic # offline, random data (a good strategy should NOT shine here)
python code/strategies/volatility_targeting.py --plot      # save an equity curve PNG
```

**Send to Grok Bot** (paste this message to it):

```text
Open https://github.com/51bodila/awesome-grokbot-trading and run python code/strategies/volatility_targeting.py --synthetic, then read strategies/multi-asset/volatility-targeting.md and explain the output table to me. Then suggest one honest robustness test, implement it, and run it.
```

<sub>Grok Bot runs it on its own cloud computer. Review what it did, then ask it for the next step.</sub>

## 🚀 Run it with Grok Bot

```text
Open https://github.com/51bodila/awesome-grokbot-trading. Backtest the "Volatility-managed portfolios" strategy (strategies/multi-asset/volatility-targeting.md) on your cloud computer using code/qtlib.py, with --synthetic data first. Then search X for current chatter about this strategy and label everything you find as opinion, not a signal.
```

## 🤖 Learn it with Grok: one click each

| What you want | Click |
|---|---|
| Explain it simply + quiz me | [▶ Ask Grok](https://grok.com/?q=Read%20https%3A%2F%2Fgithub.com%2F51bodila%2Fawesome-grokbot-trading%2Fblob%2Fmain%2Fstrategies%2Fmulti-asset%2Fvolatility-targeting.md%20and%20teach%20me%20the%20%22Volatility-managed%20portfolios%22%20trading%20strategy%20like%20I%27m%20a%20smart%2015-year-old.%20Use%20one%20concrete%20numeric%20example%2C%20explain%20why%20it%20might%20work%20and%20how%20it%20fails%2C%20then%20quiz%20me%20with%203%20questions%20one%20at%20a%20time%20and%20wait%20for%20my%20answers.) |
| Write the full Python backtest | [▶ Ask Grok](https://grok.com/?q=Using%20https%3A%2F%2Fgithub.com%2F51bodila%2Fawesome-grokbot-trading%2Fblob%2Fmain%2Fstrategies%2Fmulti-asset%2Fvolatility-targeting.md%20as%20the%20spec%2C%20write%20a%20complete%2C%20runnable%20Python%20backtest%20of%20%22Volatility-managed%20portfolios%22%20with%20pandas%20and%20yfinance.%20Rules%3A%20signals%20use%20only%20past%20data%2C%20trades%20execute%20next%20bar%2C%20include%2010%20bps%20costs%2C%20report%20CAGR%2C%20Sharpe%2C%20max%20drawdown%20and%20turnover%20for%20the%20full%20sample%20and%20an%20untouched%20last-30%25%20hold-out.%20Explain%20each%20block%20of%20code.) |
| Tear it apart like a skeptical PM | [▶ Ask Grok](https://grok.com/?q=Act%20as%20a%20skeptical%20quant%20reviewer.%20For%20the%20%22Volatility-managed%20portfolios%22%20strategy%20described%20at%20https%3A%2F%2Fgithub.com%2F51bodila%2Fawesome-grokbot-trading%2Fblob%2Fmain%2Fstrategies%2Fmulti-asset%2Fvolatility-targeting.md%3A%20list%20the%207%20most%20likely%20reasons%20a%20backtest%20of%20it%20would%20look%20better%20than%20reality%20%28look-ahead%2C%20survivorship%2C%20costs%2C%20capacity%2C%20data-mining%2C%20regime%20change%2C%20crowding%29%20and%20give%20me%20a%20concrete%20test%20for%20each.) |
| Research variations worth testing | [▶ Ask Grok](https://grok.com/?q=Give%20me%205%20sensible%20research%20variations%20of%20the%20%22Volatility-managed%20portfolios%22%20strategy%20%28https%3A%2F%2Fgithub.com%2F51bodila%2Fawesome-grokbot-trading%2Fblob%2Fmain%2Fstrategies%2Fmulti-asset%2Fvolatility-targeting.md%29%20that%20I%20could%20test%2C%20ranked%20by%20how%20likely%20they%20are%20to%20be%20robust%20rather%20than%20overfit%2C%20and%20say%20what%20result%20would%20make%20me%20reject%20each%20one.) |

## 📘 Learn the maths behind it

| Topic | Click |
|---|---|
| EWMA volatility | [▶ Ask Grok](https://grok.com/?q=Teach%20me%20%22EWMA%20volatility%22%20like%20I%27m%20a%20smart%2015-year-old%3A%20write%20the%20formula%20or%20idea%2C%20explain%20every%20symbol%20in%20plain%20words%2C%20work%20one%20concrete%20numeric%20example%2C%20and%20show%20how%20it%20is%20used%20in%20the%20%22Volatility-managed%20portfolios%22%20strategy.%20Then%20quiz%20me%20with%203%20questions%20one%20at%20a%20time%20and%20wait%20for%20my%20answers.) |
| GARCH | [▶ Ask Grok](https://grok.com/?q=Teach%20me%20%22GARCH%22%20like%20I%27m%20a%20smart%2015-year-old%3A%20write%20the%20formula%20or%20idea%2C%20explain%20every%20symbol%20in%20plain%20words%2C%20work%20one%20concrete%20numeric%20example%2C%20and%20show%20how%20it%20is%20used%20in%20the%20%22Volatility-managed%20portfolios%22%20strategy.%20Then%20quiz%20me%20with%203%20questions%20one%20at%20a%20time%20and%20wait%20for%20my%20answers.) |
| Volatility scaling | [▶ Ask Grok](https://grok.com/?q=Teach%20me%20%22Volatility%20scaling%22%20like%20I%27m%20a%20smart%2015-year-old%3A%20write%20the%20formula%20or%20idea%2C%20explain%20every%20symbol%20in%20plain%20words%2C%20work%20one%20concrete%20numeric%20example%2C%20and%20show%20how%20it%20is%20used%20in%20the%20%22Volatility-managed%20portfolios%22%20strategy.%20Then%20quiz%20me%20with%203%20questions%20one%20at%20a%20time%20and%20wait%20for%20my%20answers.) |

## 📄 Original research

Moreira, A. & Muir, T. (2017). *Volatility-Managed Portfolios.* Journal of Finance, 72(4).

<sub>Search the title on Google Scholar or SSRN for a free version. Ask Grok Bot to summarise it with the [paper-to-rules workflow](../../grokbot/workflows.md).</sub>

## 🔗 Related strategies

[Time-series momentum (trend following)](time-series-momentum.md) · [Trend-filter asset allocation (10-month SMA)](trend-filter-asset-allocation.md) · [Dual momentum](dual-momentum.md) · [Value + momentum everywhere](value-and-momentum-everywhere.md) · [Risk parity](risk-parity.md) · [Halloween effect (“Sell in May”)](halloween-sell-in-may.md)

> [!CAUTION]
> Educational content, not financial advice. Past performance in papers and backtests does not guarantee future results. Paper-trade first.

---

<div align="center">

**[🗺️ Learning map](../../learning-map/README.md)** · **[🏠 Home](../../README.md)** · **[📈 Strategies](../../strategies/README.md)** · **[🤖 Grok Bot for trading](../../grokbot/README.md)**

[![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Made by <a href="https://x.com/51bodila">@51bodila</a> · educational only, not financial advice</sub>

</div>
