<sub>[Tools](README.md)</sub>

# 🏦 Brokers & APIs for systematic traders

Choose a broker for its **API**, **paper trading**, **costs** and **the markets you need**. Grok Bot can install and run these broker libraries and APIs on its own cloud computer. Start on **paper trading**, connect it only after setting up [guardrails](../grokbot/guardrails.md), and **never give it live keys**.

| Venue | Markets | Paper trading | Official site |
|---|---|---|---|
| **Alpaca** | US stocks, ETFs, options, crypto | ✅ free | [Alpaca](https://alpaca.markets/) |
| **Interactive Brokers** | Global stocks, futures, options, FX, bonds | ✅ | [Interactive Brokers](https://www.interactivebrokers.com/) |
| **tastytrade** | US options, futures, stocks | Sandbox | [tastytrade](https://tastytrade.com/) |
| **Charles Schwab** | US stocks, options | Varies | [Charles Schwab](https://www.schwab.com/) |
| **Public / Webull / Robinhood** | US multi-asset | Varies | [Public](https://public.com/) · [Webull](https://www.webull.com/) · [Robinhood](https://robinhood.com/) |
| **Zerodha (Kite)** | India NSE/BSE, F&O | Via third parties | [Zerodha](https://zerodha.com/) |
| **Trading 212** | EU/UK stocks & ETFs | Demo | [Trading 212](https://www.trading212.com/) |
| **MetaTrader 5** | FX, CFDs | Demo | [MetaTrader 5](https://www.metatrader5.com/) |
| **Binance / OKX / Kraken / Bitget / Coinbase** | Crypto spot & derivatives | Testnets | [Binance](https://www.binance.com/) · [OKX](https://www.okx.com/) · [Kraken](https://www.kraken.com/) · [Bitget](https://www.bitget.com/) · [Coinbase](https://www.coinbase.com/) |
| **CCXT** (100+ exchanges) | Crypto | Exchange testnets | [CCXT](https://github.com/ccxt/ccxt) |
| **Hyperliquid** | On-chain perps | Testnet | [Hyperliquid](https://hyperliquid.xyz/) |
| **Polymarket / Kalshi** | Prediction markets | - | [Polymarket](https://polymarket.com/) · [Kalshi](https://kalshi.com/) |
| **QuantConnect** | Research + live via many brokers | ✅ | [QuantConnect](https://www.quantconnect.com/) |
| **TradingView** | Charts, Pine Script, alerts | Paper | [TradingView](https://www.tradingview.com/) |

> Features, fees and availability change and differ by country. Check each venue's own site before opening an account.

## What to check before choosing

- [ ] Is the API documented, stable and rate-limit friendly?
- [ ] Is there a **paper/sandbox** environment with the same API as live?
- [ ] Can API keys be restricted (no withdrawals, IP allow-list, sub-accounts)?
- [ ] Real costs: commissions, spreads, FX conversion, borrow, funding, data fees
- [ ] Is it regulated where you live, and how are client assets protected?

[▶ Ask Grok](https://grok.com/?q=I%20live%20in%20%5Bcountry%5D%20and%20want%20to%20trade%20%5Bmarkets%5D%20systematically%20with%20a%20%5Bsize%5D%20account.%20Compare%20suitable%20brokers%20on%20API%20quality%2C%20paper%20trading%2C%20costs%2C%20regulation%20and%20Grok%20Bot%20integration%2C%20and%20recommend%20a%20setup%20that%20starts%20on%20paper.%20Remind%20me%20to%20verify%20current%20fees%20and%20availability%20on%20their%20official%20sites.)

Ask Grok Bot to write and run a small read-only script against any of these on its cloud computer (prices and account status only). No orders until you have paper-traded it for weeks.

---

<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Grok Bot for trading](../grokbot/README.md)**

[![Follow @51bodila](https://img.shields.io/badge/Follow-@51bodila-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=51bodila) [![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Made by <a href="https://x.com/51bodila">@51bodila</a> · educational only, not financial advice</sub>

</div>
