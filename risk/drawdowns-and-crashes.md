<sub>[Risk](README.md)</sub>

# 📉 Drawdowns & crashes

## The asymmetry of losses

| Loss | Gain needed to recover |
|---|---|
| −10% | +11% |
| −20% | +25% |
| −30% | +43% |
| −50% | +100% |
| −75% | +300% |
| −90% | +900% |

> Gain needed = 1 / (1 − loss) − 1. 📘 [▶ Ask Grok: Loss recovery](https://grok.com/?q=Teach%20me%20the%20Loss%20recovery%20formula%20in%20plain%20English%3A%20what%20it%20measures%2C%20the%20exact%20equation%2C%20a%20worked%20numeric%20example%2C%20one%20common%20mistake%2C%20and%20a%20short%20Python%20snippet.%20Keep%20it%20under%20300%20words.%20This%20is%20education%2C%20not%20financial%20advice.)

This is why avoiding big losses matters more than catching big gains.

## Crashes every systematic trader should know

| Year | Event | Lesson |
|---|---|---|
| 1987 | Black Monday, S&P −20% in a day | Fat tails are real; “portfolio insurance” amplified selling |
| 1998 | LTCM collapse | Leverage + crowded convergence trades + correlation spikes |
| 2007 | Quant quake (August) | Crowded stat-arb books de-leveraged at the same time |
| 2008 | Global financial crisis | Carry trades and short-volatility blew up; correlations → 1 |
| 2009 | Momentum crash | Beaten-down stocks rebounded violently and hurt the short leg |
| 2010 | Flash crash | Liquidity can vanish in minutes |
| 2018 | Volmageddon (February) | Short-VIX products lost most of their value in a day |
| 2020 | COVID crash | Fastest bear market on record; liquidity crunch even in bonds |
| 2022 | Stocks and bonds fall together; crypto collapses (Terra, FTX) | 60/40 and risk parity hurt; counterparty risk in crypto |

## How the pros protect themselves

Elite funds protect themselves in five levels: survival sizing, risk-balanced portfolios, trend following and volatility targeting, tail hedges with options, and combining them all. [▶ Ask Grok: how funds survive a crash](https://grok.com/?q=Explain%20in%20plain%20English%20how%20elite%20funds%20survive%20a%20market%20crash%2C%20in%20five%20levels%3A%20survival%20sizing%2C%20risk-balanced%20portfolios%2C%20trend%20following%20and%20volatility%20targeting%2C%20tail%20hedges%20with%20options%2C%20and%20combining%20them.%20Use%20real%20crashes%20since%201987%20as%20examples%2C%20and%20keep%20each%20level%20to%20a%20short%20paragraph%20with%20one%20number.%20This%20is%20education%2C%20not%20financial%20advice.).

In this repo:
- **Balance:** [risk parity](../strategies/multi-asset/risk-parity.md)
- **Adapt:** [time-series momentum](../strategies/multi-asset/time-series-momentum.md), [trend filter](../strategies/multi-asset/trend-filter-asset-allocation.md), [volatility targeting](../strategies/multi-asset/volatility-targeting.md)
- **Size:** [position sizing](position-sizing.md), [Kelly](kelly.md)

## Your crash drill

[▶ Ask Grok](https://grok.com/?q=Stress-test%20my%20portfolio.%20I%27ll%20paste%20my%20positions%20%28ticker%2C%20weight%2C%20long%2Fshort%29.%20For%20each%20of%20these%20historical%20scenarios%20estimate%20the%20P%26L%20using%20reasonable%20proxy%20moves%3A%20Oct%201987%2C%20Aug%202007%20quant%20quake%2C%20Sep-Oct%202008%2C%20Feb%202018%20Volmageddon%2C%20Mar%202020%20COVID%2C%202022%20rates%20shock.%20Show%20a%20table%2C%20the%20worst%20scenario%2C%20and%203%20concrete%20changes%20that%20would%20reduce%20the%20worst%20loss.%20Wait%20for%20me%20to%20paste.)

🧰 Grok Bot: ask it to run a risk report (exposure, concentration, VaR, drawdown and stress tests) on your positions or a backtest, on its cloud computer.

---

<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Grok Bot for trading](../grokbot/README.md)**

[![Follow @51bodila](https://img.shields.io/badge/Follow-@51bodila-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=51bodila) [![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Made by <a href="https://x.com/51bodila">@51bodila</a> · educational only, not financial advice</sub>

</div>
