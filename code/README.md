# 🧪 Runnable code

13 small, readable Python backtests sharing one honest engine, [`qtlib.py`](qtlib.py). Every script:

- ✅ trades on the **next bar** after a signal (no look-ahead)
- ✅ charges **costs** on every trade (default 10 bps; crypto 20 bps)
- ✅ prints **net and gross** stats for the **full sample and an untouched last-30% hold-out**
- ✅ runs **offline** with `--synthetic` (random data, so a good strategy should *not* look brilliant)
- ✅ saves an equity curve with `--plot`

## Setup (2 minutes)

```bash
git clone https://github.com/51bodila/awesome-grokbot-trading
cd awesome-grokbot-trading
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r code/requirements.txt
python code/strategies/time_series_momentum.py --synthetic
```

Then try real data (downloads from Yahoo Finance): `python code/strategies/time_series_momentum.py`

## Run it with Grok Bot

Send Grok Bot this one message. It clones the repo to its own cloud computer, installs the requirements and runs every script offline:

```text
Clone https://github.com/51bodila/awesome-grokbot-trading to your cloud computer, run `pip install -r code/requirements.txt`, then run every script in code/strategies with --synthetic. Put the full-sample net Sharpe and max drawdown of each script into one table, and explain why results on random data should be close to zero. Then pick the script that looks best on random data and check whether that is a bug or chance.
```

## The scripts

| Script | Strategy | Guide |
|---|---|---|
| [momentum_cross_sectional.py](strategies/momentum_cross_sectional.py) | 12-1 momentum across sector ETFs, long-short | [guide](../strategies/equities/cross-sectional-momentum.md) |
| [short_term_reversal.py](strategies/short_term_reversal.py) | Weekly losers vs winners: watch costs kill it | [guide](../strategies/equities/short-term-reversal.md) |
| [low_volatility.py](strategies/low_volatility.py) | Hold the calmest 30% of stocks | [guide](../strategies/equities/low-volatility.md) |
| [betting_against_beta.py](strategies/betting_against_beta.py) | Beta-neutral long low-beta / short high-beta | [guide](../strategies/equities/betting-against-beta.md) |
| [pairs_trading.py](strategies/pairs_trading.py) | Rolling hedge ratio + z-score entries/exits | [guide](../strategies/equities/pairs-trading.md) |
| [turn_of_month.py](strategies/turn_of_month.py) | Hold the index only around month-end | [guide](../strategies/equities/turn-of-the-month.md) |
| [overnight_vs_intraday.py](strategies/overnight_vs_intraday.py) | Where do returns come from: night or day? | [guide](../strategies/equities/overnight-vs-intraday.md) |
| [time_series_momentum.py](strategies/time_series_momentum.py) | Trend following across 10 asset classes, vol-sized | [guide](../strategies/multi-asset/time-series-momentum.md) |
| [gtaa_trend_filter.py](strategies/gtaa_trend_filter.py) | 5 asset classes with a 10-month moving-average filter | [guide](../strategies/multi-asset/trend-filter-asset-allocation.md) |
| [dual_momentum.py](strategies/dual_momentum.py) | US vs international stocks, else bonds | [guide](../strategies/multi-asset/dual-momentum.md) |
| [risk_parity.py](strategies/risk_parity.py) | Inverse-volatility weights vs 60/40 | [guide](../strategies/multi-asset/risk-parity.md) |
| [volatility_targeting.py](strategies/volatility_targeting.py) | Constant-risk exposure to one asset | [guide](../strategies/multi-asset/volatility-targeting.md) |
| [crypto_trend.py](strategies/crypto_trend.py) | BTC/ETH above their 50-day average, vol-sized | [guide](../strategies/crypto/crypto-trend-following.md) |

Every script accepts `--tickers`, `--start`, `--end`, `--cost-bps`, `--synthetic`, `--plot`, plus its own parameters (`--help` lists them).

## Write your own

```python
import sys, pathlib; sys.path.insert(0, str(pathlib.Path(__file__).resolve().parents[1]))
from qtlib import base_args, load_prices, backtest, report, rebalance_monthly

a = base_args("my idea", ["SPY", "TLT", "GLD"]).parse_args()
px = load_prices(a.tickers, a.start, a.end, a.synthetic)
signal = (px > px.rolling(200).mean()).astype(float)        # your rule, using past data only
weights = rebalance_monthly(signal / len(a.tickers))
report(backtest(px, weights, a.cost_bps), "my idea")
```

Or let Grok Bot do it: send it `backtest <your idea in one sentence>` with the repo link (see [`grokbot/commands`](../grokbot/commands/backtest.md)).

## Limits (on purpose)

This is a **teaching engine**: daily bars, close-to-close fills, a simple cost model, no slippage modelling by size, free Yahoo data with survivorship bias. For serious research move to the frameworks in [tools](../tools/README.md) and read [backtesting pitfalls](../backtesting/pitfalls.md).

---

<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Grok Bot for trading](../grokbot/README.md)**

[![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Made by <a href="https://x.com/51bodila">@51bodila</a> · educational only, not financial advice</sub>


</div>
