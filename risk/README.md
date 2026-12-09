# 🛡️ Risk & position sizing

> “The first rule is to survive.” Returns compound only if you're still in the game.

| Page | What you'll learn |
|---|---|
| [📐 Position sizing](position-sizing.md) | Fixed-fractional, volatility-based, ATR, portfolio-level limits |
| [🎯 Kelly criterion](kelly.md) | The growth-optimal bet size, and why you should use half or less |
| [📉 Drawdowns & crashes](drawdowns-and-crashes.md) | Loss maths, crash history, how pro funds protect themselves |

## The five rules that prevent blow-ups

1. **Decide the maximum loss before the trade**: per trade, per day, in total.
2. **Size by risk, not by conviction.** Volatile assets get smaller positions.
3. **Never use leverage you don't understand.** Most blow-ups are leverage + a fat tail.
4. **Expect correlations to rise in a crash.** Your diversified book may become one big bet.
5. **Have a kill switch.** Written rules for when the strategy is switched off.

📘 Learn the maths: [▶ Ask Grok: Kelly lesson](https://grok.com/?q=Teach%20me%20Kelly%20lesson%20for%20trading%3A%20the%20intuition%20first%2C%20then%20the%20maths%20step%20by%20step%20with%20a%20worked%20numeric%20example%2C%20and%20a%20short%20Python%20snippet.%20Keep%20it%20under%20400%20words.%20This%20is%20education%2C%20not%20financial%20advice.) · [▶ Ask Grok: Position sizing](https://grok.com/?q=Teach%20me%20the%20Position%20sizing%20formula%20in%20plain%20English%3A%20what%20it%20measures%2C%20the%20exact%20equation%2C%20a%20worked%20numeric%20example%2C%20one%20common%20mistake%2C%20and%20a%20short%20Python%20snippet.%20Keep%20it%20under%20300%20words.%20This%20is%20education%2C%20not%20financial%20advice.) · [▶ Ask Grok: Risk of ruin](https://grok.com/?q=Teach%20me%20the%20Risk%20of%20ruin%20formula%20in%20plain%20English%3A%20what%20it%20measures%2C%20the%20exact%20equation%2C%20a%20worked%20numeric%20example%2C%20one%20common%20mistake%2C%20and%20a%20short%20Python%20snippet.%20Keep%20it%20under%20300%20words.%20This%20is%20education%2C%20not%20financial%20advice.) · [▶ Ask Grok: VaR](https://grok.com/?q=Teach%20me%20the%20VaR%20formula%20in%20plain%20English%3A%20what%20it%20measures%2C%20the%20exact%20equation%2C%20a%20worked%20numeric%20example%2C%20one%20common%20mistake%2C%20and%20a%20short%20Python%20snippet.%20Keep%20it%20under%20300%20words.%20This%20is%20education%2C%20not%20financial%20advice.) · [▶ Ask Grok: Expected shortfall](https://grok.com/?q=Teach%20me%20the%20Expected%20shortfall%20formula%20in%20plain%20English%3A%20what%20it%20measures%2C%20the%20exact%20equation%2C%20a%20worked%20numeric%20example%2C%20one%20common%20mistake%2C%20and%20a%20short%20Python%20snippet.%20Keep%20it%20under%20300%20words.%20This%20is%20education%2C%20not%20financial%20advice.)

🧰 Grok Bot can size positions, run a risk report and check a trade before you place it. See the [guardrails](../grokbot/guardrails.md).

## 🤖 These limits, enforced in code

The 7-agent paper-trading desk in [`desk/`](../desk/README.md) applies limits like these automatically. Its Risk Officer has a veto: a 2% daily loss halt (reduce-only orders after that), a drawdown throttle that shrinks position size and flattens the book at 15% drawdown, a 1x gross exposure cap, and a kill switch that sets every target to zero. Details in [`desk/GROKBOT.md`](../desk/GROKBOT.md). It is paper only, and Grok Bot never changes these limits.

[▶ Ask Grok](https://grok.com/?q=Write%20me%20a%20one-page%20personal%20risk%20policy%20for%20systematic%20trading%20with%20a%20%2425%2C000%20account%3A%20max%20risk%20per%20trade%2C%20per%20day%2C%20per%20week%2C%20max%20portfolio%20leverage%2C%20max%20position%20size%2C%20max%20correlated%20exposure%2C%20kill-switch%20rules%20and%20a%20review%20schedule.%20Explain%20the%20reason%20for%20each%20number%20and%20keep%20it%20conservative.)

---

<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Grok Bot for trading](../grokbot/README.md)**

[![Follow @51bodila](https://img.shields.io/badge/Follow-@51bodila-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=51bodila) [![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Made by <a href="https://x.com/51bodila">@51bodila</a> · educational only, not financial advice</sub>

</div>
