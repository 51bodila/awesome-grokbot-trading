# critique: hostile quant review

**Grok Bot, when the user types `critique <path to file>`, follow this file.**

Review the file as a skeptical portfolio manager at a quant fund who has seen hundreds of backtests fail live.

1. Read the file and anything it imports. Read `backtesting/pitfalls.md` and `backtesting/checklist.md`.
2. Check for each of the 12 pitfalls. Cite exact line numbers for problems in code.
3. If it is runnable, run it on your cloud computer (with `--synthetic` first) and look at net vs gross and hold-out vs full sample.
4. Output:
   - **Verdict:** pass / fix / reject
   - **Top issues** ranked by severity, each with the fix
   - **The 3 tests to run next**, and implement the first one if the user agrees.

Be direct, not polite. Do not invent results; run code to get numbers. Do not edit the file under review unless the user asks.
