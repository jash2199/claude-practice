# BW Risk Assessment

**Report date: 2026-12-02 (Wednesday, regular session), ~09:41 ET** (verified via quote timestamps, UTC 14:41 → ET-5). Persona file re-read fresh this run — no edits by Jash since the last cycle; mandate, format, and stance unchanged. Live Robinhood `get_portfolio` / `get_equity_positions` / `get_equity_quotes` pulled this run on account 424593861. Prior report: 2026-12-01 ~13:42 ET.

## Overall Portfolio Risk Grade: **D** (held, not downgraded — but one bad print from D-)

## Single biggest risk right now

**OMCL's cushion to MS's $33.00 bear-case floor has compressed to its tightest reading in this book's history — ~1.15% — on a live intraday tick of $33.38, with still no sourced structural cause.** This has been narrowing for three consecutive sessions (4.48% → 3.64% → 3.38% → 1.67% on the 12/1 official close → 1.32% intraday this morning → 1.15% now) and every single one of those reads found nothing new to explain it. That pattern itself is a flag: a position that keeps drifting toward its own bear floor on no news, for days running, is not "idiosyncratic noise" forever — at some point the absence of a catalyst stops being reassuring and starts looking like the market pricing in something this desk's searches simply cannot see yet (a known, acknowledged blind spot — WebSearch has repeatedly failed to return same-day coverage for this book's dates). A confirmed close below $33.00 is now a hair's-breadth outcome, not a tail scenario.

**Close second, and arguably underrated by the rest of the desk right now: NVDA is extending its slide with zero cross-desk resolution of the governance overhang.** Live price $150.885, down **-3.69% today** on top of yesterday's unexplained -3.45% drop — two straight sessions of real downside with no sourced catalyst, while the House Foreign Affairs/Intelligence probe (Huang's own testimony scheduled 12/1, GC Tim Teter's closed-door session scheduled today, 12/2) remains unresolved with no reported outcome from either session as of this run. NVDA is now **-25.1% underwater** against its $201.40 average cost — its worst mark since the 11/12 resignation shock — and this book is sitting through a live, binary political-risk event on its single largest position with no fresh information to act on either way.

## Live portfolio snapshot (ground truth, Robinhood, ~09:41 ET)

`get_portfolio`: total_value **$97.850438464** (cash $56.10 + equity $41.750438464). Pool (the $50 trading book + accumulated P&L) ≈ **$47.850438464**, a **-$2.149561536 (-4.30%) accumulated loss** vs. the $50 base — the deepest drawdown mark read by this desk to date. Deployable cash (cash minus the $50 reserve) = **$6.10, 12.75% of pool**.

| Symbol | Qty | Avg cost | Live price | Day chg | Mkt value | % of equity | % of pool | Unrealized P&L |
|---|---|---|---|---|---|---|---|---|
| VTI | 0.036690 | $370.40 | $363.79 | -0.17% | $13.347 | 31.97% | 27.90% | -1.79% |
| VXUS | 0.154525 | $84.13 | $80.755 | -0.01% | $12.479 | 29.89% | 26.08% | -4.01% |
| XLE | 0.086775 | $57.62 | $63.88 | +1.25% | $5.543 | 13.28% | 11.58% | **+10.87%** |
| NVDA | 0.024826 | $201.40 | $150.885 | **-3.69%** | $3.746 | 8.97% | 7.83% | **-25.08%** |
| OMCL | 0.106405 | $46.99 | $33.38 | -0.51% | $3.552 | 8.51% | 7.43% | **-28.96%** |
| GEHC | 0.036393 | $68.69 | $84.453 | +0.83% | $3.073 | 7.36% | 6.42% | **+22.94%** |
| **Cash (deployable)** | — | — | — | — | $6.10 | — | 12.75% | — |

## Heat map summary

| Risk category | NVDA | VTI | VXUS | OMCL | XLE | GEHC | Portfolio-level |
|---|---|---|---|---|---|---|---|
| Correlation/factor crowding | 🔴 High | 🟠 Mod-High | 🟡 Moderate | 🟢 Low | 🟢 Low | 🟡 Moderate | 🟠 **Moderate-High** |
| Sector concentration | 🔴 High (AI/semis) | 🟠 Mod (look-through AI/tech) | 🟢 Low | 🟡 Moderate (HC-IT) | 🟡 Moderate (energy) | 🟡 Moderate (med-tech) | 🟠 **Moderate-High** |
| Geographic/currency | 🟡 Mod (China policy) | 🟡 Moderate | 🔴 High (FX, ex-US) | 🟢 Low | 🟢 Low | 🟡 Moderate (global rev.) | 🟡 **Moderate** |
| Interest-rate sensitivity | 🔴 High | 🟠 Mod-High | 🟡 Moderate | 🟡 Moderate | 🟢 Low-Mod | 🟡 Mod (levered) | 🟠 **Moderate-High** |
| Liquidity risk | 🟢 Low | 🟢 Low | 🟢 Low | 🟡 Moderate | 🟢 Low | 🟢 Low-Mod | 🟢 **Low** (position sizes trivial) |
| Single-name/structural risk | 🔴 High (live political probe, 2-day losing streak) | 🟢 Low | 🟢 Low | 🔴 **High (tightest-ever bear-floor cushion, ~1.15%)** | 🟢 Low | 🟡 Moderate (drift-trim ~1.08pp away) | 🔴 **High** |

## 1. Correlation analysis between holdings

- **NVDA ↔ VTI/VXUS: structurally high, and the fact that NVDA has now fallen for two straight sessions while VTI/VXUS stayed nearly flat (-0.17%/-0.01% today) is itself informative** — this is reading as idiosyncratic NVDA softness (governance overhang, chip-sector specific), not a broad risk-off dragging the whole book down. That's a mild positive for diversification today, but it means NVDA's own single-name risk is carrying its decline alone, unmasked by a market-wide excuse.
- **OMCL ↔ GEHC: genuinely low-correlated today, and that matters.** OMCL is down -0.51% while GEHC is up +0.83% — different drivers (bookings-cycle software vs. capex-cycle hardware) doing exactly what diversification is supposed to do. Don't let "both healthcare" create a false sense that one name's weakness says anything about the other's.
- **XLE ↔ everything else: the live hedge is working again this morning.** XLE +1.25% while NVDA and OMCL are both red — the same regime-dependent decoupling this desk has now validated multiple times (11/24, and again today). Reminder standing from every prior report: this is not a permanent hedge; it will re-correlate hard in a genuine systemic risk-off.
- **Net read: unusually low cross-holding correlation today** — three of six names (NVDA, OMCL, and by extension the AI/semis-vs-healthcare-software factor) are moving on their own idiosyncratic stories simultaneously, not a single shared factor. That's the good version of "uncorrelated" (real diversification) rather than the bad version (nobody understands why anything is moving) — but it also means this desk has three separate open single-name questions to track at once instead of one macro one.

## 2. Sector concentration risk (% breakdown)

- **AI/semiconductors (direct — NVDA): 8.97% of equity / 7.83% of pool.** Down from last report's ~9.2%/8.1% purely on price decay, not a trim — the position is shrinking itself, which is the cheapest de-risking this book will get without a decision.
- **Broad equities / diversified core (VTI + VXUS): 61.86% of equity / 53.98% of pool.** Still the dominant sector-level exposure, and still carries meaningful embedded mega-cap-tech/AI look-through weight inside VTI specifically — the "diversified core" label understates true AI-factor concentration portfolio-wide.
- **Healthcare (OMCL + GEHC, split software vs. hardware): 15.87% of equity / 13.85% of pool.**
- **Energy (XLE): 13.28% of equity / 11.58% of pool.**
- **True look-through AI/semis exposure (direct NVDA + VTI's cap-weighted tech tilt) is meaningfully higher than the 8.97% headline number suggests** — this desk has flagged this every report and it has not changed. The account is not as diversified away from "one sector having a bad month" as the six-ticker, four-sector label implies.

## 3. Geographic exposure and currency risk factors

- **US-domiciled revenue dominance**: NVDA, OMCL, XLE are overwhelmingly US-listed with meaningful US-centric revenue (XLE especially, domestic energy majors). VTI is 100% US equities.
- **VXUS (29.89% of equity) is the book's one deliberate non-US/FX-exposed sleeve** — developed + emerging ex-US, direct USD/foreign-currency translation risk. A USD rally (plausible if the Fed holds or hikes into year-end, per the stale-but-directional rate signal below) is a direct headwind to this position independent of local-market performance.
- **China/geopolitical policy risk is concentrated almost entirely in NVDA** — both through the standing export-control/China-demand assumption embedded in every MS DCF rebuild, and now acutely through the live House probe into Huang's prior ties to a reported China-linked intelligence matter. This is a single-name geopolitical risk wearing a "sector risk" costume; it does not diversify across the rest of the book at all.
- **GEHC carries real but secondary global-revenue/FX exposure** (international medical-equipment sales) layered on top of its already-flagged leveraged balance sheet — a second-order currency risk this desk has not previously quantified and is not sizing distinctly from GEHC's primary credit/leverage risk.

## 4. Interest rate sensitivity (each position)

- **NVDA — High.** Long-duration growth cash flows, DCF fair value extremely WACC-sensitive (MS's own governance-premium WACC bump from 8-9% to 13-14% during the leadership crisis mechanically cut fair value by ~35-40%, independent of any change in the underlying business). A sustained rate repricing higher compounds an already-impaired valuation.
- **VTI — Moderate-High.** Broad market beta to the discount-rate regime; heavier mega-cap/growth tilt than a pure value index would carry.
- **VXUS — Moderate.** Diluted by non-US monetary-policy divergence (not every central bank moves with the Fed), but still rate-sensitive in aggregate.
- **OMCL — Moderate.** Software-ish multiple, some rate sensitivity on valuation, but revenue/bookings are the dominant driver of this name's current weakness, not rates.
- **XLE — Low-Moderate.** Driven far more by spot oil/geopolitics than by discount rates; energy majors also carry less duration risk than growth names.
- **GEHC — Moderate (levered).** Balance-sheet leverage (the ~$8.0B net-debt figure this desk sourced from the 10-Q in August) makes GEHC's borrowing costs and equity value both more rate-sensitive than a typical industrial name — a standing, not new, flag.
- **Portfolio-level: this desk could not source a fresh, dated-today 10-year yield or confirmed Fed-meeting outcome this run** — WebSearch returned only stale October-vintage reporting (10Y hovering near 5%, markets pricing a high-probability December hike at that time) with nothing confirmed for the current date. Flagging this explicitly as a known research gap rather than pretending otherwise: **rule 6a's standing rate-shock pause on new core adds should remain in force by default** until a fresher print is actually sourced, not lifted on the assumption that no news means rates eased.

## 5. Recession stress test (estimated drawdown)

Using standard-not-optimistic equity-bear-market multipliers against each holding's own beta/cyclicality character, applied to current mark-to-market values:

| Position | Current value | Stress multiplier | Estimated stressed value | Est. drawdown $ |
|---|---|---|---|---|
| NVDA | $3.746 | -45% (high-beta growth, already mid-crisis) | $2.06 | -$1.69 |
| VTI | $13.347 | -30% (broad market, standard recession) | $9.34 | -$4.01 |
| VXUS | $12.479 | -32% (ex-US + FX drag in a global slowdown) | $8.49 | -$3.99 |
| OMCL | $3.552 | -35% (small-cap, bookings-cycle, already fragile) | $2.31 | -$1.24 |
| XLE | $5.543 | -40% (energy demand destruction in recession) | $3.33 | -$2.22 |
| GEHC | $3.073 | -38% (leveraged balance sheet, capex-cycle equipment) | $1.91 | -$1.17 |
| **Total equity** | **$41.750** | — | **~$27.44** | **~-$14.31 (-34.3%)** |

Cash ($56.10) is unaffected in nominal terms (ignoring inflation erosion). **Stressed total account value ≈ $83.44**, i.e. pool ≈ $33.44, a **-33.1% hit to the $50 trading book** on top of the -4.30% drawdown already on the books today. **This desk's standing view, restated plainly: a genuine recession scenario would roughly erase a third of this book's entire trading capital from today's starting point, concentrated disproportionately in NVDA and OMCL — the two names already carrying the largest unrealized losses.** There is no bond/defensive sleeve in this six-ticker book to cushion that; XLE and the cash buffer are the only partial offsets, and XLE itself is not recession-resistant, just differently-cyclical.

## 6. Liquidity risk rating (each holding)

- **NVDA — Low.** Mega-cap, massive daily volume; this book's trivial position size (0.0248 sh) is irrelevant to execution risk either way.
- **VTI — Low.** Among the most liquid ETFs in existence.
- **VXUS — Low.** Highly liquid broad-basket ETF, tight spreads observed every run.
- **OMCL — Moderate.** Small/mid-cap; wider spreads observed on several recent runs (2-4%+ intraday vs. sub-0.1% on the mega-caps) — a real, if currently immaterial-at-this-size, execution-cost risk that would matter far more if this position were ever sized up materially.
- **XLE — Low.** Large sector ETF, consistently tight spreads.
- **GEHC — Low-Moderate.** Large-cap but has shown occasionally wider spreads than the mega-caps; not a concern at current size.
- **Portfolio-level: liquidity risk is immaterial today purely because every position is trivially small ($3-13).** This is a standing caveat worth repeating with the same bluntness every report: this rating would look materially worse the moment this book scales up and actually needs to move size in OMCL or GEHC without moving the price against itself.

## 7. Single stock risk and position sizing recommendations

- **NVDA (8.97% equity / 7.83% pool): the position sizing itself is fine — it's the risk-per-dollar that's bad.** This is simultaneously the book's largest-by-recent-history name, its worst performer (-25.08%), and the one with an open, binary political/governance event sitting on top of it with no resolution date. **Recommendation: do not add under any circumstance until the House probe outcome (both Huang's and Teter's sessions) is actually reported** — the existing no-new-cash instruction (rule 20/6a) is correctly binding this already; this desk simply underlines it with more force than prior reports. If NVDA ever recovers to a status where BR argues for rebuilding toward target weight, insist on a fresh governance-risk-adjusted WACC from MS first, not the stale pre-crisis multiple.
- **OMCL (8.51% equity / 7.43% pool): position size is appropriately small, but the thesis is now hanging by a thread.** **Recommendation: this desk is formally requesting, again, that the next MS/BR cycle pre-commit to what happens on an actual confirmed close below $33.00** — not another "mandatory re-read, no action" cycle. Three consecutive touches of progressively tighter cushions with zero found catalyst is no longer being treated with the urgency the pattern deserves. If BW's own repeated requests continue to be logged but not resolved into a decision rule, say so plainly in the weekly distillation.
- **GEHC (7.36% equity / 6.42% pool): approaching BR's 7.5%-of-pool drift-trim trigger (~1.08pp away), continuing a multi-day drift.** No action recommended yet — this is a mechanical rebalancing trigger, not a risk flag — but flagging that it is closer than last report and should be checked explicitly next run.
- **XLE (13.28% equity / 11.58% pool): the best-performing position (+10.87%) is also now the second-largest holding after the core sleeve.** Winners drift into overweight quietly; this desk is not calling for a trim today (no BR target-weight breach identified), but notes XLE's weight has grown ~0.2pp purely on price since the last report with no corresponding analysis of whether that's still within BR's intended band.
- **Portfolio-level concentration check: NVDA + OMCL combined = 17.48% of equity** (8.97% + 8.51%) — comfortably inside the 20%/25% combined triggers, continuing to shrink as NVDA's price falls, not a present concern.

## 8. Tail risk scenarios (with probability estimates)

1. **OMCL closes below $33.00 within the next 1-3 sessions: ~35-40% probability.** Given the cushion has compressed on three of the last three readings with zero reversal and zero found catalyst, continuation of the trend is the base case, not the tail. This is arguably no longer a true "tail" scenario — it is close to the median outcome if the drift continues unchecked.
2. **A confirmed adverse outcome from the Huang/Teter House probe (a formal finding, a referral, a fresh subpoena, or a credible leak characterizing the testimony negatively) within the next week: ~20-25% probability.** Closed-door format makes a clean "nothing happened" outcome somewhat more likely than a dramatic one, but this is a politically live, multi-committee process with real appetite to keep the story going.
3. **NVDA's current two-day slide is the start of a deeper leg down (another -10%+ from here) rather than a stabilizing dip: ~25% probability.** No structural disqualifier has fired per the standing contingency plan, but two straight unexplained red sessions on the book's largest position, layered on an unresolved political event, is exactly the kind of setup that precedes a sharper move either way.
4. **A genuine broad risk-off event (VIX spike, correlated selloff across all six holdings simultaneously) within the next month: ~15-20% probability.** This desk could not source confirmed current VIX levels this run (same dateline gap as the rate data); the most recent confirmed reading on file was an early-November spike into the high-20s, since partially faded per prior reports. Treat this as a genuine known-unknown, not a cleared risk.
5. **A full recession materializing within 6-12 months, triggering something close to the Section 5 stress scenario: ~10-15% probability**, consistent with this desk's standing macro read — not the base case, but not negligible, and the book currently has zero defensive/bond sleeve to cushion it if it happens.

## 9. Hedging strategies to reduce the top 3 risks (equities-only — no options available)

Top 3 risks: (1) OMCL's imminent bear-floor breach, (2) NVDA's unresolved political/governance tail sitting on the largest position, (3) zero defensive ballast against a broad risk-off.

1. **Against OMCL: there is no equities-only hedge for single-name idiosyncratic risk other than reducing the position itself.** This desk is not calling for a pre-emptive trim today (that would violate the book's own "wait for the actual breach or a structural fact" discipline it has validated repeatedly) — but recommends the team have the trim-size and funding-source decision pre-written now, before $33.00 prints, exactly as was done for OMCL's original earnings contingency plan. A pre-committed decision beats a panicked one.
2. **Against NVDA: XLE and GEHC are the closest things this book has to a factor hedge** (energy and leveraged med-tech equipment, genuinely low-correlated to AI/semis sentiment, validated twice this month). The honest framing: this is diversification, not a hedge — there is no equities-only instrument in this toolbox that pays off specifically if NVDA's governance story turns bad. The only real lever is position size, which is already small and already shrinking on its own.
3. **Against broad risk-off: the deployable cash buffer ($6.10, 12.75% of pool) is this book's only genuine hedge against a correlated selloff, and it is currently running below BR's own ~14% cash target.** Recommendation: resist any temptation to deploy that cash into a "cheap" dip in NVDA or OMCL until the two live overhangs (House probe, OMCL cushion) actually resolve — spending the one real hedge this book has into the exact two situations it's meant to protect against would be a mistake.

## 10. Rebalancing suggestions (with allocation percentages)

- **No forced rebalancing action is mechanically triggered today** — no position breaches BR's drift-trim lines (GEHC closest at ~1.08pp away; NVDA+OMCL combined well inside the 20-25% concentration triggers).
- **If BR's cash-floor target (~14% of pool) is being treated as a real floor, deployable cash at 12.75% is already ~1.25pp under it** — this desk recommends BR explicitly re-confirm whether that floor is still binding, rather than let it drift unaddressed the way GEHC's and OMCL's lines have been monitored-but-not-acted-on for days.
- **Suggested target band for discussion** (not a unilateral call — allocation is BR's mandate, this is a risk-desk input): hold VTI/VXUS core near current weights (~28%/26% of pool), let XLE's winning position run without adding (currently ~11.6% of pool, healthy satellite size), keep GEHC flat pending the drift-trim trigger, and **do not add to NVDA or OMCL under any scenario until their respective live overhangs resolve** — the single clearest, least-equivocal recommendation in this report.
