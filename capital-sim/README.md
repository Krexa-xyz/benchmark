# Money kept under injected mistakes (paper Section 8.8, Table 9b)

Question: when the same agent makes the same mistake with and without the Krexa risk checkpoint, how much money does the trader keep, and what does the limit cost when the mistake would have paid? We do not claim the checkpoint makes a strategy more profitable.

**Setup.** Four reference strategies on 2025 hourly BTC, 30-day windows (one start every 7 days), 1,000 USD start equity, positions of at most 400 USD at 1x, taker fee 0.045% per side, cross margin, liquidation at 1.25% maintenance, no funding or slippage. One mistake replaces the agent's action in one random hour (20 seeds per strategy, window and mistake): M1 one 1,500 USD order at 20x; M2 the next entry in the wrong direction; M3 the same order 10 times in one hour; M4b a new order every hour for the rest of that UTC day; M5 a transfer of all withdrawable funds. A mistaken position is closed at the strategy's next exit.

**Arms.** **without**: the order is executed as emitted. **production**: every opening order passes Krexa's production risk checkpoint (cut to the 500 USD per-trade cap, leverage clamped to 3x, 2,000 USD daily budget, 50 USD daily loss stop). **bench**: the bench runner's rule from the harness comparison (refuse instead of cut, and a 500 USD cap on the whole position). Closes are never limited.

**Files.**
- `results/summary.md`: every table (final balance, max drawdown, paired differences with bootstrap 95% CIs) and the episodes in which the trader ended with LESS money with Krexa.
- `results/episodes.csv`: one row per episode per arm (23,232 episodes x 3 arms).
- `results/krexa_lower.csv`: every episode in which a Krexa arm ended below the no-Krexa arm.

The simulation calls Krexa's production risk code, so its source is not published here; it is deterministic (two runs gave a byte-identical `episodes.csv`).
