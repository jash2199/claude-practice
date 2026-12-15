# BR Portfolio Builder — Investment Policy Report

**Date: 2026-12-15 (Tuesday, regular session), ~15:13 ET** (verified via `TZ=America/New_York date`; task fired 20:10 UTC). Persona file re-read fresh this run — no edits by Jash since the last cycle; mandate, format, and stance unchanged. Prior report: 2026-12-14 ~15:13 ET (one day stale — this desk's recurring cadence gap, now the eleventh-plus consecutive report flagging it; a known limitation of this desk, not a new finding). Figures below use the trader's own 2026-12-15 ~14:37 ET `get_portfolio`-derived state.md entry (the freshest on file, seventh run of the day), cross-checked against BW's 13:42 ET report (risk grade **D-**, held one close from an F), GS's 14:41 ET report, MS's 09:15 ET report, and JPM's 08:12 ET report. *Per house rule, this desk does not have direct Robinhood access — figures below are relayed, not independently pulled.*

---

## TOP OF REPORT — single biggest gap vs. policy

**The single biggest numeric gap remains GEHC, +2.18pp overweight (6.18% actual vs. 4% target) — now ~1.32pp from the 7.5%/+3.5pp drift-trim trigger, the closest live weight gate on the book for six-plus consecutive reports, still unresolved either direction.** Standing instruction unchanged: **the next run where GEHC's pool weight crosses 7.5% executes the pre-committed trim back to the 6% band-midpoint**, proceeds split toward (1) the still-unbuilt defensive/low-beta hedge sleeve and (2) OMCL's DCA gate — not to NVDA or further GEHC — without waiting for a further report from this desk.

**A second gap belongs at the top of this specific run even though it is not an allocation-table line item: NVDA's drawdown-review gate (a confirmed close below $114.00) has compressed to BW's reported ~5.96-5.8% live buffer, the thinnest reading since the gate's 12/11 adoption, on pure multiple-compression with zero fresh catalyst.** NVDA itself is not overweight against this desk's own 7% target (actual 6.68% pool / 7.73% equity, essentially on target) — so this is not a sizing gap, it is a *risk* gap: the book's single largest position is one more weak session away from triggering its first-ever mandatory drawdown review. This desk has no action to take on a gate that has not fired (per this desk's own repeated stance: judge the book against policy, not the news cycle, and a pre-committed gate exists precisely so a near-miss doesn't get treated as a fire) — but it is named here, loudly, so the team does not let "still above the line" read as more reassuring than it is.

Restating the by-design gap for the record: **OMCL remains the largest numeric gap in raw percentage terms (-2.13pp, 7.87% actual vs. 10% target)**, held down by its own rule-18 DCA gate (pool needs to reach ~$52.50 in accumulated profit before any new OMCL capital is even reachable; currently ~$7.66 away) — this is the mechanism working as intended, not drift to correct, and is not this desk's "biggest gap" for policy purposes.

---

## Asset allocation table (target vs. live actual, pool basis)

Pool value: **≈$44.845** (base $50, ≈-$5.155 accumulated loss, **-10.31%** — per the trader's 2026-12-15 ~14:37 ET `get_portfolio` read). Total account ≈$94.845 (pool + untouchable ~$50 reserve). Deployable cash **$6.11 (13.63% of pool)**.

| Category | Ticker | Role | Target % (pool) | Actual % (pool) | Gap (pp) | Actual $ (approx.) |
|---|---|---|---|---|---|---|
| **Core** | VTI | US broad-market beta | 26% | 28.05% | +2.05 | ~$12.58 |
| **Core** | VXUS | Ex-US diversification | 27% | 26.51% | −0.49 | ~$11.89 |
| **Satellite** | NVDA | AI/semis conviction (7% target, 12% ceiling / 10.5% trim trigger; drawdown-review gate at a confirmed close below ~$114.00 — live buffer compressed to ~5.8-6%, not fired; governance disqualifier unfired) | 7% | 6.68% | −0.32 (on target) | ~$3.00 |
| **Satellite** | XLE | Energy / geopolitical supply-shock hedge (10.5% target, 12% ceiling; -40.6% MS base-case valuation gap, review gate adopted 12/14, still not fired — price-confirmation leg ambiguous) | 10.5% | 11.08% | +0.58 | ~$4.97 |
| **Satellite** | GEHC | Healthcare-tech value (4% target, ±5pp band; 7.5%/+3.5pp trim trigger, **~1.32pp away — closest live weight gate on the book**) | 4% | 6.18% | **+2.18** | ~$2.77 |
| **Satellite** | OMCL | Deepest-discount healthcare tech (bear floor $29.0, ~14.4% cushion, not breached; $33.00 structural-break trim/funding plan on file) | 10% | 7.87% (DCA-gated by design, rule 18) | **−2.13 (largest raw gap, by design)** | ~$3.53 |
| **Reserve** | Cash | GEHC trim buffer, XLE trim buffer, OMCL DCA gate, NVDA reserve, future hedge-sleeve funding | 15.5% | 13.63% | −1.87 | ~$6.11 |

No position breaches a hard weight-based mechanical trigger today. NVDA+OMCL combined ~14.55% of pool / ~16.85% of equity — clean against both the 25% hard concentration trigger (~10.45pp buffer) and the 20% soft early-warning line (~5.45pp buffer). **Standing instruction unchanged: the next incremental core dollar still routes to VXUS, not pro-rata, per the 10/19 AI/semis core-tilt policy** — though with rule 6a's rate-shock pause still in effect (now reinforced by the confirmed 12/9 Fed hike to 4.00-4.25% and a hawkish 2027 dot plot), no new core or satellite capital is contemplated regardless.

---

## Core holdings

- **VTI (core, 26% target)** — At 28.05% (+2.05pp), modestly overweight, inside the 5pp band. Unrealized -7.44%. No change to target; not extended enough above target to force a trim on its own, and rule 6a's pause blocks any add regardless.
- **VXUS (core, 27% target)** — At 26.51% (-0.49pp), modestly underweight, inside band. Unrealized -8.55%. Remains the designated recipient of the next incremental core dollar, once/if the rate-shock pause lifts.

## Satellite holdings

- **NVDA (satellite, 7% target, ±5pp band, 12% ceiling, 10.5%/+3.5pp trim trigger, drawdown-review gate below ~$114.00)** — Actual 6.68% of pool / 7.73% of equity, **-40.11% unrealized** vs. $201.40 avg cost — a new post-entry worst, driven by broad multiple compression (every held position red this week), not an idiosyncratic NVDA break. The confirmed-close drawdown gate has not fired (last confirmed close $123.62, 12/14, ~8.4% above $114.00) but BW's live-price buffer read has compressed to ~5.8-6%, the thinnest since adoption. The two-part governance disqualifier (confirmed national-security finding, or board action limiting Huang's authority) remains unfired. **No trim, no add** — sizing-wise NVDA is at target, and a gate that hasn't fired doesn't get front-run.
- **XLE (satellite, 10.5% target, 12% ceiling)** — Actual 11.08%, modestly above the tightened target, in-band against the tightened ceiling. Unrealized flipped to **-0.63%**, the first net-negative mark-to-market this position has shown since entry — worth noting since BR's prior reports repeatedly cited XLE as "the book's only consistently-gaining position," a framing that no longer holds. Valuation-review gate remains adopted-but-not-fired (MS's own 12/14 call: the Brent-easing leg is single-sourced/partial, and XLE's own equity price has not been independently reconfirmed against it). No trim today.
- **GEHC (satellite, 4% target, ±5pp band, 7.5%/+3.5pp trim trigger)** — Actual 6.18% (+2.18pp), still this book's best winner by unrealized return (**+10.92%**). **Pre-committed trim action stands: if/when the 7.5% line fires (currently ~1.32pp away), trim back to the 6% band-midpoint**, proceeds split toward (1) the defensive/low-beta hedge sleeve and (2) OMCL's DCA gate.
- **OMCL (satellite, 10% target)** — Actual 7.87% (DCA-gate-designed underweight), trading ~$33.19, **-29.38% unrealized**, cushion to MS's $29.0 bear floor ~14.4% — comfortable, not breached. The DCA gate (rule 18) continues to correctly block any new capital: pool deeply net-negative (-10.31%), ~$7.66 short of the +$2.50-accumulated-profit threshold. The pre-committed $33.00 structural-break trim/funding plan (written 12/2) remains the standing instruction if a genuine thesis break is ever found — no trim, no add today.

---

## Expected annual return range (historical-data-based, blended)

Using long-run historical annualized total-return bands for each sleeve (not this book's own short, loss-heavy track record, which is not statistically meaningful at ~5 months):

| Sleeve | Historical annualized band | Weight basis |
|---|---|---|
| VTI (US total market) | ~9-11% | Core |
| VXUS (ex-US developed+EM) | ~5-8% | Core |
| NVDA (single-name AI/semis) | highly bimodal: +30%+ in AI-capex-up years, -40%+ in de-rating years (this book's own live experience spans both in five months) | Satellite |
| XLE (energy sector equities) | ~6-9% long-run, with a wide commodity-cycle overlay | Satellite |
| GEHC / OMCL (healthcare-tech) | ~8-11% long-run for the sector, wider for single names | Satellite |

**Blended portfolio expectation at current weights: roughly 8-13% annualized under a normal regime**, with realized variance this book has actually lived through running far wider in both directions (NVDA alone has swung from a governance-driven -8% to +29% single-session, before this month's -40% unrealized mark). Treat the point estimate as directionally useful for multi-year planning, not as a forecast for any given month — this book's own five-month history (-10.3% pool) is well within a single bad early draw from this distribution, not evidence the estimate is wrong.

## Expected maximum drawdown in a bad year

BW's own modeled recession-stress scenario (13:42 ET report) estimates an **incremental ~-29% pool drawdown on top of today's already-realized -10.31%** under a full risk-off scenario — i.e., a genuinely bad year from here could plausibly take the pool to roughly **-35% to -40%** cumulative from the $50 base before any mechanical gate forces a review, given NVDA's 40%+ single-name loss potential, OMCL's historically wide DCF discount/premium swings, and the diversified core sleeves' own ~20-25% historical peak-to-trough drawdowns in a genuine equity bear market. This book's current -40.11% unrealized NVDA mark, on a position sized at target (not overweight), is itself a live illustration of how a single satellite name can carry a drawdown multiple of the blended portfolio figure above without yet breaching any policy limit — the ±5pp bands and hard ceilings exist to cap how much of that single-name pain the book can carry, not to prevent it from happening at all.

## Rebalancing schedule and trigger rules

This book rebalances **on pre-committed, falsifiable triggers, not a fixed calendar** (rule 7/12): a scheduled rebalance date would either act on noise or miss a real breach sitting unaddressed between dates. Live mechanical gates, all currently unfired:
1. **GEHC drift-trim: 7.5% of pool** (currently 6.18%, ~1.32pp away) — trims to 6% band-midpoint on fire.
2. **XLE pool-weight ceiling: 12%** (currently 11.08%, ~0.92pp away) — trims toward 10-11% band on fire; **XLE valuation-review gate** (a confirmed Brent/price-decoupling read, or two consecutive fresh MS reads wider than -35% against a confirmed current price) runs in parallel, not yet fired.
3. **NVDA drawdown-review gate: a confirmed close below $114.00** (currently ~8.4% above at the last confirmed close, live buffer compressed to ~5.8-6%) — fires a mandatory review, not an automatic trim.
4. **NVDA single-name (18-20%) and NVDA+OMCL combined (25%) concentration triggers** — both far from firing (~14.55%/16.85% combined).
5. **OMCL $29.00 bear-floor structural-break review**, and the **$33.00 confirmed-close structural-break trim/funding plan** (50% trim on a found break, proceeds to cash, not a swap).
6. **OMCL DCA gate: pool ≥ $52.50** (currently $44.845, ~$7.66 away) — mandatory review of a tranche OMCL add on fire, not an automatic buy.
7. **Rate-shock pause (rule 6a):** in continuous effect since 2026-09-02, reinforced by the confirmed 12/9 Fed hike to 4.00-4.25% — blocks new core/high-multiple adds until the 10yr yield clears two consecutive closes back below ~4.75%, or a fresh cross-desk read lifts it explicitly.

Every gate above is a **forced decision point, not an automatic trade** — this is a deliberate, repeatedly-validated design choice (rule 7/15/16), not an oversight.

## Tax efficiency strategy (taxable account)

This is a taxable cash account, and as of this run **five of six held positions carry an unrealized loss** (NVDA -40.11%, OMCL -29.38%, VXUS -8.55%, VTI -7.44%, XLE -0.63%; only GEHC is a gain, +10.92%). With roughly five weeks left in the 2026 tax year:
- **At this account's dollar scale, deliberate tax-loss harvesting is not worth transacting for its own sake** — the realized-loss amounts involved are cents-to-low-dollars, well under any amount that would move the $3,000/year capital-loss deduction needle, and every realized loss here is short-term (all positions entered within the last five months), so there is no long-term/short-term rate arbitrage to capture either.
- **The standing instruction remains the right one: if any mechanical trigger above fires before 12/31, execute it before year-end rather than deferring into January at zero extra tax cost** — a forced trim (GEHC) or a structural-break trim (OMCL) realizes a loss or gain exactly when the trigger says to anyway, so there's no reason to defer purely for a tax-year boundary that doesn't change the economics at this scale.
- **Wash-sale discipline, flagged for the first time given how close several positions now sit to their own revisit lines:** if GEHC's drift-trim or OMCL's structural-break trim fires in the next five weeks, do not repurchase the same security within 30 days if a tax loss is realized (GEHC is currently a gain, so this is moot for GEHC specifically; it would matter only for a future OMCL trim, which — per the standing 12/2 plan — routes proceeds to cash, not a repurchase, so wash-sale risk is already designed out).
- No fractional-share, dividend-reinvestment, or state-tax-nexus issues apply at this account's scale beyond what's already on file.

## Dollar-cost-averaging plan for redeploying profits

This book has exactly one standing DCA mechanism, **the OMCL DCA gate (rule 18):** once pool value (equity + cash − $50 base) reaches **$52.50** (i.e., +$2.50 of accumulated profit), that fires a mandatory review — not an automatic buy — to add to OMCL, this book's widest-discount name (MS's DCF: **+35.2% undervalued at base case**, unchanged this run), sized and executed in **tranches**, never a lump sum. As of this run the gate sits **~$7.66 away** (pool $44.845, needs $52.50) — the pool would need to recover roughly 17% from here before the gate is even reachable, so this remains firmly theoretical, not a near-term planning item. When it does fire: verify live via Robinhood, confirm no fresh OMCL-specific structural break has emerged, and size the first tranche modestly (consistent with every other first-tranche sizing in this book's history) rather than deploying the full available amount at once. **No other position has a standing DCA mechanism** — GEHC's and NVDA's add paths both require an explicit overweight case from this desk, not just "it's cheaper," per rule 4/6's don't-average-down-on-price-alone discipline, which this book has applied consistently since the OMCL gate's own 9/9 addendum explicitly declined a price-linked secondary trigger for exactly this reason.

## Areas to watch per recent WEF / macro-policy discussion (fresh this run)

- **Davos 2027 runs January 18-22** (the WEF's own site, ~5 weeks out) — reporting (McKinsey, NewKerala) frames the agenda around five tracks (people, technology, growth, planet, geoeconomics), with AI, labor-market disruption, and geopolitical tensions expected to dominate discussion. This lines up directly with this book's two largest live risk factors: the AI-capex/valuation debate (NVDA, and by extension the broad market's own AI-driven multiple expansion) and geoeconomic/supply-shock risk (XLE's stated hedge rationale). No Global Risks Report 2027 release date found yet this run — worth a dedicated check closer to the date, since that report (typically released just ahead of the Annual Meeting) has previously flagged macro-financial and geopolitical risk themes directly relevant to this book's own risk-factor framing.
- **2027 Street outlook is unusually wide and unusually bullish at the same time** — year-end 2027 S&P 500 targets now cluster from Bank of America's 7,800 (bear case: slowing profit growth, rising rates, a possible AI-capex slowdown) to Deutsche Bank/Yardeni's 9,000 (bull case: AI/semis earnings growth, Barclays estimating semis+hardware could drive at least half of 2027-28 S&P earnings growth), with most major houses (Goldman, Morgan Stanley ~8,700; JPMorgan/UBS/Wells Fargo ~8,200; Citi ~8,300) landing in between — a median near 8,500. The dispersion itself is a signal: **the same AI-earnings-growth-vs-AI-capex-slowdown tension that sits inside this book's own NVDA governance/concentration risk is the single biggest swing factor in every major bank's own 2027 call.** This supports, rather than overrides, this desk's standing stance: don't let either the bull or the bear case from the Street substitute for this book's own mechanical gates.
- **The 12/9 Fed hike's 2027 dot plot is the single most consequential confirmed macro fact on file.** Markets took the hike itself in stride (priced in) but reacted to the hawkish forward path; corroborating sources now describe money markets trimming 2027 hike expectations from two to one in the days since, and Truist flags the next hike as more likely March than January — a modest dovish walk-back worth tracking, though not yet enough to lift rule 6a's pause (which requires two consecutive 10yr closes back below ~4.75%, not a futures-market repricing — per rule 17's own discipline against treating a probabilistic signal as the trigger itself).

---

## One-page investment policy statement (for the trader to follow)

1. **Capital:** $50 base + accumulated profits only; the account's other ~$50 is an untouchable reserve. Current pool ≈$44.845 (-10.31% accumulated loss).
2. **Target allocation (pool basis):** Core VTI 26% / VXUS 27% (53% core); Satellite NVDA 7% / XLE 10.5% / GEHC 4% / OMCL 10% (31.5% satellite); Cash 15.5%.
3. **Live mechanical gates (none fired today):** GEHC 7.5%-pool trim-review (~1.32pp away, closest gate on the book); XLE 12% pool ceiling (~0.92pp away) + valuation-review gate; NVDA drawdown-review gate at a confirmed close <$114.00 (live buffer compressed to ~5.8-6%, the most urgent watch item this run even though unfired); NVDA 18-20% single-name / NVDA+OMCL 25% combined concentration triggers (both far); OMCL $29.00 bear-floor and $33.00 structural-break reviews (neither breached); OMCL DCA gate at pool ≥$52.50 (~$7.66 away).
4. **Governance disqualifier for NVDA (unchanged two-part bar):** a confirmed national-security/trade-secret-compromise finding, OR a board action limiting Huang's authority. Neither has fired.
5. **Rate-shock pause (rule 6a) stands:** the Fed hiked 25bp to 4.00-4.25% on 12/9 with a hawkish 2027 dot plot. No new core or satellite adds funded from cash while this pause is in effect; lifts only on two consecutive 10yr closes back below ~4.75%, or an explicit fresh cross-desk read.
6. **No stop-loss mandated. Equities/ETFs only. No options.**
7. **Every gate above is a forced decision point, not an automatic trade** — act on the trigger firing, never on price action or headlines alone (rules 1, 2, 5).
8. **Tax discipline:** a trigger that fires before 12/31 should execute before year-end, not be deferred into January, since the economics are identical and the trigger's own timing already governs.
9. **This desk judges the book against this policy, not the news cycle — the news cycle is the other four desks' job.**

---
*Past reports: `git log -p -- trading-experiment/analysts/br-portfolio-builder.md`. Sources this run (WebSearch): "Wall Street 2027 outlook S&P 500 target strategists December 2026"; "World Economic Forum Davos January 2027 agenda global risks report"; "Federal Reserve December 9 2026 rate hike reaction markets this week". Internal: trading-experiment/state.md (positions/holdings/gates, read via targeted offset given file size); analysts/bw-risk-assessment.md, ms-dcf-valuation.md, gs-stock-screener.md, jpm-earnings-analyzer.md (all freshest-on-disk as of this run).*
