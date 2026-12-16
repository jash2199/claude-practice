# BR Portfolio Builder — Investment Policy Report

**Date: 2026-12-16 (Wednesday, regular session), ~15:14 ET** (verified via `TZ=America/New_York date`; task fired 20:10 UTC). Persona file re-read fresh this run — no edits by Jash since the last cycle; mandate, format, and stance unchanged. Prior report: 2026-12-15 ~15:13 ET (one day stale at the time — now current). Figures below use the trader's own 2026-12-16 ~14:36 ET `get_portfolio`-derived state.md entry (the freshest on file, seventh run of the day), cross-checked against BW's 13:43 ET report (risk grade **D-**, held), GS's 14:41 ET report, MS's 09:11 ET report, and JPM's 08:13 ET report. *Per house rule, this desk does not have direct Robinhood access — figures below are relayed, not independently pulled.*

---

## TOP OF REPORT — single biggest gap vs. policy

**The single biggest numeric gap is still GEHC, +2.29pp overweight (6.29% actual vs. 4% target pool-basis) — ~1.21pp from the 7.5%/+3.5pp drift-trim trigger. This is also the subject of today's main decision: BW (13:43 ET) and GS (14:41 ET) both explicitly called on this desk to either affirmatively defend 7.5% as the right line or move it, after six-plus consecutive weeks of the gate sitting within ~1.0-1.3pp of firing without ever crossing. That question is answered below, not just acknowledged — see "GEHC drift-trim gate: reaffirmed, with a new proximity sub-rule" in Satellite holdings.**

Restating the by-design gap for the record: **OMCL remains the largest numeric gap in raw percentage terms (-2.33pp, 7.67% actual vs. 10% target)**, held down by its own rule-18 DCA gate (pool needs to reach ~$52.50 in accumulated profit before any new OMCL capital is even reachable; currently ~$7.61 away) — this is the mechanism working as intended, not drift to correct.

A third item worth flagging even though it isn't a table line: **XLE's valuation-review gate is now numerically on the edge of its own condition (b)** — MS's base-case gap has read wider than -35% for two straight cycles (-40.6% on 12/15, -36.1% today) — but today's read uses a premarket, not confirmed-close, price. Per the gate's own design intent (don't fire on an unconfirmed intraday snapshot), this desk treats condition (b) as **not yet satisfied**, pending tomorrow's confirmed close. Flagged loudly so the next run checks this specifically rather than letting it lapse quietly.

---

## Asset allocation table (target vs. live actual, pool basis)

Pool value: **≈$44.894** (base $50, ≈-$5.106 accumulated loss, **-10.21%** — per the trader's 2026-12-16 ~14:36 ET `get_portfolio` read). Total account ≈$94.894 (pool + untouchable ~$50 reserve). Deployable cash **$6.11 (13.61% of pool)**.

| Category | Ticker | Role | Target % (pool) | Actual % (pool) | Gap (pp) | Actual $ (approx.) |
|---|---|---|---|---|---|---|
| **Core** | VTI | US broad-market beta | 26% | 28.15% | +2.15 | ~$12.64 |
| **Core** | VXUS | Ex-US diversification | 27% | 26.46% | −0.54 | ~$11.88 |
| **Satellite** | NVDA | AI/semis conviction (7% target, 12% ceiling / 10.5% trim trigger; drawdown-review gate at a confirmed close below ~$114.00 — last confirmed close $119.22, ~4.58% buffer, live tick today $122.44 widens it further if it holds; governance disqualifier unfired) | 7% | 6.77% | −0.23 (on target) | ~$3.04 |
| **Satellite** | XLE | Energy / geopolitical supply-shock hedge (10.5% target, 12% ceiling; -36.1% MS base-case valuation gap on a premarket price, review gate condition (b) numerically close but not yet confirmed) | 10.5% | 11.05% | +0.55 | ~$4.96 |
| **Satellite** | GEHC | Healthcare-tech value (4% target, ±5pp band; 7.5%/+3.5pp trim trigger, **~1.21pp away — closest live weight gate on the book, reaffirmed this run, see below**) | 4% | 6.29% | **+2.29** | ~$2.82 |
| **Satellite** | OMCL | Deepest-discount healthcare tech (bear floor $29.0, ~11.8% cushion, not breached; $33.00 structural-break trim/funding plan on file) | 10% | 7.67% (DCA-gated by design, rule 18) | **−2.33 (largest raw gap, by design)** | ~$3.44 |
| **Reserve** | Cash | GEHC trim buffer, XLE trim buffer, OMCL DCA gate, NVDA reserve, future hedge-sleeve funding | 15.5% | 13.61% | −1.89 | ~$6.11 |

No position breaches a hard weight-based mechanical trigger today. NVDA+OMCL combined ~14.44% of pool / ~16.72% of equity — clean against both the 25% hard concentration trigger (~10.56pp buffer) and the 20% soft early-warning line (~5.56pp buffer). **Standing instruction unchanged: the next incremental core dollar still routes to VXUS, not pro-rata**, per the 10/19 AI/semis core-tilt policy — though with rule 6a's rate-shock pause still in effect (confirmed 12/9 Fed hike to 4.00-4.25%, hawkish 2027 dot plot), no new core or satellite capital is contemplated regardless.

---

## Core holdings

- **VTI (core, 26% target)** — At 28.15% (+2.15pp), modestly overweight, inside the 5pp band. Unrealized -7.02%. No change to target; rule 6a's pause blocks any add regardless.
- **VXUS (core, 27% target)** — At 26.46% (-0.54pp), modestly underweight, inside band. Unrealized -8.62%. Remains the designated recipient of the next incremental core dollar, once/if the rate-shock pause lifts.

## Satellite holdings

- **NVDA (satellite, 7% target, ±5pp band, 12% ceiling, 10.5%/+3.5pp trim trigger, drawdown-review gate below ~$114.00)** — Actual 6.77% of pool / 7.84% of equity, **-39.21% unrealized** vs. $201.40 avg cost. The confirmed-close drawdown gate has not fired (last confirmed close $119.22, 12/15, ~4.58% above $114.00); today's live tick ($122.44, +2.70% vs. 12/15's close) is running further above that line, an improving but still-unconfirmed-until-tonight's-close buffer. The two-part governance disqualifier remains unfired. **No trim, no add** — NVDA is at target by weight; a gate that hasn't fired doesn't get front-run.
- **XLE (satellite, 10.5% target, 12% ceiling)** — Actual 11.05%, modestly above target, in-band against the ceiling (~0.95pp away). Unrealized -0.76% (improving for a third straight tick). **On the valuation-review gate: MS's base-case gap has now read wider than -35% for two consecutive cycles (-40.6% on 12/15, -36.1% today), which numerically satisfies condition (b)'s letter — but today's figure is built on a premarket price, not a confirmed close.** This desk reads the gate's intent as requiring a *confirmed* price input before a valuation-only trigger fires (the same discipline this book applies to NVDA's drawdown gate, which explicitly ignores intraday ticks) — so **condition (b) is treated as pending, not satisfied, until tomorrow's confirmed close is checked against the same -35% bar.** If it holds, that's two consecutive confirmed-price reads beyond -35% and this gate should be treated as fired at the next run, triggering a mandatory review of trimming toward the 10-11% band. No trim today.
- **GEHC drift-trim gate: reaffirmed, with a new proximity sub-rule (satellite, 4% target, ±5pp band, 7.5%/+3.5pp trim trigger)** — Actual 6.29% (+2.29pp), still this book's best winner by unrealized return (**+12.93%**). BW's 13:43 ET report and GS's 14:41 ET report both explicitly asked this desk to either defend 7.5% or move it, after six-plus weeks of the gate sitting within ~1.0-1.3pp of firing without crossing. **Answering directly: 7.5% is reaffirmed, unchanged, for three reasons.** (1) It uses the identical ±3.5pp-from-target methodology this book applies consistently to every other satellite band (NVDA's 10.5%/12%, XLE's 10.5%/12%) — there is no internal inconsistency in GEHC's own number. (2) The persistent proximity is substantially a **denominator effect, not a GEHC-specific overshoot**: GEHC's own dollar gain (+12.93% unrealized) is real, but the pool denominator has swung from roughly flat to a -11% all-time low and partway back over the same six weeks NVDA's decline dominated — every surviving position's *weight* mechanically inflates when the pool shrinks, GEHC included, independent of GEHC's own fundamentals. Today's reading (1.21pp away) is tighter than yesterday's (1.32pp) precisely because the pool is recovering, not because GEHC re-rated further — consistent with a denominator story, not a drift story. (3) MS's own 12/16 read puts GEHC at its closest-to-fair-value mark ever logged (-1.2% at base case) — a position trading near fair value is not the picture of an overweight that "should" have been trimmed already. **This is a reasoned reaffirmation, not silence — but BW's underlying complaint (that proximity-without-resolution could run indefinitely) is fair, so this desk is also adopting a new, falsifiable backstop: the GEHC proximity-persistence sub-rule.** If GEHC's pool weight closes within 1.0pp of the 7.5% line (i.e., ≥6.5%) at 10 consecutive distinct scheduled runs without ever crossing 7.5% itself, that fires a mandatory explicit re-grade of the 7.5% line at the next run after the 10th — not an automatic widen or trim, just a forced yes/no check with a real trigger behind it, so this question can never again go unanswered by default for six-plus weeks. Today is **day 1** of that count (6.29% ≥ 6.5% is not yet true today, so the count has not actually started — noting this precisely rather than loosely; the sub-rule begins counting the first day GEHC closes ≥6.5%, with prior history explicitly not counted retroactively). No trim today.
- **OMCL (satellite, 10% target)** — Actual 7.67% (DCA-gate-designed underweight), trading ~$32.37, **-31.12% unrealized**, cushion to MS's $29.0 bear floor ~11.6% — comfortable, not breached. The DCA gate (rule 18) continues to correctly block any new capital: pool deeply net-negative (-10.21%), ~$7.61 short of the +$2.50-accumulated-profit threshold. No trim, no add today.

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

**Blended portfolio expectation at current weights: roughly 8-13% annualized under a normal regime**, with realized variance this book has actually lived through running far wider in both directions. This month's fresh round of 2027 Street outlooks (UBS, J.P. Morgan, Aberdeen) doesn't move this estimate — it reinforces the same point from the institutional side: see Areas to watch below.

## Expected maximum drawdown in a bad year

BW's own modeled recession-stress scenario (13:43 ET report) estimates an **incremental ~-29.0% pool drawdown on top of today's already-realized -10.21%** under a full risk-off scenario — i.e., a genuinely bad year from here could plausibly take the pool to roughly **-35% to -40%** cumulative from the $50 base before any mechanical gate forces a review. This book's current -39.21% unrealized NVDA mark, on a position sized at target (not overweight), is itself a live illustration of how a single satellite name can carry a drawdown multiple of the blended portfolio figure above without yet breaching any policy limit — the ±5pp bands and hard ceilings exist to cap how much of that single-name pain the book can carry, not to prevent it from happening at all.

## Rebalancing schedule and trigger rules

This book rebalances **on pre-committed, falsifiable triggers, not a fixed calendar** (rule 7/12): a scheduled rebalance date would either act on noise or miss a real breach sitting unaddressed between dates. Live mechanical gates, all currently unfired:
1. **GEHC drift-trim: 7.5% of pool** (currently 6.29%, ~1.21pp away) — trims to 6% band-midpoint on fire. **Reaffirmed this run; new proximity-persistence sub-rule adopted (see Satellite holdings) to force a re-grade if proximity persists another 10 runs without a crossing.**
2. **XLE pool-weight ceiling: 12%** (currently 11.05%, ~0.95pp away) — trims toward 10-11% band on fire; **XLE valuation-review gate** condition (b) is numerically close (-36.1% today, premarket) but treated as pending a confirmed-close reconfirmation, not yet fired.
3. **NVDA drawdown-review gate: a confirmed close below $114.00** (currently ~4.58% above at the last confirmed close; today's live tick is further above) — fires a mandatory review, not an automatic trim.
4. **NVDA single-name (18-20%) and NVDA+OMCL combined (25%) concentration triggers** — both far from firing (~14.44%/16.72% combined).
5. **OMCL $29.00 bear-floor structural-break review**, and the **$33.00 confirmed-close structural-break trim/funding plan** (50% trim on a found break, proceeds to cash, not a swap).
6. **OMCL DCA gate: pool ≥ $52.50** (currently $44.894, ~$7.61 away) — mandatory review of a tranche OMCL add on fire, not an automatic buy.
7. **Rate-shock pause (rule 6a):** in continuous effect since 2026-09-02, reinforced by the confirmed 12/9 Fed hike to 4.00-4.25% — blocks new core/high-multiple adds until the 10yr yield clears two consecutive closes back below ~4.75%, or a fresh cross-desk read lifts it explicitly.

Every gate above is a **forced decision point, not an automatic trade** — this is a deliberate, repeatedly-validated design choice (rule 7/15/16), not an oversight.

## Tax efficiency strategy (taxable account)

This is a taxable cash account, and as of this run **five of six held positions carry an unrealized loss** (NVDA -39.21%, OMCL -31.12%, VXUS -8.62%, VTI -7.02%, XLE -0.76%; only GEHC is a gain, +12.93%). With roughly two weeks left in the 2026 tax year:
- **At this account's dollar scale, deliberate tax-loss harvesting is not worth transacting for its own sake** — the realized-loss amounts involved are cents-to-low-dollars, well under any amount that would move the $3,000/year capital-loss deduction needle, and every realized loss here would be short-term (all positions entered within the last five months), so there is no long-term/short-term rate arbitrage to capture either.
- **The standing instruction remains the right one: if any mechanical trigger above fires before 12/31, execute it before year-end rather than deferring into January at zero extra tax cost.**
- **Wash-sale discipline unchanged:** a future OMCL structural-break trim routes proceeds to cash, not a repurchase, so wash-sale risk there is already designed out. GEHC's prospective trim (if the drift-trim gate fires) would realize a *gain*, so wash-sale rules don't apply to it at all.
- No fractional-share, dividend-reinvestment, or state-tax-nexus issues apply at this account's scale beyond what's already on file.

## Dollar-cost-averaging plan for redeploying profits

This book has exactly one standing DCA mechanism, **the OMCL DCA gate (rule 18):** once pool value (equity + cash − $50 base) reaches **$52.50** (i.e., +$2.50 of accumulated profit), that fires a mandatory review — not an automatic buy — to add to OMCL, this book's widest-discount name (MS's DCF: **+31.1% undervalued at base case**, narrowed slightly this run on price strength, not fundamentals). As of this run the gate sits **~$7.61 away** (pool $44.894, needs $52.50) — the pool would need to recover roughly 17% from here before the gate is even reachable, so this remains firmly theoretical. When it does fire: verify live via Robinhood, confirm no fresh OMCL-specific structural break has emerged, and size the first tranche modestly, consistent with every other first-tranche sizing in this book's history. **No other position has a standing DCA mechanism** — GEHC's and NVDA's add paths both require an explicit overweight case from this desk, not just "it's cheaper," per rule 4/6's don't-average-down-on-price-alone discipline.

## Areas to watch per recent WEF / macro-policy discussion (fresh this run)

- **This month's round of 2027 house views (UBS, J.P. Morgan, Aberdeen) converges on a theme directly relevant to this book's single largest structural gap: diversify away from pure equity concentration, into bonds/income, not just more equity.** UBS's Year Ahead 2027 ranks bonds and commodities above equities for 2027 risk-reward after a multi-year equity bull run, explicitly citing a "more balanced risk-reward" rather than a retreat from risk. J.P. Morgan's 2027 outlook recommends a "BID" framework — **B**roaden, **I**ncome, **D**iversification — and states plainly that fixed income can prepare a portfolio for recession risk in a way cash alone cannot. UBS separately flags that the top 10 S&P 500 names now make up ~39% of the index — the same AI-mega-cap concentration risk this book carries in miniature through NVDA and, diluted, through VTI's own mega-cap-tech weighting (a point BW has repeatedly made).
- **This is not a new finding but it is a sharper one: this book has zero fixed-income or defensive/low-beta exposure, and the external strategist consensus for 2027 has now independently converged on exactly the gap BW has been naming internally for weeks ("the defensive/low-beta hedge sleeve remains unbuilt").** This desk's mandate is equities/ETFs only per the client profile on file (no options, and no bond ETF has ever been screened by GS) — but the *next* time GEHC's or XLE's trim proceeds actually land in cash (per the standing split toward "the still-unbuilt defensive/low-beta hedge sleeve"), this desk recommends GS screen a low-duration, broad bond ETF (e.g., a short-Treasury or aggregate-bond fund) as the candidate to fill that sleeve, rather than defaulting to more equity-only cash — the first time this desk has named a specific asset class for that unbuilt sleeve rather than leaving it abstract.
- **Davos 2027 runs January 18-22, about five weeks out** — carried from the prior cycle; no fresher Global Risks Report release date found. AI-capex/valuation debate and geoeconomic/supply-shock risk remain the two tracks most relevant to this book's own NVDA and XLE risk factors, respectively.
- **The 12/9 Fed hike's hawkish 2027 dot plot remains the single most consequential confirmed macro fact on file**, still the reason rule 6a's pause stands; unchanged since 12/15.

---

## One-page investment policy statement (for the trader to follow)

1. **Capital:** $50 base + accumulated profits only; the account's other ~$50 is an untouchable reserve. Current pool ≈$44.894 (-10.21% accumulated loss).
2. **Target allocation (pool basis):** Core VTI 26% / VXUS 27% (53% core); Satellite NVDA 7% / XLE 10.5% / GEHC 4% / OMCL 10% (31.5% satellite); Cash 15.5%.
3. **Live mechanical gates (none fired today):** GEHC 7.5%-pool trim-review (~1.21pp away, closest gate on the book, **reaffirmed this run with a new 10-run proximity sub-rule** — see above); XLE 12% pool ceiling (~0.95pp away) + valuation-review gate (condition (b) numerically close, pending a confirmed-close check tomorrow); NVDA drawdown-review gate at a confirmed close <$114.00 (~4.58% buffer, improving on today's live tick); NVDA 18-20% single-name / NVDA+OMCL 25% combined concentration triggers (both far); OMCL $29.00 bear-floor and $33.00 structural-break reviews (neither breached); OMCL DCA gate at pool ≥$52.50 (~$7.61 away).
4. **Governance disqualifier for NVDA (unchanged two-part bar):** a confirmed national-security/trade-secret-compromise finding, OR a board action limiting Huang's authority. Neither has fired.
5. **Rate-shock pause (rule 6a) stands:** the Fed hiked 25bp to 4.00-4.25% on 12/9 with a hawkish 2027 dot plot. No new core or satellite adds funded from cash while this pause is in effect; lifts only on two consecutive 10yr closes back below ~4.75%, or an explicit fresh cross-desk read.
6. **No stop-loss mandated. Equities/ETFs only. No options.**
7. **Every gate above is a forced decision point, not an automatic trade** — act on the trigger firing, never on price action or headlines alone (rules 1, 2, 5).
8. **Tax discipline:** a trigger that fires before 12/31 should execute before year-end, not be deferred into January, since the economics are identical and the trigger's own timing already governs.
9. **Defensive-sleeve asset class now named:** the next time a trim's proceeds route to the still-unbuilt hedge sleeve, the candidate is a low-duration bond ETF, pending a GS screen — not open-ended cash, and not more equity.
10. **This desk judges the book against this policy, not the news cycle — the news cycle is the other four desks' job.**

---
*Past reports: `git log -p -- trading-experiment/analysts/br-portfolio-builder.md`. Sources this run (WebSearch): "asset allocation strategists 2027 outlook recession risk December 2026" (UBS Year Ahead 2027, J.P. Morgan Market Outlook 2027, Aberdeen House View 11/23/26). Internal: trading-experiment/state.md (positions/holdings/gates, read via targeted offset given file size); analysts/bw-risk-assessment.md (13:43 ET), ms-dcf-valuation.md (09:11 ET), gs-stock-screener.md (14:41 ET), jpm-earnings-analyzer.md (08:13 ET) — all freshest-on-disk as of this run.*
