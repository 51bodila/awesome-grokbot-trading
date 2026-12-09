# Grok Bot Trading Desk

A 24/7 **paper-trading desk** run by 7 agents (Chief of Staff, Market Scout, Strategy Researcher, Validator, Portfolio Manager, Risk Officer, Execution Trader). Grok Bot runs it on its own cloud computer. Paper money only. Not financial advice.

## Run it with Grok Bot

Send Grok Bot this message. It reads `GROKBOT.md` and sets everything up:

```text
Open https://github.com/51bodila/awesome-grokbot-trading and follow desk/GROKBOT.md step by step. Paper trading only. Never change the risk limits, never print keys.
```

## Run it yourself

```bash
git clone https://github.com/51bodila/awesome-grokbot-trading.git
cd awesome-grokbot-trading/desk
bash scripts/setup.sh        # installs, runs the offline demo, checks the machine
bash scripts/start.sh        # starts the desk in the background
```

Offline demo only (synthetic market, no keys, no network): `gbt demo`. Tests: `pip install -e ".[dev]" && pytest`.

## Hard rules

Paper only. Never change risk limits. Never print API keys. Kill switch: `gbt kill "reason"`. Every number comes from a command, never from memory. See [`GROKBOT.md`](GROKBOT.md) and [`SECURITY.md`](SECURITY.md).

## Credit and licence

The desk is imported from [roan-maverick/grok-bot-trader](https://github.com/roan-maverick/grok-bot-trader) (MIT), copyright roan-maverick. It uses the strategy engine [ai-trading-strategy-agents](https://github.com/roan-maverick/ai-trading-strategy-agents). Changes here: clone paths and docs for this repository.
