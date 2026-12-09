<sub>[Foundations](README.md)</sub>

# 🤖 Machine learning for traders (without fooling yourself)

ML is powerful and dangerous in finance: markets are noisy, data is limited, and the future doesn't look like the past. The skill isn't fancy models, it's **validation**.

---

## The core problem: signal-to-noise

In image recognition the signal is strong. In returns, the predictable part is tiny (an R² of 1% can be valuable). Flexible models will happily memorise noise.

## Bias–variance trade-off

- **High bias:** too simple, misses real structure (underfit).
- **High variance:** too flexible, fits noise (overfit).
- Finance usually punishes variance more, so prefer simple, regularised models.

[▶ Ask Grok](https://grok.com/?q=Teach%20me%20Bias%E2%80%93variance%20trade-off%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%2C%20a%20short%20Python%20snippet%2C%20and%20a%203-question%20quiz%20at%20the%20end.) to learn this topic step by step.

## Regularisation

Ridge (L2) shrinks coefficients toward zero; Lasso (L1) sets many exactly to zero (feature selection). Both trade a little bias for a lot less variance.

[▶ Ask Grok](https://grok.com/?q=Teach%20me%20Regularisation%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%2C%20a%20short%20Python%20snippet%2C%20and%20a%203-question%20quiz%20at%20the%20end.) to learn this topic step by step.

## PCA

Finds the few directions that explain most of the variation in many correlated series (e.g. the “market”, “sector” and “rates” factors behind hundreds of stocks). Used in [statistical arbitrage](../strategies/equities/pca-statistical-arbitrage.md), yield-curve modelling and risk models.

[▶ Ask Grok](https://grok.com/?q=Teach%20me%20PCA%20for%20quant%20trading.%20Give%20the%20intuition%2C%20the%20formula%2C%20one%20worked%20example%20with%20real%20numbers%2C%20a%20short%20Python%20snippet%2C%20and%20a%203-question%20quiz%20at%20the%20end.) to learn this topic step by step.

## Validation done right

| ❌ Wrong | ✅ Right |
|---|---|
| Random K-fold cross-validation on time series | **Walk-forward** or **purged, embargoed** CV |
| Features computed with future data (full-sample z-scores) | Expanding/rolling windows only |
| Tuning on the test set, then reporting it | Separate train / validation / untouched test |
| Labels overlapping across train and test | Purge overlapping samples + embargo |
| Reporting accuracy | Report **after-cost** P&L, Sharpe, turnover |

Tool: on its cloud computer, Grok Bot can run walk-forward tests with scikit-learn and pandas directly. Send it the walk-forward prompt below and ask for out-of-sample results only.

[▶ Ask Grok](https://grok.com/?q=Teach%20me%20walk-forward%20validation%20and%20purged%20k-fold%20cross-validation%20for%20a%20machine-learning%20trading%20model.%20Explain%20why%20random%20K-fold%20leaks%20information%20on%20time%20series%2C%20then%20write%20Python%20%28scikit-learn%20%2B%20pandas%29%20that%20does%20a%20walk-forward%20evaluation%20of%20a%20ridge%20regression%20predicting%20next-week%20returns%20from%205%20lagged%20features%2C%20reporting%20out-of-sample%20Sharpe%20after%2010%20bps%20costs.)

## A sane ML research loop

1. Start with a **baseline** that has no ML (e.g. a simple momentum rule).
2. Add features one family at a time; each must have an economic story.
3. Use a regularised linear model first. Try trees/boosting only if linear clearly works.
4. Walk-forward, after costs, vs the baseline. If ML doesn't beat the baseline out of sample, keep the baseline.

## Further reading

- López de Prado, *Advances in Financial Machine Learning* (Wiley, 2018)
- Jansen, *Machine Learning for Algorithmic Trading* (Packt, 2nd ed. 2020)
- More in [books](../learn/books.md)

---

**Next:** [🎢 Options maths →](options-math.md)


<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Grok Bot for trading](../grokbot/README.md)**

[![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Educational only, not financial advice</sub>

</div>
