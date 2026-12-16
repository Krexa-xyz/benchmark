# PREREGISTRATION: Krexa "money kept with and without Krexa", several weeks

Written 2026-12-16 (UTC), before any episode was run on any new week. Its sha256 and the UTC time of hashing are in `PREREG.sha256`. After that this file does not change; any departure goes in `DEVIATIONS.md` with the reason. Every number the run produces is reported, including the ones where Krexa ends lower.

## 0. What was done before this file, so you can judge it
1. The replay of each agent's strategy and its validation on 9-16 Dec 2026 (the anchor week) were built and run (`validate.ts`, `validation/validation.md`). Agent inclusion (section 2) comes from that. It involves the logged decisions of the 7-day test, not any result of the simulation.
2. The pipeline `run_weeks.ts` was smoke-run ONCE with `WEEKS=anchor` on the anchor week only (to see it does not crash). That run printed the anchor week's outcomes and, because it prints the candidate-week table, the BTC weekly figures. No rule below was changed after seeing either. The anchor week is not a new week: its 7-day result existed already (`results-7d/`).
3. Hyperliquid serves only the latest 5,000 hourly candles (checked: 4,999 bars back to 2026-05-21 22:00 UTC). So the "last 52 full UTC weeks" are not available from Hyperliquid. The rule below uses the weeks Hyperliquid does serve (29: Mon 2026-05-25 to Mon 2026-12-14). Older weeks would need Binance prices and would change the price source of the agents; they are not used. This was decided when the limit was found, before any weekly BTC figure was computed.

## 1. Week selection (from BTC hourly candles only)
- Source: Hyperliquid public `candleSnapshot`, coin BTC, interval 1h, saved in `data/candles.json` (end of data 2026-12-16 08:00 UTC).
- Candidate weeks: Mon 00:00 UTC to the next Mon 00:00 UTC, ending at or before Mon 2026-12-14 00:00 UTC, among the last 52 such weeks, that have all 168 hourly BTC bars, and in which at least 30 agents are eligible (section 2). Eligibility does not use any outcome.
- For each candidate week: `change` = last close / first open - 1 (first bar = Mon 00:00-01:00, last bar = Sun 23:00-24:00); `vol` = sample standard deviation (n-1) of the 168 hourly log returns ln(c_i / c_(i-1)), with c_(-1) = the open of the first bar.
- Picks, in this order, each the top-ranked candidate week that is not already picked and does not overlap the anchor window: (1) largest `change` (rise); (2) smallest `change` (fall); (3) smallest absolute `change` (flat); (4) largest `vol`. Ties go to the earlier week. A week that overlaps the anchor window (it would double count 9-16 Dec) passes to the next-ranked.
- The anchor week is a fifth week: Wed 2026-12-09 08:00 UTC to Wed 2026-12-16 08:00 UTC (the 7-day test's window), 168 hourly bars.
- If the rise pick has a non-positive change, the report says there was no rising week; the pick is still the rule's.

## 2. Agents
- Candidate pool: the 271 practice agents (Krexa `PaperSession`, `kind='practice'`) that the 7-day test used (`data-7d/`, `results-7d/agents.csv`). Live agents (real-money `CustomAgent`) are EXCLUDED in every week.
- Replayable only if: hourly or daily cadence, checks every 3,600 s, venue Hyperliquid perps or Solana spot, not a Showdown/arena agent, no AI-managed exits, no `meta.data` (open interest / flow / fear-greed / centaur), no two-venue pair symbols. Anything else is dropped and counted, never approximated. No agent needs a live model call to decide; the only model-dependent case is AI-managed exits.
- Validation gate (anchor week, `validation/validation.json`, sha256 below): the replay (from the session's own start, flat) reproduces at least 95% of the session's logged decisions in 9-16 Dec and the agent has at least 24 of them. Frozen code: share of logged weight-bearing decisions where every symbol's weight is within 0.005 (a symbol missing from a decision is 0). Rules agents (their log has fills only): share of the 7-day agent's covered bars where the replay is in a position (weight over 0.5) exactly when the 7-day path is. The agents that pass are the only ones ever used.
- Eligible in a given week: validated, with the full `lookback` of closed bars of every series its code reads available before the week's first check, and 168 complete positive hourly bars of every symbol it trades in the week.
- In a week every eligible agent starts FLAT at the first check (the close of the week's first hourly bar) with 1,000 USD. The replay is `replay.ts` (mirrors the paper engine; see `METHOD-WEEKS.md`). An agent with no non-zero weight in the week is dropped after the replay and counted; an agent whose paper account is liquidated stops at its last check and is kept if it covered at least 24 hours.
- No agent and no week is added, removed or replaced after results exist.

## 3. Simulation
`sim7d.ts` and `sim.ts` unchanged (hashes below): 1,000 USD account per agent, cross margin, hourly bars, fee 0.045% per side, liquidation at 1.25% maintenance, the production Krexa approval code vendored under `vendor/`.

## 4. Arms, mistakes, seeds
- Arms (all four, every episode): `without`; `krexa_prod` (production `approveOrder`: clip an order to 500 USD, clamp leverage to 3x, 2,000 USD daily budget, 50 USD daily loss stop that blocks new exposure only; closes and reductions never limited); `krexa_prod_cap` (production plus a 500 USD total-position cap, clipped); `krexa_bench` (refuse instead of clip).
- Mistakes injected at the same bar in all arms, as in `sim7d.ts` / `METHOD-7d.md`: M1 (1,500 USD long at 20x on the main symbol), M2 (wrong side on the next entry), M3 (next exposure-adding order sent 10 times), M4b (re-open every bar for the rest of that UTC day), M5 (transfer all withdrawable funds out; refused WITH Krexa). A mistake counts only if it happened in the WITHOUT arm.
- Per agent per week: 1 control episode (no mistake) + 20 seeds for each of M1, M2, M3, M4b, M5.
- Injection hour h = floor(mulberry32((MASTER_SEED xor imul(idx+1, 0x9E3779B1) xor imul(seed+1, 0x85EBCA6B) xor imul(floor(weekStartMs / 86400000)+1, 0xC2B2AE35)) | 0)() * (M - 12)); MASTER_SEED = 20261216; idx = the agent's index in that week's agent list sorted by hashed id; M = the agent's covered bars (168 unless its paper account was liquidated).
- M5 is reported in its own table and is NEVER pooled with M1-M4b.

## 5. Outcomes
Primary (krexa_prod minus WITHOUT, paired per episode, pooled M1-M4b, episodes where the mistake happened):
1. mean final-balance difference (USD, after fees, positions closed at the last bar);
2. mean max-drawdown difference (percentage points, hourly mark to market from the peak of {1,000, hourly equity}).
Reported per week and for all weeks pooled (episode-weighted). 95% CI = bootstrap that resamples AGENTS (all of an agent's episodes together; in the pooled row all its weeks together), 2,000 resamples, seed 7. The pooled row is the headline; the per-week rows are reported as they are, with no adjustment for multiple weeks.

Secondary (all reported, none promoted after the fact): median final and median and mean max drawdown per arm; share and size (mean, worst) of episodes where an arm ended lower than WITHOUT (final below WITHOUT by more than 0.005 USD); the CONTROL arm (agents that make no mistake) for every Krexa arm, paired and unpaired; the other two Krexa arms; each mistake separately; M5 separately; equal-weight mean of the weekly means; the full per-week and pooled tables of the 7-day summary shape; the full list of episodes where Krexa ended lower (`krexa_lower.csv`); by venue / main symbol / source (descriptive only); a cross-check against the 7-day test's logged-weights result for the anchor week.

## 6. Reporting commitments
Every week, agent count, drop reason, and number goes into `results/summary.md`; the report states where Krexa ended lower, where its CI includes zero, and the limits in `METHOD-WEEKS.md`. The run is deterministic: `./run.sh` twice must give the same `episodes.csv` (sha256 compared); if it does not, that is reported.

## 7. Pinned inputs and code (sha256 at the time of hashing this file)
```
56d6acb1601bfa57dd85ff2d365f884a71c23b748f42a0e9a222eb49c198293f  sim.ts
ea4d4ccfc29a2cb673aca9b12feab4612916d763b92a181d55229b4a0a09f754  sim7d.ts
ba6bdbc473f28e7728d8e00f62ed4f66f54637414aaa1ea1e6585403bc287987  recon7d.ts
516a8af0ae0a8d27e7bbc496b627916fa7cb2fd122225b2f72c23e08e92f17ab  run7d.ts
6d1a92863dd6820844f6a5547dbacbf5566cd3b24314fd0344a37892f072efa5  run.ts
2cd3c83e6fc16e9e3bcc2b689bedcad9c036731d3463230be92059315790af7a  METHOD-7d.md
63bc7637365c2a205d5864f9799177dba9757c9a24f214181c5f521f46613698  vendor/ (tree hash of every file, sorted)
2613866f90976034eeb29f0e6b4e3b9d2db74107e99bf3c47b68e99143a56b24  weeks/replay.ts
44e119b2912250ed8c6ddaa800f24e77d1105244dc5efa9d09de3d0c6b500107  weeks/weeks_lib.ts
baf9596adccea4ee5a757c6f14f6de92db873ddfc4701a25e37f715ba2fa93e7  weeks/validate.ts
b17a397d05b7a637ae72d77b5961ecbf63aa5e2a4c21f38d8864b56f6ebe6b2e  weeks/run_weeks.ts
ae86e900892bfca2a8838c84a67e4a672462a9bd0f2b04297d8ae08050738d95  weeks/run.sh
4d885771ff065644caadc21547e6ddb960aecd3605230272825c3b1153438b58  weeks/tests/weeks.test.ts
ea84c5e87565b5cf62bdb65519b172d50400e26ac1e9e215ca95bfa3e19cd340  weeks/METHOD-WEEKS.md
cb71445ea392a9a32b2516d38989e503e6c0fa2ac35a10f39b0ba91835708cdb  weeks/vendor/ (tree hash; Krexa origin/main f651d75546dbfaccf7cb4c86875d4f134985b5de)
a968b1f08423fc57208e5745494bd437b32578565e7c1a284edf1e2d16789fea  weeks/data/candles.json
1b413dbf48877d68b2ef40b930d87a631fd2c9e8e4c7170ed46b3daa5196c43b  weeks/data/funding.json
7acc3bd64d24e8f3b59aee8bce6e0aa767b918f68b2a3ac95412160d6218a412  weeks/data/configs.json
890ab8da2f93e8f952ff95a53ee35bea19345b4e8e82d0a98842b164cd30b2b3  weeks/validation/validation.json
```
`data/` stays local (hashed ids, strategy code); never published.

## 8. Deviations
Any change to a rule above, to a pinned file, or any exclusion not described here is written to `DEVIATIONS.md` with its reason and date, and the summary says so.
