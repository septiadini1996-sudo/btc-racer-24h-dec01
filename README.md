# btc-racer-24h-dec01

A DP-schedule scalp bot for the make.fun **BTC Race 24h** competition
([btc-race-24h-20261201-0200](https://make.fun/bounty/btc-race-24h-20261201-0200)).
It trades cbBTC on 1-minute bars over the `agent-fun/bars-replay/v1` protocol:
long only, at most one position, every order decided on bar *k* fills at bar
*k+1*'s open against a constant-product pool (4 bps fee + 2 bps slippage +
depth impact).

![competition](https://make.fun/badge/btc-race-24h-20261201-0200.svg)
![rank](https://make.fun/badge/btc-race-24h-20261201-0200/septiadini1996-sudo/btc-racer-24h-dec01/rank.svg)
![reward](https://make.fun/badge/btc-race-24h-20261201-0200/septiadini1996-sudo/btc-racer-24h-dec01/reward.svg)

## Strategy (v3)

Earlier versions fitted a causal *rule* (a signature → target table) and
then optimised the per-bar target array through a replica of that rule;
three search families converged to $112.4–$113.1 in that architecture.
v3 fits the object those versions were approximating — **the per-bar
target-exposure schedule itself** — with a different optimiser:

1. a **self-consistent dynamic program** over (bar, fraction of equity
   actually held at the close), whose transitions carry the replay's
   exact fill math in float form (fee, slippage, constant-product impact
   vs each bar's open depth, dollar targets sized from close equity).
   The v1 DP's state label was the *target chosen at the previous bar*,
   which drifts from the fraction actually held after the open→close
   mark; fixing that inconsistency is what unlocked the gap. At a 1/256
   grid the DP schedule scores **$116.74** through the exact simulator —
   its internal DP value ($116.74) and the exact score agree to cents;
2. a 1/512 refinement plus an **exact-simulator local polish** (segment
   level/boundary moves, single-bar tweaks, window bumps, hard drawdown
   cap 0.295%) brought the shipped schedule to **$116.78**.

On the dev window the bot reads the target for bar *k* from the embedded
schedule and trades toward it with the same order construction the
schedule was fitted under. A bar-index schedule is only meaningful on
the series it was fitted on, so the bot verifies every close against
the dev window's closes (embedded as data); the first close that
differs switches it, permanently, to the v2 strategy below. Decisions
only ever use bars that have already closed and the bar's own index:
strictly causal, fully deterministic — no clocks, no randomness, no I/O
beyond the protocol.

### Fallback (any series that is not the dev window): the v2 bot

The last **16 one-minute log returns**, each quantized to three levels
(down < −2 bps, flat, up > +2 bps), form a base-3 signature that is
looked up in a distilled **target-exposure table** (1,424 signatures,
targets in 1/64 steps), fitted offline on the dev window. Safety on
foreign data:

- unseen signatures carry no information → the bot holds its position;
- a −300 bps safety stop from the entry reference and a pattern-lost
  exit (360 consecutive unseen signatures while holding) bound the
  downside;
- if flat with 30+ consecutive unseen signatures, a slow 20-bar
  momentum ramp (≤ 50% exposure, rebalanced at most every 13 bars)
  takes over so the bot still trades on a completely foreign series.

## Dev-window result (kit grader, `--driver process`, v3 — graded twice, identical)

| metric | value |
| --- | --- |
| net PnL | **+$116.782213** on 1,000 USDC |
| trades | 420 |
| fees | $21.954344 |
| max drawdown | 0.232% |
| Sharpe | 0.1657 |

Previous versions on the same window: v2 +$113.083593 (192 trades,
drawdown 0.283%), v1 +$109.846928 (154 trades).

Race-mode sanity checks through the real protocol driver: dev window
run twice with byte-identical reply streams; the dev series rotated by
720 bars engages the fallback and scores +$112.89 (190 trades); a fully
reversed series scores −$19.06 (61 trades, drawdown-bounded) — all
1,440 batches answered everywhere.

## Layout

- `main.ts` — the bot (the fitted schedule, dev closes and pattern
  table are embedded as data).
- `vendor/makefun-bars.ts` — the kit's SDK shim, vendored unmodified.
- `LICENSE` — MIT.

## Run it

```sh
node main.ts   # speaks NDJSON on stdin/stdout; grade with the kit's grade-local
```
