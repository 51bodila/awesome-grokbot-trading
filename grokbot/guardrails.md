<sub>[Grok Bot for trading](README.md)</sub>

# 🛡️ Guardrails: keep Grok Bot on paper until you say otherwise

An AI agent with its own computer is powerful and can make expensive mistakes fast. Set the guardrails **before** you give Grok Bot anything that touches a market.

## The principles

1. **Paper only.** Grok Bot never changes a broker setting to live and never receives live keys. Going live is a human decision made outside this repo.
2. **Never live keys.** No exchange or broker key that can place real orders goes on the cloud computer or into chat. If a data source needs a read-only key, use a read-only key in a `.env` file and never ask Grok Bot to print it.
3. **Hard limits live in files and code, not in prompts.** The desk's risk limits are in `desk.yaml` (the `risk:` and `portfolio:` sections). Grok Bot may read them and may never edit them. Only you can.
4. **Kill switch.** Say `kill` and Grok Bot runs `gbt kill "human request"` at once. It runs `gbt resume` only when you explicitly say so.
5. **Numbers must come from commands.** Every number Grok Bot reports comes from a command it ran or a file it read (`gbt status`, `gbt brief`, a backtest table). If it did not read it, it must not say it.
6. **Do not edit code to make a strategy pass.** If a test fails or the code looks broken, Grok Bot reports it. It never loosens a check to get a green result.
7. **X posts are opinion.** Live X search is for news and context. Every post is labelled news or opinion, never used as a trading signal.
8. **Log everything.** The desk writes every paper fill to `.desk/journal.csv` (append-only) and every regime change, rejection and limit hit to `.desk/logs/events.jsonl`.
9. **No secrets in code or chat.** Environment variables only.

## Hard rules to give every Bot

Copy these into every Bot's role card ([bots, routines & skills](bots-routines-skills.md)). They are the same rules the [7-agent desk](../desk/GROKBOT.md) uses:

```text
1. Paper only. Never change execution.broker to anything live. Never add live keys.
2. Never change risk limits in desk.yaml.
3. Never print, log or send API keys.
4. Never edit the code in src/ to make a strategy pass. Report what is broken.
5. If the human says "kill", run: gbt kill "human request". Resume only when the human says so.
6. Every number you send must come from a command or a file you read.
```

## Quick self-check before you trust a result

[![Ask Grok](https://img.shields.io/badge/Ask_Grok-→-000000?style=for-the-badge&logo=x&logoColor=white)](https://grok.com/?q=I%27m%20about%20to%20let%20an%20AI%20agent%20with%20its%20own%20computer%20run%20scheduled%20paper-trading%20jobs.%20Give%20me%20a%20security%20checklist%3A%20API%20key%20scopes%2C%20read-only%20keys%2C%20why%20it%20should%20never%20hold%20live%20keys%2C%20a%20kill%20switch%2C%20limits%20stored%20outside%20the%20agent%27s%20control%2C%20logging%2C%20and%20what%20to%20test%20before%20anyone%20considers%20live%20trading.%20Then%20list%20the%205%20most%20likely%20ways%20an%20AI%20agent%20could%20lose%20me%20money%20and%20the%20guardrail%20for%20each.)

> [!WARNING]
> No guardrail is perfect. Never connect an account holding money you can't afford to lose to an autonomous agent. Paper results do not promise live results.

---

<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Grok Bot for trading](../grokbot/README.md)**

[![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Educational only, not financial advice</sub>

</div>
