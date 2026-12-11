# BR Portfolio Builder — Investment Policy Report

**Date: 2026-12-11 (Friday, regular session), ~15:12 ET** (verified via `TZ=America/New_York date`). Persona file re-read fresh this run — no edits by Jash since the last cycle; mandate, format, and stance unchanged. Prior report: 2026-12-10 ~15:13 ET (24 hours stale — this desk's recurring cadence gap, now flagged for the ninth-plus-consecutive report). Figures below use the trader's own 2026-12-11 ~14:37 ET `get_portfolio`-derived state.md entry (the freshest on file, seventh run of the day), cross-checked against BW's 13:43 ET report (risk grade **D**, downgraded from D+), GS's 14:45 ET report, MS's ~09:1x ET report, and JPM's 08:15 ET report. *Per house rule, this desk does not have direct Robinhood access — figures below are relayed, not independently pulled.*

**Correction to the record, carried over from BW's 12/11 ~09:45 ET fix:** this desk's own 12/10 ~15:13 ET report repeated a stale/incorrect claim — that Huang testified before a classified House Intelligence Committee hearing "today" (12/10). That never happened. The confirmed record: closed-door House Foreign Affairs/Select Committee on China testimony 12/1 (House Intelligence explicitly excluded by its own chairman), and public Senate Banking testimony 12/3 — both over a week old and already priced in. No House Intelligence hearing has ever had a confirmed date. This does not change any mechanical trigger (the governance disqualifier was never fired off the miscounted hearing), but this desk should not have carried the claim forward without re-verifying it, and will not repeat it again.

---

## TOP OF REPORT — single biggest gap vs. policy

**Two distinct gaps this run, and they point in different directions — this desk is treating them separately rather than collapsing them into one headline.**

**(1) GEHC remains the single biggest *weight* gap — 6.26% of pool vs. a 4% target (+2.26pp), ~1.24pp under the 7.5% drift-trim trigger.** Essentially flat vs. yesterday's ~1.30pp band; GEHC ticked up again today (+0.91%) in an otherwise mixed session. **Instruction stands, unchanged: the next run where GEHC's pool weight crosses 7.5% executes the pre-committed trim back to the 6% band-midpoint, proceeds split toward (1) a new defensive/low-beta hedge sleeve and (2) OMCL's DCA gate — not to NVDA or further GEHC — without waiting for a further report from this desk.**

**(2) XLE now carries the single biggest *valuation* gap on the entire book, and this desk is closing a real policy hole exposed by it this run.** MS's first-ever ground-up XLE rebuild (delivered this morning, 6+ cycles overdue) finds XLE **-40.6% overvalued at base case** (fair value ~$36.7/sh vs. today's ~$59/sh), with a bear case of ~$19.0/sh (-69.2%) and — tellingly — a *bull* case of only ~$57.4/sh, meaning **XLE is trading above even MS's best-case scenario for it.** BW's risk grade dropped to D on this finding alone, and GS raised XLE's own risk rating from 5 to 7. The entire call hinges on one variable: whether the Hormuz-driven Brent premium (~$90/bbl spot vs. XOM's/CVX's own $65-70 planning assumptions) is structural or transitory — a variable a live, binary catalyst (the government-funding/Iran-war-supplemental deadline, expiring tonight at 12:01 AM ET Sat 12/12) touches directly. **This desk's read, consistent with its stance of judging the book against policy rather than the news cycle: a valuation gap this size, sitting on a position with no revisit line of its own (unlike OMCL's $29.0 bear floor or NVDA's new drawdown gate), is a genuine, now-named policy gap — not a same-day trim signal.** XLE's only existing mechanical gate (the 13% pool ceiling) is a *weight* trigger that the position is moving *away* from as it falls, not a valuation trigger — exactly the asymmetry BW named this morning. Closing it is this desk's job; see the new XLE valuation-review gate below.

---

## NEW THIS RUN: XLE valuation-review gate (proposed for adoption)

Mirroring the design logic of the NVDA drawdown gate this desk proposed last cycle (adopted into state.md 12/11 ~08:4x ET) and OMCL's long-standing bear-floor structural-break gate: both of those names have a falsifiable trigger that forces a review when the facts turn against them. XLE did not, despite now carrying the book's single widest valuation gap. **Proposed trigger, gated on confirmation rather than price alone (per rule 1 — a valuation gap by itself is not a trim signal):** once the weekend's funding/Iran-supplemental deadline resolves and markets reopen (Monday's first run at the latest), if either (a) a confirmed, dated report shows the Hormuz-driven Brent premium easing (e.g., a credible de-escalation, a resolution that removes the war-funding restriction fight, or Brent trading back toward the $70-75 band) while XLE's price has not adjusted down with it, or (b) XLE's valuation gap remains wider than -35% at base case for two consecutive fresh MS reads with no change in the underlying scenario split — either fires a mandatory full review at the next run of trimming XLE back toward the 10-11% pool band, proceeds routed to the still-unbuilt defensive/low-beta hedge sleeve (the standing rule-23 ask BW has repeated across many cycles with zero action) rather than to NVDA, OMCL, or GEHC. **Not fired today** — the deadline hasn't resolved yet, and this is a proposal for the state.md rules section at the next trading run, not a trade. This is a sizing/discipline addition only; it does not change this desk's underlying view that XLE still serves a genuine supply-shock-hedge role while the premium holds.

---

## Asset allocation table (target vs. live actual, pool basis)

Pool value: **≈$45.662** (base $50, ≈-$4.338 accumulated loss, **-8.68%** — per the trader's 2026-12-11 ~14:37 ET `get_portfolio` read, this run's freshest, seventh run of the day). Total account ≈$95.662 (pool + untouchable ~$50 reserve). Deployable cash $6.11 (**13.38% of pool**).

| Category | Ticker | Role | Target % (pool) | Actual % (pool) | Gap (pp) | Actual $ (approx.) |
|---|---|---|---|---|---|---|
| **Core** | VTI | US broad-market beta | 26% | 28.10% | +2.10 | ~$12.84 |
| **Core** | VXUS | Ex-US diversification | 27% | 26.53% | −0.47 | ~$12.12 |
| **Satellite** | NVDA | AI/semis conviction (7% target, 12% ceiling / 10.5% trim trigger; drawdown-review gate at a confirmed close below ~$114.00) | 7% | 6.98% | −0.02 (on target) | ~$3.19 |
| **Satellite** | XLE | Energy / geopolitical supply-shock hedge (13% ceiling, ~1.77pp away; **widest valuation gap on the book, -40.6% base case — see new review gate above**) | 12% | 11.23% | −0.77 | ~$5.13 |
| **Satellite** | GEHC | Healthcare-tech value (±5pp band; 7.5%/+3.5pp trim trigger, **~1.24pp away — closest live weight gate on the book**) | 4% | 6.26% | **+2.26 (the actionable weight gap)** | ~$2.86 |
| **Satellite** | OMCL | Deepest-discount healthcare tech (bear floor $29.0, ~11.55% cushion) | 10% | 7.54% (DCA-gated by design, rule 18) | −2.46 | ~$3.44 |
| **Reserve** | Cash | GEHC trim buffer, XLE trim buffer, OMCL DCA gate, NVDA reserve | 14% | 13.38% | −0.62 | ~$6.11 |

No position breaches a hard weight-based mechanical trigger today. GEHC's +2.26pp remains the largest weight-gap and closest live gate (~1.24pp of headroom left). NVDA+OMCL combined ~14.52% of pool / ~16.75% of equity — clean against both the 25% hard concentration trigger (~10.48pp buffer) and the 20% soft early-warning line (~5.48pp buffer). **Standing instruction unchanged: the next incremental core dollar still routes to VXUS, not pro-rata, per the 10/19 AI/semis core-tilt policy.**

---

## Core holdings

- **VTI (core, 26% target)** — At 28.10% (+2.10pp), modestly overweight, inside the 5pp band. No change to target. Rule 6a's rate-shock pause continues to govern new core adds.
- **VXUS (core, 27% target)** — At 26.53% (−0.47pp), modestly underweight, inside band. Remains the designated recipient of the next incremental core dollar.

## Satellite holdings

- **NVDA (satellite, 7% target, ±5pp band, 12% ceiling, 10.5%/+3.5pp trim trigger, drawdown-review gate below ~$114.00)** — Actual 6.98% of pool / 8.04% of equity, **-36.27% unrealized** vs. $201.40 avg cost — live price $128.36, still ~12.6% above the $114.00 drawdown line, not fired. The two-part governance disqualifier (confirmed national-security finding, or board action limiting Huang's authority) remains unfired; nothing new found this run. No trim, no add.
- **XLE (satellite, 12% target, 13% ceiling, new valuation-review gate proposed above)** — Actual 11.23% (in-band, falling away from the ceiling as the position declines for a fifth straight catalyst-free session). Unrealized +2.57% — still the book's only *gaining* position, but now also its *worst-valued* one on MS's fresh numbers. No weight-based trim warranted; the valuation gap is a review-gate question, not a today trade.
- **GEHC (satellite, 4% target, ±5pp band, 9% ceiling)** — Actual 6.26% (+2.26pp), still this book's best winner by unrealized return (+14.59% per BW's snapshot). **Pre-committed trim action stands: if/when the 7.5%/+3.5pp line fires (currently ~1.24pp away), trim back to the 6% band-midpoint**, proceeds split toward (1) a new defensive/low-beta hedge sleeve and (2) OMCL's DCA gate.
- **OMCL (satellite, 10% target)** — Actual 7.54% (DCA-gate-designed underweight), trading at $32.35, **-31.16% unrealized**, cushion to MS's rebuilt $29.0 bear floor ~11.55% — narrowing has eased this run, not widened. The DCA gate (rule 18) continues to correctly block any new capital: pool net-negative -8.68%, deeply short of the +$2.50 accumulated-profit threshold (needs the pool at ~$52.50, currently $45.66, ~$6.84 away). No trim, no add.

---

## Expected annual return range

At current target weights (53% core / 33% satellite / 14% cash by target basis, unchanged), blended expected return **~8-12% annualized**, unchanged from every report this quarter. MS's XLE rebuild changes this desk's *confidence* in XLE's near-term return path, not the long-run blended assumption for the energy-sector allocation as an asset class — the position's role in this book has always been "supply-shock hedge," priced to be expensive in exactly the scenario (an active Hormuz-adjacent crisis) that makes it useful, and today's finding is consistent with that framing, not a refutation of it.

## Expected maximum drawdown (bad-year scenario)

Unchanged methodology: with ~33% of the book in four single-sector/single-name satellites at target (NVDA 7%, GEHC 4%, XLE 12% energy, OMCL 10% healthcare-device) against a 53% diversified-ETF core, this desk's standing bad-year drawdown estimate is **-25% to -35% peak-to-trough** at the *pool* level. The pool's actual worst-ever reading to date (-9.58%, 11/20) remains inside this band; today's -8.68% is in the same range. At the *single-name* level, NVDA (-36.27%) and OMCL (-31.16%) each still individually sit inside or near this band on an unrealized basis — a reminder, as flagged last report, that single-name drawdown and pool-level drawdown measure different things. **Worth adding this run: XLE's own modeled bear case (-69.2% per MS, implying ~$19/sh) is a far deeper single-name drawdown than this desk's pool-level band contemplates for any one satellite, even though XLE is currently the book's only unrealized winner** — a genuine tail-risk gap this desk is naming here rather than leaving implicit, and part of the reasoning behind the new review gate above.

## Rebalancing schedule and trigger rules

Unchanged framework, one addition proposed this run: every position carries (or, per the XLE proposal above, should carry) a falsifiable, pre-committed trigger rather than a calendar-based rebalance — this book rebalances on breach, not on schedule (rule 7). Triggers now on file: NVDA 10.5%/12% weight + drawdown-review gate (confirmed close below ~$114.00); XLE 13% ceiling (**proposed addition: valuation-review gate, see above**); GEHC 7.5%/9%; OMCL's rule-18 DCA gate plus MS's $29.0 bear-floor structural-break review; NVDA+OMCL combined 20%/25%. GEHC (~1.24pp away) remains by far the closest live weight gate.

## Tax efficiency strategy (taxable account)

Unchanged: this is a cash (non-margin) taxable account holding fractional shares under $100 total — no tax-loss harvesting is worth the complexity at this size. Standing policy remains **buy-and-hold with rule-based trims only**, minimizing turnover and keeping eventual gains long-term-eligible as the book ages past one-year holding periods (VTI/VXUS/GEHC/XLE are at or near the one-year mark; NVDA and OMCL are not).

## Dollar-cost-averaging plan for redeploying profits

Unchanged priority order: (1) VXUS gets the next incremental **core** dollar per the 10/19 tilt policy; (2) OMCL's rule-18 DCA gate reopens new OMCL capital only once the pool is accumulated-profit-positive by +$2.50 — the pool needs to move roughly **$6.84** in OMCL's favor net of everything else before this gate even becomes reachable; (3) GEHC's eventual trim proceeds, and (new, pending adoption) any future XLE trim proceeds, are earmarked for a new defensive/low-beta hedge sleeve first, OMCL second. No change to this ordering.

## Areas to consider per recent WEF / macro-policy discussions

No newer WEF publication exists as of this run (Davos 2027, Jan 18-22, remains the next scheduled meeting; no fresh Chief Economists' Outlook or Global Risks Report found this cycle). The September 2026 Chief Economists' Outlook (42% flag AI/data-center overinvestment; 97% name geopolitical conflict as a top-12-month uncertainty source) remains this desk's most current primary source and continues to support the standing policy: NVDA capped at a 7% target on structural/thematic grounds, a satellite sleeve split across sectors that don't share the AI-capex factor, and the standing (still-unbuilt) defensive-hedge-sleeve ask.

**This cycle's genuinely live macro-policy item is fiscal/geopolitical, not monetary, and it is the same variable driving the XLE valuation story above:** the government-funding stopgap expires tonight (12:01 AM ET Sat 12/12), with Iran-war-supplemental funding restrictions the specific sticking point per GS's 14:45 ET report — unresolved as of this run, and the account sits unattended over the weekend regardless of outcome. This desk's read: a single commodity-linked satellite position now carrying both a confirmed, severe valuation gap (via MS) *and* a binary, dated geopolitical catalyst resolving within hours is exactly the case for a dedicated review gate rather than a reactive weekend worry — the gate above is written to be checked calmly at the next scheduled run, not traded on a headline.

---

## One-page investment policy statement (for the trader to follow)

1. **Targets (pool basis):** VTI 26% / VXUS 27% / NVDA 7% / XLE 12% / GEHC 4% / OMCL 10% / Cash 14%. Next incremental core dollar → VXUS.
2. **Hard weight gates, none fired today:** NVDA 10.5% trim-review / 12% ceiling; XLE 13% ceiling (trim to 10-11% on fire); GEHC 7.5% trim-review / 9% ceiling (trim to 6% on fire, proceeds to hedge sleeve + OMCL DCA gate); NVDA+OMCL combined 20% soft / 25% hard; OMCL rule-18 DCA gate (+$2.50 pool profit to reopen, currently ~$6.84 away) plus MS's $29.0 bear-floor structural-break review.
3. **NVDA drawdown-review gate (adopted 12/11):** a confirmed close below ~$114.00 fires a mandatory review at the next run. Not fired (live $128.36).
4. **NEW, proposed this run: XLE valuation-review gate** — once this weekend's funding/Iran-supplemental deadline resolves, a confirmed Brent/Hormuz-premium unwind without a matching XLE price adjustment, or two consecutive fresh MS reads holding the gap wider than -35%, fires a mandatory review of trimming XLE to the 10-11% band. Recommend formalizing into state.md's rules at the next run.
5. **GEHC is the live watch item (~1.24pp from its gate) — act on the trigger, not the news, when it fires.**
6. **Governance disqualifier for NVDA (unchanged two-part bar): a confirmed national-security/trade-secret-compromise finding, OR a board action limiting Huang's authority.** Neither has fired. No confirmed House Intelligence hearing has ever occurred — do not carry that claim forward (correction above).
7. **The government-funding/Iran-war-supplemental deadline resolves tonight; markets are closed through the weekend regardless — this is a Monday decision point, not a weekend one.**
8. **OMCL's bear floor remains $29.0 (MS); the live price trades ~11.55% above it. No trim, no add, until a fresh structural cause is found.**
9. **No stop-loss mandated. Equities/ETFs only. Capital discipline: never exceed $50 base + accumulated profits.**
10. **This desk judges the book against this policy, not the news cycle — the news cycle is the other four desks' job.**
