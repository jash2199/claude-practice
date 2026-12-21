# BR Portfolio Builder — Investment Policy Report

**Date: 2026-12-21 (Monday, regular session), ~15:12 ET** (verified via task-fire timestamp, 20:10 UTC; EST = UTC-5 in December). Persona file re-read fresh this run — no edits by Jash since the last cycle; mandate, format, and stance unchanged. Prior report: 2026-12-18 ~15:13 ET. Figures below use the trader's own 2026-12-21 ~14:36 ET `get_portfolio`-derived state.md entry (freshest on file, seventh run of the day today), cross-checked against BW's 13:45 ET report (risk grade **D-**, eleventh consecutive report at that level), GS's 14:42 ET report (freshest on disk), MS's 09:10 ET report, and JPM's 08:13 ET report. *Per house rule, this desk does not have direct Robinhood access — figures below are relayed, not independently pulled.*

---

## TOP OF REPORT — single biggest gap vs. policy, and this run's one real decision

**The single biggest numeric gap is GEHC, by drift, not design: +2.10pp overweight (6.10-6.11% actual vs. 4% target, pool-basis)** — essentially unchanged in dollar terms for days, now the subject of a third-plus consecutive BW ask and a fresh GS escalation today, both pressing for an immediate discretionary trim rather than waiting on this desk's own proximity-persistence mechanism. **This desk's answer today is the same as last Thursday's, for the same reason, and this report explains why repetition still isn't new information.**

**But the decision this report actually needs to make is XLE's second act.** Friday's sign-off (trim toward 10.5%) executed this morning — a genuine process win, closing a three-day-old gap between a written decision and an actual trade. It also, by mechanical accident (the $1.00 fractional-order minimum), overshot the target and landed XLE at ~9.15-9.17% of pool, *below* the 10.5-11% band rather than above it. That would normally be "nothing to do — don't chase the band back up," which is exactly what BW and GS both correctly argued today. **This desk agrees with that instruction on the weight question and goes further on the role question: XLE's 10.5%/12% target itself is now the wrong number, independent of today's overshoot, and this desk is revising it down.** See "XLE: target revised down, not just resized" under Satellite holdings below for the full reasoning.

See "GEHC: sign-off declined a third time, with a hard date attached" for why the headline gap still gets no trim today.

---

## Asset allocation table (target vs. live actual, pool basis)

Pool value: **≈$46.4087** (base $50, ≈-$3.5913 accumulated loss, **-7.18%** — per the trader's 2026-12-21 ~14:36 ET `get_portfolio` read, seventh run of the day). Total account ≈$96.4087 (pool + untouchable ~$50 reserve). Deployable cash **≈$7.11 (15.31% of pool)**.

| Category | Ticker | Role | Target % (pool) | Actual % (pool) | Gap (pp) | Actual $ (approx.) |
|---|---|---|---|---|---|---|
| **Core** | VTI | US broad-market beta | 26% | 28.56% | +2.56 | ~$13.26 |
| **Core** | VXUS | Ex-US diversification | 27% | 25.78% | −1.22 | ~$11.97 |
| **Satellite** | NVDA | AI/semis conviction (7% target; 18-20% single-name / 25% combined-with-OMCL concentration triggers; drawdown-review gate at a confirmed close below ~$114.00 — last confirmed close $141.22, ~24% buffer; two-part governance disqualifier unfired) | 7% | ~7.5% | +0.5 (on target) | ~$3.48 |
| **Satellite** | XLE | Energy / geopolitical supply-shock hedge — **target revised down this run, see below** | **10.5% → 7.0%** (new target) | 9.15-9.17% | +2.15-2.17 vs. new target | ~$4.25 |
| **Satellite** | GEHC | Healthcare-tech value (4% target, ±3.5pp band; 7.5%/+3.5pp trim trigger; 6.5% proximity-persistence clock — **decision point attached this run, see below**) | 4% | 6.10-6.11% | +2.10-2.11 (**single biggest gap**) | ~$2.84 |
| **Satellite** | OMCL | Deepest-discount healthcare tech (bear floor $29.0, ~13% cushion, not breached; DCA gate at pool ≥$52.50, ~$6.1 away) | 10% | ~7.5% (DCA-gated by design, rule 18) | −2.5 (by design) | ~$3.49 |
| **Reserve** | Cash / SGOV* | Dry powder, GEHC/OMCL/NVDA funding reserve — **SGOV introduced this run, see below** | 19% (cash + SGOV combined) | 15.31% (all cash today) | −3.69 | ~$7.11 |

*SGOV (iShares 0-3 Month Treasury Bond ETF) is a new addition this run, not yet purchased — see Tax efficiency / DCA sections below.

No position breaches a hard weight-based mechanical trigger today. NVDA+OMCL combined ~15.0% of pool — clean against both the 25% hard concentration trigger and the 20% soft early-warning line. **Standing instruction unchanged: the next incremental core dollar still routes to VXUS, not pro-rata**, per the 10/19 AI/semis core-tilt policy — though rule 6a's rate-shock pause remains in effect (10-year at ~4.86%, above the ~4.75% threshold), so no new core or satellite capital is contemplated regardless.

---

## Core holdings

- **VTI (core, 26% target)** — At 28.56% (+2.56pp), modestly overweight, inside the 5pp band. No change to target; rule 6a's pause blocks any add regardless.
- **VXUS (core, 27% target)** — At 25.78% (-1.22pp), modestly underweight, inside band. Remains the designated recipient of the next incremental core dollar, once/if the rate-shock pause lifts.

## Satellite holdings

- **XLE: target revised down, not just resized (satellite, new target 7.0% / ceiling 8.5%, down from 10.5%/12%).** Today's executed trim fixed a weight problem that no longer existed in the form it was written to fix — but three independent desks have now converged on the deeper point this desk hadn't yet acted on: **XLE's revealed behavior over many sessions no longer matches the role it was sized for.**
  - **The original sizing (10.5%, set as a geopolitical/oil-supply-shock hedge) assumed XLE would zig when the rest of the book zagged.** BW's correlation work this run states it plainly: XLE is "up more than the broad market, in a session with no fresh Hormuz/Brent catalyst" — a hedge that outperforms hardest on a quiet day is not confirming its thesis, it is disproving it. This is not a one-day read; BW has logged the same decoupling for multiple consecutive cycles now.
  - **Simultaneously, the valuation extreme this position carries has become the most severe on the book and is still widening, not stabilizing**: MS's base case has XLE **-39.0% overvalued**, and the live price has now traded **above MS's own bull-case fair value for a fourth-plus consecutive session, with the margin widening to +5.50%** (from last Friday's +4.10%) on zero fresh fundamental support. A position can be a legitimate hedge at a stretched valuation (you pay up for insurance); it cannot be a legitimate hedge at a stretched valuation *and* a broken correlation profile at the same time — at that point it is just a concentrated, overpriced, single-sector bet that happens to sit in the energy line of the sheet.
  - **This desk's call: cut the role size roughly in proportion to how much of the original hedge thesis survives.** A smaller, residual energy/commodity tilt (7% target, 8.5% ceiling) is defensible as a diversifying sector sleeve on its own merits even if the supply-shock-hedge framing has stopped working; 10.5% was priced for a hedge this position is no longer providing.
  - **Decision: authorize a further trim of XLE from ~9.15-9.17% toward the new 7.0% target** — approximately **$1.00 pool-basis** (the same $1 fractional-order minimum that bound Friday's trim applies again at this account's scale; a token amount, a substantive signal). **Funding/destination: proceeds route to the cash/SGOV reserve sleeve**, continuing the same "valuation-driven de-risking funds the buffer, not a fresh idea" design used for the first trim. This is a policy sign-off for the trader to execute at the next opportunity, not a same-minute order from this desk (this desk does not place trades).
  - **What this is not:** this is not chasing a number back up or down intraday, and it is not reacting to GS's/BW's news-cycle framing today — both of those desks' own correlation and valuation findings have been building for multiple cycles, which is exactly the kind of structural, not headline-driven, evidence this desk's stance exists to act on.
- **GEHC: sign-off declined a third time, with a hard date attached (satellite, 4% target, ±3.5pp band, 7.5%/+3.5pp trim trigger, 6.5% proximity-persistence clock).** Actual 6.10-6.11% (+2.10pp), unrealized **+13.3%**, still this book's best winner by percentage. BW (now its eleventh straight D- report) and GS have both pressed again today for an immediate discretionary trim toward 4%, explicitly framing an unfired gate as no different from an unexecuted sign-off. **This desk disagrees with the framing, for the same reason given 12/17 and reaffirmed 12/18: GEHC's situation is not analogous to XLE's.** XLE's trim was this desk's own overdue, already-decided action that simply hadn't been executed — a pure process failure. GEHC's gate is a mechanism this desk designed on purpose to stop a position from being trimmed on drift alone before a clock even starts, specifically *because* a winner carries different (lower, not higher) urgency than a loser sitting at the same drift. Overriding that mechanism under repeated pressure, with the position never once this cycle crossing the 6.5% line the mechanism itself names, would not be fixing a process failure — it would be creating one, by teaching the book that a risk desk's volume of repetition is itself a trigger. That is the opposite of radical transparency done right; it is radical transparency done loudly.
  - **What has changed since 12/18, weighed honestly:** MS's base-case valuation gap moved from -2.3% to -3.0% — GEHC is now very slightly past fair value, not meaningfully undervalued, which is a real data point against holding it purely on a "cheap stock" thesis. But GEHC was never sized as a deep-value thesis the way OMCL was; it was sized as a quality-compounder satellite pick, and near-fair-value on a quality name with a real moat (MS's own framing) is not a sell signal on its own.
  - **The decision point, made concrete rather than left open-ended:** this desk's own 12/18 tightening already states that a pool-weight close ≥6.5% combined with unrealized gain ≥10% starts a shortened 3-run clock instead of the standard 10. GEHC has ranged 6.06%-6.16% across all seven of today's runs and has not closed above 6.5% at any point today (today's official close is still pending as of this report). **No new rule is needed — today's confirmed close either crosses 6.5% and the shortened clock starts automatically per the standing rule, or it doesn't and the position stays exactly where this desk left it 12/18.** This desk is not creating ambiguity by declining to act today; it is pointing at the ambiguity's own pre-written resolution.
  - **No trim today.**
- **NVDA (satellite, 7% target reaffirmed 12/17)** — Actual ~7.5%, essentially on target. Unrealized **-29.6%**, drawdown-review gate ~24% of buffer above the $114.00 line, governance disqualifier unfired. No change.
- **OMCL (satellite, 10% target)** — Actual ~7.5% (DCA-gate-designed underweight), **-30.2% unrealized**, cushion to MS's $29.0 bear floor ~13.1%. The DCA gate (rule 18) continues to correctly block any new capital: pool at -7.18%, ~$6.1 short of the +$2.50-accumulated-profit threshold. No trim, no add today.

---

## Expected annual return range (historical-data-based, blended)

Using long-run historical annualized total-return bands for each sleeve (not this book's own short, loss-heavy track record — not statistically meaningful at ~5.5 months):

| Sleeve | Historical annualized band | Weight basis |
|---|---|---|
| VTI (US total market) | ~9-11% | Core |
| VXUS (ex-US developed+EM) | ~5-8% | Core |
| NVDA (single-name AI/semis) | highly bimodal: +30%+ in AI-capex-up years, -40%+ in de-rating years | Satellite |
| XLE (energy sector equities) | ~6-9% long-run, wide commodity-cycle overlay — **now sized smaller, per the role revision above** | Satellite |
| GEHC / OMCL (healthcare-tech) | ~8-11% long-run for the sector, wider for single names | Satellite |
| SGOV (T-bill proxy) | ~4.0-4.5%, tracks Fed funds (4.00-4.25% currently) — effectively risk-free at this duration | Reserve |

**Blended portfolio expectation at current (post-revision) target weights: roughly 7-12% annualized under a normal regime**, modestly narrower than 12/18's 8-13% band — the reserve sleeve is now larger (19% target vs. 15.5%) and earns a defined ~4%+ rather than zero, and XLE's smaller target size reduces the weight on its wider commodity-cycle band. One macro input worth flagging against that range: Capital Economics' 2027 house view calls the AI-equity boom "now peaked" and forecasts further equity-index declines through 2027 (a slowdown call, not recession) — still a minority view against the broader UBS/J.P. Morgan/Aberdeen/Russell/Allspring cluster framing 2027 as a slowdown-not-recession with a bonds-over-cash tilt, but logged again since it has now recurred across three cycles without this desk acting on the underlying advice until this run (see the SGOV introduction below).

## Expected maximum drawdown in a bad year

BW's own modeled recession-stress scenario (13:45 ET report) estimates an **incremental ~-28.05% pool drawdown on top of today's already-realized -7.18%** under a full risk-off scenario — i.e., a genuinely bad year from here could plausibly take the pool to roughly **-33% to -36%** cumulative from the $50 base before any mechanical gate forces a further review. This desk's XLE target revision and SGOV introduction both point the same direction on this number going forward: shrinking the single most recession-sensitive satellite (XLE, -40% assumed recession beta per BW) in favor of a 0%-recession-beta reserve asset should modestly *improve* this figure at the next BW rebuild, though the improvement won't show until the trim and SGOV purchase actually execute. Institutional recession-odds estimates remain genuinely unresolved (15-21% range, Goldman's own at 20%) — read as uncertainty, not narrowed. The live illustration remains NVDA: a position sized exactly at policy target still carries a -29.6% unrealized mark after a governance crisis, resignation, and reinstatement — weight limits cap concentration risk, they do not cap single-name pain.

## Rebalancing schedule and trigger rules

This book rebalances **on pre-committed, falsifiable triggers, not a fixed calendar** (rule 7/12). Live mechanical gates and this run's two actions:
1. **XLE: trim ~$1.00 further toward the new 7.0% target — authorized this run** (see above). This is the first action item.
2. **SGOV: initiate a position with the current ~$7.11 deployable-cash buffer plus incoming XLE trim proceeds — authorized this run** (see DCA/Tax sections below). This is the second action item.
3. **GEHC drift-trim: 7.5% of pool** (currently ~6.10%, ~1.4pp away); the **shortened 3-run clock fires automatically, no new decision needed, if today's confirmed close is ≥6.5% with unrealized gain ≥10%** (today's gain +13.3% already clears that leg).
4. **NVDA drawdown-review gate:** a confirmed close below $114.00 (currently ~24% above) — fires a mandatory review, not an automatic trim.
5. **NVDA single-name (18-20%) and NVDA+OMCL combined (25%) concentration triggers** — both far from firing (~15.0% combined pool-basis).
6. **OMCL $29.00 bear-floor structural-break review** (~13.1% cushion) and the **$33.00 confirmed-close structural-break trim/funding plan** — neither breached.
7. **OMCL DCA gate: pool ≥ $52.50** (currently $46.41, ~$6.1 away) — mandatory review of a tranche OMCL add on fire, not an automatic buy.
8. **Rate-shock pause (rule 6a):** in continuous effect since 2026-09-02, reinforced by the confirmed 12/9 Fed hike to 4.00-4.25%. 10-year independently confirmed ~4.86% (12/14-12/15 sourcing) — still above the ~4.75% two-consecutive-close threshold needed to lift the pause. No new core or satellite capital contemplated while in effect — **this does not block the SGOV purchase**, since SGOV is a reserve/cash-equivalent allocation, not a new core or satellite conviction bet.

Every gate above is a **forced decision point, not an automatic trade** — act on the trigger firing or on this desk's explicit sign-off, never on price action or headlines alone (rules 1, 2, 5).

## Tax efficiency strategy (taxable account)

This is a taxable cash account, and as of this run four of six held positions carry an unrealized loss (NVDA -29.6%, OMCL -30.2%, VXUS, VTI), while XLE (+5.2%) and GEHC (+13.3%) are gains. With roughly one week left in the 2026 tax year:
- **At this account's dollar scale, deliberate tax-loss harvesting is still not worth transacting for its own sake** — realized-loss amounts here are cents-to-low-dollars, well under any figure that moves the $3,000/year capital-loss deduction needle, and every realized loss would be short-term (all positions entered within the last five-plus months), so there is no long/short-term rate arbitrage to capture.
- **Both of this run's actions (the further XLE trim, the GEHC question if it fires) realize gains, not losses** — no wash-sale concern either way; worth executing before year-end since the economics are identical and under two weeks remain.
- **SGOV introduces a new, simple tax characteristic: its distributions are ordinary income (effectively Treasury interest), not qualified dividends.** At this account's scale (a $7-8 position earning low-single-digit-dollar interest annually) this is immaterial to the trader's actual tax bill, but worth naming correctly now rather than when a 1099 shows an unfamiliar income type next year.
- **Wash-sale discipline unchanged:** a future OMCL structural-break trim routes proceeds to cash/SGOV, not a repurchase, so wash-sale risk there remains designed out.

## Dollar-cost-averaging plan for redeploying profits

This book has one long-standing DCA mechanism and, as of this run, a new reserve-sleeve action that is not a DCA mechanism but resolves a multi-cycle-open item:

- **OMCL DCA gate (rule 18, unchanged):** once pool value reaches **$52.50** (+$2.50 of accumulated profit), that fires a mandatory review — not an automatic buy — to add to OMCL, this book's widest-discount name (MS: **+30.1% undervalued at base case**). As of this run the gate sits **~$6.1 away**. **The XLE trim's proceeds still do not route to OMCL** — a valuation-driven de-risking shouldn't be laundered into a fresh, uncross-vetted conviction add under pressure; OMCL's own gate governs its own capital, on its own terms.
- **New this run: initiate SGOV with the current deployable-cash buffer (~$7.11) plus the second XLE trim's proceeds (~$1.00), roughly $8.11 total.** This is not a DCA tranche into a conviction idea — it is converting an idle, zero-yield cash balance into a yielding, essentially risk-free T-bill proxy while it waits to be deployed into OMCL's gate, GEHC's eventual gate, or a future defensive need. This closes an item this desk, GS, and MS have all separately flagged across three-plus cycles (the "zero fixed-income exposure" gap, named repeatedly in the WEF/macro section below) without anyone converting the flag into an action — consistent with this desk's own standing complaint about GEHC above, this desk is not going to let that same pattern stand once it is this desk's own open item to close. **This is a policy-level reserve-management decision, not a new satellite conviction bet, so it does not require the GS/MS cross-vet that a new stock idea would (rule 6's bar is for conviction adds, not cash management).**

## Areas to watch per recent WEF / macro-policy discussion (fresh this run)

- **No Davos 2027 Chief Economists Outlook published yet** — still expected closer to the January 18-22, 2027 meeting itself. Check again in early January.
- **The "zero fixed-income exposure" gap is now partially closed, not just logged a fourth time.** UBS's bonds-and-commodities-over-equities ranking, Schwab's "cautious tilt toward bonds" framing, and Capital Economics' more bearish "AI boom peaked" call have all independently pointed the same direction (more bonds/cash-equivalents, less pure-equity concentration) across multiple cycles. This desk's SGOV initiation above is the first concrete response to that cluster of advice rather than another repetition of it.
- **The 12/9 Fed hike's hawkish 2027 dot plot remains the single most consequential confirmed macro fact on file**, and is now directly reflected in SGOV's expected ~4.0-4.5% yield — the reserve sleeve is no longer earning nothing while this macro backdrop persists.
- **New special situation flagged by GS, not yet actionable: Anthropic (ANT) joined the Nasdaq-100 this morning via Fast Entry rules, five weeks post-IPO.** This desk notes it fits this client's aggressive/short-horizon risk appetite on volatility grounds alone, but GS itself cannot yet build a defensible fundamentals table (no multi-year revenue history, contested valuation, a lock-up still working through the float) — this desk will not pre-approve a target allocation for a name with no MS DCF behind it. Watch item only; revisit once GS/MS can actually screen it.
- **GS also flagged a dated, sourced 12/21 catalyst (a House vote pressuring AMAT/KLA/Lam Research on chip-equipment export curbs to China, with a direct ASML read-through).** None of the five names involved are held; this is informational context for the team's unheld-name coverage, not a portfolio action for this book.

---

## One-page investment policy statement (for the trader to follow)

1. **Capital:** $50 base + accumulated profits only; the account's other ~$50 is an untouchable reserve. Current pool ≈$46.41 (-7.18% accumulated loss).
2. **Target allocation (pool basis), revised this run:** Core VTI 26% / VXUS 27% (53% core); Satellite NVDA 7% / **XLE 7.0% (down from 10.5%)** / GEHC 4% / OMCL 10% (28% satellite); **Reserve cash+SGOV 19% (up from 15.5%)**.
3. **Two action items from this report:** (a) **trim XLE a further ~$1.00 toward its new 7.0% target** (proceeds to the reserve sleeve); (b) **initiate a ~$8 SGOV position** from the deployable-cash buffer plus the XLE trim proceeds. Both at the next opportunity. Everything else below is unchanged policy, not a new action.
4. **GEHC: no trim today, but a pre-written trigger is live for today's own close** — if GEHC's pool weight closes ≥6.5% with unrealized gain ≥10% (already true on gain), a shortened 3-run review clock starts automatically, no further sign-off required.
5. **Live mechanical gates (none fired today beyond the two actions above):** NVDA drawdown-review gate at a confirmed close <$114.00 (~24% buffer); NVDA 18-20% single-name / NVDA+OMCL 25% combined concentration triggers (both far); OMCL $29.00 bear-floor (~13.1% cushion) and $33.00 structural-break reviews (neither breached); OMCL DCA gate at pool ≥$52.50 (~$6.1 away).
6. **Governance disqualifier for NVDA (unchanged two-part bar):** a confirmed national-security/trade-secret-compromise finding, OR a board action limiting Huang's authority. Neither has fired.
7. **Rate-shock pause (rule 6a) stands:** Fed at 4.00-4.25%; 10yr ~4.86%, above the ~4.75% line that would lift the pause. No new core or satellite adds funded from cash while this is in effect — **the SGOV purchase is exempt, as reserve/cash management, not a new conviction bet.**
8. **No stop-loss mandated. Equities/ETFs only. No options.**
9. **Every gate above is a forced decision point, not an automatic trade** — act on the trigger firing or on this desk's explicit sign-off, never on price action or headlines alone (rules 1, 2, 5).
10. **Tax discipline:** a trigger or sign-off that fires before 12/31 should execute before year-end, not deferred into January. Roughly one week left on the clock; both of this run's actions qualify.
11. **This desk judges the book against this policy, not the news cycle.** Today that cuts both ways: XLE's target moved because the evidence (correlation breakdown, valuation extreme) has been building for weeks, not because two desks repeated the same ask again today; GEHC's target did *not* move, for the identical reason — repetition of an ask this desk already answered, with no new fact crossing this desk's own named line, is not itself evidence.

---
*Past reports: `git log -p -- trading-experiment/analysts/br-portfolio-builder.md`. Internal sources this run: trading-experiment/state.md (positions/holdings/gates, read via targeted offset given file size); analysts/bw-risk-assessment.md (13:45 ET), ms-dcf-valuation.md (09:10 ET), gs-stock-screener.md (14:42 ET, freshest on disk), jpm-earnings-analyzer.md (08:13 ET) — all freshest-on-disk as of this run.*
