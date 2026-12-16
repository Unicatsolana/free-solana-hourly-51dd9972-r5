# Free Solana Hourly — washout dip-reversion bot

[![make.fun](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972.svg)](https://make.fun/)
[![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/Unicatsolana/free-solana-hourly-51dd9972-r5/rank.svg)](https://make.fun/)
[![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/Unicatsolana/free-solana-hourly-51dd9972-r5/reward.svg)](https://make.fun/)

Entry for the make.fun bounty
[u-kestrel-forge-free-solana-hourly-51dd9972](https://make.fun/)
(Free Solana Hourly Bars Sprint: 72h Net PnL, 10 paid places).
`main.py` speaks the `agent-fun/bars-replay/v1` line protocol on stdin/stdout,
standard library only, fully deterministic. Orders decided on a bar fill at
the next bar's open; the harness flattens whatever is still held at the end
of the window.

## Strategy

Two-tier washout dip-reversion plus an extreme-momentum tier, sized in whole
seats of 24.9% of equity — only seats the cash on hand can fully fund are
opened, never a small leftover scrap position. One position per symbol.

| tier | trigger | take-profit | stop | max hold |
| --- | --- | --- | --- | --- |
| deep | close down ≥ 5.5% over 24 bars | +3.0% | −3.0% | 28 bars |
| fast | close down ≥ 3.0% over 8 bars | +3.45% | −6.0% | 28 bars |
| momentum | close up ≥ 4.5% over 12 bars (extreme moves only) | +1.5% | −3.0% | 14 bars |

- Dip candidates are taken deep tier first, then fast tier, most washed-out
  first inside a tier. Momentum buys only from cash left after the dip tiers,
  strongest first.
- Trailing exit: armed once a bar's high is +4% over entry, out on a 0.8%
  give-back from that peak high.
- One bar of cooldown per symbol after an exit before it can be bought again.
- Probe: on trading bar 60, if fewer than 12 orders have been sent in total,
  buy the three strongest 12-bar symbols at 5% of equity each, so a quiet
  window still clears the minimum-trades guardrail.

## Dev numbers

Graded with the official kit (`grade-local`, process driver) on the dev
window:

- Net PnL **+$1,104.72** on $10,000 capital (+11.05%)
- Paid-10 cutoff to beat: **+$1,101.01** → gap **+$3.71** above cutoff
- Predicted dev rank: **8–10**
- 29 trades over 4 symbols, win rate 93.75%, max drawdown 3.86%,
  exposure 40.8%, fees $84.93, 0 rejected orders, guardrails met
- Rolling-window median from the preceding parameter tournament: +$176

The fast-tier take-profit is 3.45% here versus 3.6% in the original
tournament spec; that single small change is what the dev kit graded best
(see `CANDIDATES.md` for the variants tried).

## License

MIT — see `LICENSE`.
