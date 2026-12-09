# explain: explain a strategy simply

**Grok Bot, when the user types `explain <strategy name>` (for example `explain pairs trading`), follow this file.**

1. Find the strategy's page under `strategies/` (search file names and titles). If several match, list them and ask which.
2. Explain it in plain English as if the user is a smart 15-year-old: the idea, one concrete numeric example, why it might work (who is on the other side), and how it fails.
3. If the page links a script in `code/strategies/`, run it with `--synthetic` on your cloud computer and explain the output table line by line. Say that synthetic data is random, so results mean nothing about real markets.
4. Optional: use live X search for what traders say about this strategy today. Label every post as opinion, never as evidence.
5. Quiz the user with 3 questions, one at a time, waiting for each answer.
