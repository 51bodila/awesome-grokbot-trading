<sub>[Risk](README.md)</sub>

# 📐 Position sizing

Two traders with the same signals can end up with completely different results because of sizing alone.

## 1. Fixed-fractional (risk per trade)

Risk a fixed % of equity on each trade, measured as the loss if your stop is hit.

> **Position size = (equity × risk %) / (entry − stop)**

Example: $20,000 account, 1% risk = $200. Buy at $50 with a stop at $46 → $4 risk per share → **50 shares**.

Typical risk %: 0.25–1% per trade for systematic strategies.

## 2. Volatility sizing (risk parity per position)

Give each position the same expected volatility, not the same dollar amount.

> **Weight = target volatility / asset volatility**

Example: target 10% annual vol per position. Bonds at 6% vol → weight 1.67 (needs leverage) or capped at 1; Bitcoin at 60% vol → weight 0.17. This is how [time-series momentum](../strategies/multi-asset/time-series-momentum.md) and [risk parity](../strategies/multi-asset/risk-parity.md) size positions.

📘 [▶ Ask Grok: EWMA volatility](https://grok.com/?q=Teach%20me%20the%20EWMA%20volatility%20formula%20in%20plain%20English%3A%20what%20it%20measures%2C%20the%20exact%20equation%2C%20a%20worked%20numeric%20example%2C%20one%20common%20mistake%2C%20and%20a%20short%20Python%20snippet.%20Keep%20it%20under%20300%20words.%20This%20is%20education%2C%20not%20financial%20advice.) · [▶ Ask Grok: Volatility scaling](https://grok.com/?q=Teach%20me%20the%20Volatility%20scaling%20formula%20in%20plain%20English%3A%20what%20it%20measures%2C%20the%20exact%20equation%2C%20a%20worked%20numeric%20example%2C%20one%20common%20mistake%2C%20and%20a%20short%20Python%20snippet.%20Keep%20it%20under%20300%20words.%20This%20is%20education%2C%20not%20financial%20advice.)

## 3. ATR-based stops and sizes

Average True Range measures typical daily movement including gaps. Placing the stop at k × ATR (e.g. 2 ATR) and sizing with the fixed-fractional formula automatically shrinks positions in volatile markets.

## 4. Volatility targeting the whole portfolio

Scale the entire portfolio so its estimated volatility stays near a target (say 10–15%). See [volatility-managed portfolios](../strategies/multi-asset/volatility-targeting.md) and run `python code/strategies/volatility_targeting.py`.

## 5. Kelly (and why you shouldn't use full Kelly)

The mathematically growth-optimal size, but it's brutal on drawdowns and very sensitive to errors in your edge estimate. Read the [Kelly page](kelly.md).

## Portfolio-level limits

| Limit | Sensible starting point |
|---|---|
| Max risk per trade | 0.5–1% of equity |
| Max loss per day | 2–3% → stop trading for the day |
| Max single position | 10–20% of equity (unlevered) |
| Max gross leverage | 1–2× until you've been live a year |
| Max drawdown before review | 15–20% → stop, review, resize |

[▶ Ask Grok](https://grok.com/?q=Build%20me%20a%20position-size%20calculator%20in%20Python%20that%20takes%20equity%2C%20risk%20percent%2C%20entry%2C%20stop%2C%20and%20optionally%20ATR%20and%20target%20volatility%2C%20and%20prints%20the%20size%20under%20fixed-fractional%2C%20ATR-stop%2C%20volatility-target%20and%20half-Kelly%20methods%20side%20by%20side%2C%20with%20the%20dollar%20loss%20at%20the%20stop%20for%20each.%20Add%20input%20validation%20and%20clear%20comments.)

🧰 Grok Bot: ask it to size a trade with fixed-fractional, ATR and half-Kelly side by side on its cloud computer.

---

<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Grok Bot for trading](../grokbot/README.md)**

[![Follow @51bodila](https://img.shields.io/badge/Follow-@51bodila-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=51bodila) [![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Made by <a href="https://x.com/51bodila">@51bodila</a> · educational only, not financial advice</sub>

</div>
