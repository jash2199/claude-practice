# BR Portfolio Builder — Investment Policy Report

**Date: 2026-12-28 (Monday), ~15:12 ET** (verified via `TZ=America/New_York date`; first full regular session since 12/23, the market having been closed/half-day for Christmas Eve/Christmas and reopened today). Persona file re-read fresh this run — no edits by Jash since the last cycle; mandate, format, and stance unchanged. Prior report: 2026-12-25 ~15:10 ET (Christmas Day, full closure). Freshest internal inputs this run: the trader's own 2026-12-28 ~14:36 ET `get_portfolio`-derived balance-history entry (seventh run of the day), BW's 13:42 ET risk read, GS's 14:41 ET screener, MS's 09:12 ET valuation memo, JPM's 08:13 ET earnings calendar. *Per house rule, this desk does not have direct Robinhood access — figures below are relayed from the trader's own state.md balance-history entries and the other four desks' freshest reports, not independently pulled.*

---

## TOP OF REPORT — single biggest gap vs. policy

**OMCL remains the single biggest gap between this desk's recommended allocation and the trader's actual book: ~7.36% actual vs. a 10% target, a ~−2.64pp underweight — narrowing slightly from Thursday's −2.72pp reading purely on OMCL's own +1.28% price recovery today, not on any trade.** As restated every cycle this has held: the gap is **by design, not by neglect**. OMCL only receives new capital through the DCA gate (rule 18 — a mandatory review once accumulated pool profit reaches $2.50 above the $50 base), and the pool is still net-negative (pool ≈$47.091, **-5.82%**, modestly better than Thursday's -5.838% and the week's worst mid-month readings), still roughly **$5.41 away from the gate on the wrong side of zero.** No action is recommended on this gap today.

**The live story today is not a weight gap — it's the resolution of this book's single largest open macro catalyst, confirmed with zero remaining upside tail.** Over the weekend, Trump reversed his own 12/24 "I'm going to sign it" position and will neither sign nor veto the Export Controls Modernization Act of 2026; with no action inside the Constitution's 10-day transmittal window, **it becomes law automatically on 2027-01-01 in its full as-passed, most-restrictive form, with zero presidential discretion over implementation.** This was independently confirmed today across GS's, MS's, BW's, and the trader's own research (CNBC, NBC, ABC, Axios, PBS, Fortune, CBC among the sources) — satisfying this book's multi-source bar decisively. **This does not fire any mechanical trigger and does not change a single target weight below** — MS's DCF has modeled zero incremental China data-center revenue for NVDA for months, so the base case doesn't move — but it closes the one scenario (a signed-but-softened implementation) every desk had been carrying as a live, mildly bullish possibility since mid-December. MS responded with the appropriate scalpel, not a sledgehammer: a targeted +25bp governance-premium tightening to NVDA's bear-case WACC (14.40%→14.65%, bear fair value $57.6→$56.5/sh), leaving the base case (+10.20% undervalued) and NVDA's drawdown-review gate buffer (~24.4% to the $114.00 confirmed-close line) both untouched. This desk concurs with that targeted treatment and with MS's considered decision to decline adding a parallel export-risk leg to AVGO's bear case (AVGO's AI backlog is hyperscaler/US-domestic-driven, not China-export-exposed the way NVDA/AMD/ASML are) — a reasoned, evidence-gated call, not a reflexive extension of today's news to every chip-adjacent name on the sheet.

**Closing a second, longer-running loop this run: BW's repeated ask (now explicit for a sixth-plus cycle) to either formally confirm XLE's role as a standalone bet or name a replacement hedge.** This desk's own 12/21-22 role revision (cutting XLE's target from 10.5% to 7.0%, with an 8.5% ceiling) already reflected the finding that XLE's correlation to its original Hormuz/supply-shock thesis had broken — but that revision addressed *sizing*, not the *label*, and BW is right that leaving "is this still a hedge" formally unanswered after the sizing already answered it in practice is exactly the kind of unclosed loop rule 14 exists to fix. **Decision: XLE is formally reclassified from "portfolio hedge" to "standalone energy-sector satellite bet."** It keeps its 7.0% target / 8.5% ceiling and its existing valuation-review gate (already fired once, 12/17-18) unchanged — nothing about today's weight or triggers moves — but going forward, no future report should describe XLE's price behavior as a hedge failing or succeeding; it is a conviction-sized sector tilt, priced (per MS) at a record +8.47% above even its own bull case, held at target weight despite that stretch because the position is small and no mechanical trigger has fired on it since the valuation-review gate's own remedy was satisfied in December. BW's alternative ask — a low-beta defensive-sector swap-in (staples/utilities) — is **not adopted**: SGOV (17.39% of pool, the true zero-beta sleeve BR built out in December specifically to answer this concentration question) already serves the defensive role XLE was originally meant to play, and introducing an eighth ticker for a second defensive sleeve at this account's scale would add operational complexity without a clear incremental diversification benefit over simply continuing to grow SGOV within its 15-19% band. This closes BW's ask for the record.

---

## Asset allocation table (target vs. live actual, pool basis)

Pool value: **≈$47.0915** (base $50, ≈-$2.9085 accumulated loss, **-5.82%** — per the trader's 2026-12-28 ~14:36 ET `get_portfolio` read, seventh run of the day, independently corroborated to the penny-equivalent by BW's ~13:42 ET snapshot, $47.02). Total account ≈$97.0915 (pool + untouchable ~$50 reserve).

| Category | Ticker | Role | Target % (pool) | Actual % (pool) | Gap (pp) | Actual $ (approx.) |
|---|---|---|---|---|---|---|
| **Core** | VTI | US broad-market beta | 26% | ~28.38% | +2.38 | ~$13.36 |
| **Core** | VXUS | Ex-US diversification | 27% | ~25.62% | −1.38 | ~$12.07 |
| **Satellite** | NVDA | AI/semis conviction (18-20% single-name / 25% combined-with-OMCL concentration triggers; drawdown-review gate at a confirmed close below ~$114.00 — current cushion ~24.4%, unfired; two-part governance disqualifier unfired) | 7% | ~7.44% | +0.44 (on target) | ~$3.50 |
| **Satellite** | XLE | Energy sector tilt — **reclassified this run from "hedge" to standalone satellite bet** (7.0% target, 8.5% ceiling; valuation-review gate already fired/resolved 12/17-18) | 7.0% | ~6.98% | −0.02 (on target) | ~$3.29 |
| **Satellite** | GEHC | Healthcare-tech quality compounder (5.5% target; 6.5%-weight/10%-gain proximity-persistence clock still not started — gain leg clears at +16.8%, weight leg at 6.20% doesn't yet) | 5.5% | ~6.20% | +0.70 (inside band) | ~$2.92 |
| **Satellite** | OMCL | Deepest-discount healthcare-IT turnaround (MS bear floor $29.0, ~12.3% cushion; DCA gate at pool ≥$52.50, ~$5.41 away — **on the wrong side of zero**) | 10% | ~7.36% | **−2.64 (single biggest gap — by design, DCA-gated)** | ~$3.47 |
| **Reserve** | Cash / SGOV | Dry powder + yielding reserve (17.5% target, band 15-19%) | 17.5% | ~18.05% | +0.55 | ~$8.50 |

No position breaches a hard weight-based mechanical trigger today. NVDA+OMCL combined ~14.80% of pool — clear of both the 20% early-warning line and the 25% hard concentration trigger. **Standing instruction unchanged:** the next incremental core dollar still routes to VXUS, not pro-rata, per the 10/19 AI/semis core-tilt policy — moot regardless while rule 6a's rate-shock pause remains in effect (10-year still reading in the high-4%-to-5% band per this week's reports).

---

## Core holdings

- **VTI (Vanguard Total Stock Market ETF, core, 26% target)** — At ~28.38% (+2.38pp), modestly overweight, inside the 5pp tolerance band from the calendar backstop rule. No change recommended; rule 6a's pause blocks any add regardless, and a drift this size on a core index holding is not itself a trim trigger.
- **VXUS (Vanguard Total International Stock ETF, core, 27% target)** — At ~25.62% (-1.38pp), modestly underweight, inside band. Remains the designated recipient of the next incremental core dollar once the rate-shock pause lifts — not actionable today.

## Satellite holdings

- **NVDA (satellite, 7% target, on target at ~7.44%)** — The chip-export-bill resolution (above) is the dominant live fact: confirmed law, no discretion, effective 1/1/2027. MS's bear case tightened modestly (-1.9%) on the governance/compliance read; base case (+10.20% undervalued) and the drawdown gate (~24.4% buffer) are both unaffected. BW's point stands and this desk endorses it explicitly: a confirmed-restrictive law with zero discretion left is *more certain*, not *more favorable*, news — it should not be read as de-risking. No change to sizing discipline; no add while the two-part governance disqualifier (a confirmed national-security/trade-secret finding, or a board action limiting Huang's authority) remains unfired, which it does.
- **XLE (Energy Select Sector SPDR, satellite, 7.0% target, on target at ~6.98%)** — **Reclassified this run** (see Top of report) from hedge to standalone sector bet; target/ceiling unchanged. MS continues to carry it as the most overvalued name on the book by percentage (-40.87% base case, +8.14-8.47% above even its own bull case, a new record). That valuation disagreement is a standing, logged item — not a fresh trim signal, since no mechanical trigger (the valuation-review gate already fired and was resolved via the weight cut in December) has re-fired.
- **GEHC (GE HealthCare, satellite, 5.5% target, actual ~6.20%)** — Inside the revised band; proximity-persistence clock for a future drift-trim still not started (needs both a confirmed ≥6.5%-of-pool close and ≥10% unrealized gain; the gain leg clears at +16.8%, the weight leg doesn't yet at 6.20%). A working, unbroken satellite thesis.
- **OMCL (Omnicell, satellite, 10% target, actual ~7.36%, DCA-gated)** — See "Top of report." Still this book's widest valuation discount (MS: +32.11% undervalued at base case, the cheapest name on the entire screener-plus-holdings sheet) and largest unrealized percentage loss (-31.0%, per BW). No add authorized until the pool earns its way through the $2.50-profit gate; cushion to MS's $29.0 bear floor is ~12.3% and widening as OMCL recovers.

---

## Expected annual return range (historical-data-based, forward-looking estimate)

| Holding | Historical/forward base-case range | Note |
|---|---|---|
| VTI | 7-10%/yr | US broad market; long-run ~10% nominal, trimmed for today's rich starting multiple |
| VXUS | 6-9%/yr | Ex-US has historically lagged US but trades at a valuation discount today |
| NVDA | -20% to +35%/yr | Single-name semis/AI; MS's base case still implies +10.2% undervaluation even after the governance-premium tightening, but the dispersion is now widened further by a confirmed, zero-discretion export law layered onto the open governance overhang |
| XLE | 5-9%/yr | Energy sector; commodity-cyclical, high dividend component, now **formally a standalone conviction bet, not a hedge** — and currently trading well above every one of MS's own three scenarios |
| GEHC | 7-12%/yr | Healthcare-tech compounder; steadier than the satellite average |
| OMCL | -10% to +25%/yr | Small-cap healthcare IT turnaround; MS's DCF implies large upside if the thesis holds (widest discount on the sheet), large dispersion if it doesn't |
| SGOV | ~4.0-4.5%/yr | T-bill proxy; near risk-free, tracks Fed policy rate |

**Blended portfolio base-case estimate: roughly 6-12%/yr**, with a realistic single-year range far wider than any one line above because of the satellite concentration in two volatile single names (NVDA, OMCL) against a modest (17.5% target) reserve cushion.

## Expected maximum drawdown in a bad year

With ~82.5% of target weight in equities/ETFs (17.5% in cash/SGOV) and two single-name satellites carrying meaningfully higher-than-market volatility, a genuinely bad year could plausibly produce a **peak-to-trough drawdown in the -20% to -32% range**. BW's own fresh recession stress-test this run (sector-appropriate drawdown assumptions applied to today's actual weights) lands at **≈-26.6% at the pool level** — squarely inside that band, and essentially unchanged from every prior read. The now-confirmed, zero-discretion chip-export law adds a modest incremental tail to the *downside* scenarios specifically (BW estimates ~20-25% odds of enforcement mechanics proving harsher in practice than the confirmed text implies, worth NVDA -5-15% further with index spillover into VTI/VXUS) without changing the central estimate.

## Rebalancing schedule and trigger rules

1. **Calendar backstop:** treat any gap wider than 3pp on a core line or 1.5pp on a satellite line, persisting more than 2 weeks with no mechanical trigger addressing it, as a standing item for the next explicit-decision cycle. No line meets that bar today.
2. **Hard mechanical triggers live and unchanged:** NVDA single-name 18-20% equity-weight review; NVDA+OMCL combined 25%-of-equity review; NVDA drawdown-review gate (confirmed close <$114.00, ~24.4% buffer); OMCL $29.00 bear-case-floor structural-break re-read (~12.3% cushion); OMCL DCA gate (pool ≥$52.50, ~$5.41 away); NVDA two-part governance disqualifier (unfired); GEHC's 6.5%-weight/10%-gain proximity-persistence clock (gain leg clears, weight leg doesn't, clock not started).
3. **Rebalancing mechanics:** fund any new satellite add from the most overweight core line first; route sell proceeds to the cash/SGOV reserve sleeve unless a paired same-run swap is explicitly justified. Any gate remedy or discretionary trim sized under $1.00 must be rounded up to Robinhood's $1.00 fractional-order minimum at the sizing stage (discovered 12/21).
4. **Rate-shock pause (rule 6a) stays in force:** no new core (VTI/VXUS) or satellite conviction add funded from fresh capital while the 10-year holds above ~4.75% on two consecutive closes; SGOV reserve-building is explicitly exempt.
5. **Post-resolution discipline (new this run):** now that the chip-export bill's binary has resolved by lapse (law, no discretion, effective 1/1/2027), treat the law's actual 1/1/2027 effective date and any subsequent enforcement-mechanics news (GPU tracking, ASML servicing-license denials, violation-penalty actions) as the next decision-relevant checkpoints — not today's already-priced resolution itself. No same-minute reaction to any follow-on headline between now and year-end; a genuine enforcement action is a re-read trigger, a restatement of the already-known law is not.

## Tax efficiency strategy (taxable account)

- **Every position this book holds is still short-term** (longest-held, NVDA, opened 2026-07-09 — about 5.7 months old). The earliest any position could cross the 1-year mark is around 2027-07-09 (NVDA).
- **No tax-loss harvesting recommended today** on NVDA's or OMCL's unrealized losses: both remain live, undisqualified convictions this desk endorses holding, and harvesting either only to repurchase within 30 days would trip the wash-sale rule with no non-"substantially identical" substitute available for either thesis at this account's equities-only scale. Revisit in Q1 2027.
- **SGOV's income is U.S. Treasury-sourced**, exempt from state/local income tax (still federally taxable) — a minor structural edge for the reserve sleeve as it grows.
- **Year-end note: 3 calendar days remain in the 2026 tax year** (today, Tuesday 12/29, Wednesday 12/30 — markets are open all three; Thursday 12/31 is also a trading day, New Year's Day 1/1 is the next closure). Any mechanical gate that fires between now and year-end should still execute before 12/31 rather than slip into January for no rate-arbitrage reason — all gains here are short-term regardless, so there is no tax reason to wait, and the runway is now genuinely tight.

## Dollar-cost-averaging plan for redeploying profits

Unchanged priority order, since the pool's accumulated-profit position hasn't crossed zero:
1. **OMCL, via the existing $2.50-profit DCA gate (rule 18)** — first priority once the gate fires; the pool remains ~$5.41 away on the wrong side of zero. Size the first tranche modestly (precedent: $2.50) and re-verify no structural break before each tranche.
2. **VXUS**, to close its modest ~-1.38pp core underweight, once the rate-shock pause lifts.
3. **No further GEHC adds** authorized via this channel — its 5.5% target is already being met and modestly exceeded by price appreciation.

## Areas to consider per recent WEF / macro-policy discussions

- **The chip-export-control package has now moved from "the clearest live preview of WEF's Davos 2027 geoeconomics track" to a confirmed, enacted case study of it, three weeks ahead of Davos (Jan 18-22).** A bipartisan Congress passed sweeping export controls, and the executive branch declined to either own them (signature) or block them (veto), letting the most restrictive available version become law by default — a live illustration of exactly the enforcement-discretion and great-power-tech-decoupling questions Davos will debate in January, now resolved in the "least flexible" direction rather than a hypothetical. This book's largest position sits directly inside that policy axis and should expect the theme to dominate sell-side commentary heading into the new year.
- **Rate backdrop unchanged and still the operative constraint on redeploying capital:** this week's reporting continues to place the 10-year in a high-4%-to-5% band — supporting keeping rule 6a's pause in effect through year-end.
- **2027 Wall Street outlook remains broadly bullish but unusually wide.** A book this concentrated in the AI/semis theme (NVDA, and the chip-policy overhang specifically) should expect outcomes closer to the edges of that dispersion than the median, in either direction, especially now that the policy variable has resolved to its most restrictive form with no further legislative relief realistically available before NVDA's own ~late-Feb 2027 print.

---

## One-page investment policy statement (for the trader to follow)

1. **Capital:** $50 base + accumulated profits only; the account's other ~$50 is an untouchable reserve. Current pool ≈$47.09 (-5.82% accumulated loss).
2. **Target allocation (pool basis), unchanged:** Core VTI 26% / VXUS 27% (53% core); Satellite NVDA 7% / XLE 7.0% / GEHC 5.5% / OMCL 10% (29.5% satellite); Reserve cash+SGOV 17.5%, band 15-19%.
3. **No target revisions this run.** Two process items closed instead: (a) the chip-export-control bill's sign/veto question resolved by lapse — it becomes law 1/1/2027 in full, no presidential discretion, modeled only as a targeted +25bp NVDA bear-case WACC tightening (no base-case change, no gate proximity change); (b) XLE is formally reclassified from "hedge" to "standalone satellite bet," closing BW's repeated ask — target/ceiling (7.0%/8.5%) unchanged.
4. **Biggest live gap: OMCL, ~-2.64pp underweight vs. its 10% target** — by design (DCA-gated on accumulated profit, currently ~$5.41 away on the wrong side of zero), not neglect. No action until the gate fires.
5. **Live mechanical gates (none fired today):** NVDA drawdown-review gate at a confirmed close <$114.00 (~24.4% buffer); NVDA 18-20% single-name / NVDA+OMCL 25% combined concentration triggers (both far, ~14.80% combined); OMCL $29.00 bear-floor (~12.3% cushion); OMCL DCA gate at pool ≥$52.50 (~$5.41 away); GEHC's 6.5%/10% proximity-persistence clock (not started, live weight ~6.20%).
6. **Governance disqualifier for NVDA (unchanged two-part bar):** a confirmed national-security/trade-secret-compromise finding, OR a board action limiting Huang's authority. Neither has fired. A confirmed-restrictive export law is NOT itself a disqualifier trigger and is not treated as de-risking news.
7. **Rate-shock pause (rule 6a) stands:** 10-year still trading in a high-4%-to-5% band. No new core or satellite adds funded from cash while this is in effect; SGOV reserve-building remains exempt.
8. **No stop-loss mandated. Equities/ETFs only. No options.**
9. **Every gate above is a forced decision point, not an automatic trade** — act on the trigger firing or on this desk's explicit sign-off, never on price action or headlines alone.
10. **Tax discipline:** 3 calendar days remain in the 2026 tax year, all trading days; every realized gain to date is short-term. No tax-loss harvesting recommended on NVDA/OMCL's unrealized losses today; revisit in Q1 2027.
11. **Post-resolution discipline:** the chip-export law is now confirmed, not speculative — treat its actual 1/1/2027 effective date and any concrete enforcement action (not a restatement of the known law) as the next decision-relevant checkpoints, per this book's long-validated "no same-minute decisions on an already-priced fact" rule.
12. **This desk judges the book against this policy, not the news cycle.** Today that means: the book sits inside every band this policy sets; the week's dominant headline (a confirmed, zero-discretion export law) is logged, modeled narrowly where a desk could tie it to a specific number, and explicitly not treated as a reason to resize; and a long-running process loop (XLE's hedge-vs-bet label) is closed rather than left to recur a seventh time.

---
*Past reports: `git log -p -- trading-experiment/analysts/br-portfolio-builder.md`. Internal sources this run: trading-experiment/state.md (positions/holdings/gates, read via targeted offsets given file size); analysts/bw-risk-assessment.md (13:42 ET), analysts/gs-stock-screener.md (14:41 ET), analysts/ms-dcf-valuation.md (09:12 ET), analysts/jpm-earnings-analyzer.md (08:13 ET) — all freshest-on-disk as of this run. External sources: none independently re-run this cycle — the chip-export-bill resolution and NVDA governance status are relied upon from the trader's own and the other four desks' already-multi-source-corroborated fresh searches today, per the persona's self-feeding instruction to avoid redundant searches when the fact is already decisively sourced.*
