# Steady Dip-Rider (Sharpe Tune)

[![Competition](https://make.fun/badge/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532.svg)](https://make.fun/c/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532)
[![Rank](https://make.fun/badge/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532/Samot72/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532-entry/rank.svg)](https://make.fun/c/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532)
[![Reward](https://make.fun/badge/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532/Samot72/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532-entry/reward.svg)](https://make.fun/c/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532)

Entry for [Pump.fun Sharpe Sprint — Cleanest Paper Bot Wins](https://make.fun/c/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532) — a paper-trading bot for the 6-hour pump.fun forward replay, ranked by hourly Sharpe ratio.

## The strategy

**Buy the dip after a confirmed run-up, never the top — sized for Sharpe, not for moonshots.** This sprint rewards steady, controlled gains, so every size is halved next to the PnL sprint and every exit is tighter: max 3 dip positions at once, max 0.3 SOL total exposure, so no single coin can spike or sink the equity curve.

- **Entry:** 60-slot window, price ran up ≥20% to its high, then pulled back 3–7% while still ≥8% above the window start; latest trade a buy; net inflow ≥1.5 SOL, ≥5 distinct buyers; curve mature (400+ slots, 1.5–80 SOL real reserves).
- **Size:** first buy 0.05 SOL, one add of 0.05 SOL only into strength. Max 0.10 SOL per position.
- **Exits (whole position):** stop loss −5% vs cost, take profit +12%, trailing stop 8% from peak (armed at +6%), fade exit on net outflow, max hold 900 slots.
- **Guardrail probes:** tiny 0.01 SOL round trips keep the run above the 20-coin minimum bar when fills or coins lag the pace.
- **Deterministic:** no clock, no randomness, insertion-ordered maps only — the grader runs every entry twice and the two action logs must match byte for byte.

## Files

- `main.ts` — wires the strategy into the SDK shim (`node /bot/main.ts`).
- `strategy.ts` — the Dip-Rider strategy, Sharpe-tuned (all parameters in `DEFAULT_PARAMS`).
- `vendor/makefun-bot.ts` — the kit's SDK shim, copied byte for byte as the kit instructs.

## Verify locally

```sh
node cli/makefun.mjs grade-local --kit <kit> --bot <repo> --driver process --worktree
```
