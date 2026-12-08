# BW Risk Assessment — 2026-12-08, ~09:41 ET

## Overall portfolio risk grade: **D+** (downgraded from C-, carried unchanged since 11/27)

## Single biggest risk right now: **Tomorrow (Wednesday 12/9) is the live-fire date for everything this desk has been warning about for two weeks, and this book still has zero non-equity hedge after five-plus straight cycles of asking — the risk this desk predicted has now arrived with no mitigation in place.**

This is not a new fact, it is the old fact finally converging with the calendar, and radical transparency means saying that plainly rather than carrying the same C- forward out of habit. **Three distinct, dated, binary catalysts land on Wednesday 12/9: Nvidia's 10-Q extension deadline, the FOMC rate decision (2:00pm ET, with a Summary of Economic Projections), and AVGO's Q4 FY2026 earnings (AMC).** A fresh WebSearch this run sharpens the first of the three materially: Nvidia's own December 4 late-filing notice (independently corroborated this run via thenextweb.com, SCMP, and stockanalysis.com) confirms the material weaknesses are tied to **two named failures — "tone at the top" / an ineffective control environment, and senior management failing to report required relationships under Nvidia's own Code of Conduct and Conflict of Interest Policy** — and, new and more concrete than anything carried in this book's record to date, **the board is now reassessing specific past shipments of controlled products to Taiwan for US export-control compliance**, on top of the broader "examining potential export-control violations" framing this desk has carried since 12/4. That is a named, physical, auditable compliance question, not an abstract "under review" line — it is the closest this book's governance disqualifier (f) has come to a concrete export-control fact pattern without yet meeting its bar (no confirmed violation finding, no board action limiting Huang's authority). **This desk is downgrading the portfolio grade from C- to D+ today specifically because the risk has sharpened and the calendar has run out, while the mitigation (a non-equity hedge) still has not been built** — this is exactly the moment a grade should move, not the moment to quietly carry the same letter forward for the sixth report in a row.

---

## 1. Ground-truth position snapshot (live, Robinhood-verified, 424593861, ~09:41 ET)

| Symbol | Qty | Avg cost | Live price | Mkt value (est.) | Unrealized P&L | % of equity | % of pool |
|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $131.80 | $3.272 | **-34.56%** | 7.99% | 6.95% |
| VTI | 0.036690 | $370.40 | $357.34 | $13.111 | -3.53% | 32.01% | 27.85% |
| VXUS | 0.154525 | $84.13 | $80.125 | $12.381 | -4.76% | 30.22% | 26.30% |
| OMCL | 0.106405 | $46.99 | $34.59 | $3.681 | -26.39% | 8.99% | 7.82% |
| XLE | 0.086775 | $57.62 | $62.72 | $5.443 | **+8.85%** | 13.29% | 11.57% |
| GEHC | 0.036393 | $68.69 | $84.50 | $3.075 | **+23.01%** | 7.51% | 6.54% |
| Cash (deployable, above $50 reserve) | — | — | — | $6.11 | — | — | 12.98% |

Independently pulled this run via `get_portfolio` + `get_equity_positions` + `get_equity_quotes` (account 424593861) — **not relayed from state.md**. Total account value **$97.068565633** (equity $40.958565633 + cash $56.11). Pool (total − $50 base) ≈ **$47.068565633, a -$2.931434367 (-5.86%) accumulated loss** — a slight improvement vs. yesterday's final -5.84% read, essentially flat. **One liquidity flag on the snapshot itself: OMCL's live bid/ask is $33.86/$35.32, a ~4.2% spread** — wider than any reading this desk has logged in the last two weeks (prior range ~0.2%-2.6%) — almost certainly an early-session artifact (this check lands 11 minutes after the open) rather than a new structural liquidity problem, but flagged rather than silently smoothed over; §8 revisits this.

---

## 2. Heat map summary

| Risk factor | NVDA | VTI | VXUS | OMCL | XLE | GEHC | Portfolio |
|---|---|---|---|---|---|---|---|
| Concentration risk | 🔴 High | 🟡 Mod | 🟢 Low | 🟡 Mod | 🟡 Mod | 🟢 Low | 🟡 **Moderate** |
| Correlation to book | 🔴 High | 🔴 High | 🟡 Mod | 🟢 Low* | 🟢 Low* | 🟢 Low* | 🟡 **Regime-dependent** |
| Rate sensitivity | 🔴 High | 🟡 Mod | 🟢 Low-Mod | 🔴 High | 🟢 Low | 🟡 Mod | 🔴 **Elevated — FOMC decision + two binary earnings/filing events, all inside 24-30hrs** |
| Recession drawdown | 🔴 ~45-55% | 🟡 ~30-35% | 🟡 ~30-35% | 🔴 ~35-45% | 🔴 ~40-50% | 🟢 ~15-25% | 🔴 **~31% pool blended** |
| Liquidity risk | 🟢 Very High | 🟢 Very High | 🟢 Very High | 🟡 **Watch — ~4.2% spread this run, widest in two weeks** | 🟢 Very High | 🟢 High | 🟡 **Mostly clean, one watch item, flagged early-session noise** |
| Tail/structural risk | 🔴 **Elevated and sharpening — named Taiwan export-control reassessment + 12/9 triple-binary-event convergence** | 🟢 Low | 🟢 Low | 🟡 Mod | 🟡 Mod | 🟢 Low | 🔴 **Elevated, unresolved, now T-1** |

*Low-to-negative **today's regime only** (AI-capex/NVDA-specific shock); converges toward High in a broad macro/recession risk-off — see §3.

**Change from this desk's last report (12/7, 13:41 ET):** **Grade downgraded C- → D+.** No single mechanical trigger fired — this is a judgment downgrade, consistent with this desk's mandate to say plainly when risk has materially sharpened. Drivers: (1) the governance/compliance story is now specific and auditable (Taiwan shipment export-control reassessment), not generic "under investigation" language; (2) the 10-Q deadline, FOMC decision, and AVGO print are now T-1, not "this week" — the buffer this desk was implicitly pricing in is gone; (3) zero non-equity hedge exists heading into that window, the fifth-plus consecutive cycle this exact gap has been flagged and the first time it arrives at the actual event window rather than ahead of it.

---

## 3. Correlation analysis (qualitative — regime-aware, no dedicated price-history pull this run)

- **NVDA ↔ VTI: High.** NVDA remains one of VTI's largest index constituents; both are long US mega-cap tech beta.
- **NVDA ↔ VXUS: Moderate.** Shared global semis/AI exposure, diluted by VXUS's lower tech weight.
- **NVDA ↔ OMCL/GEHC: Low today, not structurally.** Healthcare continues to decouple from NVDA's idiosyncratic governance/compliance shock — genuine against an *idiosyncratic* NVDA shock, but converges toward 1 in a broad risk-off (e.g., a rate-driven selloff following a hawkish FOMC surprise would hit all six holdings, not just NVDA).
- **VTI ↔ VXUS: High.** Global equity beta, correlated in both directions.
- **OMCL ↔ GEHC: Moderate.** Same healthcare tailwind, different idiosyncratic risk (OMCL's bookings guidance vs. GEHC's net-debt profile).
- **XLE ↔ everything else: Low in an NVDA/governance-specific shock, converges upward in a demand-destruction recession or a hawkish-Fed/credit-tightening scenario** — regime-dependent, not stable.

**Bottom line, unchanged across many consecutive reports: this book's diversification works against idiosyncratic, single-factor shocks (exactly the kind NVDA is experiencing right now) and is materially weaker against a systemic, multi-factor shock — precisely the kind that three simultaneous binary events landing on the same calendar day could trigger if they resolve badly together rather than in isolation.**

---

## 4. Sector concentration — direct and look-through

| Sector bucket | Direct exposure (% equity) | Look-through add (VTI/VXUS, est.) | Blended total (% of equity) |
|---|---|---|---|
| Technology / AI semis (NVDA) | 7.99% | ~+15.1% (VTI ~32% tech wt., VXUS ~16%) | **~23.1%** |
| Healthcare (OMCL + GEHC) | 16.50% | ~+6.6% (VTI ~11%, VXUS ~10% healthcare wt.) | **~23.1%** |
| Energy (XLE) | 13.29% | ~+2.8% (VTI ~3%, VXUS ~6% energy wt.) | **~16.1%** |
| Everything else (financials, industrials, consumer, etc., via VTI/VXUS) | — | remainder | ~37.7% |

Look-through weights are estimates, not a same-day pull, but the conclusion stands: **headline NVDA at 8.0% of equity understates true AI-chip exposure by roughly 3x once VTI/VXUS's own tech weight is counted** — meaning tomorrow's 10-Q resolution and any sector-sentiment spillover from AVGO's print both touch closer to a quarter of this book's effective equity exposure than the single-line NVDA position suggests.

---

## 5. Geographic exposure & currency risk

- **~100% USD-denominated exposure on 5 of 6 holdings** (NVDA, OMCL, XLE, GEHC all US-listed/domiciled; VTI is US-domestic).
- **VXUS (26.30% of pool / 30.22% of equity) is the only non-USD-currency-risk sleeve** — unhedged exposure to EUR, JPY, GBP, and EM currencies.
- Net effect: **~73.7% pure-USD / ~26.3% currency-diversified**, and that slice is plain unhedged equity beta, not a true currency hedge. A hawkish FOMC surprise tomorrow (dollar-strengthening) would pressure VXUS specifically on top of any broad equity reaction — another way tomorrow's three events are not independent of each other.

---

## 6. Interest rate sensitivity

| Position | Rate sensitivity | Why |
|---|---|---|
| NVDA | **High** | Long-duration growth multiple; AI-capex narrative is financing/credit-condition dependent, now compounded by the disclosure-controls/export-control overhang landing the same day as the rate decision |
| OMCL | **High** | Small-cap growth-rated health-IT; hospital capex is itself rate-sensitive |
| VTI | Moderate | Broad market with a meaningful tech tilt pushing effective duration up |
| GEHC | Moderate | Diversified large-cap med-device, recurring service revenue, but carries post-spinoff net debt |
| VXUS | Low-Moderate | More value/financials-tilted internationally than VTI, plus direct FX sensitivity to a dollar move (§5) |
| XLE | Low | Driven primarily by commodity price, not discount rate |

**Live catalyst cluster, now T-1 and fully confirmed:** FOMC's rate decision + SEP lands **tomorrow, Wednesday 12/9, 2:00pm ET** (Fed's own calendar, independently reconfirmed this run); **Nvidia's 10-Q extension deadline is the same day**; **AVGO's AMC print is also the same day**. Three distinct, dated catalysts inside one 24-hour window, hitting this book's highest-duration name (NVDA, directly), its currency-exposed sleeve (VXUS, via any dollar move), and its most-discussed unheld name (AVGO, indirectly via sentiment spillover across the whole semis complex VTI/VXUS also carry). Rule 6a's standing rate-shock pause remains in force and correctly continues to gate new core adds regardless of tomorrow's outcome — **the first post-FOMC run should explicitly re-check the 10yr/30yr close against the 4.75%/5.25% thresholds rather than carry the pause forward by default**, per BR's own 12/7 flag.

---

## 7. Recession stress test — estimated drawdown

| Position | Pool weight | Est. recession drawdown | Pool-weighted drag |
|---|---|---|---|
| NVDA | 6.95% | -45% to -55% | ~3.48pp |
| VTI | 27.85% | -30% to -35% | ~9.05pp |
| VXUS | 26.30% | -30% to -35% | ~8.55pp |
| OMCL | 7.82% | -35% to -45% | ~3.13pp |
| XLE | 11.57% | -40% to -50% | ~5.21pp |
| GEHC | 6.54% | -15% to -25% | ~1.31pp |
| Cash | 12.98% | 0% | 0pp |

**Blended estimate: pool could draw down roughly 31% from here in a moderate-to-severe recession**, which — layered on today's already-realized -5.86% accumulated loss — would take total account value from $97.07 to roughly **$82-85**. GEHC remains the book's most defensive single holding by a clear margin. This methodology and these drawdown bands are unchanged from prior reports; today's price moves shifted weights by fractions of a point only. **Note this is a generic recession scenario, not tomorrow's specific event risk** — a bad outcome on NVDA's 10-Q or a hawkish FOMC surprise would likely produce a sharper, more concentrated single-day move than this blended multi-month estimate, concentrated disproportionately in NVDA and, via sentiment, the broader tech sleeve of VTI/VXUS.

---

## 8. Liquidity risk by holding

| Holding | Liquidity rating | Note |
|---|---|---|
| NVDA | Very High | Mega-cap, deep volume; bid/ask $131.80/$131.83, ~0.02% spread |
| VTI | Very High | Massive AUM ETF; bid/ask $357.30/$357.36, penny-wide |
| VXUS | Very High | Massive AUM ETF; bid/ask $80.12/$80.13, penny-wide |
| XLE | Very High | Large sector-SPDR AUM; bid/ask $62.71/$62.72, penny-wide |
| GEHC | High | Large-cap, ample volume; bid/ask $84.44/$84.55, ~0.13% spread |
| **OMCL** | **High, but the book's one persistent watch item** | Live bid/ask is **$33.86/$35.32, a ~4.2% spread this run** — the widest reading this desk has logged in at least two weeks (prior range ~0.2%-2.6%). This check lands only 11 minutes after the open, so an early-session liquidity thinness is the more likely explanation than a structural deterioration — but this desk has now watched this spread swing unpredictably for weeks and is not willing to wave away a 4.2%+ read as routine without saying so plainly. **Recommend the next run re-check OMCL's spread later in the session before treating today's level as noise.** |

---

## 9. Single stock risk & position sizing

- **NVDA (6.95% pool / 7.99% equity):** Still modestly below BR's 7% pool target, purely because the position fell, not a sizing decision. No add warranted on sizing grounds — rule 20's no-new-cash instruction and rule 6a's pause both apply regardless, and "it's now slightly underweight because it fell" is not an independent buy signal. The live issue is event-timing risk (§6, §10), not size, and that risk peaks tomorrow.
- **OMCL (7.82% pool / 8.99% equity):** Running **~2.18pp under** BR's 10% pool target, again from the unrealized loss, not design. An underweight created by a loss is not a buy signal, and liquidity (§8) just posted its widest spread in two weeks — a second, independent reason to resist "catching up" to target today specifically.
- **GEHC (6.54% pool / 7.51% equity):** Running **~2.54pp over** BR's 4% pool target, and **~0.96pp below** the 7.5% drift-trim trigger — essentially unchanged from the last several reports, still the tightest live mechanical gate on the book. This desk has flagged this across 15+ consecutive cycles; naming the repetition again, not a new concern, but noting that this gate could plausibly fire on tomorrow's volatility alone (a GEHC-flat, pool-shrinking day from an NVDA-driven selloff would compress the gap mechanically) even with zero GEHC-specific news.
- **XLE (11.57% pool / 13.29% equity):** **~1.43pp from the 13% hard ceiling** on a +8.85% unrealized gain. This recommendation (lock in the gain, trim toward 10-11%) is now overdue across five-plus consecutive BW reports with zero action. This is this book's best risk-adjusted winner and the position most exposed to being given back in a volatile multi-event week if the gain isn't banked. See §11.
- **NVDA+OMCL combined (14.78% pool / 16.98% equity):** Both soft (20%) and hard (25%) combined-concentration triggers remain comfortably clear — not the live risk right now; event-timing and the missing hedge are.

---

## 10. Tail risk scenarios

| Scenario | Est. probability (6-12mo) | Rationale |
|---|---|---|
| **PwC issues an adverse ICFR opinion / Nvidia's 10-Q delay drags past tomorrow's extension** | **~15-20%** | Unchanged in probability, but the fact pattern has sharpened materially — the company has now named a specific export-control-compliance reassessment (Taiwan shipments) rather than a generic "under review" line, which raises the stakes of what an adverse opinion would actually be opining on. |
| AI-capex "circular financing" unwind deepens into a structural AI-trade de-rating (NVDA -50%+ from here) | **~17-22%** | Unchanged — NVDA still carries two distinct, compounding negative catalysts (the demand scare and the disclosure-controls/export-control overhang), resolving tomorrow. |
| **A confirmed export-control violation finding on the Taiwan shipments specifically** (short of the full national-security-compromise bar, but a real regulatory/legal exposure in its own right) | **~8-12%** | New line this cycle. The company's own 12/4 filing names this reassessment specifically — this is a materially more concrete, nameable risk than this desk's prior "examining potential export-control violations" framing, even though it still does not meet the existing three-leg disqualifier's bar on its own. |
| OMCL structural break confirmed beyond the already-priced bookings trim | **~18-23%** | Unchanged — no fresh structural fact found this run. |
| Broad US recession (S&P -25%+ bear market) | **~20-25%** | Carried forward, stale-sourced. |
| Energy demand-destruction scenario (XLE -40%+) | **~10-15%** | Unchanged. |
| NVDA three-leg governance disqualifier fires | **~5-8%** | Unchanged — neither existing leg (confirmed national-security/trade-secret finding, or a board action limiting Huang's authority) has fired; this line is distinct from both the ICFR-opinion risk and the new export-control-finding line above. |
| **A disappointing or volatile AVGO print (12/9 AMC) spills over into sector-wide semis sentiment the same day NVDA is resolving its own 10-Q and the Fed is deciding rates** | **~25-30%** | Unchanged from last cycle, but now T-1 rather than T-2 — the convergence this line describes is tomorrow, not "this week." AVGO is unheld and rule-6-blocked, so this book has no direct exposure to the print itself, but a ~9.5-10.8% implied move in either direction, landing on the same calendar day as two other binary events touching this book's rate backdrop and largest position, is the realistic co-movement risk this line exists to name. |

These are directional estimates for risk-awareness, not trade signals — this desk places no trades.

---

## 11. Hedging strategies — equities-only toolbox, no options (top 3 risks)

1. **The missing non-equity hedge, now arriving at the exact window it was meant to protect against.** This book still holds no bonds, no gold, no duration hedge of any kind, heading into a 24-hour window with a Fed rate decision, a major filing deadline on its largest position, and a sector-moving earnings print. At $50-100 of total capital the dollar cost of a BIL/SHV or GLD starter position has always been trivial — the point this desk has made for five-plus straight reports is not that the gap is expensive to close, it's that the exact scenario the hedge was meant to cushion has now arrived with the gap still open. **This is this desk's single clearest instance of radical transparency this cycle: the warning was specific, dated, and repeated, and the mitigation was not built in time.** Recommend the team treat the first post-12/9 run, regardless of how the three events resolve, as the hard deadline to either fund a starter hedge position or formally and explicitly decline to, rather than letting an unactioned recommendation roll into a sixth, seventh, eighth cycle.
2. **XLE/energy cyclical-commodity risk — overdue for a fifth-plus consecutive cycle.** XLE's unrealized gain (+8.85%) and its distance to the 13% ceiling (~1.43pp) have both sat in essentially this same tight band for weeks. **Repeating again: lock in the gain while it exists.** A volatile multi-event week is exactly the kind of environment that can erase an unrealized gain fast; the cost of waiting for a forced trim after a reversal is not shrinking, and tomorrow's cluster raises the odds of exactly that kind of volatility hitting energy too via a broad risk-off.
3. **NVDA concentration, compounding a demand shock, a governance/export-control-compliance overhang, and a confirmed binary event tomorrow:** The only equities-only lever remains *dilution, not offset* — direct the next deployable dollar to VXUS (BR's own standing instruction) rather than any further single-name tech exposure, and explicitly do not average into any pre- or post-10-Q bounce before the filing and FOMC outcome are both known.

---

## 12. Rebalancing suggestions (pool-basis, vs. BR's IPS targets)

| Position | Target | Current | Gap | Suggestion |
|---|---|---|---|---|
| VTI | 26% | 27.85% | +1.85pp | Modest trim candidate; fund to VXUS or cash |
| VXUS | 27% | 26.30% | -0.70pp | Next incremental dollar destination (per BR's standing policy) |
| NVDA | 7% | 6.95% | -0.05pp | Essentially at target; no sizing action — the live issue is event timing, not size |
| XLE | 12% | 11.57% | -0.43pp (but only 1.43pp from its 13% *ceiling*) | Pre-emptive trim per §11 rec #2 — overdue, lock in the gain |
| GEHC | 4% | 6.54% | **+2.54pp** | Hold per rule 14 until the drift-trigger fires — gap named again, could fire mechanically on tomorrow's volatility alone |
| OMCL | 10% | 7.82% | -2.18pp | **Do not chase to target** — underweight-by-loss is not a buy signal, and liquidity is thinner than usual today |
| Cash | 14% | 12.98% | -1.02pp | This remains the book's only de facto shock absorber heading into tomorrow's three-way binary-event window — see §11 rec #1 |

---

*No trades placed or recommended for execution by this desk — research and risk analysis only, per mandate. This desk does not place, modify, or cancel orders.*

*Sources this run: Robinhood MCP (`get_portfolio`, `get_equity_positions`, `get_equity_quotes`, account 424593861, live ~09:41 ET) — primary ground truth, independently pulled by this desk. WebSearch: "Nvidia 10-Q filing deadline December 9 2026 material weakness update" (confirmed the Wednesday 12/9 extension deadline and, new this run, the specific Taiwan export-control shipment reassessment — corroborated across thenextweb.com, SCMP, stockanalysis.com, and others); "FOMC December 2026 meeting date rate decision" (confirmed the 12/8-12/9 meeting with the rate decision and SEP at 2:00pm ET Wednesday 12/9, via the Federal Reserve's own calendar page and independent trackers). Internal: trading-experiment/state.md (positions and run notes through 12/8 ~09:38 ET), analysts/gs-stock-screener.md (12/8 08:42 ET), analysts/ms-dcf-valuation.md (12/8 09:4x ET), analysts/jpm-earnings-analyzer.md (12/8 08:14 ET), analysts/br-portfolio-builder.md (12/7 15:11 ET, now stale) — all read fresh this run.*
