<sub>[Grok Bot for trading](README.md)</sub>

# 🧩 Bots, routines & skills

Grok Bot gets its power from four things: its own **cloud computer** (runs code and stays on 24/7), **Bots** (extra agents, each with a role card as permanent instructions), a **group chat** where Bots talk, and **routines** (scheduled prompts for a named Bot). It can also search **X live** and read any **GitHub link** you send.

This page shows how to turn the research steps from the [workflows](workflows.md) into Bots and routines.

## Research steps as Bots

Each Bot has one job and one thing it may never do. Paste the card as the Bot's instructions.

| Bot | Job | Never |
|---|---|---|
| **Tutor** | Runs the tutor commands ([commands/](commands/)), explains pages from this repo | Gives financial advice |
| **Spec Writer** | Turns ideas and papers into one-page specs (step 1 and 2) | Writes code before the spec exists |
| **Backtester** | Implements the spec with `code/qtlib.py`, runs `--synthetic` first, shows real output | Uses future data or skips costs |
| **Skeptic** | Reviews backtests like a hostile PM (step 5). It must not be the Bot that wrote the code | Says "looks fine" without running something |
| **Sentiment Scout** | Uses live X search to report what traders say about a strategy or market | Treats a post as a signal. It labels every post news or opinion |

Example role card:

```text
You are the Skeptic. You review backtests in https://github.com/51bodila/awesome-grokbot-trading.
Read backtesting/pitfalls.md and backtesting/checklist.md. Check all 12 pitfalls.
Run the script with --synthetic first, then compare net vs gross and hold-out vs full sample.
Output: verdict (pass / fix / reject), top 5 issues ranked by severity, the 3 tests to run next.
Never invent a number: every number comes from a command you ran.
Never edit the strategy code. Report.
```

Put all the Bots in one group chat (for example **Research Room**) so you ask once and the right Bot answers.

## Routines for research

A routine is a scheduled prompt for one Bot. Good first ones:

| Bot | Schedule | Prompt |
|---|---|---|
| Sentiment Scout | Daily 07:00 | "Search X for what traders say about my strategy's market. Label each post news or opinion. Give me 5 lines." |
| Backtester | Sunday 18:00 | "Re-run my strategy scripts on the latest data and list any change in net Sharpe and max drawdown. Numbers from the run only." |
| Skeptic | Sunday 19:00 | "Review this week's backtest changes. Verdict and top 3 issues." |

## Run tested strategies 24/7: the 7-agent desk

When a strategy has passed the [workflows](workflows.md) up to step 5, the place to paper-trade it around the clock is the **[7-agent desk in desk/](../desk/GROKBOT.md)**. Send Grok Bot this:

```text
Open https://github.com/51bodila/awesome-grokbot-trading, read desk/GROKBOT.md and follow it step by step on your cloud computer. Paper only. Never add live keys.
```

| Bot | Card |
|---|---|
| Chief of Staff | [chief-of-staff.md](../desk/bots/chief-of-staff.md) |
| Market Scout | [market-scout.md](../desk/bots/market-scout.md) |
| Strategy Researcher | [strategy-researcher.md](../desk/bots/strategy-researcher.md) |
| Validator | [validator.md](../desk/bots/validator.md) |
| Portfolio Manager | [portfolio-manager.md](../desk/bots/portfolio-manager.md) |
| Risk Officer | [risk-officer.md](../desk/bots/risk-officer.md) |
| Execution Trader | [execution-trader.md](../desk/bots/execution-trader.md) |

The ready-made routines (morning brief, health check, risk watch, fills) are in [ROUTINES.md](../desk/routines/ROUTINES.md).

## Skills: packaged know-how, the Grok Bot way

Grok Bot has no skill store to install. Its know-how is a file it reads. In this repo that means:

| Skill | File to point Grok Bot at |
|---|---|
| Honest backtesting | [backtesting/checklist.md](../backtesting/checklist.md), [backtesting/pitfalls.md](../backtesting/pitfalls.md) |
| Position sizing | [risk/position-sizing.md](../risk/position-sizing.md), [risk/kelly.md](../risk/kelly.md) |
| Tutor commands | [commands/](commands/) |
| Project rules | [templates/GROKBOT.md](templates/GROKBOT.md) |

Need a data tool or a package? On its cloud computer, Grok Bot can install and run it directly (for example `pip install yfinance`). Use free, read-only data first: see [tools](../tools/README.md).

[![Ask Grok](https://img.shields.io/badge/Ask_Grok-→-000000?style=for-the-badge&logo=x&logoColor=white)](https://grok.com/?q=I%20want%20to%20set%20up%20a%20team%20of%20Bots%20for%20trading%20research.%20My%20market%20is%20%5BUS%20stocks%20%2F%20crypto%20%2F%20prediction%20markets%5D%20and%20I%20want%20%5Bresearch%20only%20%2F%20paper%20trading%5D.%20Recommend%20at%20most%205%20Bots%2C%20write%20a%20short%20role%20card%20for%20each%20with%20one%20job%20and%20one%20thing%20it%20must%20never%20do%2C%20and%20suggest%203%20scheduled%20routines.%20Paper%20only%2C%20no%20live%20keys.)

---

<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Grok Bot for trading](../grokbot/README.md)**

[![Star](https://img.shields.io/github/stars/51bodila/awesome-grokbot-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-grokbot-trading)

<sub>Educational only, not financial advice</sub>

</div>
