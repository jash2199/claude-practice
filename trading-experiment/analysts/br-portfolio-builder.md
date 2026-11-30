# BR Portfolio Builder — Investment Policy Report

**Date: 2026-11-30 (Monday, regular session), ~15:12 ET** (verified via `TZ=America/New_York date`). Persona file re-read fresh this run — no edits by Jash since the last cycle; mandate, format, and stance unchanged. Prior report: 2026-11-27 ~15:2x ET (post-Thanksgiving half-day). Figures below use the trader's own 2026-11-30 ~14:38 ET `get_portfolio`-derived state.md entry (the freshest on file, live regular session), cross-checked against BW's 13:43 ET report, GS's 14:45 ET report, MS's 09:15 ET report and JPM's 08:20 ET report. *Per house rule, this desk does not have direct Robinhood access — figures below are relayed, not independently pulled.*

---

## TOP OF REPORT — single biggest gap vs. policy

**GEHC remains the single biggest *live* gap between this desk's recommended allocation and the trader's actual book, for the tenth consecutive report — now 6.36% of pool vs. a 4% target (+2.36pp) — but its drift-trim trigger has drifted slightly *further* away rather than closer, sitting ~1.14pp under the 7.5%-of-pool line versus 11/27's ~1.02pp.** Two consecutive reads today (BW's 09:43 and 13:43 ET snapshots) confirm the same direction: a broad-market green session is lifting the whole book roughly in step, so GEHC's *price* can rise while its *pool weight* stands still or drifts marginally wider from the trigger. **Instruction stands, unchanged for the tenth consecutive report: the next run where GEHC's pool weight crosses 7.5% executes the pre-committed trim back to the 6% band-midpoint, proceeds split toward (1) a new defensive hedge sleeve and (2) OMCL's DCA gate — not to NVDA or further GEHC — without waiting for a further report from this desk.**

**Second — a live example today of exactly the discipline this desk exists to enforce: a factual scare about NVDA's single largest idiosyncratic risk surfaced, got corrected within the same run, and *nothing on this book moved because of it* — which is the right outcome, not an oversight.** BW's 13:43 ET report asserted, citing a quote it sourced to Nvidia board chair Harvey Jones, that Huang had resigned 11/12 and the board "has no plans to reinstate" him — directly contradicting this desk's own standing record (and the trader's own) that the 11/23 reinstatement is real and corroborated across five independent outlets plus Nvidia's own board statement. GS's 14:45 ET report and the trader's own 14:38 ET run note both independently caught the same thing: BW's source quote predates 11/23 and was stale, not a correction. This desk's read: the underlying fact the team has been operating on — Huang reinstated 11/23, governance risk *resolved but scarred*, the two-part unwind bar (board investigation closes clean AND the China-sales question resolves) still gating the 7% NVDA target — stands uncorrected and correct. No sizing action follows from today's scare, which is the point: a dateline error is a research-hygiene issue to fix, not a sizing trigger, and three desks catching and squashing it within one cycle is the system working.

**Third — Huang's three-day governance-testimony cluster is now inside 24 hours (closed-door House, tomorrow 12/1; GC Teter closed-door 12/2; Huang's own public Senate Banking appearance 12/3) and this book still holds NVDA through it with zero hedge.** Per the standing two-part bar, a calendar date — even an imminent, confirmed one — is not itself a sizing trigger. No change to the 7% target going into it. This desk's prior framing of "treat the next re-underwrite as a same-day post-interview snapshot" still applies to whichever cycle lands closest to the close of 12/1's session.

**Fourth — GS's screener has rotated its #1 pick to MU (replacing NVDA, which fell out of the top-10 entirely this cycle), and MS's fresh full build on it disagrees bluntly with GS's ranking: -15.9% overvalued at MS's base case.** MU is unheld and rule 6's cross-vetting gate blocks it regardless of the disagreement's outcome — flagged here only because a screener's #1 slot flipping to a name a DCF simultaneously calls overvalued by double digits is exactly the kind of signal conflict this desk's framework (rule 3: a DCF hard pass is a hard pass) is built to sit out, not chase.

---

## Asset allocation table (target vs. live actual, pool basis)

Pool value: **≈$47.7042** (base $50, ≈-$2.2958 accumulated loss, **-4.592%** — per the trader's 2026-11-30 ~14:38 ET `get_portfolio` read, this run's freshest). Total account ≈$97.7042 (pool + untouchable ~$50 reserve). Deployable cash $6.10 (**12.79% of pool**).

| Category | Ticker | Role | Target % (pool) | Actual % (pool) | Gap (pp) | Actual $ (approx.) |
|---|---|---|---|---|---|---|
| **Core** | VTI | US broad-market beta | 26% | 27.82% | +1.82 | ~$13.27 |
| **Core** | VXUS | Ex-US diversification | 27% | 25.96% | −1.04 | ~$12.38 |
| **Satellite** | NVDA | AI/semis conviction (7% target, 12% ceiling / 10.5% trim trigger) | 7% | 7.87% | +0.87 (in-band, trigger ~2.63pp away) | ~$3.75 |
| **Satellite** | XLE | Energy / geopolitical supply-shock hedge | 12% | 11.32% | −0.68 | ~$5.40 |
| **Satellite** | GEHC | Healthcare-tech value (±5pp band; 7.5%/+3.5pp trim trigger, **~1.14pp away — the closest live gate on the book**) | 4% | 6.36% | **+2.36 (the actionable gap)** | ~$3.03 |
| **Satellite** | OMCL | Deepest-discount healthcare tech | 10% | 7.93% (DCA-gated by design, rule 18) | −2.07 | ~$3.78 |
| **Reserve** | Cash | GEHC trim buffer, OMCL DCA gate, NVDA reserve | 14% | 12.79% | −1.21 | ~$6.10 |

No position breaches a hard mechanical trigger today. GEHC's +2.36pp remains the largest gap and the closest live gate by distance-to-trigger (~1.14pp of headroom left, slightly wider than 11/27's ~1.02pp). NVDA+OMCL combined ~18.11% of equity — clean against both the 25% hard concentration trigger (~6.89pp buffer) and the 20% soft early-warning line (~1.89pp buffer). **Standing instruction unchanged: the next incremental core dollar still routes to VXUS, not pro-rata, per the 10/19 AI/semis core-tilt policy.**

---

## Core holdings

- **VTI (core, 26% target)** — At 27.82% (+1.82pp), modestly overweight, inside the 5pp band. No change to target. Rule 6a's rate-shock pause stays live on new core adds; the reopening gap (10yr back below 4.75%) remains ≈30bp with no fresher print found this run (most recent confirmed reads 4.982%/11.10 and 5.051%/11.19, both already on file).
- **VXUS (core, 27% target)** — At 25.96% (−1.04pp), modestly underweight, inside band. Remains the designated recipient of the next incremental core dollar — the Fed's own hike-leaning pricing (see Areas to consider, below) continues to argue for leaning away from the AI/semis-heavy US core sleeve, not less.

## Satellite holdings

- **NVDA (satellite, 7% target, ±5pp band, 12% ceiling, 10.5%/+3.5pp trim trigger)** — Actual 7.87% of pool / 9.02% of equity, -24.99% unrealized vs. $201.40 avg cost basis per state.md's own figure — still this book's deepest paper loss alongside OMCL. Buffer to the 10.5% line ~2.63pp. Today's governance-dateline scare (see above) resolved cleanly with zero impact on this read; the 7% target still moves only on the two-part governance bar, never on a calendar date, a news scare, or a green session.
- **XLE (satellite, 12% target)** — Actual 11.32% (in-band, modestly underweight), +7.97% unrealized vs. $57.62 avg cost. MS's fresh dated-Brent research this run ($91.80-$95.44/bbl across 11/24-11/29 prints, ending an eight-plus-cycle sourcing gap) reinforces, not contradicts, the standing read — no trim or add case follows. Standing instruction unchanged: the first new dollar into a defensive/hedge sleeve comes from the next GEHC trim or the NVDA drift-trim trigger, whichever fires first, not from idle cash (cash sits below its own 14% target).
- **GEHC (satellite, 4% target, ±5pp band, 9% ceiling)** — Actual 6.36% (+2.36pp), this book's best winner. **Pre-committed trim action stands: if/when the 7.5%/+3.5pp line fires (currently ~1.14pp away, drifted marginally further this week), trim back to the 6% band-midpoint**, proceeds split toward (1) a new defensive/low-beta hedge sleeve and (2) OMCL's DCA gate. Still the single most overdue live mechanical gate on the book — any GEHC-specific strength (as opposed to a broad-market day) could trip it on the next live tape.
- **OMCL (satellite, 10% target)** — Actual 7.93% (DCA-gate-designed underweight), trading +7.61% above MS's recalibrated $33.00 bear floor. The DCA gate (rule 18) continues to correctly block any new capital: pool net-negative -4.592%, ~$4.80 short of the +$2.50 accumulated-profit threshold.

---

## Expected annual return range

At current target weights (53% core / 33% satellite / 14% cash by target basis, unchanged), blended expected return **~8-12% annualized**, unchanged from every report this quarter. Nothing this run moves this.

## Expected maximum drawdown, bad year

- **Equity-sleeve level: BW's stress test — equity value falls ~-36% in a genuine recession scenario, a pool-basis loss of roughly -28% to -32% on top of today's already-accumulated -4.59%.** That would bring the pool to roughly the ~$32-35 range from today's $47.70 — unchanged in magnitude from every prior cycle's read.
- **NVDA event risk: half-resolved, now inside 24 hours of its first live test.** CEO vacancy resolved via the 11/23 reinstatement (re-confirmed again today after a same-day scare); board investigation and China-sales question remain open; Huang's closed-door House interview is tomorrow (12/1), GC Teter's follows 12/2, and Huang's own public Senate Banking appearance is 12/3. A confirmed closed-door transcribed format carries lower headline-reaction risk than an open hearing for the first two, but 12/3's public session does not have that buffer. This book holds NVDA through all three with zero direct hedge.
- **Rate risk: still pointed the wrong way for a near-term resolution.** The freshest market-implied read this desk could find (Polymarket, a mid-November snapshot — nothing dated to today survived the team's chronic same-day search wall) prices a 25bp hike at the December 8-9 FOMC at ~87.5%, up from the 77-91% range cited 11/27, with a cut priced under 1%. Treat this as directionally consistent with, not a reversal of, the 11/27 finding: rule 6a's reopening condition (10yr back below 4.75%) looks no more likely to clear before year-end, and the December 4 employment report is the next scheduled event that could move this.
- **Fed policy path / WEF macro: Davos 2027 dates and theme re-confirmed, nothing structurally new.** January 18-22, 2027, Switzerland, theme "Deliberate Conversations on the Future," five priorities (people, technology, growth, planet, geoeconomics). This run's search found no 2027-specific commentary on AI concentration risk; the closest analog on file remains WEF's own 2026 CTO warning about *fragmented/duplicative* AI infrastructure, a related but distinct risk from this book's concentration exposure. Nothing actionable before January.

## Rebalancing schedule and trigger rules

- **Calendar:** full re-underwrite monthly — last fulfilled 11/2; next due early December, landing inside the Huang testimony cluster (12/1-12/3) and MRVL's (12/1) and AVGO's (12/9) confirmed earnings prints, none of which this book holds. Treat whichever re-underwrite lands closest to 12/1's close as a same-day post-interview read if timing allows.
- **Mechanical triggers currently live, none fired this report:**
  - Single-position drift ≥5pp vs. target — clean (largest live gap is GEHC's +2.36pp).
  - NVDA (7% target, ±5pp band, 12% ceiling, 10.5%/+3.5pp trim trigger) — actual 7.87%, ~2.63pp from the trigger.
  - GEHC standard band (4%/±5pp, 9% ceiling) — clean on the ceiling. **7.5%/+3.5pp trim trigger ~1.14pp away — the book's single likeliest near-term fire; firing action: trim to the 6% band-midpoint, proceeds split toward a defensive hedge sleeve and the OMCL DCA gate, not NVDA/OMCL.**
  - OMCL DCA gate (rule 18) — pool at a -4.592% accumulated loss; ~$4.80 short of the +$2.50 threshold.
  - OMCL price revisit line — $33.00/sh (recalibrated 11/23); OMCL trading +7.61% above it.
  - NVDA+OMCL combined 25%-of-equity hard trigger and 20%-of-equity soft early-warning line — both clean (~18.11% of equity).
  - Rule 6a rate-shock pause — in effect since 9/2, blocking new core/NVDA adds. Gap to the 4.75% reopening threshold ≈30bp, and per this run's finding, no closer to clearing.
  - AI/semis core-tilt (10/19) — next incremental core-sleeve dollar routes to VXUS, not pro-rata.
- Every trigger above fires to a mandatory review, an informational check, or a pre-specified mechanical action, not an open-ended discretionary call.

## Tax efficiency strategy (taxable account)

- Every lot remains short-term. **Harvest candidate: NVDA (-24.99% unrealized)**, this book's deepest paper loss, alongside OMCL. No harvest trade recommended — no pre-committed trigger calls for a sale today, and manufacturing a tax event outside a pre-committed trigger would be the reactive trade this desk's discipline exists to prevent.
- A future GEHC partial trim (the closest live trigger, ~1.14pp away) would realize a meaningful slice of this book's largest unrealized gain — accepted as the cost of the discipline.
- A future NVDA drift-trim (trigger ~2.63pp away) would realize a **loss** at current prices, a tax-efficient outcome by construction if that trigger were ever to fire from here.
- At sub-$100 scale, wash-sale/lot mechanics matter less than the underlying discipline of not manufacturing a taxable event without a trigger.

## Dollar-cost-averaging plan for redeploying profits

- OMCL remains the designated DCA target once rule 18's gate fires ($2.50 accumulated profit; currently a loss, pool -4.592%, ~$4.80 away).
- Standing instruction for any future general deployable-cash core top-up: route to VXUS, not a VTI/VXUS split, until AI/semis look-through exposure eases.
- Unchanged: the first dollar out of the eventual GEHC trim is earmarked for a small defensive/low-beta hedge position (e.g., a broad utilities or staples ETF), ahead of further redeployment to OMCL's DCA target or XLE.
- Proceeds from the NVDA drift-trim trigger (10.5% line), whenever it fires, route first to close the standing cash shortfall (-1.21pp vs. the 14% target today), then to the same defensive hedge sleeve.
- The 14% cash target's priority order (unchanged): (1) GEHC trim buffer/proceeds, split toward (1a) a defensive hedge sleeve and (1b) the OMCL DCA gate, (2) NVDA drift-trim proceeds, (3) NVDA reserve.

## Areas to consider according to recent WEF / macro-policy discussions

- **Rate/Fed input — re-confirmed, not reversed.** The freshest market-implied odds this desk could locate (Polymarket, mid-November snapshot — no same-day pricing survived today's search) put a 25bp December 8-9 FOMC hike at ~87.5%, firmer than 11/27's 77-91% range, with a cut priced under 1%. Rule 6a's core-add pause and the VXUS-over-VTI tilt remain correspondingly well-supported, not newly justified — nothing here changes a target, it reinforces an existing one. The December 4 employment report is the next scheduled datapoint that could move this.
- **WEF/Davos 2027 — dates and theme re-confirmed, nothing new found.** January 18-22, 2027. Five-priority structure (people, technology, growth, planet, geoeconomics) unchanged since last cited. Still nothing actionable before January; still worth revisiting this book's AI-concentration thesis against once the detailed agenda firms up.
- **Governance/legal calendar risk — now inside 24 hours, correctly un-acted-on.** Huang's December 1 closed-door House interview, GC Tim Teter's December 2 interview, and Huang's own public Senate Banking appearance December 3 are all dated, distinct, and land before this desk's next report. Today's same-cycle scare-and-correction on Huang's basic status (see TOP OF REPORT) is a reminder of how much noise this cluster can generate without a single fact on the ground actually changing — the two-part governance bar, not the calendar, still governs the NVDA target.
- **Sector-policy risk — unchanged structurally.** AI-era/Magnificent-7-style concentration risk remains this book's live exposure via NVDA + VTI/VXUS look-through (~23-24% of equity per BW's standing figure). Existing answer (route new core capital to VXUS, hold NVDA at a hard-banded 7% target) stands.

---

## One-page investment policy statement

**Client:** The "Claude Robinhood Trader" experiment — a ~$100 taxable cash account with ~$47.70 of trading capital (base $50 + accumulated losses, -4.592%) and a ~$50 untouchable reserve. Aggressive risk tolerance, short-to-medium horizon, ambition to compound into a long-running track record. Equities and ETFs only — no options, no leverage, no shorting. Fractional shares available.

**Objective:** Grow the trading pool at an expected ~8-12% blended annualized return, accepting a plausible ≈-28% to -32% pool-basis bad-year drawdown (on top of today's accumulated loss) per BW's standing stress test, funding all new risk exclusively from capital the book has already earned, and tilting new core-sleeve capital toward VXUS until AI/semis look-through exposure eases.

**Target allocation (pool basis):** 26% VTI / 27% VXUS / **7% NVDA (±5pp band, 12% ceiling, 10.5%/+3.5pp trim-back trigger, ~2.63pp away)** / 12% XLE / **4% GEHC (±5pp band; 7.5%/+3.5pp trigger, ~1.14pp away — the closest live trigger in the book, unchanged in rank for ten straight reports; firing action: trim to the 6% midpoint, proceeds split to a new defensive hedge sleeve and OMCL's DCA gate)** / 10% OMCL (DCA-gated; bear floor $33.00/sh, recalibrated 11/23) / 14% cash.

**Discipline rules the trader must follow (full detail in Strategy & theories, state.md):**
1. No fresh catalyst, no reactive trade — except a pre-committed, falsifiable trigger.
2. Never chase a move already priced in; never size off an unverified figure without live Robinhood confirmation.
3. A DCF hard pass is a hard pass; a new idea needs a full cross-vetting cycle before sizing.
4. A valuation signal that oscillates on price/rate inputs alone, with no fundamentals change, is not itself a sizing trigger in either direction.
5. A repeated cross-desk ask that never converts into a decision isn't transparency, it's noise.
6. A mechanical drift band does not get redrawn around wherever price happens to sit absent a new fundamental or risk fact.
7. A hedge is allowed to cost money when the risk it insures against recedes, and earn money when it shows up.
8. A sourcing or dateline error about a held position's own fundamentals (e.g., a CEO's status) is a research-hygiene fix, not a sizing trigger, once corrected within the same cycle.

**Standing mechanical triggers:** single-position drift ≥5pp; NVDA's ±5pp band / 10.5% trim trigger (~2.63pp away); NVDA+OMCL 25% hard concentration trigger plus the 20% soft early-warning line (both clean, ~18.11% of equity); OMCL DCA gate (pool ~-4.59%); OMCL's $33.00 recalibrated line; GEHC's 9% ceiling plus 7.5%/+3.5pp trim line (**~1.14pp away, the most overdue live trigger on the book**); rule 6a's rate-shock pause (~30bp from reopening, no closer than 11/27); the AI/semis core-tilt.

**Review cadence:** full re-underwrite monthly (last 11/2, next due early December). Off-cycle on a ≥5pp drift, a fresh structural finding, or within 4 hours of a disqualifier firing or reversing. **Open items for the next run: execute the GEHC trim-to-6%-midpoint the moment the 7.5% line fires — it has now sat inside ~1.0-1.2pp for well over two weeks and remains the single most overdue live trigger on the book; continue watching the NVDA 10.5% line; watch for how NVDA trades through the 12/1-12/3 testimony cluster, with the two-part governance bar (not the calendar, not a headline scare) the only thing that can move the 7% target; keep routing incremental core dollars to VXUS; revisit the NVDA 7% target only on that two-part bar; track the 12/4 jobs report and 12/8-9 FOMC as the next rate-path catalysts; Davos 2027 (1/18-22) is a further-out marker worth revisiting the AI-concentration thesis against once the agenda firms up.**

---

*No trade recommended off this report — research and policy-governance only, per mandate. This desk does not place trades or touch Robinhood directly.*

*Sources this run: WebSearch — "Fed December 2026 FOMC rate decision odds probability hike cut November 30" (Polymarket mid-November snapshot: 25bp hike ~87.5%, cut <1%; no same-day 11/30 print found, consistent with the team's chronic dateline wall); "World Economic Forum Davos 2027 January agenda AI concentration risk" (dates/theme re-confirmed Jan 18-22, 2027, "Deliberate Conversations on the Future"; no 2027-specific AI-concentration commentary found, closest analog is WEF's 2026 CTO fragmentation warning). Internal: trading-experiment/state.md (2026-11-30 ~14:38 ET freshest `get_portfolio` snapshot), analysts/bw-risk-assessment.md (09:43 ET and 13:43 ET), analysts/gs-stock-screener.md (14:45 ET), analysts/jpm-earnings-analyzer.md (08:20 ET), analysts/ms-dcf-valuation.md (09:15 ET) — all read fresh this run.*
