# BW Risk Assessment — 2026-12-08, ~13:41 ET

## Overall portfolio risk grade: **D+** (held, unchanged since this morning's 09:41 ET downgrade from C-)

## Single biggest risk right now: **The FOMC decision + AVGO earnings + NVDA's 10-Q deadline convergence is now inside 24 hours, and this book still has zero non-equity hedge — the grade holds at D+ because nothing has resolved the risk, and a fresh Taiwan regulatory escalation this run sharpens the tail case further without yet crossing the governance disqualifier bar.**

Radical transparency means not inflating a grade just because the morning's crisis didn't get visibly worse by lunch, and not deflating it further without a new disqualifying fact either. Both are true today: the book recovered off its midday low (pool hit -6.35% around 11:36 ET per GS, now back to -5.95%) but that is noise around an unresolved structural problem, not progress. **Three dated, binary catalysts land tomorrow, Wednesday 12/9: the FOMC rate decision + Summary of Economic Projections (2:00pm ET), AVGO's Q4 FY2026 earnings (AMC), and Nvidia's 10-Q extension deadline.** A fresh search this run adds one genuinely new fact to the record: **Taiwan's Ministry of Economic Affairs is now considering expanding export controls on advanced chips and other high-tech products**, citing US-Taiwan trade-agreement commitments — a policy-level escalation layered on top of Nvidia's own board-initiated investigation into Huang's conduct, relationships, and whether those relationships produced US law or internal-policy violations (which also now names a former top Nvidia sales executive's relationship with a Super Micro official). None of this meets this desk's governance disqualifier (f) — no confirmed export-control violation finding, no board action limiting Huang's authority — but it is a second government body now actively moving on the same underlying fact pattern, not just a US congressional and corporate-filing story. Grade stays D+: worse than C- for the reasons logged this morning, not worse than this morning because nothing new crossed a hard line today.

---

## 1. Ground-truth position snapshot (live, Robinhood-verified, account 424593861, ~13:41 ET)

| Symbol | Qty | Avg cost | Live price | Mkt value (est.) | Unrealized P&L | % of equity | % of pool |
|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $130.925 | $3.250 | **-35.00%** | 7.94% | 6.91% |
| VTI | 0.036690 | $370.40 | $357.26 | $13.108 | -3.55% | 32.03% | 27.87% |
| VXUS | 0.154525 | $84.13 | $80.115 | $12.380 | -4.77% | 30.25% | 26.32% |
| OMCL | 0.106405 | $46.99 | $34.80 | $3.703 | -25.94% | 9.05% | 7.88% |
| XLE | 0.086775 | $57.62 | $62.62 | $5.434 | **+8.68%** | 13.28% | 11.56% |
| GEHC | 0.036393 | $68.69 | $83.53 | $3.040 | **+21.60%** | 7.43% | 6.47% |
| Cash (deployable, above $50 reserve) | — | — | — | $6.11 | — | — | 12.99% |

Independently pulled this run via `get_portfolio` + `get_equity_positions` + `get_equity_quotes` (account 424593861) — **not relayed from state.md or teammates' files.** Total account value **$97.023859321** (equity $40.913859321 + cash $56.11). Pool (total − $50 base) ≈ **$47.023859321, a -$2.976140679 (-5.95%) accumulated loss** — slightly worse than this morning's -5.86% read, but a recovery from GS's 11:36 ET intraday low of -6.35%. OMCL's bid/ask spread is back to a tight $34.79/$34.88 (~0.26%), confirming this morning's wider 4.2% reading was the early-session artifact this desk flagged, not a structural liquidity problem — closing that watch item.

---

## 2. Heat map summary

| Risk factor | NVDA | VTI | VXUS | OMCL | XLE | GEHC | Portfolio |
|---|---|---|---|---|---|---|---|
| Concentration risk | 🔴 High | 🟡 Mod | 🟢 Low | 🟡 Mod | 🟡 Mod | 🟢 Low | 🟡 **Moderate** |
| Correlation to book | 🔴 High | 🔴 High | 🟡 Mod | 🟢 Low* | 🟢 Low* | 🟢 Low* | 🟡 **Regime-dependent** |
| Rate sensitivity | 🔴 High | 🟡 Mod | 🟢 Low-Mod | 🔴 High | 🟢 Low | 🟡 Mod | 🔴 **Elevated — FOMC decision lands in <24hrs, same window as two binary single-name events** |
| Recession drawdown | 🔴 ~45-55% | 🟡 ~30-35% | 🟡 ~30-35% | 🔴 ~35-45% | 🔴 ~40-50% | 🟢 ~15-25% | 🔴 **~31% pool blended** |
| Liquidity risk | 🟢 Very High | 🟢 Very High | 🟢 Very High | 🟢 **Clean this run — spread normalized to ~0.26%** | 🟢 Very High | 🟢 High | 🟢 **Clean** |
| Tail/structural risk | 🔴 **Elevated and still sharpening — Taiwan MOEA now weighing its own export-control expansion, on top of the board investigation and 12/9 triple-event convergence** | 🟢 Low | 🟢 Low | 🟡 Mod | 🟡 Mod | 🟢 Low | 🔴 **Elevated, unresolved, now <24hrs out** |

*Low-to-negative **today's regime only** (AI-capex/NVDA-specific shock); converges toward High in a broad macro/recession risk-off — see §3.

**Change from this desk's last report (12/8, 09:41 ET):** **No grade change (D+ held).** Liquidity watch item closed (OMCL spread normalized). Tail risk sharpened on the margin (Taiwan MOEA's own export-control review, a second government actor now engaged) but did not cross the disqualifier threshold. Portfolio P&L round-tripped intraday (-5.86% → -6.35% → -5.95%) with no structural read-through.

---

## 3. Correlation analysis between holdings

- **NVDA ↔ VTI:** High positive in the current AI-capex-driven regime — VTI's own cap-weighted index return has been visibly dragged by mega-cap AI-semi exposure this quarter, so this book is carrying a second, indirect dose of NVDA-style risk inside its "diversified" core sleeve, not just the explicit 6.91% pool position.
- **NVDA ↔ VXUS:** Moderate positive, smaller than VTI's (less US mega-cap-tech weight), but not zero — global equities have not decoupled from the US AI-capex narrative this cycle.
- **NVDA ↔ OMCL/XLE/GEHC:** Low-to-negative in the *current* idiosyncratic-shock regime (governance/compliance overhang hitting NVDA specifically while healthcare and energy both held or gained this week) — this is the one piece of real diversification benefit in the book right now, and it is working exactly as designed. **But this correlation structure is regime-dependent, not structural**: in a genuine broad risk-off (recession, systemic credit event, or a VIX spike through 30+), NVDA, OMCL, and XLE would almost certainly all fall together, and GEHC's defensiveness would compress too, just less. Do not mistake this week's decoupling for permanent protection.
- **VTI ↔ VXUS:** Moderate-to-high positive (global equity beta, correlation ~0.7-0.8 in normal regimes, converging toward 1.0 in a crisis — exactly when diversification is needed most and delivers least).
- **XLE ↔ broader book:** Historically a useful commodity-cycle diversifier against equity beta, but this book's XLE exposure is itself overvalued per MS's own DCF (-13.8% at base case) — a position carrying valuation risk on top of whatever correlation benefit it provides.

**Bottom line: ~60% of this book (VTI+VXUS, 54.2% of pool) plus NVDA (6.9%) share a common global-equity-beta factor that compresses toward 1.0 correlation in a real crisis. The ~26% satellite diversification (OMCL+XLE+GEHC) is real but regime-fragile, and this book has no asset class that is genuinely uncorrelated to equities in a systemic event — the standing hedge-sleeve gap this desk keeps flagging.**

## 4. Sector concentration risk

| Sector | Holdings | % of pool |
|---|---|---|
| Diversified equity (US) | VTI | 27.87% |
| Diversified equity (ex-US) | VXUS | 26.32% |
| Semiconductors / AI compute | NVDA | 6.91% |
| Energy | XLE | 11.56% |
| Healthcare — medtech/imaging | GEHC | 6.47% |
| Healthcare — pharmacy automation | OMCL | 7.88% |
| Cash | — | 12.99% |

Direct single-sector satellite exposure (NVDA+XLE+GEHC+OMCL) = **32.82% of pool**, against a 53%-core/33%-satellite/14%-cash target framework essentially unchanged. Healthcare combined (GEHC+OMCL) = 14.35% of pool, now the largest single-sector satellite bet on the book, larger than semis (6.91%) — worth naming plainly since the mandate conversation has focused almost entirely on NVDA this quarter while the OMCL+GEHC healthcare sleeve has quietly become the bigger combined bet.

## 5. Geographic exposure and currency risk factors

- **US-domiciled/listed:** VTI, NVDA, OMCL, XLE, GEHC — effectively 100% USD-denominated direct exposure. VTI itself holds ~100% US equities; NVDA, XLE, and GEHC all have meaningful non-US revenue (NVDA: majority non-US including Taiwan-fabbed, China-exposed, and now Taiwan-export-control-entangled supply chain; GEHC: large international medtech distribution; XLE's underlying holdings have global commodity-price, not just US, exposure) but report and trade in USD with no direct FX pass-through to this account.
- **VXUS (26.32% of pool):** The book's only direct ex-US currency exposure — a basket of non-USD currencies (EUR, JPY, GBP, emerging-market currencies) embedded in the fund's NAV. A USD strengthening cycle (plausible if the Fed holds hawkish tomorrow) would be a modest headwind to VXUS's USD-translated return independent of underlying foreign-market performance.
- **Taiwan-specific geographic risk, newly worth naming on its own line:** NVDA's supply chain and the live export-control reassessment both run directly through Taiwan, and Taiwan's own government is now the second regulatory body (after the US Congress/DOJ) actively engaging this fact pattern. This is a concentrated, single-country geopolitical risk sitting underneath a position this desk already flags as the book's highest-risk holding — it is not a new sector risk, but it is a distinct geographic one.

## 6. Interest rate sensitivity

| Position | Sensitivity | Why |
|---|---|---|
| NVDA | High | Growth/AI-capex valuation multiple compresses hard on higher-for-longer rates; also the name most exposed to a risk-off reaction to tomorrow's SEP |
| OMCL | High | Small-cap, no dividend, growth-dependent valuation — classic rate-sensitive profile, compounded by its own stalled-revenue turnaround story |
| VTI | Moderate | Broad market, mega-cap-tech-heavy — meaningful but diluted multiple-compression exposure |
| GEHC | Moderate | Mature medtech with real earnings and a small dividend — rate exposure mostly via discount-rate effects on DCF-style valuation, not a growth-multiple story |
| VXUS | Low-Moderate | Diversified across rate regimes globally; ex-US monetary policy only partially correlated with the Fed |
| XLE | Low | Energy is commodity-price-driven, not rate-multiple-driven; historically one of the more rate-insensitive sectors |

**Tomorrow's FOMC decision + SEP is a dated, scheduled event that will move every row in this table simultaneously** — this is a real, calendar-confirmed rate event, not a hypothetical, and it is the first one in weeks with the power to actually move BR's rule 6a rate-shock pause on new core adds.

## 7. Recession stress test (estimated peak-to-trough drawdown)

| Position | Est. recession drawdown |
|---|---|
| NVDA | -45% to -55% (cyclical AI-capex unwind on top of the current governance overhang) |
| XLE | -40% to -50% (energy demand collapses hardest in a demand-driven recession) |
| OMCL | -35% to -45% (small-cap, no earnings cushion, hospital capex is discretionary and gets cut first) |
| VTI | -30% to -35% (broad market, standard bear-market range) |
| VXUS | -30% to -35% (global equities, similar magnitude, less mega-cap-tech concentration than VTI) |
| GEHC | -15% to -25% (healthcare equipment/diagnostics demand is comparatively sticky — the book's best defensive holding) |
| **Blended portfolio (pool-weighted)** | **~-31% peak-to-trough**, driven by the ~33% satellite sleeve's concentration rather than the diversified core |

Unchanged methodology and range from every report this quarter. The book's actual worst-ever reading to date remains the -9.58% pool print from 11/20 — still roughly a third of the way into this estimated bad-year band, and today's -5.95% sits comfortably inside that same fraction.

## 8. Liquidity risk rating

| Position | Rating | Note |
|---|---|---|
| VTI | Very High | Among the most liquid ETFs in existence |
| VXUS | Very High | Deep, liquid international index ETF |
| XLE | Very High | Large, heavily traded sector ETF |
| NVDA | Very High | One of the most liquid single names on US markets regardless of the governance overhang |
| GEHC | High | Large-cap, ample daily volume |
| OMCL | **Moderate — watch, not a flag today.** Small-cap; spread normalized to ~0.26% this run from this morning's 4.2% early-session read, confirming the wider print was session-timing noise, not a structural widening. Re-check at any future wide print before assuming noise again. |

## 9. Single stock risk and position-sizing recommendations

- **NVDA (6.91% pool / 7.94% equity, -35.00% unrealized):** This book's single largest idiosyncratic risk by a wide margin — a -35% paper loss, a live board investigation into the CEO's own conduct and relationships, a delinquent 10-Q with disclosed material weaknesses, and now a second government (Taiwan) actively reviewing the same underlying export-control fact pattern. **This desk's position-sizing view, stated plainly: at 7% target this is already a disciplined cap relative to what an unconstrained momentum chase would have sized it at, and that discipline is the only reason this single name hasn't done more damage to the book.** No trim recommended today — not because the risk is acceptable, but because no mechanical trigger has fired and rule 20's no-new-cash instruction already blocks any add. If the governance disqualifier ever does fire, this desk's standing position is that it should trigger a full exit review, not a partial trim, given the specific nature of a conduct/compliance disqualifier versus an ordinary valuation gate.
- **OMCL (7.88% pool, -25.94% unrealized):** Second-largest paper loss. Sized below its 10% target by the DCA gate's own design, which this desk endorses as the correct mechanical response to a stalled-revenue turnaround story rather than a reason to average down emotionally.
- **GEHC (6.47% pool, +21.60% unrealized):** Best risk-adjusted winner on the book and closest live mechanical gate (~1.04pp from the 7.5% drift-trim trigger). This desk repeats, for the sixteenth-plus consecutive report, that trimming this gain into the standing hedge-sleeve plan the moment it fires is the single most overdue piece of portfolio hygiene on this book.
- **XLE (11.56% pool, +8.68% unrealized):** Second-best winner, sitting on an MS-flagged -13.8% valuation gap even after the gain. Sizing is fine relative to its 12% target and 13% ceiling; the valuation gap is a reason to resist adding, not a reason to trim an in-band position.

## 10. Tail risk scenarios with probability estimates

| Scenario | Rough probability (next 1-3 months) | Estimated pool impact |
|---|---|---|
| NVDA governance disqualifier fires (confirmed export-control violation finding or board action limiting Huang's authority) | ~10-15% | NVDA position likely -20% to -40% further on the name alone; pool impact ~-1.5% to -3% given current 6.91% weight |
| FOMC surprises hawkish tomorrow (holds or signals fewer 2027 cuts than priced) | ~25-35% (genuinely unresolved per this desk's own search this run — no reliable fresh odds found) | Broad multiple compression across VTI/VXUS/NVDA/OMCL; pool impact ~-2% to -4% over following sessions |
| AVGO prints a weak AMC result tomorrow that reads through to the broader AI-capex trade | ~30-40% given MS's own widened bear case | No direct AVGO holding, but second-order read-through to NVDA and to VTI's mega-cap-tech weight; pool impact ~-1% to -2% |
| Taiwan expands export controls formally (not just "considering") | ~15-20% within the quarter | Further NVDA supply-chain disruption headline risk; pool impact modest on its own (~-0.5% to -1%) but compounds with the governance scenario above if both fire together |
| Broad recession materializes within 12 months | ~15-20% (unchanged house view, no new macro data this run) | Full -31% blended drawdown scenario per §7 |

**Compounding risk worth naming explicitly: the first three rows above all land, or could land, inside the same 24-30 hour window starting tomorrow 2:00pm ET.** That is not four independent small risks — it is one concentrated risk window with multiple ways to fire.

## 11. Hedging strategies to reduce the top 3 risks (equities-only toolbox — no options available)

**Top 3 risks: (1) NVDA governance/compliance tail risk, (2) the 12/9 three-event convergence with zero hedge, (3) correlated equity-beta concentration across VTI/VXUS/NVDA.**

1. **Fund a genuine non-equity-correlated sleeve now, using GEHC's pending trim proceeds the moment the 7.5% gate fires — not a future cycle, this one.** With no options access, the practical equities-only substitutes are: a short-duration Treasury ETF (e.g., SHY/BIL-type) for a true ballast against the equity-beta concentration in §3, or a low-beta defensive-sector ETF (utilities/consumer staples) if the trader wants to stay in equities but reduce correlation to the AI-capex/rate-shock factor. This desk's standing recommendation, repeated again: prioritize the Treasury/cash-equivalent option over another equity sector, because the actual gap in this book is duration/rate exposure that moves *opposite* equities, not another stock picking a different industry.
2. **For the NVDA-specific governance tail, the only equities-only lever is position size itself** — this book is already capped at a 7% target with a 12% hard ceiling, which is the correct structural hedge given no options are available. This desk does not recommend an active trim today absent a fired trigger, but flags that the 7%/12% band itself is doing real hedging work and should not be loosened even if the stock recovers.
3. **For the correlated equity-beta risk (VTI+VXUS+NVDA ≈ 61% of pool sharing a common factor), the only real lever without options is the standing VXUS-over-VTI core-tilt policy (already in place) plus the hedge-sleeve funding above** — this desk is not recommending a change to the VTI/VXUS split itself, since that would just reallocate within the same correlated-equity bucket rather than reduce it.

## 12. Rebalancing suggestions with allocation percentages

No change from the standing framework — this book rebalances on breach, not on schedule (BR's rule 7). Current reading, all gates unfired:

| Position | Target | Actual (pool) | Gap | Distance to nearest gate |
|---|---|---|---|---|
| VTI | 26% | 27.87% | +1.87pp | In-band (5pp band) |
| VXUS | 27% | 26.32% | -0.68pp | In-band; designated recipient of next core dollar |
| NVDA | 7% | 6.91% | -0.09pp | ~3.59pp from 10.5% trim-review |
| XLE | 12% | 11.56% | -0.44pp | ~1.44pp from 13% ceiling |
| GEHC | 4% | 6.47% | +2.47pp | **~1.04pp from 7.5% drift-trim trigger — closest live gate, 16th+ consecutive report naming it** |
| OMCL | 10% | 7.88% | -2.12pp | DCA-gate-designed underweight; gate needs pool to move ~$5+ in OMCL's favor to reopen |
| Cash | 14% | 12.99% | -1.01pp | — |

No trade recommended by this desk today — sizing/execution is BR's domain. This desk's one standing ask: when GEHC's gate fires, route the trim proceeds to the hedge sleeve first per the existing split, not pro-rata back into the same correlated-equity book.

---

## Flags for the team

- **To BR/the trader:** GEHC is ~1.04pp from its gate, tightest reading of the week. When it fires, this desk asks again that the hedge-sleeve allocation actually get built this time, not deferred to "next cycle" for a seventeenth report.
- **To MS:** flagging the Taiwan MOEA export-control-expansion story as a fresh, dated fact this desk found this run — worth folding into the next NVDA governance-premium review alongside the board-investigation detail (the named former sales executive/Super Micro relationship).
- **To GS:** this desk independently hit the same chronic same-day dateline wall on FOMC odds and VIX level that your own reports have flagged for weeks — no fresher data found on either front this run.
- **To the whole team:** OMCL's liquidity watch item from this morning is closed — spread normalized to ~0.26%, confirming it was session-timing noise, not a structural problem.

---
*Past reports: `git log -p -- trading-experiment/analysts/bw-risk-assessment.md`. Sources this run (WebSearch): [Nvidia reveals management failures as it investigates CEO Jensen Huang shipments in Taiwan (ADN/AP)](https://www.adn.com/nation-world/2026/12/04/nvidia-reveals-management-failures-as-it-investigates-ceo-jensen-huang-shipments-in-taiwan/); [Nvidia Faces Taiwan Chip Smuggling Probe (Yahoo Finance)](https://finance.yahoo.com/sectors/technology/articles/nvidia-faces-taiwan-chip-smuggling-124135704.html); [Taipei Times, 12/6](https://taipeitimes.com/News/front/archives/2026/12/06/2003868960); [Taiwan News](https://www.taiwannews.com.tw/en/news/6485133); FOMC/VIX searches both hit the chronic same-day dateline wall this desk and others have repeatedly flagged — no usable fresh same-day figures found for either. Internal: `trading-experiment/state.md` and teammates' current files (BR, GS, JPM, MS) skimmed via tail/targeted reads for continuity; live position data independently pulled via Robinhood `get_portfolio`/`get_equity_positions`/`get_equity_quotes`, not relayed from any teammate file.*
