# BW Risk Assessment

**Report date: 2026-12-01 (Tuesday, regular session), ~13:42 ET** (verified via `TZ=America/New_York date`; persona file re-read fresh this run — no edits by Jash since last cycle, mandate/format/stance unchanged). Live Robinhood `get_portfolio` / `get_equity_positions` / `get_equity_quotes` on account 424593861, pulled this run (~13:41 ET quotes). Seventh BW-adjacent read of the day (prior reports 08:38–13:43 ET).

## Overall Portfolio Risk Grade: **D** (held, not upgraded)

## Single biggest risk right now

**NVDA's closed-door House testimony (the Megaspeed/China-espionage briefing before the Foreign Affairs/Intelligence/China select committees, running 12/1–12/3) has an unknown outcome, and that uncertainty sits directly on top of this book's largest holding.** This desk's own fresh WebSearch this run found reporting only on the lead-up (Huang agreeing to testify, the scope of the ask) — nothing dated 12/1 or later on what was actually said or found behind closed doors, consistent with the format. That is a genuine, live, unresolved tail risk, not a historical one: the board's own investigation (per BR's framing) remains open regardless of Huang's 11/23 reinstatement, and a closed-door session can still leak or get characterized adversely by a committee member after the fact. Second-closest concern: OMCL's cushion to MS's $33.00 bear-case floor narrowed again intraday to **3.38%** (from 4.48% at 12:36 ET and 3.64% at 13:36 ET) — a new session low, still with no sourced structural cause.

## Live portfolio snapshot (ground truth, Robinhood, ~13:41 ET)

`get_portfolio`: total_value **$97.946944725** (cash $56.10 + equity $41.846944725). Pool (the $50 trading book + accumulated P&L) ≈ **$47.946944725**, a **-$2.053055275 (-4.11%) accumulated loss** vs. the $50 base. Deployable cash (cash minus the $50 reserve) = **$6.10, 12.72% of pool** — just under BR's ~14% cash target, as flagged last report.

| Symbol | Qty | Avg cost | Live price | Mkt value | % of equity | % of pool |
|---|---|---|---|---|---|---|
| VTI | 0.036690 | $370.40 | $363.97 | $13.356 | 31.93% | 27.85% |
| VXUS | 0.154525 | $84.13 | $80.625 | $12.459 | 29.79% | 25.98% |
| XLE | 0.086775 | $57.62 | $63.115 | $5.477 | 13.09% | 11.42% |
| NVDA | 0.024826 | $201.40 | $155.69 | $3.865 | 9.24% | 8.06% |
| OMCL | 0.106405 | $46.99 | $34.115 | $3.630 | 8.68% | 7.57% |
| GEHC | 0.036393 | $68.69 | $84.14 | $3.062 | 7.32% | 6.39% |
| **Cash (deployable)** | — | — | — | $6.10 | — | 12.72% |

## Heat map summary

| Risk category | NVDA | VTI | VXUS | OMCL | XLE | GEHC | Portfolio-level |
|---|---|---|---|---|---|---|---|
| Correlation/factor crowding | 🔴 High | 🟠 Mod-High | 🟡 Moderate | 🟢 Low | 🟢 Low | 🟡 Moderate | 🟠 **Moderate-High** |
| Sector concentration | 🔴 High (AI/semis) | 🟠 Mod (look-through AI/tech) | 🟢 Low | 🟡 Moderate (HC-IT) | 🟡 Moderate (energy) | 🟡 Moderate (med-tech) | 🟠 **Moderate-High** |
| Geographic/currency | 🟡 Mod (China policy) | 🟡 Moderate | 🔴 High (FX, ex-US) | 🟢 Low | 🟢 Low | 🟡 Moderate (global rev.) | 🟡 **Moderate** |
| Interest-rate sensitivity | 🔴 High | 🟠 Mod-High | 🟡 Moderate | 🟡 Moderate | 🟢 Low-Mod | 🟡 Mod (levered) | 🟠 **Moderate-High** |
| Liquidity risk | 🟢 Low | 🟢 Low | 🟢 Low | 🟡 Moderate | 🟢 Low | 🟢 Low-Mod | 🟢 **Low** (position sizes trivial) |
| Single-name/structural risk | 🔴 High (live governance event) | 🟢 Low | 🟢 Low | 🟠 Mod-High (bear-floor, no catalyst) | 🟢 Low | 🟡 Moderate (trigger ~1.1pp away) | 🟠 **Moderate-High** |

## 1. Correlation analysis between holdings

- **NVDA ↔ VTI/VXUS: structurally high and rising.** NVDA is both a direct 9.24%-of-equity position and an indirect look-through exposure inside VTI's (and to a lesser extent VXUS's) mega-cap-tech weighting. A chip/AI-capex scare hits both the direct line and part of the "diversified" core sleeve simultaneously — this book's own 11/24 AI/semis selloff proved the direct side of this (NVDA fell with AMD/ADI/ALAB/SNDK/MU) while VTI/VXUS absorbed a smaller, correlated drag.
- **OMCL ↔ GEHC: low-to-moderate, not redundant.** Both are "healthcare," but OMCL is hospital-pharmacy software (recurring-revenue, bookings-cycle risk) and GEHC is medical imaging/diagnostics equipment (capex-cycle, global-revenue, leveraged-balance-sheet risk). Different drivers; genuine diversification within the sleeve, not a disguised single bet.
- **XLE ↔ everything else: the one real diversifier, now validated twice.** XLE's oil/energy factor has decoupled cleanly from the AI/semis complex on 11/24 and again this week (+2.40% unexplained pop 12/1 while NVDA cooled), and GS/MS have both confirmed this is a genuine regime-dependent decoupling, not a permanent hedge (rule 9's caveat still applies — a multi-factor risk-off event can still hit all six at once).
- **VXUS ↔ VTI: moderate-to-high in risk-off, lower in calm markets.** International equities provide real diversification day-to-day but historically converge toward unity with US equities during genuine systemic stress — don't count on VXUS as ballast in the tail scenario that matters most.
- **Net read: five of six holdings (NVDA, VTI, VXUS, OMCL via general-equity-beta, GEHC) share meaningful equity-market-beta correlation; only XLE is a true factor diversifier at the moment**, and even that is regime-dependent.

## 2. Sector concentration risk

- **AI/semiconductors (direct + look-through): the single largest sector bet in this book, not any one position.** NVDA alone is 9.24% of equity, but VTI's and VXUS's own mega-cap-tech weightings push the real look-through AI/semis exposure meaningfully higher — GS's own 10/16 sector analysis put this at roughly 23% of pool once VTI/VXUS look-through was counted; NVDA's price decline since then pulls the direct leg down, but the look-through leg (unpriced by this desk independently this run) has not shrunk proportionally. **This remains underweighted in every informal discussion of "NVDA risk," which keeps framing it as a single-stock problem when it is a sector-concentration problem.**
- **Healthcare (OMCL + GEHC): 13.96% of pool combined**, split across software (7.57%) and equipment (6.39%) — a real but secondary concentration, with OMCL carrying nearly all of the near-term structural-break risk in the sleeve right now.
- **Energy (XLE): 11.42% of pool**, single-factor commodity exposure (oil/gas), unhedged.
- **Broad/core (VTI + VXUS): 53.83% of pool** — nominally diversified, but per the point above, a material slice of VTI specifically re-concentrates back into the same AI/mega-cap-tech factor as NVDA.
- **Cash: 12.72% of pool**, the only true sector-neutral holding.

## 3. Geographic exposure and currency risk

- **VXUS (25.98% of pool) carries the book's only direct, material non-USD currency translation risk** — a basket of EUR, JPY, GBP, and EM-currency exposure via its ex-US holdings. A USD rally (typical in a global risk-off episode) would be a direct drag on VXUS returns in dollar terms, on top of any local-market equity decline.
- **GEHC has meaningful international revenue** (global medical-equipment sales) despite being a US-listed, USD-reporting stock — an indirect FX-translation risk embedded in its earnings that a US-only risk read would miss.
- **NVDA's geographic risk is policy, not currency**: China/export-control exposure (Huawei-capability concerns raised with lawmakers per this week's own reporting, plus the ongoing testimony) is a genuine geopolitical risk factor distinct from, and arguably larger than, ordinary FX translation.
- **VTI, OMCL, XLE: predominantly USD-denominated, domestic-revenue-weighted** (VTI's mega-caps have global revenue too, but reported and mostly hedged in USD terms at the index level).
- **Net: roughly a quarter of the pool (VXUS) has direct currency risk, plus two more positions (GEHC, and NVDA via policy rather than FX) carry meaningful indirect international exposure** — this is a book with real, underappreciated geographic risk for its size.

## 4. Interest-rate sensitivity by position

| Position | Sensitivity | Why |
|---|---|---|
| NVDA | **High** | Long-duration growth/AI-capex story; MS's own DCF is WACC-sensitive and the rate-shock trigger (rule 6a) was written specifically to gate further growth adds here. |
| VTI | **Moderate-High** | Broad index but mega-cap/growth-tilted; moves with the same discount-rate sensitivity as NVDA, diluted. |
| VXUS | **Moderate** | Diversifying rate regime (ECB/BOJ/EM central banks don't move in lockstep with the Fed), but still equity-duration exposed. |
| OMCL | **Moderate** | Healthcare-software multiple compresses with rates like any growth-tilted small/mid-cap; balance-sheet debt-service exposure is secondary. |
| GEHC | **Moderate** | Med-tech capex is sensitive to hospital-system cost of capital, and GEHC itself carries ~$8B net debt (per MS's 10-Q-sourced figure) — a higher-than-average interest-expense sensitivity for this book. |
| XLE | **Low-Moderate** | Energy demand/oil price is the dominant driver, not discount rates; capex-heavy E&P balance sheets have some rate sensitivity but it's second-order here. |
| Cash | **Inverse (benefit)** | The only position that gets *better*, not worse, as rates rise — the book's one natural (small) rate hedge. |

**Standing regime flag:** rule 6a's trigger (10Y sustained above ~4.75% or 30Y above ~5.25% on two consecutive closes) has already fired once this cycle; the last confirmed reading on file is 5.051% (11/19) — still elevated, still the active regime, and this desk's own fresh search today again hit the team's chronic same-day dateline wall on a current 10Y print, so treat the rate backdrop as "last confirmed elevated, not reverted" rather than resolved.

## 5. Recession stress test

Using sector-typical peak-to-trough drawdown ranges for a garden-variety recession (not a 2008/2020-style extreme), weighted by current pool share:

| Position | Pool wt. | Stress drawdown est. | Weighted drag |
|---|---|---|---|
| NVDA | 8.06% | -45% to -55% (cyclical semis/AI-capex) | ≈ -4.0pp |
| VTI | 27.85% | -30% to -35% (broad market) | ≈ -8.9pp |
| VXUS | 25.98% | -25% to -35% (ex-US + USD-strength drag) | ≈ -7.8pp |
| OMCL | 7.57% | -35% to -45% (small/mid-cap HC-software) | ≈ -3.0pp |
| XLE | 11.42% | -35% to -45% (demand-destruction on oil) | ≈ -4.6pp |
| GEHC | 6.39% | -25% to -35% (more defensive, but levered) | ≈ -1.9pp |
| Cash | 12.72% | 0% | 0 |

**Blended estimate: roughly -30% pool-level drawdown in an ordinary recession**, with the 12.72% cash buffer providing modest, not material, cushioning. **In a true systemic/correlated crash — where XLE's and VXUS's diversification benefit partially fails, per rule 9's own caveat — this desk would widen that to -35% to -40%.** This book has never experienced a real recession-grade drawdown; the -8.2% worst single-day pool reading (11/25, AI/semis selloff) is the closest live analog so far, and it recovered within days.

## 6. Liquidity risk by holding

| Position | Liquidity rating | Note |
|---|---|---|
| NVDA | **Low risk** | Mega-cap, among the most heavily traded names globally. |
| VTI | **Low risk** | Massive-AUM core ETF. |
| VXUS | **Low-Moderate** | Large-AUM ETF, but underlying foreign-market trading hours/liquidity vary. |
| XLE | **Low risk** | Large, liquid sector ETF. |
| GEHC | **Low-Moderate** | Large-cap but below mega-cap average daily volume. |
| OMCL | **Moderate** | Mid-cap, the thinnest name in the book; this book has directly observed gap-risk here (the 7/30 and recent earnings-adjacent drops), which is the liquidity risk that actually matters at this size — spread/gap drag, not execution capacity. |

At the book's actual position sizes ($3–13 per holding), market-impact/execution liquidity risk is immaterial — nobody is moving these tickers. The real liquidity risk this small is **gap risk around news**, and OMCL is the one name where that has repeatedly bitten.

## 7. Single-stock risk and position-sizing recommendations

- **NVDA remains the book's largest idiosyncratic risk** at 9.24% of equity / 8.06% of pool — now running about **1.06pp over BR's own 7%-of-pool target**, with a live, outcome-unknown governance event (the 12/1–12/3 testimony) sitting on top of it. This is not a historical risk being carried forward out of habit; the board's investigation is reportedly still open, and a closed-door session doesn't retire the tail, it just delays when it becomes visible. **Recommendation: let any bounce be an opportunity to trim back toward the 7% target rather than waiting for the drift-trigger math to force it — the governance tail argues for erring toward the target, not around it.**
- **OMCL carries the second-largest single-name risk, by a different mechanism**: no concentration problem (7.57% of pool, trivial dollar size), but the sustained ~20%-over-the-past-month decline (confirmed by this run's own WebSearch) continues with no dated, sourced structural cause — a genuine tension with this book's own "a structural break, not a number, is the trim trigger" discipline. That discipline is correct in principle; it is also the reason a real deterioration, if one is underway, could go unaddressed longer than it should. **Flagging again, plainly: if the next OMCL-specific report (JPM's or GS's) finds anything resembling a dated catalyst for the decline, that should get a same-cycle read, not a "wait for the next scheduled check."**
- **GEHC's drift-trim trigger is the closest live mechanical gate in the entire book (~1.11pp from firing).** This is working as designed, not a danger sign — but worth restating for the record: when it fires, the pre-committed instruction (trim to the 6%-of-pool band-midpoint) should execute mechanically, not get re-litigated in the moment.
- **VTI, VXUS, XLE carry no idiosyncratic single-stock risk** (diversified baskets) — their risk is concentration/correlation-based, covered above, not single-name.

## 8. Tail risk scenarios with probability estimates

| Scenario | Estimated impact | Rough probability (next 1–4 weeks) |
|---|---|---|
| NVDA testimony surfaces a damaging new fact (export-control finding, renewed leadership uncertainty) | NVDA -15% to -30% single-session; pool drag ≈ -1.2 to -2.4pp | ~10-15% over the 12/1-12/3 window |
| Repeat AI/semis sector-wide capex scare (11/24-style) | NVDA -10% to -15%, VTI -1 to -2%, OMCL/GEHC/XLE likely green (per 11/24 precedent) | ~20-25% over the next month |
| Sustained rate shock (10Y decisively above ~4.75-5%) | Broad multiple compression, NVDA/VTI/VXUS hit hardest; pool drag ≈ -3 to -6pp | ~25-30%, given the 12/8-9 FOMC catalyst already on BR's calendar |
| OMCL structural break actually confirmed (guidance cut, contract loss) | OMCL -15% to -25% from here, decisive breach of the $33 floor | ~15%, given the decline so far is unexplained but real |
| Full systemic risk-off / recession confirmation | Pool -30% to -40% (see §5); cash buffer only partial ballast | ~10% over 1-3 months; this book has **no hedge** against this scenario by mandate |

## 9. Hedging strategies for the top 3 risks (equities-only — no options available)

**Top 3 risks, ranked: (1) NVDA governance/concentration risk, (2) OMCL structural-drift/bear-floor risk, (3) rate-shock/growth-multiple-compression risk.**

1. **NVDA:** the only real equities-only hedge is position-size discipline itself — trim toward BR's 7% target rather than letting price action alone decide it, and route any incremental new capital toward already-validated low-correlation diversifiers (XLE, VXUS) rather than adding to the AI/semis cluster. There is no inverse-NVDA or options overlay available in this toolbox; sizing is the hedge.
2. **OMCL:** trim incrementally on strength (a bounce toward the $37-40 range) rather than waiting purely for the $33 floor to break, and treat a second uncorrelated healthcare name (if one ever clears MS's/GS's screen) as a way to dilute reliance on OMCL specifically rather than concentrating further healthcare exposure in it.
3. **Rate shock:** cash is the only true hedge available without options — build the buffer back toward BR's ~14% target (currently 12.72%) rather than redeploying trim proceeds into growth names. As a secondary, equities-only partial hedge, route any new core dollars toward the less rate-sensitive sleeve (XLE, GEHC) over the more rate-sensitive one (NVDA, VTI/VXUS growth tilt) while the regime stays elevated.

## 10. Rebalancing suggestions

| Position | Current (% of pool) | BR's last-known target | Gap | Suggested action |
|---|---|---|---|---|
| NVDA | 8.06% | 7% | +1.06pp | Trim toward target on any bounce; governance tail argues against waiting for the drift-trigger math |
| GEHC | 6.39% | ~4% (7.5% trigger) | +2.39pp (1.11pp to trigger) | Hold — let the pre-committed trigger fire mechanically, don't preempt or delay it |
| OMCL | 7.57% | n/a (satellite, no fixed target) | — | Hold size; the issue is cushion/catalyst clarity, not oversizing |
| XLE | 11.42% | ~12% | -0.58pp | Hold; within normal band |
| VTI | 27.85% | ~28% | -0.15pp | Hold; within normal band |
| VXUS | 25.98% | n/a (core, growing via top-ups) | — | Continue routing incremental core dollars here per BR's standing instruction |
| Cash | 12.72% | ~14% | -1.28pp | Build modestly; direct any NVDA-trim proceeds here rather than redeploying into growth |

*(BR's exact current policy targets for VTI/VXUS/XLE/Cash should be cross-checked against BR's own freshest report before acting — this desk tracks them secondhand and they have been revised multiple times this cycle; this table reflects the most recent figures on file as of this run.)*

---

**Radical transparency note:** today's reads have been a story of narrowing margins, not new disasters — OMCL's cushion to its own bear floor keeps compressing intraday with still no sourced reason, GEHC's trigger keeps creeping closer, and NVDA sits modestly over its own just-cut target while the one event that could actually move the needle on its governance risk is happening right now, behind closed doors, with zero public readout so far. None of that is a crisis. All of it is this book declining to act on any of it without a confirmed structural catalyst — which is the right discipline, and also exactly the condition under which small, narrowing margins can compound into a real problem before anyone names it. The grade holds at D for the same reasons it held last report: unhedged concentration in the book's largest holding during its most scrutinized week, an overdue defensive/hedging capability this toolbox doesn't have, and now a second position (OMCL) whose cushion is shrinking without an explanation this desk is willing to accept as sufficient.

---
*Sources this run: WebSearch — "Jensen Huang House committee closed-door testimony outcome December 1 2026" (confirms the session's scope and scheduling lineage; no outcome reported, consistent with closed-door format — chronic team dateline wall persists); "Omnicell OMCL stock news December 1 2026 decline" (confirms a sustained ~20% one-month decline per Nasdaq/Zacks, Zacks Rank #5 Strong Sell, but no dated same-day catalyst found); "10 year treasury yield today December 1 2026" and "XLE energy ETF oil price December 1 2026" (both hit the chronic same-day dateline wall — no independently dated 12/1 print found for either; last confirmed 10Y reading remains 5.051%, 11/19). Internal, all read fresh this run: trading-experiment/state.md (12/1 ~13:36 ET freshest `get_portfolio` entry), analysts/br-portfolio-builder.md (11/30 ~15:12 ET), analysts/ms-dcf-valuation.md (12/1 ~09:1x ET), analysts/gs-stock-screener.md (12/1 ~08:50 ET), analysts/jpm-earnings-analyzer.md (12/1 ~08:15 ET). Robinhood `get_portfolio` / `get_equity_positions` / `get_equity_quotes` on account 424593861, pulled live this run (~13:41 ET).*
