<sub>[Grok Bot for trading](README.md)</sub>

# 🚀 Getting started with Grok Bot for trading

## Grok vs Grok Bot

| | **Grok** (grok.com, browser) | **Grok Bot** (agent with its own cloud computer) |
|---|---|---|
| Best for | Learning, explaining, planning, quick analysis | Cloning repos, running code, scheduled work, 24/7 |
| Reads your files | Text you paste | Any GitHub link you send, plus its own files |
| Runs code | Not on a computer of its own | On its cloud computer (Linux terminal, Python) |
| Live X search | Yes | Yes |
| Extra helpers | No | Bots with role cards, a group chat, routines |
| In this repo | **Ask Grok** buttons | The five tutor commands: `learn` `explain` `backtest` `quiz` `critique` |

## Step 1: Learn with Grok (2 minutes)

Click any **Ask Grok** button in this repo. It opens Grok with the prompt filled in. Read it, edit it to your situation, send.

[![Ask Grok](https://img.shields.io/badge/Ask_Grok-→-000000?style=for-the-badge&logo=x&logoColor=white)](https://grok.com/?q=You%20are%20my%20quant%20trading%20tutor.%20Before%20teaching%20anything%2C%20ask%20me%203%20questions%20one%20at%20a%20time%20about%20my%20background.%20Then%20explain%20what%20systematic%20trading%20is%20using%20an%20example%20from%20the%20market%20I%20care%20most%20about%2C%20and%20end%20with%20a%205-question%20quiz.)

## Step 2: Send Grok Bot this repo

Grok Bot can read any GitHub link. Send it this message:

```text
Open https://github.com/51bodila/awesome-grokbot-trading, read GROKBOT.md, then clone the repo to your cloud computer. Run: pip install -r code/requirements.txt. Then run one strategy with --synthetic to prove it works, for example: python code/strategies/time_series_momentum.py --synthetic. Show me the results table and explain it.
```

What happens: Grok Bot clones the repo, installs the packages, runs a backtest on **synthetic (random) data** and shows you the table. Random data should not give a great result. If it does, that is a bug worth finding, and it is your first lesson.

## Step 3: Start learning

Type `learn` to Grok Bot. It reads [GROKBOT.md](../GROKBOT.md) and [commands/learn.md](commands/learn.md), asks your level one question at a time, then walks the [learning map](../learning-map/README.md) with you.

## Step 4: Start your own research project

1. Create a new folder (or GitHub repo) for your strategy research.
2. Copy the **[GROKBOT.md template](templates/GROKBOT.md)** into it. It sets research rules Grok Bot will follow (no look-ahead, costs, hold-out, paper-only).
3. Copy `code/qtlib.py` in, or let Grok Bot build your own engine.
4. Read [guardrails](guardrails.md) **before** any broker connection.
5. Pick data sources from [tools](../tools/README.md) and Bots from [bots, routines & skills](bots-routines-skills.md).

## Step 5: Use the workflows

Follow the [research workflows](workflows.md): idea → spec → backtest → walk-forward → skeptic review → paper.

## Tips that make a big difference

- **Ask for the plan first.** “Before coding, write the plan and wait for my OK.”
- **Make it test itself.** “Run the script and show me the output”, not “write a script”.
- **Ask it to disagree.** “What's the strongest argument this strategy doesn't work?”
- **Keep a spec file.** Grok Bot does better when the rules live in a file it can re-read.
- **Use X search for context, not for signals.** “Find what traders on X say about this strategy and label it as opinion.”
- **Never paste secrets.** Use a `.env` file on the cloud computer, and never ask Grok Bot to print it.

---

<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Grok Bot for trading](../grokbot/README.md)**

[![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Educational only, not financial advice</sub>

</div>
