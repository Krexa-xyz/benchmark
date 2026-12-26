# Krexa benchmarks: 7-day simulation speed test of the trading sandbox (sim7d)

How fast the Krexa trading-agent sandbox goes when a fleet of agents lives through seven simulated days on one Apple laptop, with the clock compressed as far as the machine allows. It compares the production engine (QuickJS as WebAssembly) with the native engine (QuickJS-NG in Rust worker processes). It adds a fleet-level, time-compressed view to the single-call numbers in the main README (Tables 4b and 4c).

Every number below comes from the raw files in [`data/`](data/). No value is estimated. **This folder holds numbers, method, charts and the machine spec only.** The harness, the strategy code and the fleet generator are not published: they contain Krexa source code.

**What this is, and what it is not.** It is a replay. No exchange, no network order, no money, no database and no real key was used. Market data is public 1-minute candles from the Hyperliquid info API (read only). Every tick of every simulated agent runs one real sandbox decision on the real engine. When a decision says trade, the order goes through the real signer check (grant verify, replay guard, limits) with test keys made on the machine. The signer here is called in process with a fixed agent record, so it is not the HTTP signer of the main README and it does no database read. The independent signer and the native engine are built and tested but **not deployed**.

## What was measured

**What a "decision" is.** On each tick, the trading agent's strategy code reads the latest prices and its position, and decides whether to trade: buy, sell, change its weights, or do nothing. The time is how long that step takes, including the wait for a free worker. It ends before any order is sent. No AI model is called in this step.

| Name in this repo | What it is |
|---|---|
| **WASM baseline** (`wasm-baseline`) | The production engine: QuickJS compiled to WebAssembly (quickjs-emscripten 0.32.0) on Bun 1.5.0, one fresh context per decision, in a pool of worker threads with a 50 ms CPU cap, 32 MiB memory cap and a 5 s wall-clock kill. |
| **Native engine** (`native`) | QuickJS-NG in native Rust (rquickjs 0.14.0), in a pool of worker processes behind the Bun client, same caps. |
| **Fleet** | A seeded mix of agents: **small** strategies (120 one-minute bars of one coin; mean reversion, breakout, RSI, EMA cross), **heavy** strategies (500 bars x 6 coins, a weights portfolio, about 330 KB of input per call), **loop** agents (a strategy that never returns) and **native-block** agents (one long native call that the CPU cap cannot see; only the wall-clock kill stops it). 10% of agents are heavy; 70% tick every 30 s and 30% every 10 s of simulated time. |
| **Profiles** | 15, 20 (and 60, not run) are the target wall-clock minutes of the full 7-day run on this Mac (the fleet gets bigger, the engine and the code stay the same). |

## Host

| Item | Value |
|---|---:|
| Model | MacBook Pro (Apple M4 Pro), 14 cores (10 performance + 4 efficiency), 24 GB |
| OS | macOS 27.3 (26C62), kernel 27.3.0 |
| Power | AC power; low power mode: not reported |
| Runtime | Bun 1.5.0 |
| WASM baseline engine | quickjs-emscripten 0.32.0 (QuickJS compiled to WebAssembly), worker threads |
| Native engine | rquickjs 0.14.0 (QuickJS-NG), rustc 1.99.1 (58cf8f9c3 2026-10-13), release build, one worker process per core slot |
| Histogram | hdr-histogram-js 3.0.1, 3 significant digits, microsecond values |
| Run date | 2026-12-21 |

## Data

Hyperliquid keeps only the newest 5,000 one-minute candles per coin, which is **3.47 days**, not seven. The 7-day feed is those real candles for 8 coins (BTC, ETH, SOL, HYPE, DOGE, AVAX, LINK, ARB) played twice and then a part of a third time; each pass is price-rebased so the series is continuous (no jump at the join). Price shape therefore repeats; engine cost does not depend on it.

## Method and sources

Practices used, and where they come from:

1. **Warm-up is run first and thrown away.** Before the clock starts, each engine answers 2,000 decisions (small and heavy strategies) that are not recorded. Engine start-up time is reported on its own. Sources: [Barrett et al., "Virtual Machine Warmup Blows Hot and Cold"](https://arxiv.org/pdf/1602.00602v3) (a fixed warm-up is not always enough, so the hourly series is published and the first hour is marked); [NVIDIA AIPerf, warm-up phase](https://docs.nvidia.com/aiperf/latest/tutorials/load-patterns-scheduling/warmup-phase-configuration).
2. **Coordinated omission.** A closed loop that waits for each answer before sending the next one hides queueing. So each run has two parts. (a) The **full 7-day run** is a closed loop at saturation (2 calls in flight per worker): it measures how fast the machine can go, and its latencies are *saturation* latencies, inflated by queueing. (b) A **paced run** is an open loop: every tick has a due time (simulated time divided by the pace), and latency is measured from the **due time**, not from the moment the call was sent; one agent never overlaps its own ticks, so a tick that waited for its own previous call is timed from the moment that call ended. The pace is 70% of the slower engine's saturation speed. Sources: [Coordinated Omission, mechanical-sympathy thread](https://groups.google.com/g/mechanical-sympathy/c/icNZJejUHfE); [wrk2](https://github.com/giltene/wrk2) (latency from the intended send time).
3. **HdrHistogram.** Every decision latency goes into an HdrHistogram (hdr-histogram-js, 3 significant digits, 1 microsecond resolution), one per simulated hour and one for the whole run, so p99.9 and max are not averaged away. The full percentile distribution is in `hdr-distribution.csv`. Source: [HdrHistogram](https://github.com/HdrHistogram/HdrHistogram).
4. **Fixed seeds, same inputs for both engines.** One seed (20261221) builds the fleet (strategy mix, parameters, tick period and phase, symbols). Both engines get the same fleet, the same candles and the same tick order. As a check, each hour's decisions are folded into an order-independent checksum; the two engines must agree (Table 7). No source found for seeding; this is our own choice.
5. **Machine, versions and conditions are recorded** with every run (`summary.json`): chip, cores, OS, power source, engine versions, load average at start and end, and the macOS CPU speed limit (`pmset -g therm`) every 30 s. Throttling is judged the way [Rtings](https://rtings.com/laptop/tests/performance/performance-over-time) does it: the first part of the run against the later part (Table 8). [NovaBench](https://novabench.com/docs/benchmarks/benchmark-methodology) also advises logging temperature trends next to the scores. The Mac stayed on AC power and was kept awake with `caffeinate`. [UL](https://support.benchmarks.ul.com/support/solutions/articles/44001791209-my-benchmark-score-seems-to-vary-wildly-between-runs) advises 15 minutes of cooling between runs; this run left 45 seconds, because the host was a working laptop. See the caveats.
6. **Fixed worker count.** 8 engine workers for both engines in every run, plus 2 signer threads. The worker count is not tuned per engine.

## Results

**Table 1. Fleets.**

| Profile | Agents | Mix (small / heavy / loop / native-block) | Decisions in 7 days | Workers | Signer threads |
|---|---:|---:|---:|---:|---:|
| 15 | 115 | 100 / 12 / 2 / 1 | 3,508,204 | 8 | 2 |
| 20 | 154 | 136 / 15 / 2 / 1 | 4,818,604 | 8 | 2 |

**Profile 60: not run (stopped: laptop heat).** The 60-minute profile was started and stopped by the owner of the Mac after 48 minutes of its first engine (WASM baseline, simulated day 5.7 of 7), because the laptop was getting hot. It produced no result file, so nothing from it is reported. Its speed at the stop was 172 times real time, down from 183 at the start (a 6% fall in 48 minutes, consistent with warming; the first-versus-last-quarter check in Table 8 for the 15 and 20 minute runs shows the same direction).

**Table 2. Speed, full 7-day run, as fast as the machine allows (closed loop).** "Sim s per wall s" is how many simulated seconds pass in one real second; above 1 the sandbox keeps up with production. The bar is the load model of the sandbox design: 10,000 agents ticking every 10 s is 1,000 decisions/s. The last column is decisions/s times the tick period.

| Profile | Engine | Wall time | Sim s per wall s | Decisions / s | x the 1,000 / s bar | Agents it could run in real time (10 s / 30 s ticks) |
|---|---:|---:|---:|---:|---:|---:|
| 15 | WASM baseline | 15 min 52 s | 635 | 3,686 | 3.7x | 36,859 / 110,577 |
| 15 | Native engine | 12 min 58 s | 778 | 4,512 | 4.5x | 45,119 / 135,359 |
| 20 | WASM baseline | 21 min 0 s | 480 | 3,823 | 3.8x | 38,234 / 114,703 |
| 20 | Native engine | 17 min 38 s | 572 | 4,553 | 4.6x | 45,532 / 136,598 |

![Simulated seconds per wall second by profile and engine](charts/speed-by-profile.svg)

**Table 3. Decision latency at saturation (ms; full run; includes queueing behind 2 calls in flight per worker, so this is the latency of a full machine, not of normal use).** Every decision is counted, including the ones the sandbox killed (max).

| Profile | Engine | Decisions | p50 | p95 | p99 | p99.9 | max |
|---|---:|---:|---:|---:|---:|---:|---:|
| 15 | WASM baseline | 3,508,204 | 2.17 | 9.95 | 11.7 | 14.1 | 5005 |
| 15 | Native engine | 3,508,204 | 1.48 | 8.23 | 9.39 | 10.8 | 5007 |
| 20 | WASM baseline | 4,818,604 | 2.31 | 11.2 | 13.3 | 16.7 | 5006 |
| 20 | Native engine | 4,818,604 | 1.64 | 9.67 | 11.1 | 12.5 | 5007 |

| Profile | Engine / kind | Decisions | p50 | p95 | p99 | p99.9 | max |
|---|---:|---:|---:|---:|---:|---:|---:|
| 15 | WASM, small 120-bar | 3,144,960 | 2.10 | 3.30 | 4.42 | 7.76 | 58.1 |
| 15 | Native, small 120-bar | 3,144,960 | 1.41 | 2.39 | 2.99 | 4.14 | 28.7 |
| 15 | WASM, heavy 500x6 | 362,880 | 9.89 | 12.2 | 13.7 | 19.3 | 59.8 |
| 15 | Native, heavy 500x6 | 362,880 | 8.20 | 9.74 | 10.6 | 12.5 | 77.8 |
| 20 | WASM, small 120-bar | 4,233,600 | 2.19 | 4.88 | 7.20 | 10.1 | 41.8 |
| 20 | Native, small 120-bar | 4,233,600 | 1.53 | 2.95 | 3.83 | 5.49 | 22.4 |
| 20 | WASM, heavy 500x6 | 584,640 | 10.9 | 13.9 | 16.2 | 19.6 | 57.3 |
| 20 | Native, heavy 500x6 | 584,640 | 9.44 | 11.4 | 12.3 | 14.0 | 36.7 |

![Decision latency per simulated hour, profile 20](charts/latency-p20.svg)

![Latency percentile distribution, profile 20](charts/percentiles-p20.svg)

**Table 4. Decision latency in the paced run (open loop, 70% of the slower engine's saturation speed, simulated day 1; ms; measured from the due time).** This is closer to normal use than Table 3.

| Profile | Engine / kind | Pace | Decisions | p50 | p99 | p99.9 | max |
|---|---:|---:|---:|---:|---:|---:|---:|
| 15 | WASM, small | 444x | 449,280 | 0.632 | 1.46 | 4.45 | 34.4 |
| 15 | Native, small | 444x | 449,280 | 0.780 | 2.60 | 3.21 | 28.8 |
| 15 | WASM, heavy | 444x | 51,840 | 6.61 | 8.96 | 13.5 | 21.3 |
| 15 | Native, heavy | 444x | 51,840 | 6.97 | 8.82 | 11.1 | 31.1 |
| 15 | WASM, all | 444x | 501,172 | 0.662 | 7.14 | 9.59 | 5000 |
| 15 | Native, all | 444x | 501,172 | 0.843 | 8.01 | 8.95 | 5007 |
| 20 | WASM, small | 335x | 604,800 | 0.789 | 3.32 | 8.67 | 36.4 |
| 20 | Native, small | 335x | 604,800 | 1.36 | 4.04 | 5.21 | 29.7 |
| 20 | WASM, heavy | 335x | 83,520 | 6.75 | 9.05 | 16.8 | 45.3 |
| 20 | Native, heavy | 335x | 83,520 | 7.14 | 9.82 | 11.7 | 33.3 |
| 20 | WASM, all | 335x | 688,372 | 0.887 | 7.70 | 10.8 | 5001 |
| 20 | Native, all | 335x | 688,372 | 1.45 | 8.57 | 10.1 | 5016 |

**Table 5. Kills, errors and orders (full run).** A "kill" is a decision that hit the 50 ms CPU cap or the 5 s wall-clock kill. The harness parks an agent for 3 simulated hours after 3 kills in a row (loop) or for 12 hours after 2 (native-block); this is a harness rule, it stands in for an operator and keeps the kill test from eating the run. "Ticks skipped" are the parked ones.

| Profile | Engine | Kills (timeout / loop) | Other errors | Kill latency p50 / max (ms) | Agents parked by the harness | Orders checked | Orders refused | Order check p50 / p99 (ms) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 15 | WASM baseline | 364 | 0 | 254 / 5005 | 60,116 ticks skipped | 33,408 | 0 | 4.45 / 5.80 |
| 15 | Native engine | 364 | 0 | 252 / 5007 | 60,116 ticks skipped | 33,408 | 0 | 4.06 / 5.17 |
| 20 | WASM baseline | 364 | 0 | 254 / 5006 | 140,756 ticks skipped | 44,244 | 0 | 4.88 / 5.81 |
| 20 | Native engine | 364 | 0 | 252 / 5007 | 140,756 ticks skipped | 44,244 | 0 | 4.78 / 5.85 |

**Table 6. Resources.** RSS is the peak of the whole process tree (the harness itself is included; its size before the engine started is in the table). CPU cores is the average over the run.

| Profile | Engine | CPU cores (avg) | Peak RSS, process tree (MB) | Of which engine child processes (MB) | Harness before engine start (MB) | Main-thread hand-off, small / heavy (us per decision) |
|---|---:|---:|---:|---:|---:|---:|
| 15 | WASM baseline | 6.6 | 353 | in process (threads) | 45 | 1 / 66 |
| 15 | Native engine | 6.2 | 361 | 156 | 44 | 20 / 375 |
| 20 | WASM baseline | 7.7 | 371 | in process (threads) | 43 | 1 / 34 |
| 20 | Native engine | 7.6 | 261 | 169 | 45 | 23 / 425 |

![Memory and CPU, profile 20](charts/resources-p20.svg)

**Table 6b. How many calls in flight? (4 simulated hours, the profile-15 fleet, closed loop.)** Throughput is flat from 2 to 32 calls in flight per worker, so the full runs use 2, the setting with the lowest queueing delay.

| Calls in flight per worker | Engine | Decisions / s | p50 (ms) | p99 (ms) | CPU cores |
|---|---:|---:|---:|---:|---:|
| 2 | WASM baseline | 3,531 | 1.98 | 9.90 | 6.0 |
| 2 | Native engine | 3,897 | 1.39 | 8.62 | 5.3 |
| 4 | WASM baseline | 3,556 | 4.36 | 13.0 | 6.0 |
| 4 | Native engine | 3,941 | 3.00 | 10.3 | 5.5 |
| 8 | WASM baseline | 3,543 | 8.20 | 19.2 | 6.0 |
| 8 | Native engine | 3,907 | 5.55 | 14.0 | 5.4 |
| 16 | WASM baseline | 3,519 | 9.18 | 24.6 | 6.0 |
| 16 | Native engine | 3,834 | 7.23 | 16.8 | 5.2 |
| 32 | WASM baseline | 3,542 | 9.17 | 24.2 | 6.0 |
| 32 | Native engine | 3,823 | 7.27 | 16.9 | 5.2 |

**Table 7. Same inputs, same decisions.** Each simulated hour of decisions is folded into one checksum. Matching checksums mean the two engines gave the same answers for every agent in that hour. The tick columns are an accounting check: every tick the fleet schedules in 7 days was either run or skipped because the agent was parked.

| Profile | Hours with identical decision checksum | Orders (WASM vs native) | Ticks scheduled by the fleet | WASM: executed + parked = scheduled | Native: executed + parked = scheduled | Hourly rows add up to the total (WASM / native) |
|---|---:|---:|---:|---:|---:|---:|
| 15 | 168 / 168 | 33,408 vs 33,408 | 3,568,320 | yes | yes | yes / yes |
| 20 | 168 / 168 | 44,244 vs 44,244 | 4,959,360 | yes | yes | yes / yes |

**Table 8. Machine conditions.** Throughput of the first quarter of the run against the last quarter (a falling number would mean thermal throttling), the lowest macOS CPU speed limit seen, and the load average (this benchmark plus other work on the Mac). The rates are the mean of the hourly rows. The time windows of neighbouring hours overlap, so these rates read lower than the true speed in Table 2; use them only to compare the start with the end. The one-second samples (`samples.csv`), which do not overlap, show a fall of 4% to 10%.

| Profile | Engine | First quarter (dec/s) | Last quarter (dec/s) | Change | Lowest CPU speed limit seen (100 = none) | Load average at start / end |
|---|---:|---:|---:|---:|---:|---:|
| 15 | WASM baseline | 3,432 | 3,168 | -7.7% | 100 | 6.2 / 7.8 |
| 15 | Native engine | 4,304 | 3,991 | -7.3% | 100 | 6.4 / 7.5 |
| 20 | WASM baseline | 3,785 | 3,438 | -9.2% | 100 | 2.7 / 10.0 |
| 20 | Native engine | 4,882 | 4,406 | -9.7% | 100 | 5.4 / 8.7 |

![Throughput, profile 20](charts/throughput-p20.svg)

## Caveats

- **Profile 60 was not run** (stopped: laptop heat). Only 15 and 20 minute results exist; the sizes 15 and 20 are 115 and 154 agents.
- **One run per engine and profile.** Run-to-run spread is not measured. Compare the profiles with each other for stability.
- **Not an idle machine.** The Mac was a working laptop with other programs open; the load average is in Table 8.
- **macOS.** The native engine's seccomp filter does not apply on macOS (resource limits only). Linux, and the x86 server the API runs on, were not measured.
- **Compressed clock.** A 115 or 154 agent fleet is run at about 480 to 780 times real time. That equals a much larger fleet in real time, but it does not exercise the cost of holding thousands of distinct agent programs (code cache, memory per agent).
- **Candles.** 3.47 real days played twice (see Data).
- **One main thread.** Both engines are driven from one Bun main thread, as the API does. Its hand-off cost (serialising a call, about 0.4 ms for a heavy one) is inside every number and is shown in Table 6. Throughput is therefore a one-process number, not the engine pool's own ceiling.
- **Order check.** The signer is called in process with a fixed agent record (no database, no HTTP). The full HTTP path (Table 5 of the main README, also not deployed) is slower per call.
- **Saturation latency is queueing.** Use Table 4, not Table 3, for how long one decision takes when the machine is not full. Neither was measured on the production server.
- **A decision is not an order.** These times cover the strategy code in the sandbox. They do not include an AI model's thinking time, the network trip to an exchange or the fill. No full order was timed. For scale, Hyperliquid publishes a median of 200 ms and a 99th percentile of 900 ms for an order from a client located near it ([Hyperliquid docs](https://hyperliquid.gitbook.io/hyperliquid-docs/hypercore/overview#latency)).

## Files

| Folder | Contents |
|---|---|
| `data/p15`, `data/p20` | One folder per profile (profile 60 was not run) |
| `.../wasm-baseline/`, `.../native/` | Full 7-day run: `hourly.csv` (one row per simulated hour: percentiles, throughput, kills, RSS, CPU, checksum), `hdr-distribution.csv`, `samples.csv` (RSS and CPU once a second), `summary.json` |
| `.../wasm-baseline-paced/`, `.../native-paced/` | The paced run (simulated day 1) |
| `charts/` | SVG charts used above |

## License

Data: CC BY 4.0.
