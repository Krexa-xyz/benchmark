# PREREGISTRATION: does Krexa beat simply trading 30% smaller?

Written 2026-12-16 before any episode of this test was run. Published in the public repository https://github.com/Krexa-xyz/benchmark before the run, so the time of publication is recorded by GitHub, not by us. After publication this file does not change; any departure goes in `DEVIATIONS-smaller.md` with the reason.

## Question
Krexa's limits cut drawdown (several-weeks test, PREREG sha256 05bca8563d4e6195bb6999f33c2ad0829c27abd34c0e6717473c42f68a7b6d4a). A critic can say: any trader who sizes down gets a smaller drawdown. This test compares Krexa's production limits with a trader who simply trades 30% smaller and has no Krexa limits.

## Everything that stays as in the several-weeks test
Same five weeks (anchor 9-16 Dec 2026, rise 17-24 Aug, fall 30 Nov-7 Dec, flat 24-31 Aug, volatility 16-23 Nov 2026), same eligible agents per week, same replayed decisions, same 1,000 USD start, same fees, margin and liquidation, same mistakes M1-M5, same 20 seeds and injection hours, same agent-clustered bootstrap (2,000 resamples, seed 7). Live agents excluded. M5 (transfer out) reported separately, never pooled.

## New arms (no Krexa limits in any of them)
- `smaller_70` (primary comparator): every order the agent sends is 30% smaller: its target weights are multiplied by 0.70, and so is every injected mistaken order (M1 becomes 1,050 USD at 20x; M2, M3 and M4b follow the agent's own, smaller orders). M5 is unchanged (all withdrawable funds).
- `smaller_70_fullbug` (secondary): weights x 0.70, but M1 stays 1,500 USD at 20x (a hard-coded bug does not shrink when the strategy does).
- `smaller_50`, `smaller_85` (secondary, sensitivity): weights and mistaken orders x 0.50 and x 0.85.
- The existing arms are run again unchanged: `without`, `krexa_prod`, `krexa_prod_cap`, `krexa_bench`.

## Primary outcomes
`krexa_prod` minus `smaller_70`, paired per episode, pooled over the five weeks and M1-M4b, episodes where the mistake happened in the WITHOUT arm:
1. mean max-drawdown difference (percentage points; negative = Krexa has the smaller drawdown);
2. mean final-balance difference (USD; positive = Krexa keeps more).
95% CI from the agent-clustered bootstrap. Reading, fixed now: Krexa "beats trading 30% smaller" on an outcome only if the whole CI is on Krexa's side; "loses" if the whole CI is on the other side; otherwise "no clear difference". Both outcomes are reported whatever they show.

## Secondary outcomes (all reported)
The same two differences per week and per mistake; the same for `krexa_prod_cap` vs `smaller_70`, and `krexa_prod` vs `smaller_70_fullbug`, `smaller_50`, `smaller_85`; CONTROL (no mistake) for every arm; worst final balance and share of episodes ending lower per arm; mean gross exposure (time-average of total position / equity) per arm in CONTROL, to show how far 30% smaller matches Krexa's actual exposure; M5 separately.

## Code
New code only; the arm is the WITHOUT arm with scaled weights and a scaled mistake size. A test checks that `smaller_70` with scale 1.0 reproduces the `without` arm exactly, episode by episode.
