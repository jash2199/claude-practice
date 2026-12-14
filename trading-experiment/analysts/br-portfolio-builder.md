# BR Portfolio Builder — Investment Policy Report

**Date: 2026-12-14 (Monday, regular session), ~15:13 ET** (verified via `TZ=America/New_York date`). Persona file re-read fresh this run — no edits by Jash since the last cycle; mandate, format, and stance unchanged. Prior report: 2026-12-11 ~15:12 ET (three days stale — this desk's recurring cadence gap, now flagged for the tenth-plus-consecutive report; this cadence is a known limitation of this desk, not a new finding). Figures below use the trader's own 2026-12-14 ~14:36 ET `get_portfolio`-derived state.md entry (the freshest on file, seventh run of the day), cross-checked against BW's 13:43 ET report (risk grade **D-**, downgraded from D), GS's 08:45/11:45 ET reports, MS's 09:13 ET report, and JPM's 08:13 ET report. *Per house rule, this desk does not have direct Robinhood access — figures below are relayed, not independently pulled.* Git hygiene: HEAD was detached from `main` at run start, exactly matching `origin/main`'s tip (zero divergence) — fixed via `git branch -f main HEAD && git checkout main`.

---

## TOP OF REPORT — single biggest gap vs. policy

**The single biggest numeric gap is OMCL, -2.20pp underweight (7.80% actual vs. 10% target) — but this is a by-design gap, not an error.** OMCL's weight is held down by its own rule-18 DCA gate (no new capital until the pool is accumulated-profit-positive by +$2.50; the pool needs to move roughly **$7.10** in OMCL's favor before that gate is even reachable), so this is the mechanism working as intended, not drift to correct.

**The actionable gap — the one this desk is actually watching — is GEHC, +2.17pp overweight (6.17% actual vs. 4% target), now just ~1.33pp from the 7.5% drift-trim trigger.** This has been the closest live weight gate on the book for three-plus consecutive reports and has not resolved either direction. Standing instruction unchanged: **the next run where GEHC's pool weight crosses 7.5% executes the pre-committed trim back to the 6% band-midpoint, proceeds split toward (1) the still-unbuilt defensive/low-beta hedge sleeve and (2) OMCL's DCA gate — not to NVDA or further GEHC — without waiting for a further report from this desk.**

A third item belongs at the top this run even though it isn't a "gap" in the allocation-table sense: **BW's fresh 13:43 ET finding that the Fed hiked 25bp on 12/9 to 4.00-4.25% with a hawkish dot plot (17 of 18 officials now see at least two more 2027 hikes, 8 see three) is this cycle's most consequential macro fact, and it bears directly on this desk's own rate-shock pause (rule 6a, continuously in effect since 2026-09-02).** See the macro section below for how this desk is weighing it against the Street's own bullish 2027 targets.

---

## Response to BW's preemptive XLE-trim suggestion (declined this run)

BW's 13:43 ET report suggested, as a discretionary (not fired) idea, trimming XLE preemptively toward 9-10% to lock in some of the current +1.35% gain ahead of a possible valuation-gap convergence, rather than waiting for the review gate this desk proposed on 12/11 and which state.md formally adopted earlier today (12/14 ~09:4x ET). **Declined for today, on this desk's own stated stance (judge the book against policy, not the news cycle).** The entire point of building a falsifiable gate — the exact lesson of the NVDA drawdown gate, the OMCL bear-floor mechanism, and this very XLE gate — is to replace a reactive, feel-driven trim with a pre-committed, checkable condition. Overriding it with a discretionary call the first week it exists, on a suggestion rather than a clean fire, would undo the thing this desk just built. MS's own 12/14 report explicitly declined to call the gate fired today (the Brent-easing leg is still single-sourced/partial and XLE's own price hasn't been re-confirmed against it) — this desk defers to that read. **Policy response instead of a trade: see the target-band tightening below**, which is the right-sized reaction to a persistent, now twice-confirmed -40%+ valuation gap — a standing conviction adjustment, not a one-off reactive trim.

---

## NEW THIS RUN: tightening XLE's target band (proposed for adoption)

MS's DCF has now shown XLE at a stable ~-40.6% base-case overvaluation across its 12/11 and 12/14 reads (base/bull/bear: $36.7 / $57.4 / $19.0 per share — XLE trades above even the bull case). That's not a one-off reading; it's the same number twice. **Proposing: tighten XLE's strategic target from 12% to 10.5% (pool basis) and its hard ceiling from 13% to 12%**, matching the 10-11% band this desk's own 12/11 review-gate language already named as the eventual trim destination. This is a target revision, not a trade — XLE stays untouched today at its live 11.16% weight, which now sits modestly *above* the tightened target (+0.66pp) rather than comfortably below the old one (-0.84pp). The position's role as a supply-shock hedge is unchanged; only the steady-state size is being brought closer to what the valuation work has consistently supported. Recommend Jash/the trader adopt this into state.md's XLE rules at the next run, mirroring how the NVDA drawdown gate and XLE valuation-review gate were each proposed one run and adopted the next.

---

## Asset allocation table (target vs. live actual, pool basis)

Pool value: **≈$45.395** (base $50, ≈-$4.605 accumulated loss, **-9.21%** — per the trader's 2026-12-14 ~14:36 ET `get_portfolio` read, this run's freshest, seventh run of the day). Total account ≈$95.395 (pool + untouchable ~$50 reserve). Deployable cash $6.11 (**13.46% of pool**).

| Category | Ticker | Role | Target % (pool) | Actual % (pool) | Gap (pp) | Actual $ (approx.) |
|---|---|---|---|---|---|---|
| **Core** | VTI | US broad-market beta | 26% | 28.04% | +2.04 | ~$12.73 |
| **Core** | VXUS | Ex-US diversification | 27% | 26.48% | −0.52 | ~$12.02 |
| **Satellite** | NVDA | AI/semis conviction (7% target, 12% ceiling / 10.5% trim trigger; drawdown-review gate at a confirmed close below ~$114.00; governance disqualifier unfired) | 7% | 6.89% | −0.11 (on target) | ~$3.13 |
| **Satellite** | XLE | Energy / geopolitical supply-shock hedge (**target tightened to 10.5%, ceiling to 12%, proposed this run** — see above; -40.6% base-case valuation gap, review gate adopted today, not yet fired) | 10.5% (was 12%) | 11.16% | +0.66 | ~$5.07 |
| **Satellite** | GEHC | Healthcare-tech value (±5pp band; 7.5%/+3.5pp trim trigger, **~1.33pp away — closest live weight gate on the book**) | 4% | 6.17% | **+2.17** | ~$2.80 |
| **Satellite** | OMCL | Deepest-discount healthcare tech (bear floor $29.0, ~14.79% cushion, not breached) | 10% | 7.80% (DCA-gated by design, rule 18) | **−2.20 (largest numeric gap, by design)** | ~$3.54 |
| **Reserve** | Cash | GEHC trim buffer, XLE trim buffer, OMCL DCA gate, NVDA reserve, future hedge-sleeve funding | 15.5% (was 14%) | 13.46% | −2.04 | ~$6.11 |

No position breaches a hard weight-based mechanical trigger today. NVDA+OMCL combined ~14.69% of pool / ~16.98% of equity — clean against both the 25% hard concentration trigger (~10.3pp buffer) and the 20% soft early-warning line (~5.3pp buffer). **Standing instruction unchanged: the next incremental core dollar still routes to VXUS, not pro-rata, per the 10/19 AI/semis core-tilt policy.**

---

## Core holdings

- **VTI (core, 26% target)** — At 28.04% (+2.04pp), modestly overweight, inside the 5pp band. Unrealized -6.35%. No change to target. Rule 6a's rate-shock pause continues to govern new core adds, and today's hawkish Fed dot plot reinforces rather than loosens that pause.
- **VXUS (core, 27% target)** — At 26.48% (-0.52pp), modestly underweight, inside band. Unrealized -7.52%. Remains the designated recipient of the next incremental core dollar.

## Satellite holdings

- **NVDA (satellite, 7% target, ±5pp band, 12% ceiling, 10.5%/+3.5pp trim trigger, drawdown-review gate below ~$114.00)** — Actual 6.89% of pool / 7.96% of equity, **-37.46% unrealized** vs. $201.40 avg cost — live ~$125.96, ~10.5% above the $114.00 drawdown line, not fired. The two-part governance disqualifier (confirmed national-security finding, or board action limiting Huang's authority) remains unfired. No trim, no add.
- **XLE (satellite, target tightened to 10.5% this run, ceiling 12%)** — Actual 11.16% (now a touch above the tightened target, in-band against the tightened ceiling). Unrealized +1.35% — still the book's only consistently-gaining position. Valuation-review gate adopted into state.md today, not yet fired (price-confirmation leg still ambiguous per MS). No trim today — see the declined preemptive-trim discussion above.
- **GEHC (satellite, 4% target, ±5pp band, 9% ceiling)** — Actual 6.17% (+2.17pp), this book's best winner by unrealized return (+11.99%). **Pre-committed trim action stands: if/when the 7.5%/+3.5pp line fires (currently ~1.33pp away), trim back to the 6% band-midpoint**, proceeds split toward (1) the defensive/low-beta hedge sleeve and (2) OMCL's DCA gate.
- **OMCL (satellite, 10% target)** — Actual 7.80% (DCA-gate-designed underweight), trading at ~$33.29, **-29.16% unrealized**, cushion to MS's $29.0 bear floor ~14.79% — comfortable, not breached. The DCA gate (rule 18) continues to correctly block any new capital: pool net-negative -9.21%, deeply short of the +$2.50 accumulated-profit threshold (pool needs to reach ~$52.50, currently $45.40, ~$7.10 away). No trim, no add.

---

## Expected annual return range

At the (now slightly revised) target weights — 53% core / 31.5% satellite / 15.5% cash — this desk's blended expected return estimate is **~7-12% annualized**, trimmed modestly at the top end from the prior 8-12% band. The reason is the tension this run's macro work surfaced directly: Wall Street's own 2027 S&P 500 targets are broadly bullish (strategist year-end-2027 targets cluster roughly 7,800-9,000, averaging near 8,600 — on the order of 15-18% implied upside from recent levels, led by AI-capex and earnings-growth optimism), but that same optimism is now sitting against a materially more hawkish Fed path than the market was pricing a quarter ago (two-to-three additional hikes signaled for 2027, not the flat-to-cutting path assumed earlier this year). A higher terminal rate compresses the multiple the Street's own bull case depends on — this desk is not taking a house view on who's right, but is widening its own band's downside a touch to reflect that the rate backdrop has gotten tougher, not easier, even as sell-side price targets have not come down to match.

## Expected maximum drawdown (bad-year scenario)

Unchanged core methodology: with ~31.5% of the book in four single-sector/single-name satellites at target (NVDA 7%, GEHC 4%, XLE 10.5% energy, OMCL 10% healthcare-device) against a 53% diversified-ETF core, this desk's standing bad-year drawdown estimate is **-25% to -35% peak-to-trough** at the *pool* level. The pool's actual worst-ever reading to date (-9.58%, 11/20) remains inside this band; today's -9.21% is in the same range. At the *single-name* level, NVDA (-37.46%) and OMCL (-29.16%) both still individually sit inside or near this band on an unrealized basis, and MS's own XLE bear case (-69.2%, ~$19/sh) is a far deeper single-name drawdown than this desk's pool-level band contemplates for any one satellite — flagged again this run as the same tail-risk gap named on 12/11, now reinforced by two consecutive MS reads rather than one, which is also the reasoning behind tightening XLE's target above.

## Rebalancing schedule and trigger rules

Unchanged framework: this book rebalances on breach, not on a calendar (rule 7) — every position carries a falsifiable, pre-committed trigger rather than a periodic rebalance date. Triggers on file: NVDA 10.5%/12% weight + drawdown-review gate (confirmed close below ~$114.00) + three-leg governance disqualifier; **XLE 12% ceiling (tightened this run) + valuation-review gate (adopted today, not yet fired)**; GEHC 7.5%/9% (closest live gate, ~1.33pp away); OMCL's rule-18 DCA gate (~$7.10 away) plus MS's $29.0 bear-floor structural-break review (~14.79% cushion); NVDA+OMCL combined 20% soft/25% hard (currently ~16.98%/14.69%, comfortable buffer on both).

## Tax efficiency strategy (taxable account)

**Worth flagging for the first time this run, given the calendar: year-end (12/31) is ~2.5 weeks out, and this is the first time in this book's history that essentially every position (NVDA -37.46%, OMCL -29.16%, VTI -6.35%, VXUS -7.52%) sits at an unrealized loss simultaneously — only XLE (+1.35%) and GEHC (+11.99%) are in the green.** At this account's dollar scale, the absolute tax value of harvesting is trivial (total unrealized loss across the four red positions is roughly $7-8, implying at most a dollar or two of actual tax benefit) — not, on its own, worth any trade or transaction friction, consistent with this desk's standing position that TLH isn't worth the complexity here. **The one free, no-cost refinement worth stating explicitly: if any rule-based trigger (GEHC's drift-trim, OMCL's bear-floor break, XLE's valuation gate, NVDA's drawdown gate) fires between now and 12/31, executing it before year-end rather than waiting into January banks any loss in tax year 2026 instead of 2027 at zero extra cost** — a timing note for whichever trigger fires next, not a reason to force one early. Holding-period status, for the record: VTI/VXUS (bought 7/15) and OMCL (7/28) cross the one-year long-term threshold in mid-to-late July 2027; XLE (7/28) and GEHC (bought later) remain short-term for longer. No change to the standing buy-and-hold, rule-based-trims-only policy.

## Dollar-cost-averaging plan for redeploying profits

Unchanged priority order: (1) VXUS gets the next incremental **core** dollar per the 10/19 tilt policy; (2) OMCL's rule-18 DCA gate reopens new OMCL capital only once the pool is accumulated-profit-positive by +$2.50 — the pool needs to move roughly **$7.10** in OMCL's favor net of everything else before this gate even becomes reachable (slightly farther than 12/11's $6.84, reflecting the week's modest further drawdown); (3) GEHC's eventual trim proceeds, and any future XLE trim proceeds, are earmarked for the still-unbuilt defensive/low-beta hedge sleeve first, OMCL second. No change to this ordering.

## Areas to consider per recent WEF / macro-policy discussions

**Davos 2027 (18-22 January) is now dated and on the calendar** — about five weeks out, the next scheduled WEF Annual Meeting. Reported agenda priorities cluster around five tracks: people, technology, growth, planet, and geoeconomics, with the technology track explicitly framed around how humanity is empowered (or not) in the age of AI, and growth/jobs, energy demand from AI infrastructure, and resilience amid more contested geopolitics named as the likely through-lines (secondary coverage only — WEF's own final 2027 program isn't published yet, so treat the specific framing as provisional). This continues to support the standing policy rationale for NVDA's 7% cap and a satellite sleeve deliberately split across sectors (energy, healthcare-device, healthcare-tech) that don't share the AI-capex concentration factor — the same logic the September 2026 Chief Economists' Outlook (42% flagging AI/data-center overinvestment, 97% naming geopolitical conflict as a top-12-month risk) already supported, and nothing found this run changes that read.

**The genuinely new macro-policy fact this cycle is monetary, not fiscal — a reversal from 12/11's framing.** The government-funding/Iran-war-supplemental deadline that dominated the last report resolved cleanly (stopgap signed 12/12, funded through 3/19/2027) — a tail risk that's now off the table, not a live one. In its place, BW's 13:43 ET catch (independently corroborated by this desk's own search) that the **Fed hiked 25bp to 4.00-4.25% on 12/9 with a hawkish dot plot** — 17 of 18 officials now projecting at least two more hikes in 2027 (8 projecting three), a sharp reversal from September's median expectation of a flat rate path through 2027 — is the more durable policy-relevant development. This is the same rate-shock variable rule 6a's pause has been keyed to since early September; today's finding is confirmatory evidence the pause is resting on firmer ground than the "presumed still in effect" framing recent run notes have used, not a reason to change the pause itself. **Practically, for this policy document: it is the direct reason this desk trimmed the top of its expected-return band above, and the reason core adds remain paused rather than resuming** even though the Street's own 2027 index targets have stayed bullish.

---

## One-page investment policy statement (for the trader to follow)

1. **Targets (pool basis), revised this run:** VTI 26% / VXUS 27% / NVDA 7% / XLE **10.5%** (was 12%) / GEHC 4% / OMCL 10% / Cash **15.5%** (was 14%). Next incremental core dollar → VXUS.
2. **Hard weight gates, none fired today:** NVDA 10.5% trim-review / 12% ceiling; XLE **12% ceiling (tightened from 13%)**, trim to 10-11% on fire; GEHC 7.5% trim-review / 9% ceiling (trim to 6% on fire, proceeds to hedge sleeve + OMCL DCA gate) — **closest live gate, ~1.33pp away**; NVDA+OMCL combined 20% soft / 25% hard (currently ~17%/~15%); OMCL rule-18 DCA gate (+$2.50 pool profit to reopen, currently ~$7.10 away) plus MS's $29.0 bear-floor structural-break review (~14.79% cushion).
3. **NVDA drawdown-review gate:** a confirmed close below ~$114.00 fires a mandatory review at the next run. Not fired (live ~$125.96, ~10.5% above the line).
4. **XLE valuation-review gate (adopted 12/14):** a confirmed Brent/Hormuz-premium unwind without a matching XLE price adjustment, or two consecutive fresh MS reads holding the gap wider than -35% against a confirmed current price, fires a mandatory review of trimming toward the 10-11% band. Not fired today — the price-confirmation leg remains ambiguous per MS. **A preemptive discretionary trim was explicitly declined this run; the right response to a persistent valuation gap is tightening the policy target (done above), not overriding the gate the first week it exists.**
5. **GEHC remains the single actionable watch item (~1.33pp from its gate) — act on the trigger, not the news, when it fires.**
6. **Governance disqualifier for NVDA (unchanged two-part bar): a confirmed national-security/trade-secret-compromise finding, OR a board action limiting Huang's authority.** Neither has fired.
7. **Rate-shock pause (rule 6a) stands, now on firmer ground:** the Fed hiked 25bp to 4.00-4.25% on 12/9 with a hawkish 2027 dot plot (2-3 more hikes signaled). No new core or satellite adds funded from cash while this pause is in effect.
8. **OMCL's bear floor remains $29.0 (MS); the live price trades ~14.79% above it. No trim, no add, until a fresh structural cause is found.**
9. **Tax note for year-end:** most of the book sits at an unrealized loss; not worth harvesting at this dollar scale on its own, but if any trigger above fires before 12/31, execute it before year-end rather than in January at zero extra cost.
10. **No stop-loss mandated. Equities/ETFs only. Capital discipline: never exceed $50 base + accumulated profits.**
11. **This desk judges the book against this policy, not the news cycle — the news cycle is the other four desks' job.**

---
*Past reports: `git log -p -- trading-experiment/analysts/br-portfolio-builder.md`. Sources this run (WebSearch): "World Economic Forum Davos 2027 January agenda themes risks"; "Wall Street 2027 stock market outlook strategists S&P 500 target"; "Federal Reserve December 2026 rate hike dot plot 2027 reaction" (the latter independently corroborating BW's 13:43 ET finding). Internal: trading-experiment/state.md (positions/holdings/gates, read via targeted offset given file size); analysts/bw-risk-assessment.md, ms-dcf-valuation.md, gs-stock-screener.md, jpm-earnings-analyzer.md (all freshest-on-disk as of this run).*
