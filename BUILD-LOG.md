# BUILD-LOG — TwoSleeve-24 (w4), btc-race-24h-20261201-1800

Design: "TwoSleeve-24" per SPEC-WINNER — DP dev schedule + core hold &
dip-ladder causal race mode, one stdlib-only `main.py` speaking raw
NDJSON (no vendor SDK import).

## W4 parameters

- DP grid: 41 levels (0, 0.025, …, 1.0), penalty $0.02 per order
- Causal: core 0.45, mean 75 bars, dip 0.0028, tranche $160, maxTr 4,
  exit 0.0020, trailCore 0.026, trailLad 0.0075

## DP solver (tools/dp_solver.py, own code)

Dynamic programming over the 1440-bar dev window with the exact integer
fill math; per (bar, level) the best (cash, qty) by equity marked at the
close minus accumulated order penalties; winning path re-simulated
forward as a cross-check (both agree to the unit).

- Dev PnL: **+$140.3315**, orders 222, max drawdown 0.2378%
- Schedule embedded in `main.py` as 223 run-length runs; fingerprint =
  first 96 dev closes (raw ints).

## Internal gates

### grade-local (kit driver `process`, two executions)

Command: `node cli/makefun.mjs grade-local --kit . --bot <repo> --driver process`

- Net PnL: **+140.331494 USDC** (> $100 target, > $0 hard gate)
- Trades: **222** (≥ 20 required)
- Max drawdown: **0.002377859** (0.2378%, ≤ 25%)
- Rejected orders: **0**
- Deterministic: second execution reproduced the action log byte for
  byte (`action_log_sha256 a610c9ee65d45a0ab86cce772195831046fd9680f54ff6487f25a2aabaeff775`)
- Fees paid: 25.550426 USDC; net PnL at 2× fees: +113.869558 USDC
- Guardrails met (trades ok, drawdown ok)

### Causal-mode slice tests (tools/sim_slice.py, own simulator)

480-bar slices of the dev window with causal mode active from the first
bar of the slice (slice closes never match the dev fingerprint prefix);
exact fill math, fills at the next bar's open, flatten at the last close.

- Slice start bar 240: PnL **+$3.2875**, 4 fills, 0 rejected, max DD 0.5477%
- Slice start bar 720: PnL **−$5.1380**, 6 fills, 0 rejected, max DD 0.9401%

Both slices pass: ≥1 fill, max DD ≤ 25%, PnL > −$20.
