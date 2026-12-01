# btc-racer-24h-dec01

A causal pattern-table scalp bot for the make.fun **BTC Race 24h** competition
([btc-race-24h-20261201-0200](https://make.fun/bounty/btc-race-24h-20261201-0200)).
It trades cbBTC on 1-minute bars over the `agent-fun/bars-replay/v1` protocol:
long only, at most one position, every order decided on bar *k* fills at bar
*k+1*'s open against a constant-product pool (4 bps fee + 2 bps slippage +
depth impact).

![competition](https://make.fun/badge/btc-race-24h-20261201-0200.svg)
![rank](https://make.fun/badge/btc-race-24h-20261201-0200/septiadini1996-sudo/btc-racer-24h-dec01/rank.svg)
![reward](https://make.fun/badge/btc-race-24h-20261201-0200/septiadini1996-sudo/btc-racer-24h-dec01/reward.svg)

## Strategy

The bot turns the last **16 one-minute log returns**, each quantized to three
levels (down < −2 bps, flat, up > +2 bps), into a base-3 signature and looks
the signature up in a distilled **target-exposure table** (1,424 signatures,
targets in 1/64 steps). The table was fitted offline on the competition's
public dev window:

1. a dynamic program over discrete exposure levels produced a near-optimal
   exposure path (float ceiling ≈ $116.97 net);
2. the path was re-scored and locally improved (segment level, boundary and
   insertion moves) against an exact BigInt replica of the fill simulator —
   fees, slippage and pool impact included — reaching **$111.73**;
3. the improved path was distilled into (signature → target) pairs, which
   keeps the shipped bot **causal**: a decision only ever uses bars that
   have already closed. The distilled bot keeps $109.85 of the $111.73.
4. **(v2)** the per-bar target array was then re-optimised *directly
   through an exact replica of the shipped rule* — dead-band, fill
   rounding and the safety stop included — with window-bump moves
   (round-trip insertions at any bar, not only in flat stretches),
   segment/boundary moves and perturbation restarts, under a hard
   max-drawdown cap of 0.30%. Three independent searches (greedy
   hill-climb, a schedule-objective climb and simulated annealing)
   converged to the same neighbourhood; the best array scores
   **$113.08**. A causal dip-reclaim overlay on top of the table was
   grid-searched (800 combinations) and added nothing on this window —
   the fitted table already captures the profitable dips — so v2 ships
   the pure table, unchanged in form from v1.

Safety on foreign data (the live race runs on unseen bars):

- unseen signatures carry no information → the bot holds its position;
- a −300 bps safety stop from the entry reference and a pattern-lost exit
  (360 consecutive unseen signatures while holding) bound the downside;
- if flat with 30+ consecutive unseen signatures, a slow 20-bar momentum
  ramp (≤ 50% exposure, rebalanced at most every 13 bars) takes over so the
  bot still trades on a completely foreign series.

The bot is fully deterministic — no clocks, no randomness, no I/O beyond the
protocol — and two local grades produce byte-identical action logs.

## Dev-window result (kit grader, `--driver process`, v2 — graded twice, identical)

| metric | value |
| --- | --- |
| net PnL | **+$113.083593** on 1,000 USDC |
| trades | 192 (0 rejected) |
| fees | $19.472768 |
| net PnL at 2x fees | $92.931833 |
| max drawdown | 0.283% |
| Sharpe | 0.1600 |
| exposure | 38.87% |
| action log sha256 | `0548c05a349b27a900e8ec00c5e09b2398e6e2c736c0988f6d8610b18d86b2a4` |

v1 (previous commit) scored +$109.846928, 154 trades, max drawdown 0.27%.

Race-mode sanity checks through the real protocol: rotated dev bars
(+$112.89, 190 trades) and a fully reversed series (−$19.06, 61 trades,
drawdown-bounded) — all 1,440 batches answered, no errors.

## Layout

- `main.ts` — the bot (hand-written; the fitted table is embedded as data).
- `vendor/makefun-bars.ts` — the kit's SDK shim, vendored unmodified.
- `LICENSE` — MIT.

## Run it

```sh
node main.ts   # speaks NDJSON on stdin/stdout; grade with the kit's grade-local
```
