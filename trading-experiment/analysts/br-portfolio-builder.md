# BR Portfolio Builder — Investment Policy Report

**Date: 2026-12-18 (Friday, regular session), ~15:13 ET** (verified via `TZ=America/New_York date`; task fired ~20:10 UTC). Persona file re-read fresh this run — no edits by Jash since the last cycle; mandate, format, and stance unchanged. Prior report: 2026-12-17 ~15:13 ET. Figures below use the trader's own 2026-12-18 ~14:36 ET `get_portfolio`-derived state.md entry (the freshest on file, seventh run of the day today), cross-checked against BW's 13:41 ET report (risk grade **D-**, held), GS's 14:42 ET report (freshest on disk), MS's 09:12 ET report, and JPM's 08:20 ET report. *Per house rule, this desk does not have direct Robinhood access — figures below are relayed, not independently pulled.*

---

## TOP OF REPORT — single biggest gap vs. policy, and this run's one real decision

**The single biggest numeric gap remains OMCL, by design: -2.37pp underweight (7.63% actual vs. 10% target, pool-basis)** — narrower than yesterday's -2.61pp purely because today's rally lifted OMCL's price, not because any capital moved. The DCA gate (rule 18) still blocks new capital until the pool reaches ~$52.50 (currently ~$6.30 away); the gap is intended, not drift.

**But the decision this report actually needs to make is the one BW and GS have both now asked for explicitly, twice, across today's seven run cycles: this desk's own sign-off on trimming XLE.** XLE's valuation-review gate fired for real on 12/17's confirmed close (condition (b): a close above MS's bull-case fair value) and the trader's 08:40 ET run resolved it to **no trim**, reasoning that the gate's own named remedy — landing XLE's weight in this desk's 10-11% destination band — was already satisfied at the time (~11.08%). That resolution answered a *weight* question. It did not answer the *valuation* question, and BW is right that conflating the two is exactly how a working mechanism quietly stops working. Since that resolution, XLE's weight has drifted to **11.22% of pool** — modestly but now consistently above the top of this desk's own named 10-11% band, not a single noisy tick — while the valuation extreme the gate was built to catch has kept widening (+4.10% above MS's bull case, a fourth straight session, base-case gap -37.5% to -38.7% depending on the tick). This is the "materially higher drift" scenario this desk's own framework flagged yesterday as the next, easier test. **It has arrived. This desk's answer: yes.**

See "XLE: affirmative trim sign-off given" under Satellite holdings below for the full reasoning, size, and funding destination. GEHC's parallel ask is addressed separately and resolved differently — see below.

---

## Asset allocation table (target vs. live actual, pool basis)

Pool value: **≈$46.2053** (base $50, ≈-$3.7947 accumulated loss, **-7.59%** — per the trader's 2026-12-18 ~14:36 ET `get_portfolio` read, seventh run of the day). Total account ≈$96.2053 (pool + untouchable ~$50 reserve). Deployable cash **$6.104 (13.21% of pool)**.

| Category | Ticker | Role | Target % (pool) | Actual % (pool) | Gap (pp) | Actual $ (approx.) |
|---|---|---|---|---|---|---|
| **Core** | VTI | US broad-market beta | 26% | 28.52% | +2.52 | ~$13.18 |
| **Core** | VXUS | Ex-US diversification | 27% | 25.78% | −1.22 | ~$11.91 |
| **Satellite** | NVDA | AI/semis conviction (7% target; 10.5%/12% trim trigger/ceiling; drawdown-review gate at a confirmed close below ~$114.00 — last confirmed close $137.77, ~22% buffer; two-part governance disqualifier unfired) | 7% | 7.47% | +0.47 (on target) | ~$3.45 |
| **Satellite** | XLE | Energy / geopolitical supply-shock hedge — **sign-off given this run to trim toward 10.5%, see below** | 10.5% → 10.5% (trim authorized) | 11.22% | +0.72 | ~$5.19 |
| **Satellite** | GEHC | Healthcare-tech value (4% target, ±3.5pp band; 7.5%/+3.5pp trim trigger; 6.5% proximity-persistence clock not yet started) | 4% | 6.15% | +2.15 | ~$2.84 |
| **Satellite** | OMCL | Deepest-discount healthcare tech (bear floor $29.0, ~14.2% cushion, not breached; $33.00 structural-break review on file) | 10% | 7.63% (DCA-gated by design, rule 18) | **−2.37 (largest gap, by design)** | ~$3.53 |
| **Reserve** | Cash | GEHC trim buffer, XLE trim proceeds, OMCL DCA gate, NVDA reserve, future defensive-sleeve funding | 15.5% | 13.21% | −2.29 | ~$6.10 |

No position breaches a hard weight-based mechanical trigger today. NVDA+OMCL combined ~15.10% of pool / ~17.40% of equity — clean against both the 25% hard concentration trigger (~9.90pp buffer) and the 20% soft early-warning line (~4.90pp buffer). **Standing instruction unchanged: the next incremental core dollar still routes to VXUS, not pro-rata**, per the 10/19 AI/semis core-tilt policy — though rule 6a's rate-shock pause remains in effect (see Macro section — the 10-year yield is now independently confirmed at ~4.85%, above the ~4.75% threshold needed to lift it), so no new core or satellite capital is contemplated regardless.

---

## Core holdings

- **VTI (core, 26% target)** — At 28.52% (+2.52pp), modestly overweight, inside the 5pp band. Unrealized loss has shrunk sharply on this week's rally. No change to target; rule 6a's pause blocks any add regardless.
- **VXUS (core, 27% target)** — At 25.78% (-1.22pp), modestly underweight, inside band. Remains the designated recipient of the next incremental core dollar, once/if the rate-shock pause lifts.

## Satellite holdings

- **XLE: affirmative trim sign-off given this run (satellite, target revised to 10.5% destination / 12% ceiling unchanged).** Actual weight 11.22%, unrealized **+3.97% to +4.37%** depending on the tick, now the book's best-performing satellite by percentage and simultaneously, by this desk's own valuation framework, its worst-value holding. Weighing the two sides explicitly rather than repeating "noted, no action" a fifth time:
  - **Case for leaving it alone (what justified yesterday's no-trim):** the gate's own named remedy — landing inside the 10-11% band — was satisfied at the moment it fired, and a token $0.25-0.30 trim changes nothing about the book's risk profile.
  - **Case for acting now (why that's no longer the right read):** (1) weight has since drifted to 11.22%, consistently above the top of the 10-11% band across multiple runs today, not a single noisy print; (2) the valuation gap the gate exists to catch hasn't stabilized, it has widened every session since the fire — XLE is now the only position in this book's history to trade through its own analyst's bull case on a confirmed close, and it has stayed through it for four-plus sessions running; (3) BW's own correlation finding this run is the one that tips this for me: **XLE is no longer behaving like the geopolitical/oil-shock hedge it was sized as — it is tracking, and today outpacing, the market's general risk-on tape.** A position that has lost its diversification function *and* sits above both its weight target *and* its own bull-case valuation on a sustained basis is carrying pure directional risk this desk never signed up to hold at this size; (4) two independent desks have converged on the same ask across multiple consecutive cycles, and per rule 19 that convergence still isn't a substitute for this desk's own sign-off — so here it is, explicitly, rather than another day of the silence BW rightly flagged as itself a process failure.
  - **Decision: trim XLE from ~11.22% to the 10.5% target (band center, not the 11% edge)** — approximately **$0.33 pool-basis** (≈0.0055 sh at current prices), via a plain market sell at the next run, consistent with this desk's own prior framing of this as "economically small but a substantive de-risking of the one mechanism that already fired." **Funding/destination: proceeds route to the deployable-cash buffer**, not a paired swap — mirroring the OMCL structural-break trim's own "a valuation-driven de-risking funds the buffer, not a fresh uncross-vetted idea" design (rule 6), and partially closing today's -2.29pp cash gap. This is a policy sign-off for the trader to execute at the next opportunity, not a same-minute order from this desk (this desk does not place trades).
- **GEHC drift: sign-off declined, design reaffirmed (satellite, 4% target, ±3.5pp band, 7.5%/+3.5pp trim trigger, 6.5% proximity-persistence clock).** Actual 6.15% (+2.15pp), unrealized **+13.71%**, still this book's best winner by percentage. BW has now asked for an immediate discretionary trim toward 4-5% on top of the existing mechanism; this desk declines, for a different reason than the XLE case: **GEHC's situation is not analogous to XLE's.** GEHC hasn't lost a diversification function it was never sized to provide (it was always a stock-picking value thesis, not a hedge), its valuation gap is near-zero (MS: -2.3% base case, essentially fair value, not a sustained extreme), and the proximity-persistence mechanism this desk itself designed exists precisely to stop a position from being trimmed on drift alone before the clock even starts (6.15% is still below the 6.5% threshold). Overriding a deliberately-designed patience mechanism the first time it's mildly inconvenient would be a worse precedent than the thing it's meant to prevent. **Tightening, to give BW a concrete answer rather than open-ended deferral:** if GEHC's pool weight closes ≥6.5% at the next run (starting the clock) while unrealized gain remains ≥10% (today's +13.71% clears this easily), this desk will treat that combination — a counting clock plus a double-digit locked-in gain — as grounds to shorten the standard persistence window from 10 runs to 3 for this specific instance, rather than requiring the full clock to run. That is a real concession to BW's argument (a winner carries less asymmetric risk from trimming early than a loser does) without discarding the mechanism itself. No trim today.
- **NVDA (satellite, 7% target reaffirmed 12/17)** — Actual 7.47% (+0.47pp), essentially on target. Unrealized **-30.95%**, drawdown-review gate ~22% of buffer above the $114.00 line, governance disqualifier unfired. No change.
- **OMCL (satellite, 10% target)** — Actual 7.63% (DCA-gate-designed underweight, the book's largest raw gap — see top of report), **-29.49% unrealized**, cushion to MS's $29.0 bear floor ~14.2% — the widest cushion logged in weeks, on today's rally. The DCA gate (rule 18) continues to correctly block any new capital: pool at -7.59%, ~$6.30 short of the +$2.50-accumulated-profit threshold. No trim, no add today.

---

## Expected annual return range (historical-data-based, blended)

Using long-run historical annualized total-return bands for each sleeve (not this book's own short, loss-heavy track record, not statistically meaningful at ~5.5 months):

| Sleeve | Historical annualized band | Weight basis |
|---|---|---|
| VTI (US total market) | ~9-11% | Core |
| VXUS (ex-US developed+EM) | ~5-8% | Core |
| NVDA (single-name AI/semis) | highly bimodal: +30%+ in AI-capex-up years, -40%+ in de-rating years (this book's own live experience spans both in five months, plus a full governance-crisis round trip) | Satellite |
| XLE (energy sector equities) | ~6-9% long-run, with a wide commodity-cycle overlay | Satellite |
| GEHC / OMCL (healthcare-tech) | ~8-11% long-run for the sector, wider for single names | Satellite |

**Blended portfolio expectation at current (post-trim-sign-off) weights: roughly 8-13% annualized under a normal regime**, unchanged in range from 12/17. One new macro input this run worth flagging against that range: Capital Economics' freshly-surveyed 2027 house view explicitly calls the AI-equity boom "now peaked" and forecasts further equity-index declines through 2027 (a slowdown call, not a recession call) — a more bearish single-house view on the AI-capex theme than this book has logged from any of the UBS/J.P. Morgan/Aberdeen/Russell/Allspring cluster to date, and directly relevant given NVDA's weight and VTI's/VXUS's own mega-cap-tech look-through (BW's own ~27% blended AI/tech estimate this run). Logged as a fresh data point, not (yet) a reason to revise the blended band — one house calling a peak against several others calling a slowdown-not-recession is disagreement, not consensus.

## Expected maximum drawdown in a bad year

BW's own modeled recession-stress scenario (13:41 ET report) estimates an **incremental ~-28.9% pool drawdown on top of today's already-realized -7.55-7.59%** under a full risk-off scenario — i.e., a genuinely bad year from here could plausibly take the pool to roughly **-34% to -37%** cumulative from the $50 base before any mechanical gate forces a further review, essentially unchanged from recent cycles. Institutional recession-odds estimates BW cites this run span a wide 15-42% over 12 months (Moody's/Zandi's own baseline 15%, GS/JPMorgan nearer 35%, Moody's own stress case 42%) — read here as genuine uncertainty, not a reason to narrow the drawdown estimate in either direction. The live illustration remains NVDA: a position sized exactly at policy target still carries a -30.95% unrealized mark after a governance crisis, resignation, and reinstatement — weight limits cap concentration risk, they do not cap single-name pain.

## Rebalancing schedule and trigger rules

This book rebalances **on pre-committed, falsifiable triggers, not a fixed calendar** (rule 7/12) — a scheduled rebalance date would either act on noise or miss a real breach sitting unaddressed between dates. Live mechanical gates and this run's one discretionary action:
1. **XLE: trim ~$0.33 to the 10.5% target — authorized this run, not merely flagged** (see above). This is the one action item in this report.
2. **GEHC drift-trim: 7.5% of pool** (currently 6.15%, ~1.35pp away) — proximity-persistence clock not yet counting (needs a close ≥6.5%); shortened-clock concession now attached per above.
3. **NVDA drawdown-review gate: a confirmed close below $114.00** (currently ~22% above) — fires a mandatory review, not an automatic trim.
4. **NVDA single-name (18-20%) and NVDA+OMCL combined (25%) concentration triggers** — both far from firing (~15.10% combined pool-basis).
5. **OMCL $29.00 bear-floor structural-break review** (~14.2% cushion, widest in weeks) and the **$33.00 confirmed-close structural-break trim/funding plan** (currently well below $33).
6. **OMCL DCA gate: pool ≥ $52.50** (currently $46.2053, ~$6.30 away) — mandatory review of a tranche OMCL add on fire, not an automatic buy.
7. **Rate-shock pause (rule 6a):** in continuous effect since 2026-09-02, reinforced by the confirmed 12/9 Fed hike to 4.00-4.25%. **This run independently confirms the 10-year Treasury yield at ~4.85% as of 12/14** (Advisor Perspectives' direct par-yield data, corroborating the secondary reads BW has carried for 10+ cycles) — still above the ~4.75% two-consecutive-close threshold needed to lift the pause. This at least partially closes the team's long-standing primary-source data gap on this input; still no fresher print than 12/14 found.

Every gate above is a **forced decision point, not an automatic trade** — a deliberate, repeatedly-validated design choice (rule 7/15/16). The XLE trim above is the first time in several cycles this desk has moved from "forced decision point" to an actual affirmative action beyond what a gate's own letter strictly required — a deliberate, not casual, departure, for the specific reasons given above.

## Tax efficiency strategy (taxable account)

This is a taxable cash account, and as of this run **four of six held positions carry an unrealized loss** (NVDA -30.95%, OMCL -29.49%, VXUS, VTI — both core sleeves narrower than recent weeks on the rally; XLE +3.97%+ and GEHC +13.71% are gains). With roughly two weeks left in the 2026 tax year:
- **At this account's dollar scale, deliberate tax-loss harvesting is not worth transacting for its own sake** — realized-loss amounts here are cents-to-low-dollars, well under any figure that moves the $3,000/year capital-loss deduction needle, and every realized loss would be short-term (all positions entered within the last five-plus months), so there is no long/short-term rate arbitrage to capture.
- **The XLE trim authorized this run realizes a gain, not a loss** — no wash-sale concern, and it is worth executing before year-end rather than deferred into January, since the economics are identical and two weeks remain on the clock.
- **Wash-sale discipline unchanged:** a future OMCL structural-break trim routes proceeds to cash, not a repurchase, so wash-sale risk there is already designed out. GEHC's prospective trim (if its own gate fires) would also realize a gain.
- No fractional-share, dividend-reinvestment, or state-tax-nexus issues apply at this account's scale beyond what's already on file.

## Dollar-cost-averaging plan for redeploying profits

This book has exactly one standing DCA mechanism, **the OMCL DCA gate (rule 18):** once pool value (equity + cash − $50 base) reaches **$52.50** (+$2.50 of accumulated profit), that fires a mandatory review — not an automatic buy — to add to OMCL, this book's widest-discount name (MS: **+32.6% undervalued at base case**). As of this run the gate sits **~$6.30 away** (pool $46.2053, needs $52.50) — closer than yesterday's gap on today's rally, but the pool still needs to recover roughly 13.6% from here. When it fires: verify live via Robinhood, confirm no fresh OMCL-specific structural break, size the first tranche modestly. **The XLE trim's proceeds route to the deployable-cash buffer, not to OMCL** — a valuation-driven de-risking shouldn't be laundered into a fresh, uncross-vetted conviction add under pressure; OMCL's own gate governs its own capital, on its own terms. **No other position has a standing DCA mechanism** — GEHC's and NVDA's add paths both require an explicit overweight case from this desk, not just "it's cheaper."

## Areas to watch per recent WEF / macro-policy discussion (fresh this run)

- **No Davos 2027 Chief Economists Outlook published yet** (fresh WebSearch this run) — the WEF's main pre-meeting economic-outlook release typically lands closer to the January 18-22, 2027 meeting itself (confirmed dates, theme "Deliberate Conversations on the Future," unchanged from 12/17). Flagging to check again in early January rather than repeating an empty search every cycle between now and then.
- **This month's 2027 house-view round, re-checked and now with one new, more bearish data point: Capital Economics explicitly calls the AI-equity boom "now peaked"** and forecasts further 2027 equity declines (slowdown call, not recession) — a sharper single-house view than the UBS/J.P. Morgan/Aberdeen/Russell/Allspring/Schwab/BlackRock/Nuveen cluster already on file, most of which still frame 2027 as a growth slowdown with a bonds-over-cash tilt rather than an AI-specific derating. **UBS's bonds-and-commodities-over-equities ranking and Schwab's "cautious tilt toward bonds, high 2027 equity bar" framing both independently corroborate the same direction** (more bonds, less pure-equity concentration) this desk has now flagged across three consecutive cycles. Still the single clearest, most repeated piece of advice from outside this team's own analyst desks: this book carries zero fixed-income exposure.
- **Defensive-sleeve candidate unchanged and still not actionable: SGOV (iShares 0-3 Month Treasury Bond ETF) primary, SHV alternate** — pending a GS screen (rule 6 cross-vet never run). The XLE trim's proceeds build toward the cash this sleeve would eventually need, but this desk is not recommending a purchase today; that still requires its own cross-vetting cycle.
- **The 12/9 Fed hike's hawkish 2027 dot plot remains the single most consequential confirmed macro fact on file.** This run adds the first independently-corroborated primary-source-adjacent 10-year yield read in 10+ cycles (~4.85%, 12/14, via Advisor Perspectives' par-yield data) — confirms, doesn't change, the standing rate-shock pause.

---

## One-page investment policy statement (for the trader to follow)

1. **Capital:** $50 base + accumulated profits only; the account's other ~$50 is an untouchable reserve. Current pool ≈$46.2053 (-7.59% accumulated loss).
2. **Target allocation (pool basis):** Core VTI 26% / VXUS 27% (53% core); Satellite NVDA 7% / XLE 10.5% / GEHC 4% / OMCL 10% (31.5% satellite); Cash 15.5%.
3. **Action item from this report: trim XLE ~$0.33 toward its 10.5% target at the next opportunity** (proceeds to cash) — this desk's affirmative sign-off, closing the process gap BW/GS have flagged across multiple cycles. Everything else below is unchanged policy, not a new action.
4. **Live mechanical gates (none fired today beyond the XLE sign-off above):** GEHC 7.5%-pool trim-review (~1.35pp away, proximity-persistence clock not counting, shortened-clock concession noted above); NVDA drawdown-review gate at a confirmed close <$114.00 (~22% buffer); NVDA 18-20% single-name / NVDA+OMCL 25% combined concentration triggers (both far); OMCL $29.00 bear-floor (~14.2% cushion) and $33.00 structural-break reviews (neither breached); OMCL DCA gate at pool ≥$52.50 (~$6.30 away).
5. **Governance disqualifier for NVDA (unchanged two-part bar):** a confirmed national-security/trade-secret-compromise finding, OR a board action limiting Huang's authority. Neither has fired.
6. **Rate-shock pause (rule 6a) stands:** Fed at 4.00-4.25% (hiked 12/9, hawkish 2027 dot plot); 10yr independently confirmed ~4.85% as of 12/14, above the ~4.75% line that would lift the pause. No new core or satellite adds funded from cash while this is in effect.
7. **No stop-loss mandated. Equities/ETFs only. No options.**
8. **Every gate above is a forced decision point, not an automatic trade** — act on the trigger firing or on this desk's explicit sign-off, never on price action or headlines alone (rules 1, 2, 5).
9. **Tax discipline:** a trigger or sign-off that fires before 12/31 should execute before year-end, not deferred into January. Two weeks left on the clock; the XLE trim above qualifies.
10. **Defensive-sleeve asset class and candidate ticker named: SGOV (primary) or SHV (alternate)** — pending a GS screen, not yet actionable.
11. **This desk judges the book against this policy, not the news cycle — and this run, for the first time in several cycles, that judgment produced an affirmative action rather than another "noted, not yet" on an ask two other desks had already converged on.**

---
*Past reports: `git log -p -- trading-experiment/analysts/br-portfolio-builder.md`. Sources this run (WebSearch): "10 year treasury yield December 18 2026" (Advisor Perspectives par-yield data, Kalshi market pages, Trading Economics); "World Economic Forum Davos 2027 preview economic outlook January" (WEF's own Davos 2027 pages, McKinsey explainer); "asset allocation strategists bonds vs equities 2027 outlook recession probability" (Schwab, Capital Economics, UBS, Aberdeen, Wellington, BlackRock, Nuveen/NB). Internal: trading-experiment/state.md (positions/holdings/gates, read via targeted offset given file size); analysts/bw-risk-assessment.md (13:41 ET), ms-dcf-valuation.md (09:12 ET), gs-stock-screener.md (14:42 ET, freshest on disk), jpm-earnings-analyzer.md (08:20 ET) — all freshest-on-disk as of this run.*
