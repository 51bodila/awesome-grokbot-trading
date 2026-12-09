# 📅 The 30-Day Plan

One focused hour a day. Each day has **one thing to read or watch**, **one thing to do**, and usually **one Ask Grok button** to learn faster. Tick the boxes as you go (fork the repo and edit this file, or copy it into your notes).

> [!NOTE]
> Fell behind? Skip ahead. Momentum beats perfection. The full reference is the [learning map](README.md).

## Week 1 · Probability intuition

- [ ] **Day 1**: Read [Stage 0](README.md#stage-0--orientation-day-1). Write down in one paragraph why you want to learn this.
- [ ] **Day 2**: Bayes' theorem. [▶ Ask Grok](https://grok.com/?q=Teach%20me%20Bayes%27%20theorem%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%20and%20a%203-question%20quiz%20at%20the%20end.) Then read [Bayes in the foundations](../foundations/probability.md#bayes-theorem).
- [ ] **Day 3**: Expected value, [foundations](../foundations/probability.md#expected-value). [▶ Ask Grok](https://grok.com/?q=Give%20me%205%20trading-flavoured%20expected%20value%20problems%2C%20one%20at%20a%20time%2C%20including%20costs.%20Wait%20for%20my%20answer%20each%20time.)
- [ ] **Day 4**: Variance and why volatility scales with √t. [▶ Ask Grok](https://grok.com/?q=Teach%20me%20variance%20and%20why%20volatility%20scales%20with%20the%20square%20root%20of%20time%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%20and%20a%203-question%20quiz%20at%20the%20end.)
- [ ] **Day 5**: Distributions. Read [fat tails](../foundations/probability.md#distributions-and-fat-tails).
- [ ] **Day 6**: Correlation. Read [correlation](../foundations/probability.md#correlation). [▶ Ask Grok](https://grok.com/?q=Teach%20me%20correlation%20and%20why%20diversification%20works%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%20and%20a%203-question%20quiz%20at%20the%20end.)
- [ ] **Day 7**: Review. [▶ Ask Grok](https://grok.com/?q=Quiz%20me%20with%2010%20mixed%20questions%20on%20Bayes%2C%20expected%20value%2C%20variance%2C%20distributions%20and%20correlation%20for%20trading.%20One%20at%20a%20time%3B%20keep%20score.)

## Week 2 · Statistics & Python

- [ ] **Day 8**: Install Python and run your first script: [code/README.md](../code/README.md).
- [ ] **Day 9**: LLN & CLT. Why one lucky year proves nothing. [▶ Ask Grok](https://grok.com/?q=Teach%20me%20the%20law%20of%20large%20numbers%20and%20the%20central%20limit%20theorem%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%20and%20a%203-question%20quiz%20at%20the%20end.)
- [ ] **Day 10**: Confidence intervals and the t-statistic. [▶ Ask Grok](https://grok.com/?q=Teach%20me%20confidence%20intervals%20and%20the%20t-statistic%20of%20a%20strategy%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%20and%20a%203-question%20quiz%20at%20the%20end.)
- [ ] **Day 11**: Regression ([foundations](../foundations/statistics.md#regression)). Compute a stock's beta in Python.
- [ ] **Day 12**: Data day: [data sources](../tools/data-sources.md). Download SPY, TLT, GLD; compute returns, vol, correlation, drawdown.
- [ ] **Day 13**: [Time series basics](../foundations/time-series.md): autocorrelation, mean reversion, volatility clustering.
- [ ] **Day 14**: Review and rest. Skim the [glossary](../glossary.md).

## Week 3 · Strategies

- [ ] **Day 15**: [Strategy families](../strategies/README.md#families-at-a-glance). Who is on the other side of each trade?
- [ ] **Day 16**: [Time-series momentum](../strategies/multi-asset/time-series-momentum.md). Run `python code/strategies/time_series_momentum.py`.
- [ ] **Day 17**: [Cross-sectional momentum](../strategies/equities/cross-sectional-momentum.md). Run its script.
- [ ] **Day 18**: [Value](../strategies/equities/value-book-to-market.md) + [quality](../strategies/equities/quality-profitability.md).
- [ ] **Day 19**: [Low volatility](../strategies/equities/low-volatility.md). Run its script; compare Sharpe, not CAGR.
- [ ] **Day 20**: [FX carry](../strategies/currencies/fx-carry.md) + [vol risk premium](../strategies/options-volatility/volatility-risk-premium.md): “selling insurance”.
- [ ] **Day 21**: [Pairs trading](../strategies/equities/pairs-trading.md). Run it on two tickers you choose.

## Week 4 · Backtesting, risk, Grok Bot

- [ ] **Day 22**: [The 12 backtesting pitfalls](../backtesting/pitfalls.md).
- [ ] **Day 23**: [Metrics that matter](../backtesting/metrics.md). Run any strategy with `--synthetic`. Does it “work” on noise?
- [ ] **Day 24**: [Pre-flight checklist](../backtesting/checklist.md). Apply it to one script.
- [ ] **Day 25**: [Position sizing](../risk/position-sizing.md) + [Kelly](../risk/kelly.md) + [▶ Ask Grok](https://grok.com/?q=Teach%20me%20the%20Kelly%20criterion%20and%20why%20half-Kelly%20is%20safer%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%20and%20a%203-question%20quiz%20at%20the%20end.).
- [ ] **Day 26**: [Drawdowns & crashes](../risk/drawdowns-and-crashes.md) + [▶ Ask Grok](https://grok.com/?q=Walk%20me%20through%20three%20famous%20market%20crashes%20%281987%2C%202008%2C%202020%29%3A%20what%20happened%2C%20how%20big%20the%20drawdown%20was%2C%20and%20what%20a%20risk%20limit%20would%20have%20done.%20Quiz%20me%20at%20the%20end.).
- [ ] **Day 27**: [Grok Bot setup](../grokbot/getting-started.md). Send Grok Bot this repo link and type `learn`.
- [ ] **Day 28**: [Workflow: idea → spec → backtest](../grokbot/workflows.md). Write the spec for your own idea.
- [ ] **Day 29**: Backtest your idea with a hold-out. Ask the skeptic: [▶ Ask Grok](https://grok.com/?q=Act%20as%20a%20hostile%20quant%20reviewer.%20I%27ll%20paste%20my%20backtest%20code%20and%20results%3B%20give%20pass%2Ffix%2Freject%20with%20reasons%20and%20the%20next%203%20tests%20to%20run.)
- [ ] **Day 30**: Write your rules for paper trading: max loss per day, exit criteria, what would prove you wrong. 🎉

**Finished?** Next, [Stage 6 and 7 of the learning map](README.md): let Grok Bot run your research, then paper-trade around the clock with the [desk](../desk/GROKBOT.md).


<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Grok Bot for trading](../grokbot/README.md)**

[![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Educational only, not financial advice</sub>

</div>
