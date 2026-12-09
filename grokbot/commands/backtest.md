# backtest: from idea to an honest backtest

**Grok Bot, when the user types `backtest <idea in one sentence>`, follow this file.**

1. Read `backtesting/checklist.md` and `code/qtlib.py`.
2. Turn the idea into a one-page spec by asking the user, one at a time, only the questions you cannot answer sensibly yourself: universe, signal formula, entry and exit, sizing, rebalance frequency, costs, benchmark, and what result would make them reject it. Write the spec to `research/<short-name>-spec.md`.
3. Implement it as `code/strategies/<short_name>.py` in the style of the existing scripts (`base_args`, `load_prices`, `backtest`, `report`, `--synthetic`).
4. Run it with `--synthetic` first. It should NOT look great on random data; if it does, find the bug. Then run it with real data if the cloud computer has internet access.
5. Show the results table and interpret it: net vs gross, hold-out vs full sample, t-stat, drawdown, turnover.
6. Go through the checklist and list anything that fails. Suggest the next 3 robustness tests.

Never use future data. Execute on the next bar. Always include costs. Paper only. Every number comes from a command you ran.
