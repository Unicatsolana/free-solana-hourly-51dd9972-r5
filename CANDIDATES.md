# Candidates and parameter iteration

## Tournament result handed to this build

The strategy spec came out of a preceding parameter tournament:

- Tournament dev grade-local: **+$1,142.60**
- Rolling-window median: **+$176**
- Paid-10 cutoff to beat: **+$1,101.01**
- Predicted dev rank at that score: **8–10**

Spec: two-tier washout dip-reversion (deep −5.5%/24 bars, TP +3%, stop −3%;
fast −3%/8 bars, TP +3.6%, stop −6%) plus an extreme-momentum tier
(+4.5%/12 bars, TP +1.5%, stop −3%, max hold 14), 24.9%-of-equity whole
seats funded from cash on hand, trailing arm +4% / give-back −0.8%, max hold
28 bars, 1-bar cooldown after exit, and a bar-60 probe (3 strongest 12-bar
symbols at 5% each) if fewer than 12 orders have been sent.

## This build, graded on the official dev kit

All numbers below are `grade-local --driver process` on the official kit,
$10,000 capital. Max drawdown was 3.86% in every variant listed unless
noted; guardrails (≥8 trades, ≤25% drawdown) were met in all of them.

First grade came back +$232.81 / 11 trades: the fill messages'
`decided_bar`/`fill_bar` are bar timestamps in milliseconds, not batch
sequence numbers, so hold time and cooldown counted from them never fired
and sold symbols were never re-bought. Counting both from the bot's own
decision seq fixed it.

| variant (one change at a time from the spec) | dev PnL | trades |
| --- | ---: | ---: |
| spec exactly as handed over (fast TP +3.6%) | +$1,074.59 | 28 |
| fast TP +3.3% | +$1,099.48 | 29 |
| fast TP +3.0% | +$1,075.68 | 29 |
| **fast TP +3.45% (shipped)** | **+$1,104.72** | **29** |
| fast TP +3.5% | +$1,097.86 | 28 |
| deep TP +3.3% (on fast TP +3.3%) | +$1,099.48 | 29 |
| trailing give-back −0.5% (on fast TP +3.3%) | +$1,099.48 | 29 |
| fast trigger −2.8% | +$928.78 | 28 |
| fast trigger −3.2% | +$1,035.35 | 27 |
| deep trigger −5.2% | +$1,099.48 | 29 |
| deep trigger −5.8% | +$1,043.71 | 28 |
| fast stop −4.5% | +$1,001.05 | 31 |
| momentum trigger +4.0% | +$1,099.48 | 29 |

Notes:

- The spec as implemented here grades +$1,074.59, $26.42 under the
  +$1,101.01 cutoff and below the tournament's +$1,142.60; small
  interpretation differences (candidate ordering, probe placement) account
  for the rest. The one change kept is fast TP 3.6% → 3.45%, which puts dev
  at +$1,104.72, **+$3.71 above cutoff**, predicted dev rank 8–10.
- Deep TP, trailing give-back, deep trigger −5.2% and momentum trigger
  +4.0% changed nothing on dev: deep exits happen through other rules,
  take-profits fire before the trailing arm matters, and momentum never
  finds both an extreme mover and a free seat in this window. They stay at
  spec values because the final window is a different 72 hours.
- Loosening the fast trigger to −2.8% or tightening the fast stop to −4.5%
  both hurt badly; the washout has to be real and given room.
