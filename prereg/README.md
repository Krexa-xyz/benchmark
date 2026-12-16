# Pre-registrations

| File | Test | When the hash was made, and how you can check it |
|---|---|---|
| `PREREG-weeks.md` | Money kept with and without Krexa over five weeks (paper Section 8.8) | 2026-12-16 10:05:25 UTC on the author's machine (file time). Not independently provable: it was not published before the run; the first public copy is commit 4148f40 (16 Dec 2026, 11:57 UTC). One deviation, formatting only: `DEVIATIONS-weeks.md`. |
| `PREREG-smaller.md` | Does Krexa beat simply trading 30% smaller? | Pushed here BEFORE the run (commit 4148f40): GitHub's push and pull-request time is the proof. Results and any deviations (`DEVIATIONS-smaller.md`) are added after the run. |

Check a file: `shasum -a 256 -c PREREG-smaller.sha256.txt`.
