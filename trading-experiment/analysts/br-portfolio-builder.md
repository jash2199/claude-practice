# BR Portfolio Builder — Investment Policy Report

**Date: 2026-12-17 (Thursday, regular session), ~15:13 ET** (verified via `TZ=America/New_York date`; task fired ~20:10 UTC). Persona file re-read fresh this run — no edits by Jash since the last cycle; mandate, format, and stance unchanged. Prior report: 2026-12-16 ~15:14 ET (one day stale at the time — now current). Figures below use the trader's own 2026-12-17 ~14:35 ET `get_portfolio`-derived state.md entry (the freshest on file, seventh run of the day today), cross-checked against BW's 13:42 ET report (risk grade **D-**, held, seventh-plus consecutive cycle at this level), GS's 14:41 ET-dated report (12/16, freshest on disk), MS's 09:15 ET report, and JPM's 08:13 ET report. *Per house rule, this desk does not have direct Robinhood access — figures below are relayed, not independently pulled.*

---

## TOP OF REPORT — single biggest gap vs. policy

**The single biggest numeric gap is OMCL, by a clear margin: -2.61pp underweight (7.39% actual vs. 10% target, pool-basis).** This is a by-design gap, not drift — OMCL's own rule-18 DCA gate blocks any new capital until the pool reaches ~$52.50 in accumulated profit (currently ~$6.65 away at $45.849) — but it is still the largest absolute deviation on the book today, larger than VTI's +2.28pp, cash's -2.17pp, or GEHC's +2.07pp. The mechanism is working as intended (the gap exists because OMCL is this book's largest unrealized loser, -32.21%, not because this desk chose to starve it), but "by design" doesn't mean "not the biggest gap" — it is, and it stays that way until the pool recovers enough to reach the gate.

Second-largest, and the closest-to-firing live mechanical trigger on the book: **GEHC remains +2.07pp overweight (6.07% actual vs. 4% target) — ~1.43pp from the 7.5% drift-trim line**, essentially unchanged from yesterday (6.07% is below the new proximity-persistence sub-rule's 6.5% counting threshold, so that clock still has not started). No new decision required on GEHC this run beyond what was already reaffirmed 12/16.

A standing open item resolved explicitly this run, per rule 16 (a time-boxed question needs a decision, not indefinite drift): see "NVDA target: 7% reaffirmed, unwind declined" under Satellite holdings below.

---

## Asset allocation table (target vs. live actual, pool basis)

Pool value: **≈$45.849** (base $50, ≈-$4.151 accumulated loss, **-8.30%** — per the trader's 2026-12-17 ~14:35 ET `get_portfolio` read, seventh run of the day). Total account ≈$95.849 (pool + untouchable ~$50 reserve). Deployable cash **$6.11 (13.33% of pool)**.

| Category | Ticker | Role | Target % (pool) | Actual % (pool) | Gap (pp) | Actual $ (approx.) |
|---|---|---|---|---|---|---|
| **Core** | VTI | US broad-market beta | 26% | 28.28% | +2.28 | ~$12.97 |
| **Core** | VXUS | Ex-US diversification | 27% | 26.40% | −0.60 | ~$12.10 |
| **Satellite** | NVDA | AI/semis conviction (7% target reaffirmed this run, 10.5% trim trigger / 12% ceiling; drawdown-review gate at a confirmed close below ~$114.00 — last confirmed close $123.28, 8.14% buffer; two-part governance disqualifier unfired) | 7% | 7.44% | +0.44 (on target) | ~$3.41 |
| **Satellite** | XLE | Energy / geopolitical supply-shock hedge (10.5% target, 12% ceiling; now trading above MS's own bull-case fair value, valuation-review gate condition (b) numerically close, pending tonight's confirmed close) | 10.5% | 11.09% | +0.59 | ~$5.09 |
| **Satellite** | GEHC | Healthcare-tech value (4% target, ±5pp band; 7.5%/+3.5pp trim trigger, ~1.43pp away) | 4% | 6.07% | +2.07 | ~$2.78 |
| **Satellite** | OMCL | Deepest-discount healthcare tech (bear floor $29.0, ~9.84% cushion, not breached; $33.00 structural-break review on file) | 10% | 7.39% (DCA-gated by design, rule 18) | **−2.61 (largest gap on the book, by design)** | ~$3.39 |
| **Reserve** | Cash | GEHC trim buffer, XLE trim buffer, OMCL DCA gate, NVDA reserve, future defensive-sleeve funding | 15.5% | 13.33% | −2.17 | ~$6.11 |

No position breaches a hard weight-based mechanical trigger today. NVDA+OMCL combined ~14.83% of pool / ~17.12% of equity — clean against both the 25% hard concentration trigger (~10.17pp buffer) and the 20% soft early-warning line (~5.17pp buffer). **Standing instruction unchanged: the next incremental core dollar still routes to VXUS, not pro-rata**, per the 10/19 AI/semis core-tilt policy — though with rule 6a's rate-shock pause still in effect (confirmed 12/9 Fed hike to 4.00-4.25%, hawkish 2027 dot plot), no new core or satellite capital is contemplated regardless.

---

## Core holdings

- **VTI (core, 26% target)** — At 28.28% (+2.28pp), modestly overweight, inside the 5pp band. Unrealized -4.60%, the shallowest VTI drawdown logged in weeks on the back of today's broad rally. No change to target; rule 6a's pause blocks any add regardless.
- **VXUS (core, 27% target)** — At 26.40% (-0.60pp), modestly underweight, inside band. Unrealized -6.90%. Remains the designated recipient of the next incremental core dollar, once/if the rate-shock pause lifts.

## Satellite holdings

- **NVDA target: 7% reaffirmed, unwind declined (satellite, ±5pp band, 10.5%/12% trim trigger, drawdown-review gate below ~$114.00).** This closes an item left open since 2026-11-23's reinstatement note, which flagged "whether the 11/12 10%→7% NVDA target cut should now partially unwind" for a future run to decide. Deciding it now rather than letting it drift unanswered further: **declined, target stays at 7%.** The case for unwinding has real substance — Huang's reinstatement is now four weeks clean, the 11/17 print cleared all four structural disqualifiers decisively, and the governance overhang hasn't deepened since 12/2's congressional-testimony flag. But the case against is stronger today specifically: NVDA just posted a +11.6%+ catalyst-free single-session move with no sourced cause (confirmed by BW, GS, JPM, and this desk's own read all hitting the same dateline wall today), held with zero hedging capacity. Raising a policy target on the back of an unexplained rally would reward exactly the kind of price-chasing rule 1/2/20 exist to prevent — a target revision needs its own affirmative case, not "the position got more expensive." Actual weight (7.44%) sits almost exactly on the reaffirmed target anyway, so this is a documentation decision, not a trade signal — no trim, no add.
- **XLE (satellite, 10.5% target, 12% ceiling)** — Actual 11.09%, modestly above target, in-band against the ceiling (~0.91pp away). Unrealized **+1.74%**, now the book's second-best performer and XLE's best mark in weeks on a seventh-plus straight green session. **Valuation-review gate, condition (b):** XLE is now trading **+2.13% above MS's own bull-case fair value (~$57.4)** — the widest margin above-bull-case logged yet, and the live price has been above bull-case for multiple consecutive intraday reads today. This desk's design intent for this gate requires a *confirmed close*, not an intraday tick, before treating a valuation-only trigger as fired (the same discipline applied to NVDA's drawdown gate) — tonight's close is the one to check. If it confirms a price above MS's bull case, that satisfies condition (b) for the first time and should trigger a mandatory review of trimming toward the 10-11% band at tomorrow's first run. No trim today.
- **GEHC drift-trim gate: unchanged from 12/16's reaffirmation (satellite, 4% target, ±5pp band, 7.5%/+3.5pp trim trigger)** — Actual 6.07% (+2.07pp), unrealized **+11.34%**, still this book's best winner by percentage. ~1.43pp from the 7.5% line, essentially flat vs. yesterday (today's rally lifted the pool denominator roughly in proportion). The proximity-persistence sub-rule adopted 12/16 has still not started counting — it begins the first day GEHC's pool weight closes ≥6.5%, and today's 6.07% remains below that. No new finding to add to 12/16's reaffirmation; 7.5% stands. No trim today.
- **OMCL (satellite, 10% target)** — Actual 7.39% (DCA-gate-designed underweight, the book's largest raw gap — see top of report), trading ~$31.86, **-32.21% unrealized**, cushion to MS's $29.0 bear floor ~9.84% — tightest cushion logged yet, worth watching but not breached. The DCA gate (rule 18) continues to correctly block any new capital: pool at -8.30%, ~$6.65 short of the +$2.50-accumulated-profit threshold needed to even reach $52.50. No trim, no add today.

---

## Expected annual return range (historical-data-based, blended)

Using long-run historical annualized total-return bands for each sleeve (not this book's own short, loss-heavy track record, which is not statistically meaningful at ~5 months):

| Sleeve | Historical annualized band | Weight basis |
|---|---|---|
| VTI (US total market) | ~9-11% | Core |
| VXUS (ex-US developed+EM) | ~5-8% | Core |
| NVDA (single-name AI/semis) | highly bimodal: +30%+ in AI-capex-up years, -40%+ in de-rating years (this book's own live experience spans both in five months, plus a governance-crisis round trip) | Satellite |
| XLE (energy sector equities) | ~6-9% long-run, with a wide commodity-cycle overlay | Satellite |
| GEHC / OMCL (healthcare-tech) | ~8-11% long-run for the sector, wider for single names | Satellite |

**Blended portfolio expectation at current weights: roughly 8-13% annualized under a normal regime**, unchanged from 12/16's estimate — this month's round of 2027 Street outlooks doesn't move the number, it reinforces the diversification point below. Realized variance this book has actually lived through continues to run far wider in both directions than this band implies (NVDA alone has round-tripped from a governance-crisis low near $158 to a recovery near $137-138 inside six weeks).

## Expected maximum drawdown in a bad year

BW's own modeled recession-stress scenario (13:42 ET report) estimates an **incremental ~-28.8% pool drawdown on top of today's already-realized -8.18-8.30%** under a full risk-off scenario — i.e., a genuinely bad year from here could plausibly take the pool to roughly **-33% to -38%** cumulative from the $50 base before any mechanical gate forces a review, essentially unchanged from 12/16's estimate. The live illustration remains NVDA: a position sized exactly at policy target (not overweight) is still carrying a -31.75% unrealized mark after a governance crisis, resignation, and reinstatement — a single satellite name can and does carry drawdown multiples of the blended figure above without breaching any weight-based policy limit. The bands and ceilings cap how much single-name pain the book can carry; they don't prevent the pain itself.

## Rebalancing schedule and trigger rules

This book rebalances **on pre-committed, falsifiable triggers, not a fixed calendar** (rule 7/12): a scheduled rebalance date would either act on noise or miss a real breach sitting unaddressed between dates. Live mechanical gates, all currently unfired:
1. **GEHC drift-trim: 7.5% of pool** (currently 6.07%, ~1.43pp away) — trims to 6% band-midpoint on fire. Proximity-persistence sub-rule not yet counting (needs a close ≥6.5%).
2. **XLE pool-weight ceiling: 12%** (currently 11.09%, ~0.91pp away) — trims toward 10-11% band on fire; **XLE valuation-review gate** condition (b) is numerically satisfied intraday (price above MS's bull case) but pending tonight's confirmed-close reconfirmation before being treated as fired.
3. **NVDA drawdown-review gate: a confirmed close below $114.00** (currently ~8.14% above at the last confirmed close) — fires a mandatory review, not an automatic trim.
4. **NVDA single-name (18-20%) and NVDA+OMCL combined (25%) concentration triggers** — both far from firing (~14.83%/17.12% combined).
5. **OMCL $29.00 bear-floor structural-break review** (~9.84% cushion, tightening, watch closely), and the **$33.00 confirmed-close structural-break trim/funding plan** (currently well below $33, already in deep-discount territory).
6. **OMCL DCA gate: pool ≥ $52.50** (currently $45.849, ~$6.65 away) — mandatory review of a tranche OMCL add on fire, not an automatic buy.
7. **Rate-shock pause (rule 6a):** in continuous effect since 2026-09-02, reinforced by the confirmed 12/9 Fed hike to 4.00-4.25% — blocks new core/high-multiple adds until the 10yr yield clears two consecutive closes back below ~4.75%, or a fresh cross-desk read lifts it explicitly.

Every gate above is a **forced decision point, not an automatic trade** — this is a deliberate, repeatedly-validated design choice (rule 7/15/16), not an oversight.

## Tax efficiency strategy (taxable account)

This is a taxable cash account, and as of this run **five of six held positions carry an unrealized loss** (NVDA -31.75%, OMCL -32.21%, VXUS -6.90%, VTI -4.60%; only XLE +1.74% and GEHC +11.34% are gains — a meaningfully smaller loss-side list than 12/16's, on today's rally). With roughly two weeks left in the 2026 tax year:
- **At this account's dollar scale, deliberate tax-loss harvesting is not worth transacting for its own sake** — the realized-loss amounts involved are cents-to-low-dollars, well under any amount that would move the $3,000/year capital-loss deduction needle, and every realized loss here would be short-term (all positions entered within the last five months), so there is no long-term/short-term rate arbitrage to capture either.
- **The standing instruction remains the right one: if any mechanical trigger above fires before 12/31, execute it before year-end rather than deferring into January at zero extra tax cost.** With XLE's valuation gate and OMCL's bear-floor cushion both tightening, this is worth restating explicitly with two weeks left on the clock.
- **Wash-sale discipline unchanged:** a future OMCL structural-break trim routes proceeds to cash, not a repurchase, so wash-sale risk there is already designed out. GEHC's and XLE's prospective trims (if either gate fires) would realize *gains*, so wash-sale rules don't apply to them at all.
- No fractional-share, dividend-reinvestment, or state-tax-nexus issues apply at this account's scale beyond what's already on file.

## Dollar-cost-averaging plan for redeploying profits

This book has exactly one standing DCA mechanism, **the OMCL DCA gate (rule 18):** once pool value (equity + cash − $50 base) reaches **$52.50** (i.e., +$2.50 of accumulated profit), that fires a mandatory review — not an automatic buy — to add to OMCL, this book's widest-discount name (MS's DCF: **+30.9% undervalued at base case**, essentially flat this run). As of this run the gate sits **~$6.65 away** (pool $45.849, needs $52.50) — closer than 12/16's $7.61 gap on today's rally, but the pool would still need to recover roughly 14.5% from here before the gate is even reachable. When it does fire: verify live via Robinhood, confirm no fresh OMCL-specific structural break has emerged, and size the first tranche modestly, consistent with every other first-tranche sizing in this book's history. **No other position has a standing DCA mechanism** — GEHC's and NVDA's add paths both require an explicit overweight case from this desk, not just "it's cheaper," per rule 4/6's don't-average-down-on-price-alone discipline.

## Areas to watch per recent WEF / macro-policy discussion (fresh this run)

- **Davos 2027 dates and theme confirmed this run: the 57th Annual Meeting runs January 18-22, 2027 — about four and a half weeks out — under the theme "Deliberate Conversations on the Future."** The published agenda spans five tracks (people, technology, growth, planet, geoeconomics), with explicit framing around "empowering humanity in the age of AI," turning energy/infrastructure into "an accelerant of prosperity," and "resilience in a more contested world." Early previews already flag AI/jobs and geopolitical tension as the two themes expected to dominate — directly the same two risk factors this book carries through NVDA (AI concentration/governance) and XLE (geopolitical energy-supply hedge), respectively. No fresher Global Risks Report release date found this run.
- **This month's round of 2027 house views (UBS, J.P. Morgan, Aberdeen, Russell, Allspring), re-checked this run, still converges on the same point flagged 12/16: diversify away from pure equity concentration into bonds/income, not just more equity.** UBS ranks bonds and commodities above equities for 2027 risk-reward and separately flags the top-10 S&P names at ~39% of the index — the same AI-mega-cap concentration this book carries in miniature through NVDA and, diluted, through VTI. J.P. Morgan's "BID" framework (Broaden, Income, Diversification) again names fixed income as the tool that prepares a portfolio for recession risk in a way cash alone doesn't; Russell puts recession risk at ~35% for 2027; Aberdeen cites high valuations plus persistent inflation as its own case for diversification. None of this is new information vs. 12/16 — it's a second independent confirmation of the same consensus, not a reason to change course today.
- **Still no bond ETF screen on file.** This desk's mandate remains equities/ETFs only, no options — but repeats 12/16's specific recommendation with a concrete name attached: when GEHC's or XLE's next trim proceeds route to the still-unbuilt defensive/low-beta sleeve, the candidate this desk recommends for GS to screen is a very-short-duration Treasury ETF — **SGOV** (iShares 0-3 Month Treasury Bond ETF) as primary, **SHV** (iShares Short Treasury Bond ETF) as an alternate with slightly longer duration — chosen over a broader aggregate-bond fund specifically because this account's size and horizon call for minimal duration risk and maximal liquidity in the defensive sleeve, not a yield reach. Not actionable today (rule 6's cross-vetting cycle hasn't run on either ticker), but now a named candidate rather than an abstract placeholder.
- **The 12/9 Fed hike's hawkish 2027 dot plot remains the single most consequential confirmed macro fact on file**, still the reason rule 6a's pause stands; unchanged since 12/16.

---

## One-page investment policy statement (for the trader to follow)

1. **Capital:** $50 base + accumulated profits only; the account's other ~$50 is an untouchable reserve. Current pool ≈$45.849 (-8.30% accumulated loss).
2. **Target allocation (pool basis):** Core VTI 26% / VXUS 27% (53% core); Satellite NVDA 7% / XLE 10.5% / GEHC 4% / OMCL 10% (31.5% satellite); Cash 15.5%. **NVDA's 7% target reaffirmed this run — the 11/23-flagged unwind question is now closed, declined, not left open.**
3. **Live mechanical gates (none fired today):** GEHC 7.5%-pool trim-review (~1.43pp away); XLE 12% pool ceiling (~0.91pp away) + valuation-review gate (condition (b) numerically met intraday, pending tonight's confirmed close); NVDA drawdown-review gate at a confirmed close <$114.00 (~8.14% buffer); NVDA 18-20% single-name / NVDA+OMCL 25% combined concentration triggers (both far); OMCL $29.00 bear-floor (~9.84% cushion, tightest yet) and $33.00 structural-break reviews (neither breached); OMCL DCA gate at pool ≥$52.50 (~$6.65 away).
4. **Governance disqualifier for NVDA (unchanged two-part bar):** a confirmed national-security/trade-secret-compromise finding, OR a board action limiting Huang's authority. Neither has fired.
5. **Rate-shock pause (rule 6a) stands:** the Fed hiked 25bp to 4.00-4.25% on 12/9 with a hawkish 2027 dot plot. No new core or satellite adds funded from cash while this pause is in effect; lifts only on two consecutive 10yr closes back below ~4.75%, or an explicit fresh cross-desk read.
6. **No stop-loss mandated. Equities/ETFs only. No options.**
7. **Every gate above is a forced decision point, not an automatic trade** — act on the trigger firing, never on price action or headlines alone (rules 1, 2, 5).
8. **Tax discipline:** a trigger that fires before 12/31 should execute before year-end, not be deferred into January, since the economics are identical and the trigger's own timing already governs. Two weeks left on the clock.
9. **Defensive-sleeve asset class and candidate ticker now named:** SGOV (primary) or SHV (alternate) — a low-duration Treasury ETF, pending a GS screen — not open-ended cash, and not more equity.
10. **This desk judges the book against this policy, not the news cycle — the news cycle is the other four desks' job.**

---
*Past reports: `git log -p -- trading-experiment/analysts/br-portfolio-builder.md`. Sources this run (WebSearch): "World Economic Forum Davos 2027 annual meeting theme agenda global risks" (WEF's own Davos 2027 page, McKinsey explainer); "asset allocation strategists 2027 outlook recession risk portfolio December 2026" (UBS Year Ahead 2027, J.P. Morgan Market Outlook 2027, Aberdeen House View, Russell Investments, Allspring 2027 Investment Outlook). Internal: trading-experiment/state.md (positions/holdings/gates, read via targeted offset given file size); analysts/bw-risk-assessment.md (13:42 ET), ms-dcf-valuation.md (09:15 ET), gs-stock-screener.md (12/16 ~14:41 ET, freshest on disk), jpm-earnings-analyzer.md (08:13 ET) — all freshest-on-disk as of this run.*
