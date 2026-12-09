# 🧯 Backtesting without lying to yourself

A backtest is a simulation of what *would* have happened. It is the most useful and the most dangerous tool in quant trading: useful because it's fast and cheap, dangerous because it's very easy to build one that looks amazing and means nothing.

| Page | What you'll learn |
|---|---|
| [⚠️ The 12 pitfalls](pitfalls.md) | Every common way backtests lie, and the fix for each |
| [📏 Metrics that matter](metrics.md) | Sharpe, drawdown, turnover, t-stat, and which to ignore |
| [✅ Pre-flight checklist](checklist.md) | 25 checks before you trust a result |

## The three golden rules

1. **Only use information you'd have had at the time.** Signals on day *t* trade on day *t+1*. Fundamentals are used from their publication date. Index members as they were *then*.
2. **Pay realistic costs.** Commissions, spreads, slippage, borrow fees, funding. If the edge disappears at 2× your cost estimate, you don't have an edge.
3. **Test once on data you never touched.** Keep a hold-out; look at it only when the strategy is final.

All 13 scripts in [`code/`](../code/README.md) follow these rules by default: next-bar execution, a cost on every trade, and stats printed for the full sample **and** an untouched last-30% hold-out.

## Grok as your skeptic

[▶ Ask Grok](https://grok.com/?q=Act%20as%20the%20head%20of%20risk%20at%20a%20quant%20fund%20reviewing%20a%20junior%27s%20backtest.%20I%20will%20paste%20code%20and%20results.%20Check%20for%3A%20look-ahead%20bias%2C%20survivorship%20bias%2C%20unrealistic%20fills%2C%20missing%20or%20too-low%20costs%2C%20data-snooping%20%28how%20many%20variants%20were%20tried%3F%29%2C%20too-short%20samples%2C%20regime%20dependence%20and%20capacity.%20Give%20a%20verdict%20%28pass%20%2F%20fix%20%2F%20reject%29%20and%20the%203%20most%20important%20tests%20to%20run%20next.%20Wait%20for%20me%20to%20paste.)

Want it run for you? Send this to Grok Bot, which has its own cloud computer:

```text
Open https://github.com/51bodila/awesome-grokbot-trading and read backtesting/pitfalls.md and backtesting/checklist.md.
Then backtest my idea on your cloud computer with code/qtlib.py: next-bar fills, costs on every trade, an untouched last-30% hold-out.
Finish with a pass / fix / reject verdict and the 3 most important tests to run next. Scan X for current chatter about the idea and label it opinion, not a signal.
```

See the [Grok Bot workflows](../grokbot/workflows.md) for how this fits into a full routine. The tutor commands `backtest <idea>` and `critique <file>` do the same job.

## Learn the statistics behind it

- [Statistics for traders](../foundations/statistics.md): t-stats, confidence intervals, multiple testing
- Ask Grok to teach it: [▶ Ask Grok: Confidence intervals](https://grok.com/?q=Teach%20me%20Confidence%20intervals%20for%20trading%3A%20the%20intuition%20first%2C%20then%20the%20maths%20step%20by%20step%20with%20a%20worked%20numeric%20example%2C%20and%20a%20short%20Python%20snippet.%20Keep%20it%20under%20400%20words.%20This%20is%20education%2C%20not%20financial%20advice.) · [▶ Ask Grok: Bias–variance](https://grok.com/?q=Teach%20me%20Bias%E2%80%93variance%20for%20trading%3A%20the%20intuition%20first%2C%20then%20the%20maths%20step%20by%20step%20with%20a%20worked%20numeric%20example%2C%20and%20a%20short%20Python%20snippet.%20Keep%20it%20under%20400%20words.%20This%20is%20education%2C%20not%20financial%20advice.) · [▶ Ask Grok: Sharpe ratio](https://grok.com/?q=Teach%20me%20the%20Sharpe%20ratio%20formula%20in%20plain%20English%3A%20what%20it%20measures%2C%20the%20exact%20equation%2C%20a%20worked%20numeric%20example%2C%20one%20common%20mistake%2C%20and%20a%20short%20Python%20snippet.%20Keep%20it%20under%20300%20words.%20This%20is%20education%2C%20not%20financial%20advice.) · [▶ Ask Grok: Max drawdown](https://grok.com/?q=Teach%20me%20the%20Max%20drawdown%20formula%20in%20plain%20English%3A%20what%20it%20measures%2C%20the%20exact%20equation%2C%20a%20worked%20numeric%20example%2C%20one%20common%20mistake%2C%20and%20a%20short%20Python%20snippet.%20Keep%20it%20under%20300%20words.%20This%20is%20education%2C%20not%20financial%20advice.)

---

<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Grok Bot for trading](../grokbot/README.md)**

[![Follow @51bodila](https://img.shields.io/badge/Follow-@51bodila-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=51bodila) [![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Made by <a href="https://x.com/51bodila">@51bodila</a> · educational only, not financial advice</sub>

</div>
