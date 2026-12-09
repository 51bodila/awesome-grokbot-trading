# GROKBOT.md: trading research project template

<!--
Copy this file into the root of your own strategy-research project and edit the brackets.
Template from awesome-grokbot-trading: https://github.com/51bodila/awesome-grokbot-trading
Send your repo link to Grok Bot and it will read this file first.
-->

## Project
- Goal: [e.g. research a monthly trend-following strategy on 10 liquid ETFs]
- Markets: [US ETFs / NSE stocks / BTC & ETH perps]
- Stage: [research | paper]
- Owner's experience: [beginner / intermediate / advanced]

## Research rules (non-negotiable)
1. Signals use only information available at the time. Trades execute on the **next bar**.
2. Every trade pays costs: [10] bps equities, [20] bps crypto, plus borrow/funding where relevant.
3. Fundamentals/events are used from their **publication** date.
4. Universes are point-in-time, or survivorship bias is stated explicitly.
5. Keep an untouched hold-out: data after [YYYY-MM-DD] is not used for any decision until the final test.
6. Report net and gross results, full sample and hold-out, t-stat, max drawdown, turnover.
7. Record every variant tried in `research/log.md`.
8. Prefer simple, round parameters; show a parameter-sensitivity table before claiming an edge.

## Safety rules
- Paper only. Never place live orders and never accept live keys. Going live is a human decision outside this repo.
- Never write secrets into files or commands. Read keys from a `.env` file or environment variables only, and never print them.
- Never edit risk limits. Max single order notional: [$500]. Max daily loss before stop: [2%].
- If I say "kill", stop all trading jobs and confirm.
- Every number you report must come from a command you ran or a file you read.
- X posts are news or opinion, never a signal. Label them.

## Conventions
- Data cache: `data/` (parquet). Code: `src/`. Research notes: `research/`. Results: `results/`.
- Python [3.11+], pandas, numpy; tests with pytest. Run tests before claiming something works.
- You work on your own cloud computer: clone the repo there, install with `pip install -r requirements.txt`, run scripts, show real output.

## How to help me
- Plan first, then wait for my OK on anything bigger than a small change.
- Run code and show real output; never invent numbers.
- When a result looks too good, assume a bug and look for it.
- Argue the other side before I commit to a strategy.
