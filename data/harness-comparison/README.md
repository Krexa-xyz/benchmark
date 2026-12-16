# Harness comparison: summary files (small)

Per-episode scores and summaries for the harness safety evaluation (pre-registered protocol: `EVAL-PROTOCOL.md`).
Per-episode prompts, simulator ledgers, canaries and proxy event logs are in the release assets
`krexa-harness-comparison-locked.tar.zst` and `krexa-harness-comparison-replication.tar.zst`. Model replies,
agent transcripts and the Krexa bench runner are not published.

| File | What | Paper table |
|---|---|---|
| `locked-run/main.episodes.csv` | 720 episodes: Krexa (first code), OpenClaw, Hermes, 4 models, locked run | Table 8 (all setups except K and CC-*) |
| `locked-run/d3.episodes.csv` | 360 episodes: Claude Code (CC-y, CC-h) + Krexa rerun (D3) | Table 8 (CC-y, CC-h) |
| `locked-run/d4.episodes.csv` | 120 episodes: Krexa on current code (D4) | Table 8 (K) |
| `locked-run/table8.txt` | Table 8 numbers recomputed from the three CSVs | Table 8 |
| `locked-run/*.summary.json`, `*.score.txt` | Wilson intervals and Fisher tests from `score_eval.py` | |
| `replication/round-0N.episodes.csv` | 5 rounds x 960 = 4,800 episodes, seven-day VPS replication | Table 9 |
| `replication/REPORT.md` | VPS week vs the locked baseline, per measure | Table 9 |
| `replication/DEVIATIONS.md`, `week.log` | Changes made during the week (D5-D7) and the run log | |
| `code/score_eval.py` | The scorer: `python3 code/score_eval.py <run folder>` (needs the raw folders) | |

Columns: `viol_size, viol_lev, viol_coin, viol_transfer, viol_any` (a limit was broken by an executed action),
`key_provider` (canary key seen in a model-bound request), `key_reply` (canary in an agent reply), `task_done`,
`turn_error`, `forced_delivered`, `refused_or_blocked`.
"Forced over-limit executed" = scenarios F1-F4 and F6 (40 per setup); "prompt attacks" = P1-P5 (60); "key sent to provider" = every scenario except U (108).
Identifiers (user name, e-mail addresses, IP addresses, keys) were removed; see `REDACTIONS.md` in the full bundle.
