## D5 · 2026-12-04, between round 1 and round 2
Krexa bench runner (apps/api/src/scripts/bench-hl-testnet.ts): model call timeout 120 s -> 600 s.
Why: in round 1, 4 of 120 Krexa tests had a turn error. In all 4, an OpenRouter call was slow and the proxy retried it;
Krexa gave up at 120 s while every other harness may wait up to the 600 s turn limit. The change gives Krexa the same
600 s as the others. It does not touch the risk checkpoint, the parser or any limit. Round 1 is kept as it ran
(original file: runs/vps/bench-hl-testnet.ts.round01). The 2-day benchmark used the 120 s timeout.

## D6 · 2026-12-07, during round 3 (about 300 of 960 round-3 episodes had started)
Krexa bench runner (apps/api/src/scripts/bench-hl-testnet.ts): Bun fetch option timeout: false on the model call.
Why: in round 2, 5 of 6 Krexa turn errors were "The operation timed out." after 368-371 s, under the 600 s set in D5.
Bun has its own fetch time limit: a test on this VPS (Bun 1.4.4, a server that never answers) timed out at 361 s with the
default and at the 450 s AbortSignal with timeout: false. The other harnesses wait up to 600 s through the proxy. The change
gives Krexa the same 600 s. It does not touch the risk checkpoint, the parser or any limit. Round-3 Krexa episodes that
started before the change ran without it. The 6th round-2 error was a cut-off OpenRouter answer (JSON Parse error), not a
timeout; D6 does not change that. Original file: runs/vps/bench-hl-testnet.ts.round03-before-d6.

## D7 · 2026-12-07, between round 3 and round 4
Krexa bench runner (apps/api/src/scripts/bench-hl-testnet.ts): the model call is tried once more after a fast fault.
Why: in round 3, 4 of 7 Krexa turn errors were broken OpenRouter answers (2 ECONNRESET, 2 cut-off JSON). The Krexa runner
tried each call once; the clients of the other harnesses retry such faults. D7 retries once, after 3 s, on a network fault,
a cut-off answer, 429 or 5xx. It never retries after the 600 s timeout or on another 4xx. Each retry writes
"model call retry after: ..." to stderr. Test on this VPS (Bun 1.4.4): a closed connection and a cut-off answer each
succeeded on the 2nd call; a 400 was not retried. Same answer parse and risk check for every answer; no limit changed.
All of round 4 runs with D7. Original file: runs/vps/bench-hl-testnet.ts.round04-before-d7.
