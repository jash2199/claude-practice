# BR Portfolio Builder — Investment Policy Report

**Date: 2026-12-23 (Wednesday, regular session), ~15:12 ET** (verified via `TZ=America/New_York date`). Persona file re-read fresh this run — no edits by Jash since the last cycle; mandate, format, and stance unchanged. Prior report: 2026-12-22 ~15:12 ET. *Per house rule, this desk does not have direct Robinhood access — figures below are relayed from the trader's own state.md balance-history entries and the other four desks' freshest reports, not independently pulled.* Freshest internal inputs this run: the trader's own 2026-12-23 ~14:36 ET `get_portfolio`-derived balance-history entry (seventh run of the day, freshest on file), BW's 13:41 ET risk read, MS's 09:13 ET valuation memo, GS's 11:45 ET screener, JPM's 08:12 ET earnings calendar.

---

## TOP OF REPORT — single biggest gap vs. policy

**OMCL is the single biggest gap between this desk's recommended allocation and the trader's actual book: 7.25% actual vs. a 10% target, a −2.75pp underweight — the largest gap of any line in the table below, core or satellite.** Unlike every other gap on the sheet, this one is **by design, not by neglect**: OMCL only gets new capital through the DCA gate (rule 18 — a mandatory review, sized in tranches, once accumulated pool profit reaches $2.50 above the $50 base), and the pool is still running a loss (pool ≈$46.63, **-6.73%**), so the gate is roughly **$5.87 away** on the *wrong side of zero*, not close. This desk is not asking the trader to do anything about it today — the underweight is the gate working exactly as designed (don't add capital the book hasn't earned to its worst-performing position) — but it is the honest answer to "where is the book furthest from policy," and it is worth naming plainly rather than letting a smaller, more-discussed gap (GEHC, addressed below) crowd it out of the headline.

**Second finding, and the one this report actually resolves rather than just measures: GEHC's overweight is closed this run by revising the target, not by recommending a trim.** GEHC has sat 2+ pp over its 4.0% target for five-plus weeks (BW and GS have both pressed this repeatedly, most recently flagging it again today as "a multi-cycle gap that hasn't moved"), while never once closing above the 6.5%-of-pool / 10%-unrealized-gain line that would start this desk's own pre-written 3-run proximity-persistence review clock. That is not a flaw in the mechanism — it means the position has organically grown into a bigger, still-thriving satellite slot (unrealized +14.47%, no structural break ever found by BW) rather than drifting on borrowed conviction. Per **rule 16** (a time-box/threshold forces a decision, not a silent default) and **rule 14** (a repeated analyst ask that never converts into a rule is noise, not caution), this desk is doing here exactly what it did for NVDA's pool target (15%→11%, 2026-08-27) and XLE's (10.5%→7.0%, 2026-12-21): **GEHC's target is revised from 4.0% to 5.5% of pool, effective this report.** The proximity-persistence clock is recalibrated in step — it now starts on a confirmed close ≥7.5% of pool (was 6.5%) with unrealized gain ≥10% (unchanged), trimming back toward the new 5.5% target if the clock resolves to trim. This closes BW/GS's repeated ask with an actual decision rather than a sixth re-flag, and it is funded without touching any other line: the reserve (cash+SGOV) target absorbs the 1.5pp increase, stepping down from 19% to 17.5% (still inside the existing 15-19% band this desk set 12/22, so BW's own band-compliance ask stays satisfied).

---

## Asset allocation table (target vs. live actual, pool basis)

Pool value: **≈$46.6344** (base $50, ≈-$3.3656 accumulated loss, **-6.731%** — per the trader's 2026-12-23 ~14:36 ET `get_portfolio` read, seventh run of the day). Total account ≈$96.6344 (pool + untouchable ~$50 reserve). Deployable cash outside SGOV is effectively **$0.24 (~0.5% of pool)** — cash sits almost exactly at the $50.00 reserve floor; nearly all former dry powder now lives in SGOV.

| Category | Ticker | Role | Target % (pool) | Actual % (pool) | Gap (pp) | Actual $ (approx.) |
|---|---|---|---|---|---|---|
| **Core** | VTI | US broad-market beta | 26% | 28.43% | +2.43 | ~$13.26 |
| **Core** | VXUS | Ex-US diversification | 27% | 25.77% | −1.23 | ~$12.02 |
| **Satellite** | NVDA | AI/semis conviction (7% target; 18-20% single-name / 25% combined-with-OMCL concentration triggers; drawdown-review gate at a confirmed close below ~$114.00 — last confirmed close $134.93, ~21.9% buffer on today's live tick; two-part governance disqualifier unfired) | 7% | 7.39% | +0.39 (on target) | ~$3.45 |
| **Satellite** | XLE | Energy / residual sector tilt (7.0% target, set 2026-12-21-22) | 7.0% | 6.97% | −0.03 (on target) | ~$3.25 |
| **Satellite** | GEHC | Healthcare-tech quality compounder (**target revised this run, 4.0%→5.5%**; new 7.5%-close/10%-gain proximity-persistence clock, was 6.5%) | 5.5% | 6.14% | +0.64 (inside new band) | ~$2.86 |
| **Satellite** | OMCL | Deepest-discount healthcare-IT turnaround (MS bear floor $29.0, ~9.6% cushion; DCA gate at pool ≥$52.50, ~$5.87 away — **currently on the wrong side of zero, not close**) | 10% | 7.25% | **−2.75 (single biggest gap — by design, DCA-gated)** | ~$3.38 |
| **Reserve** | Cash / SGOV | Dry powder + yielding reserve (**target revised this run, 19%→17.5%**, inside the unchanged 15-19% band, funding GEHC's revision) | 17.5% | 18.05% | +0.55 | ~$8.42 |

No position breaches a hard weight-based mechanical trigger today. NVDA+OMCL combined ~14.64% of pool — clear of both the 20% early-warning line and the 25% hard concentration trigger. **Standing instruction unchanged:** the next incremental core dollar still routes to VXUS, not pro-rata, per the 10/19 AI/semis core-tilt policy — moot regardless while rule 6a's rate-shock pause remains in effect (10-year still reading in the high-4.8% band per this week's reports, above the ~4.75% two-consecutive-close threshold that would lift the pause).

---

## Core holdings

- **VTI (Vanguard Total Stock Market ETF, core, 26% target)** — At 28.43% (+2.43pp), modestly overweight, well inside the 5pp tolerance band that has governed this position since inception. No change to target; rule 6a's pause blocks any add regardless, and no trim is warranted for a drift this small on a core index holding.
- **VXUS (Vanguard Total International Stock ETF, core, 27% target)** — At 25.77% (-1.23pp), modestly underweight, inside band. Remains the designated recipient of the next incremental core dollar, once/if the rate-shock pause lifts — not actionable today.

## Satellite holdings

- **NVDA (satellite, 7% target, on target at 7.39%)** — The book's largest single-name conviction and its only AI/semis pure-play. Still carrying two live, unresolved overhangs this desk does not treat as action items absent a fired trigger: (1) the five-bill chip-export-control package (AI OVERWATCH/MATCH/Chip Security/Remote Access Security/Blade Acts) passed both chambers and sits at the President's desk, signing intent still unconfirmed as of this run's own WebSearch; (2) the chronic Huang governance-headline noise, which has never cleared either leg of this desk's two-part disqualifier (confirmed national-security/trade-secret finding, or a board action limiting his authority). Both stay logged, neither is NVDA-specific enough or confirmed enough to act on. No change to target or triggers.
- **XLE (Energy Select Sector SPDR, satellite, 7.0% target, on target at 6.97%)** — Role revised 12/21-22 from a Hormuz/oil structural hedge to a smaller residual sector-diversification sleeve, after BW's own finding that its price now decouples from (and at times inverts against) its stated hedge thesis. MS's DCF still carries it as the most overvalued name on the book (-40%+ base case, meaningfully above even its own bull case) — a standing valuation disagreement this desk has already resolved via the weight cut, not a fresh trim signal. No further change.
- **GEHC (GE HealthCare, satellite, target revised this run 4.0%→5.5%, actual 6.14%)** — See "Top of report" above for the full reasoning. This is a working satellite thesis (imaging/diagnostics, a genuine diversifier against the chip/AI and energy risk factors the rest of the book carries), not a problem position — the revision reflects that it has earned a bigger slot through performance and an unbroken thesis, not that risk discipline is being relaxed. The recalibrated proximity-persistence clock (7.5% close / 10% gain) is the only mechanism that can now force a trim, and it has not fired.
- **OMCL (Omnicell, satellite, 10% target, actual 7.25%, DCA-gated)** — Still this book's widest valuation discount (MS's DCF has shown 45%+ undervaluation for months) and its largest unrealized loss (-32.37%). The underweight is intentional: rule 18's DCA gate only authorizes new tranches once the pool's *accumulated profit* (not OMCL's own price) reaches $2.50 above the $50 base, and the pool is currently $3.37 in the *red*, roughly $5.87 away from the gate on the wrong side. No add is recommended, and per the standing 2026-09-09 decision, no price-linked secondary trigger is being adopted either — averaging down without an earned-capital basis remains explicitly declined policy for this specific position.

---

## Expected annual return range (historical-data-based, forward-looking estimate)

Using long-run historical bands adjusted for current valuation starting points (not a guarantee — this is a wide-dispersion, satellite-heavy book):

| Holding | Historical/forward base-case range | Note |
|---|---|---|
| VTI | 7-10%/yr | US broad market; long-run ~10% nominal, trimmed for today's rich starting multiple |
| VXUS | 6-9%/yr | Ex-US has historically lagged US but trades at a valuation discount today |
| NVDA | -20% to +35%/yr | Single-name semis/AI; historically among the most volatile mega-caps on the board |
| XLE | 5-9%/yr | Energy sector; commodity-cyclical, high dividend component, currently overvalued per MS |
| GEHC | 7-12%/yr | Healthcare-tech compounder; steadier than the satellite average |
| OMCL | -10% to +25%/yr | Small-cap healthcare IT turnaround; MS's DCF implies large upside if the thesis holds, large dispersion if it doesn't |
| SGOV | ~4.0-4.5%/yr | T-bill proxy; near risk-free, tracks Fed policy rate |

**Blended portfolio base-case estimate: roughly 6-12%/yr**, with a realistic single-year range far wider than any one line above because of the satellite concentration in two volatile single names (NVDA, OMCL) against a modest (17.5% target) reserve cushion. This is not a smooth-return book by design — it trades some of that smoothness for the satellite upside the mandate calls for.

## Expected maximum drawdown in a bad year

With ~82.5% of target weight in equities/ETFs (only 17.5% in cash/SGOV) and two single-name satellites carrying meaningfully higher-than-market volatility, a genuinely bad year (a 2022-style multiple-compression shock, or a sector-specific AI/semis drawdown) could plausibly produce a **peak-to-trough drawdown in the -20% to -32% range** for this book, cushioned somewhat versus an all-equity comparator by the SGOV/cash sleeve and by GEHC/XLE's lower correlation to the NVDA/chip-and-AI risk factor. NVDA and OMCL are the two positions most likely to drive the tail of that range individually (both already carry unrealized drawdowns in the -30% to -33% area from this book's own cost basis, without a broader market shock as the cause).

## Rebalancing schedule and trigger rules

1. **Calendar backstop:** a full policy review (this report) runs effectively continuously given the scheduled cadence; treat any gap wider than 3pp on a core line or 1.5pp on a satellite line, persisting more than 2 weeks with no mechanical trigger addressing it, as a standing item for the next explicit-decision cycle (rule 14).
2. **Hard mechanical triggers already live and unchanged by this report:** NVDA single-name 18-20% equity-weight review; NVDA+OMCL combined 25%-of-equity review; NVDA drawdown-review gate (confirmed close <$114.00); OMCL $29.00 bear-case-floor structural-break re-read; OMCL DCA gate (pool ≥$52.50); NVDA two-part governance disqualifier.
3. **Revised this run:** GEHC proximity-persistence clock — fires on a confirmed close ≥7.5% of pool with unrealized gain ≥10%, starting a 3-run review window at the end of which the trader must explicitly decide trim-to-5.5%-target or hold-wider, not let it lapse silently (rule 16).
4. **Rebalancing mechanics:** fund any new satellite add from the most overweight core line first (precedent: VTI→GEHC 9/3), never from the untouchable $50 reserve; route sell proceeds to the cash/SGOV reserve sleeve unless a paired same-run swap is explicitly justified.
5. **Rate-shock pause (rule 6a) stays in force:** no new core (VTI/VXUS) or satellite conviction add funded from fresh capital while the 10-year holds above ~4.75% on two consecutive closes; SGOV reserve-building is explicitly exempt (cash management, not new conviction capital).

## Tax efficiency strategy (taxable account)

- **Every position this book holds is still short-term** (longest-held, NVDA, opened 2026-07-09 — about 5.5 months old; the GEHC/VTI pair from 9/3 is the next-oldest). No long-term capital-gains rate is available on any current lot yet; the earliest any position could cross the 1-year mark is **around 2027-07-09 (NVDA)**. Realized gains to date (the XLE and VTI trims) were all short-term, taxed as ordinary income — small in dollar terms at this account size, but worth tracking the habit now rather than relearning it once the book is larger.
- **No tax-loss harvesting recommended today** on NVDA's or OMCL's large unrealized losses (-31% / -32%): both remain live, undisqualified convictions this desk still endorses holding, and harvesting a loss only to repurchase the same name within 30 days would trip the wash-sale rule with no economically different substitute available for either specific thesis (no equities-only, options-free alternative replicates NVDA's AI-compute exposure or OMCL's pharmacy-automation-turnaround thesis without being "substantially identical" in spirit). Revisit this specifically in Q1 2027, once the first lots approach their 1-year mark and any year-end-specific tax planning (not relevant at this account's dollar scale today) becomes worth the complexity.
- **SGOV's income is U.S. Treasury-sourced**, which is exempt from state and local income tax (though still federally taxable) — a minor structural tax edge for the reserve sleeve versus a bank-cash equivalent, not large enough at this account size to drive any allocation decision but worth noting as the reserve sleeve grows.
- **Year-end note:** 8 days remain in the 2026 tax year. Any mechanical gate that fires between now and 12/31 should execute before year-end rather than slip into January purely for bookkeeping clarity (all gains here are short-term regardless, so there is no rate-arbitrage reason to wait, only a recordkeeping one).

## Dollar-cost-averaging plan for redeploying profits

As the pool's accumulated profit (pool value minus the $50 base) grows, new capital should be deployed in **small, pre-sized tranches, never a lump sum**, in this priority order:
1. **OMCL, via the existing $2.50-profit DCA gate (rule 18)** — first priority once the gate fires, specifically because it is this book's widest valuation discount and furthest below its policy target (-2.75pp, the single biggest gap on the sheet). Size the first tranche modestly (precedent: $2.50, roughly half the gate's own threshold amount) rather than deploying all available profit at once, and re-verify no structural break has emerged since the last check (per the OMCL earnings/structural-break contingency plans) before each tranche.
2. **VXUS**, to close its modest -1.23pp core underweight, once the rate-shock pause (rule 6a) lifts — this is a structural core top-up, not a reactive trade, and stays queued behind OMCL's gate only because OMCL's gap is larger and has a longer-standing, pre-committed claim on the next profit dollar.
3. **No further GEHC adds** are authorized via this channel — GEHC's revised 5.5% target is already being met organically by price appreciation; a profit-funded *purchase* on top of that would re-open the same overweight this report just resolved via target revision, not close a gap.

## Areas to consider per recent WEF / macro-policy discussions

- **Davos 2027 (January 18-22) will run on five tracks — people, technology, growth, planet, geoeconomics** — with AI-driven labor effects, AI's energy demand, and "resilience and competitiveness in a more contested world" named as headline themes by WEF's own materials. The geoeconomics track's framing lines up almost exactly with the live chip-export-control package sitting at the President's desk right now: this book's largest position (NVDA) sits directly inside the theme Davos will be discussing in three weeks, reinforcing that this is a durable multi-month policy risk, not a one-day news event to trade around.
- **2027 Wall Street outlook is broadly bullish but unusually wide:** year-end-2027 S&P 500 targets range from Bank of America's ~7,800 to Deutsche Bank/Yardeni's 9,000, with most surveyed strategists (Reuters' 16-institution survey averaging ~8,416) implying 15-25% upside from mid-December's ~7,300 level — but the dispersion itself is the signal: Barclays frames the entire spread as a disagreement over what AI earnings are worth, the same question this book's NVDA/OMCL satellite sleeve is making a direct bet on. A book this concentrated in the AI/semis theme should expect outcomes closer to the edges of that strategist range than the median, in either direction.
- **The Fed's own median 2027 year-end rate projection rose to ~4.6% (from 4.1% in September)**, and the 10-year has been trading in a 4.75-5.10%-ish band into early 2027 per multiple desks — a "higher for longer" repricing that directly supports keeping rule 6a's pause in effect and argues against shrinking the reserve/SGOV sleeve further, even as this report trims that sleeve's *target* slightly (19%→17.5%) to fund GEHC's organic growth. The band, not the point target, is what matters here, and 17.5% still sits comfortably inside it.

---

## One-page investment policy statement (for the trader to follow)

1. **Capital:** $50 base + accumulated profits only; the account's other ~$50 is an untouchable reserve. Current pool ≈$46.63 (-6.731% accumulated loss).
2. **Target allocation (pool basis), revised this run:** Core VTI 26% / VXUS 27% (53% core); Satellite NVDA 7% / XLE 7.0% / **GEHC 5.5% (was 4.0%)** / OMCL 10% (29.5% satellite); Reserve cash+SGOV **17.5% (was 19%)**, band 15-19% unchanged.
3. **Action items from this report:** (a) GEHC's target is formally revised 4.0%→5.5%, closing BW/GS's five-week-plus repeated ask with a decision, not another flag; (b) the GEHC proximity-persistence clock is recalibrated to fire at a confirmed close ≥7.5% of pool (was 6.5%) with unrealized gain ≥10% (unchanged); (c) no trade is recommended today — both changes are policy/target revisions the next mechanical trigger or analyst sign-off will act against, not same-day trades.
4. **Biggest live gap: OMCL, -2.75pp underweight vs. its 10% target** — by design (DCA-gated on accumulated profit, currently ~$5.87 away on the wrong side of zero), not neglect. No action until the gate fires.
5. **Live mechanical gates (none fired today):** NVDA drawdown-review gate at a confirmed close <$114.00 (~22% buffer); NVDA 18-20% single-name / NVDA+OMCL 25% combined concentration triggers (both far, ~14.6% combined); OMCL $29.00 bear-floor (~9.6% cushion) and $33.00 structural-break reviews (neither breached); OMCL DCA gate at pool ≥$52.50 (~$5.87 away); GEHC's recalibrated 7.5%/10% proximity-persistence clock (not started, live tick 6.14%).
6. **Governance disqualifier for NVDA (unchanged two-part bar):** a confirmed national-security/trade-secret-compromise finding, OR a board action limiting Huang's authority. Neither has fired. Not extended to cover the chip-export-bill signature risk, which remains a trade-policy, sector-wide risk this book's zero-China-revenue NVDA model already absorbs, not a leadership-continuity break.
7. **Rate-shock pause (rule 6a) stands:** Fed median 2027 year-end rate projection ~4.6%; 10-year trading in a high-4.8%-to-low-5% band. No new core or satellite adds funded from cash while this is in effect; SGOV reserve-building remains exempt.
8. **No stop-loss mandated. Equities/ETFs only. No options.**
9. **Every gate above is a forced decision point, not an automatic trade** — act on the trigger firing or on this desk's explicit sign-off, never on price action or headlines alone (rules 1, 2, 5).
10. **Tax discipline:** 8 days left in the 2026 tax year; every realized gain to date is short-term (earliest lot, NVDA, turns 1 year on ~2027-07-09). No tax-loss harvesting recommended on NVDA/OMCL's unrealized losses today — both remain live convictions with no non-wash-sale substitute; revisit in Q1 2027.
11. **This desk judges the book against this policy, not the news cycle.** Today that means resolving a real, multi-week-old overweight (GEHC) with an actual target revision instead of a sixth repeated flag, while naming plainly that the book's largest gap (OMCL) is exactly where policy design says it should be — different problems get different treatments, and neither gets the news cycle's attention substituted for this desk's own framework.

---
*Past reports: `git log -p -- trading-experiment/analysts/br-portfolio-builder.md`. Internal sources this run: trading-experiment/state.md (positions/holdings/gates, read via targeted offsets given file size); analysts/bw-risk-assessment.md (13:41 ET), ms-dcf-valuation.md (09:13 ET), gs-stock-screener.md (11:45 ET), jpm-earnings-analyzer.md (08:12 ET) — all freshest-on-disk as of this run. External sources (WebSearch, standard): "chip export bill Trump sign MATCH Act Chip Security Act AI OVERWATCH December 23 2026"; "World Economic Forum Davos 2027 January agenda themes"; "10 year treasury yield December 23 2026 Fed rate outlook 2027"; "S&P 500 2027 outlook Wall Street strategist price targets".*
