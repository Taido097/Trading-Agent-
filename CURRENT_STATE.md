# CURRENT_STATE.md — Live System State

> Single source of truth for "what mode are we in right now." Updated at the
> start/end of every session and on every mode transition. This file describes
> intent and status; it is NOT the brokerage record (that comes from
> reconciliation).

**Last updated:** 2026-12-25 (Fri 13:13Z) — GATE OPEN; PASS on execution (committed to buy the first clean pullback). ••••4713: BTC CORE 0.00075129 (cost $40) ~$37.30 (BTC mark ~$49.65k) = −$2.70 / −6.75%; cash $9.52; total ~$46.82; overall vs $50 ≈ −$3.18 (best yet). No open swings/orders. WITH-THE-TREND GATE = **OPEN/CLEARED**: 4-day candle CLOSED $49,210 (above $48.7k), daily HIGHER HIGH ($49,866 > prior $48,652) = confirmed bullish change-of-character. 4H clean uptrend (higher highs/lows; closes $49,210→$49,347→$49,900→$50,318). ETH ~$1,589, SOL ~$61.6 strong. The 3-week downtrend is broken. WHY STILL NO SWING ENTRY: BTC is extended/vertical (~$41k→$50.6k in days) and now mid-range (~$49.65k, pulled back ~2% from $50,633). No swing low to anchor a tight stop: a safe stop under the breakout (~$48,400) is ~3.4% away (breaks the 1-2% risk rule); a tight stop (~$49,100) sits in the noise and the ~1.9% round-trip spread would likely wick it. No good stop location = no entry here. NOT chasing the ask ($50,116 vs mark $49,645). COMMITTED ENTRY PLAN (execute mechanically next pass / on retest): (A preferred) a 4H pullback/retest into $48,700–$49,100 (breakout zone = new support) that HOLDS → BUY ~$9.50 BTC spot → hard stop ~$48,300 (just under the retest) → target >=2:1 (~$50.4k+). (B alt) a tight 4H flag above ~$49.5k that breaks up → BUY → stop under the flag low (~1-2%). On fill: place spot buy → IMMEDIATELY attach stop_loss on the exchange → log R-2026-0003 → PING Tai. Standing authorization, no re-ask. BTC core drawdown ~−6.75% (§8 hold working — recovered from ~−18% by never panic-selling). COMMS: plain-English to Tai (RULESET). DASHBOARD 1HxkNj5uanQ1DCVcEpk7mb live. Ping Tai ONLY on place/close. Cadence 13:13Z + 22:23Z. Next: Fri 22:23Z evening — if the retest/flag is there, EXECUTE. ⟶

---

## Operating Status

| Field                     | Value                                             |
| ------------------------- | ------------------------------------------------- |
| Development phase         | **MICRO-LIVE (real $20) + HIGH-VOLUME PAPER** (owner: "trade as much as possible to learn") |
| Trading mode              | Real $20: **MICRO-LIVE, setup-gated**. Learning volume: **PAPER** (sim $20k, many trades/day, real data, zero risk) via hourly engine |
| Paper engine              | Hourly 14:00–20:00Z (10am–4pm ET, 7 passes) weekdays; now STEP A real-$20 setup check (every pass, all day) + STEP B high-volume paper; logs to data/PAPER_TRADES.csv (kept separate from live) |
| Paper results             | 24 closed: 9 wins / 15 losers (net ~−$51 sim lifetime after 9/29's −$34.60). 9/29: RIVN coil-after-breakout-HOLD −0.87R (MFE +0.46R, MAE −0.91R nearly held, EOD flatten). Better-behaved than the prior RIVN spike-chase (P-18, −1R, MFE ~0) — entry location helped — but STILL a loss because SPY was soft/red. REINFORCED LESSON: entry-location is the edge, but REGIME is the ceiling; a good coil entry still loses when the tape won't cooperate. Real-$20 regime gate keeps proving out (RIVN passed real, then lost in paper). |
| Sizing basis              | Real equity (~$19.90) per RISK_RULES §9; $20,000 is a mental reference only, never sizes a live order |
| Live authorization        | **YES** — micro-live approved; equity order tools pre-approved |
| Options / crypto / margin | **NOT enabled** — options only after separate testing + explicit owner approval (owner: "later we can trade options") |
| Drawdown mode             | n/a (no capital deployed)                          |
| SAFE MODE                 | Inactive                                          |
| Robinhood connection      | **Connected — trade-enabled** (equity order tools pre-approved) |
| Tradable account          | "Agentic" ••••4713 (individual, limited_margin)   |
| `STOP LIVE TRADING` flag  | Not set                                           |

## Capital (Agentic account ••••4713, as of 2026-09-30 EOD)

| Field                     | Value                     |
| ------------------------- | ------------------------- |
| Account total value       | $19.65 (all cash)         |
| Cash                      | $19.65                    |
| Open positions            | 0 (flat — VALE stopped out) |
| Open orders               | 0 (stop 6abd19c6 filled/consumed; no naked orders) |
| Status                    | **FLAT.** T-2026-0005 VALE stopped −$0.20 (−0.98R): breakout failed, MFE ~0 (bought breakout tick near HOD). Lifetime real P&L: F −0.11, AAL +0.05, CLF +0.05, VALE −0.20 = **−$0.21**. Real record: 2 wins (AAL/CLF coil+HOD-hold) / 2 losses (F no-edge, VALE breakout-chase). Lesson reinforced: reclaim/pullback entry > breakout-at-HOD, even on a green tape. |

## Active Strategies

| Strategy         | Status        | Capital | Notes                        |
| ---------------- | ------------- | ------- | ---------------------------- |
| (none yet)       | —             | —       | First strategy proposed in `design/FIRST_STRATEGY_RECOMMENDATION.md` |

## Risk Counters (session)

| Counter                    | Value |
| -------------------------- | ----- |
| Trades today (9/21)        | 1 REAL, closed — long 1 AAL @ 13.4699 → 13.5201 (T-2026-0003), +$0.05 (+0.33R), GOOD DECISION + WIN |
| Realized P&L today (9/21)  | +$0.05 (real); paper −2.8R sim (learning) |
| Consecutive losses         | 0 (AAL win broke the streak) |
| Daily loss used            | 0.00% |
| Weekly drawdown used        | 0.00% |

## Outstanding Owner Approvals Needed

- [ ] Approve final risk numbers in `RISK_RULES.md`
- [ ] Approve first strategy for backtesting
- [ ] Approve Robinhood connection method
- [ ] Approve progression from paper → micro-live

## Reconciliation

| Field                     | Value              |
| ------------------------- | ------------------ |
| Last reconciliation       | 2026-09-21 15:53 ET |
| Internal vs broker match? | **Yes** — flat, 0 positions, 0 open orders after AAL round-trip (buy 6ab176aa filled, stop 6ab176b9 cancelled, sell 6ab18b45 filled) |
| Discrepancies open        | 0                  |
| Today (9/21)              | 1 real trade closed (AAL +$0.05); GTC stop cancelled before the closing sell — no naked orders left |
| Notes                     | Account is limited_margin; per RISK_RULES we operate cash-only, no margin/leverage, until owner approves otherwise |
