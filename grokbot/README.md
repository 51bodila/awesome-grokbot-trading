# 🤖 Grok Bot for trading

How to use **Grok Bot** (an agent with its own cloud computer) and **Grok** (quick questions in the browser) as your **tutor**, **research assistant**, **quant developer** and **skeptical risk manager**, safely.

| Page | What's inside |
|---|---|
| [🚀 Getting started](getting-started.md) | Grok vs Grok Bot, send Grok Bot this repo, first backtest |
| [💬 100 copy-paste prompts](prompts.md) | Learning, research, coding, backtesting, risk, journaling, one click each |
| [🔁 Research workflows](workflows.md) | Idea → spec → backtest → walk-forward → skeptic → paper → live (by a human) |
| [🧩 Bots, routines & skills](bots-routines-skills.md) | Turn research steps into Grok Bot Bots and routines, link to the 7-agent desk |
| [🛡️ Guardrails](guardrails.md) | Keep Grok Bot on paper until *you* say otherwise |
| [📄 GROKBOT.md template](templates/GROKBOT.md) | Drop-in project instructions for your own trading research repo |
| [⌨️ Tutor commands](commands/learn.md) | `learn`, `explain`, `backtest`, `quiz`, `critique` |

## What Grok Bot is great at (and what it isn't)

| ✅ Great at | ⚠️ Be careful | ❌ Don't |
|---|---|---|
| Explaining concepts at your level, quizzing you | Numbers it states from memory: make it run code or read data | Let it place live orders |
| Turning papers and ideas into precise rules | Market “predictions”: it has no crystal ball | Treat its backtest as truth without review |
| Writing, running and debugging backtest code on its cloud computer | Posts on X: they are opinion, not evidence | Paste API secrets into chat |
| Playing hostile reviewer on your results | Over-confident strategy claims, so ask it to argue the other side | Skip paper trading because the code “looks right” |
| Reading what traders say on X right now (live X search) | | |
| Running routines on a schedule, 24/7 | | |

## This repo is Grok Bot-ready

- **Every page** has **Ask Grok** buttons that open grok.com with a ready prompt.
- **Send the repo link to Grok Bot** and it reads [GROKBOT.md](../GROKBOT.md), clones the repo to its cloud computer and acts as your tutor. You get five tutor commands, defined in [`commands/`](commands/):

| Command | What it does |
|---|---|
| `learn` | Personal tutor: assesses your level and walks the learning map with you |
| `explain <strategy>` | Explains any strategy page simply, with a numeric example and a quiz |
| `backtest <idea>` | Turns an idea into a spec and an honest backtest using `code/qtlib.py` |
| `quiz <topic>` | Interview-style quiz on any topic, one question at a time |
| `critique <file>` | Hostile quant review of a backtest or strategy |

Send this to Grok Bot to start:

```text
Open https://github.com/51bodila/awesome-grokbot-trading and read GROKBOT.md and grokbot/README.md. Then run the learn command with me: ask my level in maths, coding and markets, one question at a time.
```

## Go further

- **[The 7-agent paper-trading desk](../desk/GROKBOT.md)**: run your tested strategies 24/7 on Grok Bot's cloud computer, paper only
- **[Tools: data and brokers](../tools/README.md)**: free data sources and paper accounts

---

<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Grok Bot for trading](../grokbot/README.md)**

[![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Educational only, not financial advice</sub>

</div>
