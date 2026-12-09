<sub>[Tools](README.md)</sub>

# 📡 Data sources

Good research starts with data you understand. Free data is fine for learning; know its limits before trusting a result.

> Grok Bot can install and run all of these on its cloud computer (yfinance, CCXT, FRED and the rest are a `pip install` away), so you can ask it to download, clean and check a dataset for you. Use read-only or public data first, keep API keys in a `.env` file it never prints, and never hand it live trading keys.

## Stocks & ETFs

| Source | Cost | Notes |
|---|---|---|
| Yahoo Finance via [yfinance](https://github.com/ranaroussi/yfinance) | Free | Daily adjusted prices, decent history; unofficial, occasional gaps; **current** tickers only (survivorship bias) |
| [Alpha Vantage](https://www.alphavantage.co/) | Free key / paid | Prices, fundamentals, options with Greeks, indicators |
| [Massive (formerly Polygon)](https://polygon.io/) | Free tier / paid | Stocks, options, FX, crypto, news |
| [Financial Datasets](https://www.financialdatasets.ai/) | Paid | Prices, statements and filings shaped for AI agents |
| [SEC EDGAR](https://www.sec.gov/edgar/search/) | Free | Official US filings; use [edgartools](https://github.com/dgunning/edgartools) |
| Broker APIs (Alpaca, IBKR, Zerodha…) | With account | Often the best free real-time data, see [brokers & APIs](brokers-and-apis.md) |
| [Zerodha Kite](https://kite.trade/) | Free / account | NSE/BSE data through the Kite API |

## Factors & academic data

| Source | Notes |
|---|---|
| [Ken French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html) | Free factor returns (market, size, value, momentum, profitability, investment) back to 1926. Essential for checking “is my alpha just a factor?” |
| [AQR datasets](https://www.aqr.com/Insights/Datasets) | Free factor and strategy return series (value, momentum, quality, BAB, time-series momentum) |
| [Open Source Asset Pricing](https://www.openassetpricing.com/) | Free replications of 200+ published stock-return predictors |

## Macro

| Source | Notes |
|---|---|
| [FRED](https://fred.stlouisfed.org/) | 800k+ US and global macro series; it has a free API key. Beware revisions: use ALFRED vintages for point-in-time |
| [World Bank](https://data.worldbank.org/), [IMF](https://data.imf.org/), [OECD](https://data.oecd.org/) | Cross-country macro |

## Futures, FX & options

| Source | Notes |
|---|---|
| Broker APIs (IBKR) | Futures and options data with an account |
| [CBOE](https://www.cboe.com/) | VIX and index-option data, some free |
| [QuantConnect](https://www.quantconnect.com/) | Large multi-asset dataset inside its platform |

## Crypto & on-chain

| Source | Notes |
|---|---|
| Exchange APIs via [CCXT](https://github.com/ccxt/ccxt) | Free OHLCV, order books, funding rates from 100+ exchanges |
| [CoinGecko](https://www.coingecko.com/en/api) | Free market data tier |
| [DexPaprika](https://dexpaprika.com/) | DEX pools and trades across 30+ chains, no key |
| [DefiLlama](https://defillama.com/) | TVL, yields, fees, stablecoins |
| [Bitquery](https://bitquery.io/) | On-chain trading analytics |
| 0xArchive | Historical Hyperliquid & Lighter order books, trades, funding |

See [on-chain data](../onchain/onchain-data.md) for what's worth measuring.

## Who's trading what (public filings)

13F holdings, insider trades, congressional trades, short interest and whale wallets: the primary sources are free: [SEC EDGAR](https://www.sec.gov/edgar/search/) for 13F filings and Form 4 insider trades. Grok Bot can pull them on its cloud computer, and can search X for what people say about a filing (label it opinion, never a signal).

## Data hygiene checklist

- [ ] Adjusted for splits/dividends (or you adjust yourself)
- [ ] Dead/delisted assets included, or survivorship bias acknowledged
- [ ] Timestamps and time zones aligned
- [ ] Point-in-time: fundamentals/macro as known **then**, not as revised later
- [ ] Spot-checked: plot it, look for spikes and flat lines

[▶ Ask Grok](https://grok.com/?q=I%20want%20to%20build%20a%20clean%20daily%20dataset%20for%20backtesting%20US%20equity%20strategies%20on%20a%20zero%20budget.%20Walk%20me%20through%20the%20best%20free%20sources%2C%20how%20to%20handle%20survivorship%20bias%2C%20splits%2C%20dividends%20and%20delistings%2C%20how%20to%20store%20it%20%28parquet%20%2B%20DuckDB%29%2C%20and%20give%20me%20Python%20to%20download%2C%20validate%20and%20cache%20it.)

---

<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Grok Bot for trading](../grokbot/README.md)**

[![Follow @51bodila](https://img.shields.io/badge/Follow-@51bodila-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=51bodila) [![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Made by <a href="https://x.com/51bodila">@51bodila</a> · educational only, not financial advice</sub>

</div>
