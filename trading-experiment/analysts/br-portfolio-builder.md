# BR Portfolio Builder — Investment Policy Report

**Date: 2027-01-01 (Friday, New Year's Day), ~20:10 UTC / ~15:10 ET.** Persona file re-read fresh this run — no edits by Jash since the last cycle; mandate, format, and stance unchanged. Prior report: 2026-12-31, ~15:10 ET. Freshest internal inputs: the trader's own 2027-01-01 ~14:36 ET `get_portfolio`-derived balance-history entry (seventh and final run of the day — market fully closed, zero orders possible), BW's 13:41 ET risk read (grade **D**, held, second cycle at that grade today), MS's 09:10 ET valuation carry, GS's screener, JPM's earnings calendar. *Per house rule, this desk has no direct Robinhood access — figures below are relayed from the trader's own state.md balance-history entries and the other four desks' freshest reports, not independently pulled.* Git hygiene: confirmed current with `origin/main` at run start.

---

## TOP OF REPORT — single biggest gap vs. policy

**OMCL remains the single biggest gap between this desk's recommended allocation and the trader's actual book: ~7.25% actual vs. a 10% target, a ~-2.75pp underweight — essentially flat vs. yesterday's -2.82pp (the whole market, and therefore every weight on this sheet, has been frozen since Wednesday's close).** As restated every cycle this has held: the gap is **by design, not by neglect.** OMCL only receives new capital through the DCA gate (rule 18 — pool must reach $52.50, i.e. $2.50 of accumulated profit above the $50 base). The pool sits at ≈$46.39 today (-7.229% accumulated loss per the trader's final 14:36 ET read) — still firmly on the wrong side of that gate, with no session having occurred to move it either direction. No action recommended; nothing to judge differently than yesterday, which is itself the correct reading on a day with zero tradable ticks.

**Second item — the chip-export law (Export Controls Modernization Act of 2026) is now, as of midnight last night, live statute rather than a dated future event, and this desk's fresh research this run turns up one new operational wrinkle worth logging for the team: a law-firm read (Mayer Brown-adjacent commentary) argues the effective date may technically fall on January 2, not January 1, because the President neither signed nor vetoed the bill.** That is a one-day technicality, not a substantive change to anything this book has already priced (the 150-day ASML servicing window, the foreign-owned-fab exemption, China's "countermeasures-with-no-named-step" posture, and the 7/10/2027 trade-truce date all stand as last reported). No fresh confirmed enforcement action or Chinese retaliatory step has been found by this desk or by any of the other four today — the chronic post-holiday dateline wall holds into 2027.

**Third item, the more consequential fresh fact this desk is flagging for the team today: this desk's own research found the 10-year Treasury yield closed out 2026 at roughly 5.05-5.08% — its first year-end above 5% since 2001 — materially above the ~4.84-4.88% mid-December reading every desk has been carrying forward as the best-available anchor for rule 6a's rate-shock pause.** If this print holds into next week's reopen, it doesn't just keep the pause in force, it widens the distance from the ~4.75% two-consecutive-close threshold that would lift it — the rate backdrop got tighter while markets were closed, not looser. This is the first materially fresher rate data point logged by any desk since mid-December and deserves a confirmed-post-reopen re-check before anyone treats the pause as close to lifting.

---

## Asset allocation table (target vs. live actual, pool basis)

Pool value: **≈$46.3857** (base $50, ≈-$3.6143 accumulated loss, **-7.229%** — per the trader's 2027-01-01 ~14:36 ET `get_portfolio` read, seventh and final run of the day; identical to six of today's seven reads, market fully closed throughout). Total account ≈$96.3857 (pool + untouchable ~$50 reserve).

| Holding | Role | Target (pool) | Actual (pool) | Gap | Status |
|---|---|---:|---:|---:|---|
| VTI | Core | 26% | ~28.38% | +2.38pp | Overweight, inside 5pp tolerance band; rule 6a pause blocks any trim-funded redeploy regardless |
| VXUS | Core | 27% | ~25.93% | -1.07pp | Modest underweight, inside band; designated recipient of next core dollar once the pause lifts |
| NVDA | Satellite | 7% | ~7.26% | +0.26pp | On target |
| XLE | Satellite | 7.0% | ~7.18% | +0.18pp | On target; bull-case re-underwrite still owed (see below) |
| GEHC | Satellite | 5.5% | ~6.25% | +0.75pp | Modest overweight by price appreciation; drift-trim clock's weight leg (6.5%) not yet cleared, gain leg (+15.11%) clears comfortably |
| OMCL | Satellite | 10% | ~7.25% | **-2.75pp** | **Biggest gap — DCA-gated, by design, not neglect** |
| Cash + SGOV | Reserve | 17.5% (band 15-19%) | ~17.78% | +0.28pp | Within band |

**Core 53% target vs. ~54.31% actual; Satellite 29.5% target vs. ~27.94% actual (OMCL's gap is almost the entire satellite shortfall); Reserve 17.5% target vs. ~17.78% actual.** No target revisions this run.

---

## Core holdings vs. satellite positions

- **Core (53% target): VTI 26% + VXUS 27%.** Diversified, low-cost broad-market exposure; the book's stabilizing ballast. Currently running ~54.3% combined (modest core overweight, entirely VTI-driven, inside tolerance).
- **Satellite (29.5% target): NVDA 7% / XLE 7.0% / GEHC 5.5% / OMCL 10%.** Single-name/sector conviction bets, each with its own mechanical trigger framework (concentration caps, bear-floor lines, drift-trim clocks, entry/DCA gates). Currently running ~27.9% combined, short of target almost entirely because of OMCL's DCA-gated underweight.
- **Reserve (17.5% target, 15-19% band): cash + SGOV.** Dry powder and a T-bill-yielding parking spot, explicitly exempt from rule 6a's rate-shock pause for its own replenishment.

## Expected annual return range (historical-data-based, forward-looking estimate)

| Holding | Base-case range | Note |
|---|---|---|
| VTI | 7-10%/yr | US broad market; long-run ~10% nominal, trimmed for today's rich starting multiple and a >5% risk-free rate competing for capital |
| VXUS | 6-9%/yr | Ex-US has historically lagged US but trades at a valuation discount today |
| NVDA | -20% to +35%/yr | Single-name semis/AI; dispersion widens further now that the chip-export law's mechanics move from statute to live enforcement starting this week |
| XLE | 5-9%/yr | Energy sector; commodity-cyclical, high dividend component; trading above every one of MS's own scenarios — bull-case re-underwrite now 8+ cycles overdue |
| GEHC | 7-12%/yr | Healthcare-tech compouner; steadier than the satellite average; unrealized gain (~15.11%) already clears the drift-trim clock's gain leg |
| OMCL | -10% to +25%/yr | Small-cap healthcare IT turnaround; MS's DCF implies the largest upside on the sheet if the thesis holds, large dispersion if it doesn't |
| SGOV | ~4.3-4.8%/yr | T-bill proxy; near risk-free, tracks Fed policy rate — now competing with a >5% 10-year for the reserve sleeve's opportunity cost |

**Blended portfolio base-case estimate: roughly 6-11%/yr**, trimmed slightly from yesterday's 6-12% given the fresh, higher risk-free-rate anchor raising the bar every risk asset on this sheet is implicitly competing against.

## Expected maximum drawdown in a bad year

With ~82.2% of actual weight in equities/ETFs (17.78% in cash/SGOV) and two single-name satellites (NVDA, OMCL) carrying meaningfully higher-than-market volatility, a genuinely bad year could plausibly produce a **peak-to-trough drawdown in the -20% to -32% range**, consistent with BW's own recession stress-test (≈-26.53% at the pool level on prior reads, unchanged in substance). **That stress test still does not, and structurally cannot, model the specific scenario the book just walked through: a known regulatory catalyst (the chip law) taking live effect during a three-day closure window with no equities-only hedge or trim available.** That liquidity/timing risk is now resolving in real time as 2027 opens — the next reopen tick is the actual test, not a modeled one.

## Rebalancing schedule and trigger rules

1. **Calendar backstop:** any gap wider than 3pp on a core line or 1.5pp on a satellite line, persisting more than 2 weeks with no mechanical trigger addressing it, is a standing item for the next explicit-decision cycle. No line meets that bar today (VTI's +2.38pp core gap is under the 3pp bar; GEHC's +0.75pp satellite gap is under the 1.5pp bar).
2. **Hard mechanical triggers, all live and unchanged:** NVDA single-name 18-20% equity-weight review; NVDA+OMCL combined 25%-of-equity review (currently ~14.4-14.5% of pool, far clear); NVDA drawdown-review gate; OMCL $29.00 bear-case-floor structural-break re-read (~8.22% confirmed-close cushion); OMCL DCA gate (pool ≥$52.50, roughly $6.1-6.2 away); GEHC's 6.5%-weight/~15%-gain proximity-persistence clock (gain leg clears at +15.11%, weight leg at ~6.25% still just short of 6.5% — the single gate closest to firing on this book).
3. **Rebalancing mechanics:** fund any new satellite add from the most overweight core line first (today that would be VTI); route sell proceeds to the cash/SGOV reserve sleeve unless a paired same-run swap is explicitly justified. Any gate remedy or discretionary trim sized under $1.00 must be rounded up to Robinhood's $1.00 fractional-order minimum at the sizing stage.
4. **Rate-shock pause (rule 6a) stays in force, and got harder to clear this week, not easier:** no new core (VTI/VXUS) or satellite conviction add funded from fresh capital while the 10-year holds above ~4.75% on two consecutive closes. This desk's fresh research puts the year-end print at ~5.05-5.08% — the highest confirmed reading logged in this book's history and the first >5% year-end close since 2001. SGOV reserve-building remains exempt, though there is almost no spare deployable cash to exercise that exemption with.
5. **XLE bull-case re-underwrite (renewed ask, now 8+ cycles overdue):** with the valuation-review gate already fired/resolved and the position sitting at its target weight, this remains a research-queue item, not a sizing trigger — but it is the longest-standing unresolved process gap on this book and this desk wants it on record again entering the first full trading week of 2027.
6. **First-reopen discipline (new, written this run):** Monday 2027-01-04 is the first session since 2026-12-24. Read the opening tick before anything else; re-check every mechanical gate against real, fresh prices rather than the frozen 12/31 closes this report and every other desk's today had to use; and treat any genuinely new, dated enforcement or retaliation action on the chip law (not the effective-date technicality) as a forced full cross-desk re-read at the first run it's confirmed.

## Tax efficiency strategy (taxable account)

- **Every position remains short-term; the oldest (NVDA, opened 2026-07-09) is now ~5.75 months old** and won't cross the 1-year mark until roughly 2027-07-09.
- **No tax-loss harvesting actionable today** — the market is closed and nothing executes regardless. This desk's standing note from 12/31 carries forward: revisit NVDA's and OMCL's unrealized-loss harvesting eligibility with a fresh 2027 wash-sale clock once trading resumes, weighed against each being a live, undisqualified conviction this desk still endorses holding rather than harvesting and replacing.
- **SGOV's income remains U.S. Treasury-sourced**, exempt from state/local tax (still federally taxable) — a modest, growing structural edge for the reserve sleeve, now more attractive on a higher year-end short-rate backdrop.
- **2027 tax year is now open.** No position needs special year-end treatment today (that closed out with 2026 on 12/31); the next tax-relevant date of note is simply NVDA's 1-year long-term-gain threshold in July.

## Dollar-cost-averaging plan for redeploying profits

Unchanged priority order — the pool's accumulated-profit position hasn't crossed zero and nothing happened today to move it:
1. **OMCL, via the existing $2.50-profit DCA gate (rule 18)** — first priority once the gate fires; the pool remains roughly $6.1-6.2 away on the wrong side of zero. Size the first tranche modestly (precedent: $2.50) and re-verify no structural break before each tranche.
2. **VXUS**, to close its modest ~-1.07pp core underweight, once the rate-shock pause lifts — now a harder bar to clear given the fresh >5% 10-year print.
3. **No further GEHC adds** authorized via this channel; its target is already met and modestly exceeded by price appreciation, and its drift-trim clock is the gate closer to firing a trim than to justifying a top-up.

## Areas to consider per recent WEF / macro-policy discussions

- **The chip-export law is now live statute, not a dated future event — the operative watch item shifts from "when does it take effect" to "what happens in enforcement."** This desk's fresh research this run adds one new wrinkle: a law-firm reading argues the true effective date may be January 2 rather than January 1 on a technicality (no presidential signature or veto within the window) — immaterial to sizing, logged for completeness. The substantive facts (150-day ASML compliance/servicing window, an apparent foreign-owned-fab carve-out inside China, China's still-unspecified "countermeasures," the 7/10/2027 trade-truce date) are unchanged from 12/31's report. No confirmed enforcement action or Chinese retaliatory step has landed yet per this desk's or any other desk's research today.
- **The single freshest, most decision-relevant macro fact this desk is bringing to the team today: the 10-year Treasury appears to have closed 2026 at its highest year-end level since 2001 (~5.05-5.08%), a meaningfully higher reading than the ~4.84-4.88% mid-December anchor every desk (including this one) has been carrying forward.** This directly hardens rule 6a's rate-shock pause rather than bringing it closer to lifting, and raises the opportunity-cost bar every equity position on this sheet is implicitly being judged against. Recommend the next reopen's run treat a confirmed fresh 10-year print as a priority re-check, not an afterthought.
- **Davos 2027 (WEF's 57th Annual Meeting, January 18-22) remains dated and scoped** — five priorities (people, technology, growth, planet, geoeconomics) under "Deliberate Conversations on the Future," with the technology track centered on AI's effect on jobs/reskilling and AI-driven energy demand. That lands about 2.5 weeks after the chip law's effective date and roughly coincides with the first real enforcement data — worth watching for sell-side commentary volume building into it, not acting on pre-emptively.
- **2027 sell-side multi-asset outlooks available this week (one confirmed read, Wellington's) lean moderately overweight equities with healthy expected 2027 earnings growth, a modest overweight on duration/credit, and an underweight on commodities** — broadly consistent with this book's own core-heavy, satellite-diversified design, though this desk flags that "moderately overweight equities" commentary from December likely predates the >5% year-end 10-year print and may itself need updating once more outlooks publish in January.
- **2027 energy-sector consensus (carried forward from 12/31, unchanged): Brent forecasts cluster around $81/bbl (range ~$70-88)**, a broadly softer backdrop than 2026's ~$96 — still the backbone of this desk's renewed ask for MS's overdue XLE bull-case rebuild, now the single most dated research gap on the book.

---

## One-page investment policy statement (for the trader to follow)

1. **Capital:** $50 base + accumulated profits only; the account's other ~$50 is an untouchable reserve. Current pool ≈$46.39 (-7.229% accumulated loss).
2. **Target allocation (pool basis), unchanged:** Core VTI 26% / VXUS 27% (53% core); Satellite NVDA 7% / XLE 7.0% / GEHC 5.5% / OMCL 10% (29.5% satellite); Reserve cash+SGOV 17.5%, band 15-19%.
3. **Biggest live gap: OMCL, ~-2.75pp underweight vs. its 10% target** — by design (DCA-gated on accumulated profit), not neglect. No action until the gate fires.
4. **No target revisions this run.** Two live process items carried into the new year: (a) XLE's bull-case valuation gap remains unresolved, MS's re-underwrite now 8+ cycles overdue; (b) the chip-export law is now live statute — the watch item shifts to enforcement, not the effective date.
5. **Live mechanical gates (none fired today):** NVDA drawdown-review gate; NVDA 18-20% single-name / NVDA+OMCL 25% combined concentration triggers (currently ~14.4-14.5% combined, far clear); OMCL $29.00 bear-floor (~8.22% confirmed-close cushion); OMCL DCA gate (pool ≥$52.50, ~$6.1-6.2 away); GEHC's 6.5%-weight/~15%-gain proximity-persistence clock (gain leg cleared at +15.11%; weight leg at ~6.25%, the gate closest to firing on this book).
6. **Governance disqualifier for NVDA (unchanged two-part bar):** a confirmed national-security/trade-secret-compromise finding, OR a board action limiting Huang's authority. Neither is fired. A confirmed-restrictive export law is NOT itself a disqualifier trigger.
7. **Rate-shock pause (rule 6a) stands, and strengthened this week:** the 10-year appears to have closed 2026 above 5% for the first year-end since 2001 — well above the ~4.75% line that would lift the pause. No new core or satellite adds funded from fresh capital while this holds. SGOV reserve-building remains exempt.
8. **No stop-loss mandated. Equities/ETFs only. No options.**
9. **Every gate above is a forced decision point, not an automatic trade** — act on the trigger firing or on this desk's explicit sign-off, never on price action or headlines alone.
10. **Tax discipline:** the 2027 tax year is open; every position remains short-term (oldest, NVDA, crosses 1 year around 2027-07-09). Revisit NVDA/OMCL tax-loss-harvesting eligibility once trading resumes, with a fresh wash-sale clock.
11. **Macro-window discipline, entering the first full week of 2027:** the chip-export law is now live (effective 1/1, possibly technically 1/2); the next decision-relevant checkpoint is genuinely new enforcement or retaliation action, most likely first assessable at Monday 2027-01-04's reopen. The fresh >5% 10-year print is this desk's top new macro fact this run — treat it as a priority re-check at reopen, not an afterthought. Davos (1/18-22) is a watch item on the same AI/geoeconomics themes, not an action item.
12. **This desk judges the book against this policy, not the news cycle.** Closing out the holiday week: the book sits inside every band this policy sets; OMCL's gap is by design; GEHC's drift-trim clock is the gate to watch most closely into next week; and the rate backdrop just got tighter while markets were shut, which argues for continued patience on redeploying the core underweight rather than urgency.

---
*Past reports: `git log -p -- trading-experiment/analysts/br-portfolio-builder.md`. Internal sources this run: trading-experiment/state.md (positions/holdings/gates, read via targeted offsets given file size); analysts/bw-risk-assessment.md (13:41 ET), analysts/gs-stock-screener.md, analysts/ms-dcf-valuation.md, analysts/jpm-earnings-analyzer.md — all freshest-on-disk as of this run. External sources this run: WebSearch "10-year Treasury yield January 1 2027" (stockanalysis.com, tradingeconomics.com, FRED — no official 1/1/2027 print exists since bond markets are closed; year-end 2026 close reads ~5.05-5.08%, first year-end above 5% since 2001); WebSearch "chip export control law January 1 2027 enforcement China retaliation reaction" (PBS NewsHour, AP/Washington Times, ABC News, SCMP, Korea Times, Boston Globe, AFS Law — confirms effective date, a law-firm reading suggesting a possible 1/2 technical effective date, China's still-unspecified "countermeasures," the 7/10/2027 truce date); WebSearch "2027 market outlook asset allocation strategists January" (Wellington's "2027 allocator checklist" — moderately overweight equities, modest overweight duration/credit, underweight commodities; only one firm's outlook found, not a full survey).*
