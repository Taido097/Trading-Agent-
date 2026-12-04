# GOVERNING RULESET — TRW Trading Knowledge (Part 1)

**Status:** As of 2026-12-04, Tai uploaded `knowledge/TRW-Trading-Knowledge-Part1.md` and instructed: "use these rules only." This TRW system is now the governing trading framework. Source of truth for method = that file. This doc maps it onto the live operation and records the integration decision.

## Standing SAFETY constraints are NOT overridden by TRW (they still bind)
TRW reinforces most of these. They remain hard rules unless Tai explicitly says otherwise:
- Only account 563174713 (Agentic ••••4713). Real trading BLOCKED while buying power = $0 (currently day 34).
- A broker-held HARD STOP after every real fill, stop defined FIRST (TRW §6.3 agrees: hard stop every time, risk-first).
- Never hold the real $20 overnight.
- options / crypto / margin currently OFF (see OPEN FORK below — TRW is a crypto system, so this is the key tension).
- Scheduled triggers are not consent; never force a trade (TRW §7.1 The Challenge agrees).

## What TRW CHANGES vs the ad-hoc system I was running
- Gate every setup through Process -> System -> Setup (TRW §1.2). Pick ONE style, one entry trigger, one exit trigger.
- Risk-first in R units; grade every trade A+/A/B/C and only size up on A/A+ (§1.6, §6).
- Daily loss limit for day-trading (max ~1%/day) (§6.1).
- The Challenge: 30 perfect trades at $1-tiny risk, live, before risking real size (§7.1). Real is blocked anyway -> keep proving discipline in sim.
- Do NOT trade the hours around FOMC/CPI/data (negative EV) (§7.2) — already aligned.
- Confirmation = candle CLOSE; reason to enter = reason to exit; never move a stop; accept 40-60% win rate (§1.7, §6.3).
- Backtest 100 outcomes before trading a new system live (§1.5).

## What TRANSFERS to the current Robinhood US-EQUITIES operation
- NY Open / Opening-Drive momentum template (§2.11, §5.2) — TRW explicitly covers equities (MU, PLTR, NQ/ES, 1-3min scalps). Directly usable.
- Market structure: BOS/MSB, Under-Over/Over-Under, breakouts (2 entries), ranges (4 rules), order/breaker blocks, liquidity, false breakouts, Wyckoff, AMT (§2, §4).
- Indicators: VWAP, volume (20-MA, effort vs result), RSI, EMA 12/21 bands (noted: weaker on stocks than crypto), Bollinger/Keltner, pivots (§3).
- A/B/C grading, journaling workflow, the Perfect Loser, probability/EV discipline (§1.6, §7).

## What is CRYPTO-SPECIFIC and does NOT map to the equities account as-is
- Coin screener (volatility/volume/RVol on crypto pairs) (§1.4).
- Funding rates, Open Interest, CVD, order-flow/footprint on crypto perps (§3.9-3.12) — no equivalent in the current equity toolset/universe.
- 4-year/halving cycle, 80/20 BTC portfolio, PvE/PvP, tokenomics, no-leverage spot-crypto path (§8).

## OPEN FORK (Tai to decide — cannot resolve unilaterally)
TRW is fundamentally a CRYPTO system; the live account + paper engine currently trade US EQUITIES with crypto HARD-OFF. Pending Tai's answer:
1. Asset class — keep US equities (adapt the transferable TRW rules), pivot to crypto (apply TRW fully), or both.
2. If crypto: that requires lifting the standing "crypto OFF" safety constraint — needs Tai's explicit go-ahead; not done unilaterally.
3. Replace vs layer — fully replace the accrued ad-hoc lessons (O002/O003/whipsaw/etc.) with TRW, or keep them as sub-notes under the TRW framework.
Until answered: continue current cadence, but decisions are graded against TRW; no asset-class change and no crypto enablement without explicit confirmation.
