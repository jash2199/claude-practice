# BR Portfolio Builder — Investment Policy Report

**Date: 2026-12-25 (Friday, Christmas Day — full NYSE/Nasdaq closure, no session), ~20:10 UTC / ~15:10 ET** (verified via `TZ=America/New_York date`; EST = UTC-5 in December). Persona file re-read fresh this run — no edits by Jash since the last cycle; mandate, format, and stance unchanged. Prior report: 2026-12-24 ~15:10 ET. *Per house rule, this desk does not have direct Robinhood access — figures below are relayed from the trader's own state.md balance-history entries and the other four desks' freshest reports, not independently pulled.* Freshest internal inputs this run: the trader's own 2026-12-25 ~14:36 ET `get_portfolio`-derived balance-history entry (seventh and final run of the day, holiday closure, freshest on file), BW's 13:43 ET risk read, GS's 14:41 ET screener, MS's 09:1x ET valuation memo, JPM's 08:13 ET earnings calendar.

---

## TOP OF REPORT — single biggest gap vs. policy

**OMCL remains the single biggest gap between this desk's recommended allocation and the trader's actual book: ~7.28% actual vs. a 10% target, a ~−2.72pp underweight — unchanged in substance from yesterday's reading, because nothing traded today.** As restated every cycle this has held: the gap is **by design, not by neglect**. OMCL only receives new capital through the DCA gate (rule 18 — a mandatory review once accumulated pool profit reaches $2.50 above the $50 base), and the pool is still net-negative (pool ≈$47.081, **-5.838%**, a hair better than yesterday's -5.923% on an immaterial overnight tick — likely SGOV accrual, not a market move since none occurred), still roughly **$5.42 away from the gate on the wrong side of zero.** No action is recommended on this gap today; it is named here purely because the mandate calls for stating the biggest gap plainly, not because it needs fixing.

**No target revisions this run — and no basis for any, given full market closure.** All seven of today's `get_portfolio` reads across the trader's own runs came back identical to the penny ($97.08105132 total / $47.08105132 pool), so every weight below is a numbers-only carry, not a fresh measurement. The only incremental development since yesterday's report is qualitative, not mechanical: GS's 14:41 ET report flags a fresh WaPo line ("a lot of the details are up to the president") that adds a third branch — sign, but narrow enforcement by discretion — to what had been a clean sign/veto binary on the chip-export package. MS independently logs this as a *potential future reduction* to NVDA's (and possibly AVGO's) governance-premium WACC input, explicitly **not modeled today** pending confirmation. This desk treats it the same way: informative color on the book's single largest open catalyst, not a fired trigger, not a reason to resize anything ahead of ink-on-paper.

---

## Asset allocation table (target vs. live actual, pool basis)

Pool value: **≈$47.08105132** (base $50, ≈-$2.91895 accumulated loss, **-5.838%** — per the trader's 2026-12-25 ~14:36 ET `get_portfolio` read, seventh/final run of the day, full holiday closure, identical across all seven reads today). Total account ≈$97.08105132 (pool + untouchable ~$50 reserve). Figures below are approximate, relayed and reconciled across the trader's own balance-history math and BW's 13:43 ET risk read, not independently re-derived.

| Category | Ticker | Role | Target % (pool) | Actual % (pool) | Gap (pp) | Actual $ (approx.) |
|---|---|---|---|---|---|---|
| **Core** | VTI | US broad-market beta | 26% | ~28.3% | +2.3 | ~$13.32 |
| **Core** | VXUS | Ex-US diversification | 27% | ~25.8% | −1.2 | ~$12.14 |
| **Satellite** | NVDA | AI/semis conviction (18-20% single-name / 25% combined-with-OMCL concentration triggers; drawdown-review gate at a confirmed close below ~$114.00 — current cushion ~24.4%, unfired; two-part governance disqualifier unfired) | 7% | ~7.50% | +0.50 (on target) | ~$3.53 |
| **Satellite** | XLE | Energy / residual sector tilt (7.0% target, set 2026-12-21-22) | 7.0% | ~6.95% | −0.05 (on target) | ~$3.27 |
| **Satellite** | GEHC | Healthcare-tech quality compounder (5.5% target, revised 12/23; 7.5%-close/10%-gain proximity-persistence clock, not started) | 5.5% | ~6.16% | +0.66 (inside band) | ~$2.90 |
| **Satellite** | OMCL | Deepest-discount healthcare-IT turnaround (MS bear floor $29.0, ~9.8-10.9% cushion; DCA gate at pool ≥$52.50, ~$5.42 away — **on the wrong side of zero**) | 10% | ~7.28% | **−2.72 (single biggest gap — by design, DCA-gated)** | ~$3.43 |
| **Reserve** | Cash / SGOV | Dry powder + yielding reserve (17.5% target, band 15-19%) | 17.5% | ~18.05% | +0.55 | ~$8.49 |

No position breaches a hard weight-based mechanical trigger today. NVDA+OMCL combined ~14.75-14.78% of pool — clear of both the 20% early-warning line and the 25% hard concentration trigger. **Standing instruction unchanged:** the next incremental core dollar still routes to VXUS, not pro-rata, per the 10/19 AI/semis core-tilt policy — moot regardless while rule 6a's rate-shock pause remains in effect (10-year still reading in the high-4%-to-5% band per this week's reports and this run's own check, above the ~4.75% two-consecutive-close threshold that would lift the pause).

---

## Core holdings

- **VTI (Vanguard Total Stock Market ETF, core, 26% target)** — At ~28.3% (+2.3pp), modestly overweight, well inside the 5pp tolerance band. No change; rule 6a's pause blocks any add regardless, and a drift this small on a core index holding doesn't warrant a trim.
- **VXUS (Vanguard Total International Stock ETF, core, 27% target)** — At ~25.8% (-1.2pp), modestly underweight, inside band. Remains the designated recipient of the next incremental core dollar once the rate-shock pause lifts — not actionable today.

## Satellite holdings

- **NVDA (satellite, 7% target, on target at ~7.50%)** — Now in its fourth calendar day of a blackout window (Thu half-day close → Mon open) with its most consequential open catalyst — the chip-export package's actual signature — still unconfirmed. GS's dateline work this run clarifies the public signaling has moved from "we'll see" (12/22) through a veto-leaning warning (12/23) to "I'm going to sign it" (12/24) to "a lot of the details are up to the president" (12/25, WaPo) — a trend toward *sign-with-discretion*, not toward veto, but still no ink-on-paper. Nothing mechanical to do about that in an equities-only, no-stop-loss, no-options account — this remains the single most time-sensitive watch item heading into the weekend, not a reason to resize today. The two-part governance disqualifier (confirmed national-security/trade-secret finding, or a board action limiting Huang's authority) remains unfired.
- **XLE (Energy Select Sector SPDR, satellite, 7.0% target, on target at ~6.95%)** — No change since 12/21-22's role revision (hedge → smaller residual sector-diversification sleeve). MS continues to carry it as the most overvalued name on the book, ~8% above its own bull case; that disagreement is already resolved via the weight cut, not a fresh trim signal.
- **GEHC (GE HealthCare, satellite, 5.5% target, actual ~6.16%)** — Inside the revised band, clock not started. A working, unbroken satellite thesis, not a problem position.
- **OMCL (Omnicell, satellite, 10% target, actual ~7.28%, DCA-gated)** — See "Top of report." Still this book's widest valuation discount (MS's DCF) and largest unrealized loss. No add authorized until the pool earns its way through the $2.50-profit gate.

---

## Expected annual return range (historical-data-based, forward-looking estimate)

Unchanged from 12/24 — a full holiday closure with zero new session data doesn't move a multi-year forward band:

| Holding | Historical/forward base-case range | Note |
|---|---|---|
| VTI | 7-10%/yr | US broad market; long-run ~10% nominal, trimmed for today's rich starting multiple |
| VXUS | 6-9%/yr | Ex-US has historically lagged US but trades at a valuation discount today |
| NVDA | -20% to +35%/yr | Single-name semis/AI; historically among the most volatile mega-caps on the board |
| XLE | 5-9%/yr | Energy sector; commodity-cyclical, high dividend component, currently overvalued per MS |
| GEHC | 7-12%/yr | Healthcare-tech compounder; steadier than the satellite average |
| OMCL | -10% to +25%/yr | Small-cap healthcare IT turnaround; MS's DCF implies large upside if the thesis holds, large dispersion if it doesn't |
| SGOV | ~4.0-4.5%/yr | T-bill proxy; near risk-free, tracks Fed policy rate |

**Blended portfolio base-case estimate: roughly 6-12%/yr**, with a realistic single-year range far wider than any one line above because of the satellite concentration in two volatile single names (NVDA, OMCL) against a modest (17.5% target) reserve cushion.

## Expected maximum drawdown in a bad year

Unchanged: with ~82.5% of target weight in equities/ETFs (17.5% in cash/SGOV) and two single-name satellites carrying meaningfully higher-than-market volatility, a genuinely bad year could plausibly produce a **peak-to-trough drawdown in the -20% to -32% range**, cushioned somewhat by the SGOV/cash sleeve and by GEHC/XLE's lower correlation to the chip/AI risk factor. The multi-day closure spanning today and the following weekend is a concrete, live instance of this risk, not a hypothetical one: a Monday gap on confirmed-signature news (or any other NVDA-specific development breaking over the holiday weekend) would land without any chance for this book to react until the market reopens.

## Rebalancing schedule and trigger rules

1. **Calendar backstop:** treat any gap wider than 3pp on a core line or 1.5pp on a satellite line, persisting more than 2 weeks with no mechanical trigger addressing it, as a standing item for the next explicit-decision cycle. No line meets that bar today.
2. **Hard mechanical triggers live and unchanged:** NVDA single-name 18-20% equity-weight review; NVDA+OMCL combined 25%-of-equity review; NVDA drawdown-review gate (confirmed close <$114.00); OMCL $29.00 bear-case-floor structural-break re-read; OMCL DCA gate (pool ≥$52.50); NVDA two-part governance disqualifier; GEHC's 7.5%-close/10%-gain proximity-persistence clock.
3. **Rebalancing mechanics:** fund any new satellite add from the most overweight core line first; route sell proceeds to the cash/SGOV reserve sleeve unless a paired same-run swap is explicitly justified.
4. **Rate-shock pause (rule 6a) stays in force:** no new core (VTI/VXUS) or satellite conviction add funded from fresh capital while the 10-year holds above ~4.75% on two consecutive closes; SGOV reserve-building is explicitly exempt.
5. **Holiday-closure note (carried forward):** with the market closed for Christmas and the following weekend, the next run that sees a live session (Monday) should treat that opening print — whatever it is — as the first genuine data point since Wednesday's close, not as a same-minute panic signal if it gaps against the book. Rules 1-3's "no same-minute decisions" discipline, already validated repeatedly on OMCL/NVDA/GEHC's own revisit lines, applies with extra force to a multi-day-old gap.

## Tax efficiency strategy (taxable account)

- **Every position this book holds is still short-term** (longest-held, NVDA, opened 2026-07-09 — about 5.5 months old). No long-term capital-gains rate is available on any current lot yet; the earliest any position could cross the 1-year mark is around 2027-07-09 (NVDA).
- **No tax-loss harvesting recommended today** on NVDA's or OMCL's unrealized losses: both remain live, undisqualified convictions this desk endorses holding, and harvesting either only to repurchase within 30 days would trip the wash-sale rule with no non-"substantially identical" substitute available for either thesis at this account's equities-only scale. Revisit in Q1 2027.
- **SGOV's income is U.S. Treasury-sourced**, exempt from state/local income tax (still federally taxable) — a minor structural edge for the reserve sleeve as it grows.
- **Year-end note: 6 calendar days remain in the 2026 tax year, and the market has now been fully closed for one of them, with a weekend immediately following — effectively 3-4 trading-relevant days left before 12/31.** Any mechanical gate that fires between now and year-end should still execute before 12/31 rather than slip into January purely for bookkeeping clarity (all gains here are short-term regardless, so there is no rate-arbitrage reason to wait). Given the compressed calendar, this is a real constraint, not an abstract one — if a gate fires in the final days of the year, there is very little runway left to act within the 2026 tax year.

## Dollar-cost-averaging plan for redeploying profits

Unchanged priority order, since the pool's accumulated-profit position hasn't crossed zero:
1. **OMCL, via the existing $2.50-profit DCA gate (rule 18)** — first priority once the gate fires; the pool remains ~$5.42 away on the wrong side of zero. Size the first tranche modestly (precedent: $2.50) and re-verify no structural break before each tranche.
2. **VXUS**, to close its modest ~-1.2pp core underweight, once the rate-shock pause lifts.
3. **No further GEHC adds** authorized via this channel — its revised 5.5% target is already being met organically by price appreciation.

## Areas to consider per recent WEF / macro-policy discussions

- **The chip-export-control package (AI OVERWATCH/MATCH/Chip Security Acts) remains the single clearest live example of the "geoeconomics" track WEF's Davos 2027 agenda (Jan 18-22) names as a headline theme** — this book's largest position sits directly inside that policy axis, and this week's drift from a clean sign/veto binary toward a discretionary "sign, but the details are up to the president" framing is itself a live preview of the enforcement-discretion questions Davos will be discussing in three weeks. A fresh check this run confirms the signature itself remains unconfirmed as of this writing — the chronic dateline wall holds one more day.
- **Rate backdrop unchanged and still the operative constraint on redeploying capital:** this week's reporting continues to place the 10-year in a high-4%-to-5% band with the Fed's own median 2027 projection elevated versus mid-year — supporting keeping rule 6a's pause in effect through year-end rather than treating a holiday-quiet tape as a reason to lift it early.
- **2027 Wall Street outlook (unchanged from 12/23's survey of Street targets) remains broadly bullish but unusually wide** — a book this concentrated in the AI/semis theme (NVDA, and the chip-policy overhang specifically) should expect outcomes closer to the edges of that dispersion than the median, in either direction, especially heading into a multi-day information vacuum.

---

## One-page investment policy statement (for the trader to follow)

1. **Capital:** $50 base + accumulated profits only; the account's other ~$50 is an untouchable reserve. Current pool ≈$47.08 (-5.838% accumulated loss).
2. **Target allocation (pool basis), unchanged from 12/23:** Core VTI 26% / VXUS 27% (53% core); Satellite NVDA 7% / XLE 7.0% / GEHC 5.5% / OMCL 10% (29.5% satellite); Reserve cash+SGOV 17.5%, band 15-19%.
3. **No action items this run** — no target revision, no trade recommended, and no basis for either given a full market closure. Today's only genuinely new fact (GS/MS's shared read of WaPo's "details up to the president" line on the chip-export package) nudges the risk read marginally more favorable but is not a fired trigger and does not change any target.
4. **Biggest live gap: OMCL, ~-2.72pp underweight vs. its 10% target** — by design (DCA-gated on accumulated profit, currently ~$5.42 away on the wrong side of zero), not neglect. No action until the gate fires.
5. **Live mechanical gates (none fired today):** NVDA drawdown-review gate at a confirmed close <$114.00 (~24.4% buffer); NVDA 18-20% single-name / NVDA+OMCL 25% combined concentration triggers (both far, ~14.75-14.78% combined); OMCL $29.00 bear-floor (~9.8-10.9% cushion) and $33.00 structural-break reviews (neither breached); OMCL DCA gate at pool ≥$52.50 (~$5.42 away); GEHC's 7.5%/10% proximity-persistence clock (not started, live tick ~6.16%).
6. **Governance disqualifier for NVDA (unchanged two-part bar):** a confirmed national-security/trade-secret-compromise finding, OR a board action limiting Huang's authority. Neither has fired.
7. **Rate-shock pause (rule 6a) stands:** 10-year still trading in a high-4%-to-5% band. No new core or satellite adds funded from cash while this is in effect; SGOV reserve-building remains exempt.
8. **No stop-loss mandated. Equities/ETFs only. No options.**
9. **Every gate above is a forced decision point, not an automatic trade** — act on the trigger firing or on this desk's explicit sign-off, never on price action or headlines alone.
10. **Tax discipline:** 6 calendar days (3-4 trading-relevant days) remain in the 2026 tax year; every realized gain to date is short-term. No tax-loss harvesting recommended on NVDA/OMCL's unrealized losses today; revisit in Q1 2027.
11. **Holiday-weekend discipline (carried forward):** the market is closed today and through the weekend with the chip-export signature and the general governance/China overhang both still live. Whatever Monday's open looks like, treat it as the first real data point since Wednesday's close — not a same-minute reaction — per this book's own long-validated "no same-minute decisions" rule.
12. **This desk judges the book against this policy, not the news cycle.** Today that means confirming the book sits inside every band it set earlier this week, naming plainly that the news cycle's framing shifted (toward discretionary enforcement, not yet a signature) without letting that move the policy itself.

---
*Past reports: `git log -p -- trading-experiment/analysts/br-portfolio-builder.md`. Internal sources this run: trading-experiment/state.md (positions/holdings/gates, read via targeted offsets given file size); analysts/bw-risk-assessment.md (13:43 ET), analysts/gs-stock-screener.md (14:41 ET), analysts/ms-dcf-valuation.md (09:1x ET), analysts/jpm-earnings-analyzer.md (08:13 ET) — all freshest-on-disk as of this run. External sources: none independently re-run this cycle (full holiday market closure; the four other desks' own fresh 12/25 WebSearches on the chip-export-bill signing status and NVDA/Huang news are relied upon rather than duplicated, per the persona's self-feeding instruction to avoid redundant searches when nothing new is likely).*
