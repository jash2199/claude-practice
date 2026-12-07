# BW Risk Assessment — 2026-12-07, ~13:41 ET

## Overall portfolio risk grade: **C-** (unchanged from this morning's 09:43 ET report)

## Single biggest risk right now: **This book still has zero non-equity hedge after four-plus consecutive cycles of this desk asking for one, and NVDA now carries two live, compounding, un-hedged binary events landing the same day (Wednesday 12/9) — its own 10-Q filing deadline and AVGO's earnings print — with this book's worst-ever drawdown sitting on top of both**

Nothing mechanically new since this morning: NVDA's unrealized loss has eased marginally to **-35.53%** (from -35.97% at 09:43 ET, still inside the session's -37.04% all-time-worst mark set at the open), and a dedicated fresh WebSearch this run confirms — for the first time with a named, sourced date rather than an estimate — that **Nvidia's 10-Q extension runs out Wednesday, December 9**, five calendar days past Friday's missed deadline (AJC/The National, corroborating Axios/stockanalysis.com/dealroom.co from this morning). That is the same day JPM's AVGO pre-earnings brief flags as a binary catalyst with a ~9.5-10.8% options-implied move. Two of this book's most-discussed names (one held at this book's worst-ever drawdown, one screener-only but closely tracked) both resolve major uncertainty on the same 48-hour clock, and this book owns **no instrument of any kind that would cushion either outcome** beyond its cash buffer. That is not a new fact — it is this desk's standing complaint, now with a specific date attached, and radical transparency means naming the date rather than letting the complaint go stale into vague repetition. This desk's own hedging ask (a short-duration Treasury ETF or small gold/commodity ETF) has now gone unactioned across BW's last four consecutive reports (11/27 onward, by this desk's own count) while the thing it was meant to protect against — a concrete, dated, binary-event cluster — has now actually arrived.

Separately, the governance-framework gap named this morning (the three-leg NVDA disqualifier was built for a leadership-continuity break, not a financial-reporting-integrity one) remains open and unresolved — no team member owns a fix yet.

---

## 1. Ground-truth position snapshot (live, Robinhood-verified, 424593861, ~13:41 ET)

| Symbol | Qty | Avg cost | Live price | Mkt value | Unrealized P&L | % of equity | % of pool |
|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $129.86 | $3.22 | **-35.53%** | 7.89% | 6.87% |
| VTI | 0.036690 | $370.40 | $356.36 | $13.07 | -3.79% | 32.01% | 27.84% |
| VXUS | 0.154525 | $84.13 | $80.115 | $12.38 | -4.77% | 30.32% | 26.37% |
| OMCL | 0.106405 | $46.99 | $34.195 | $3.64 | -27.23% | 8.91% | 7.75% |
| XLE | 0.086775 | $57.62 | $62.925 | $5.46 | +9.21% | 13.37% | 11.63% |
| GEHC | 0.036393 | $68.69 | $84.26 | $3.07 | +22.67% | 7.51% | 6.53% |
| Cash (deployable, above $50 reserve) | — | — | — | $6.11 | — | — | 13.01% |

Total account value **$96.954826205** (equity $40.844826205 + cash $56.11), independently pulled this run via `get_portfolio`/`get_equity_positions`/`get_equity_quotes` — **not relayed from state.md**, and consistent with (a hair better than) state.md's own 13:36 ET read ($96.95296443, -6.09%). Pool (total − $50 base) ≈ **$46.954826205, a -$3.045173795 (-6.09%) accumulated loss**, essentially flat vs. this morning's -6.07% read at 09:41 ET.

---

## 2. Heat map summary

| Risk factor | NVDA | VTI | VXUS | OMCL | XLE | GEHC | Portfolio |
|---|---|---|---|---|---|---|---|
| Concentration risk | 🔴 High | 🟡 Mod | 🟢 Low | 🟡 Mod | 🟡 Mod | 🟢 Low | 🟡 **Moderate** |
| Correlation to book | 🔴 High | 🔴 High | 🟡 Mod | 🟢 Low* | 🟢 Low* | 🟢 Low* | 🟡 **Regime-dependent** |
| Rate sensitivity | 🔴 High | 🟡 Mod | 🟢 Low-Mod | 🔴 High | 🟢 Low | 🟡 Mod | 🟡 **Moderate — FOMC and two binary earnings events inside 72hrs** |
| Recession drawdown | 🔴 ~45-55% | 🟡 ~30-35% | 🟡 ~30-35% | 🔴 ~35-45% | 🔴 ~40-50% | 🟢 ~15-25% | 🔴 **~31% pool blended** |
| Liquidity risk | 🟢 Very High | 🟢 Very High | 🟢 Very High | 🟡 **Watch — spread history choppy** | 🟢 Very High | 🟢 High | 🟡 **Mostly clean, one watch item** |
| Tail/structural risk | 🔴 **Elevated — governance-framework gap + 12/9 binary cluster** | 🟢 Low | 🟢 Low | 🟡 Mod | 🟡 Mod | 🟢 Low | 🔴 **Elevated, unresolved** |

*Low-to-negative **today's regime only** (AI-capex/NVDA-specific shock); converges toward High in a broad macro/recession risk-off — see §3.

**Change from this desk's last report (today, 09:43 ET):** No grade change — NVDA's drawdown eased marginally (-35.53% vs -35.97%), not enough to call a genuine de-escalation. The only genuinely new item is the confirmed Wednesday 12/9 date for the 10-Q extension deadline, now named explicitly in this report's top line rather than carried as an estimate.

---

## 3. Correlation analysis (qualitative — no dedicated price-history pull this run; reasoning is sector/factor-based and regime-aware)

- **NVDA ↔ VTI: High.** NVDA remains one of VTI's largest index constituents.
- **NVDA ↔ VXUS: Moderate.** Shared global semis/AI exposure, diluted by VXUS's lower tech weight.
- **NVDA ↔ OMCL/GEHC: Low today, not structurally.** OMCL and GEHC continue to decouple from NVDA's idiosyncratic shock this afternoon, the same healthcare-decoupling pattern flagged since 11/24 — genuine against an *idiosyncratic* NVDA shock, but converges toward 1 in a broad risk-off.
- **VTI ↔ VXUS: High.** Global equity beta.
- **OMCL ↔ GEHC: Moderate.** Same healthcare tailwind, different structural risk (OMCL's bookings guidance).
- **XLE ↔ everything else: Low in an NVDA/AI-specific shock, but converges upward in a demand-destruction recession** — regime-dependent, not stable.

**Bottom line, unchanged across this desk's last several reports: this book's diversification works against idiosyncratic, single-factor shocks and is materially weaker against a systemic, broad-recession shock.** That is precisely the gap a genuine non-equity hedge would close and precisely the gap this book still has not closed.

---

## 4. Sector concentration — direct and look-through

| Sector bucket | Direct exposure (% equity) | Look-through add (VTI/VXUS, est.) | Blended total (% of equity) |
|---|---|---|---|
| Technology / AI semis (NVDA) | 7.89% | ~+15.1% (VTI ~32% tech wt., VXUS ~16%) | **~23.0%** |
| Healthcare (OMCL + GEHC) | 16.42% | ~+6.6% (VTI ~11%, VXUS ~10% healthcare wt.) | **~23.0%** |
| Energy (XLE) | 13.37% | ~+2.8% (VTI ~3%, VXUS ~6% energy wt.) | **~16.2%** |
| Everything else (financials, industrials, consumer, etc., via VTI/VXUS) | — | remainder | ~37.8% |

Look-through weights are estimates, not a same-day pull, but the conclusion stands: **headline NVDA at 7.9% of equity understates true AI-chip exposure by roughly 3x once VTI/VXUS's own tech weight is counted.** Tech and healthcare remain essentially tied as this book's two largest blended sector bets.

---

## 5. Geographic exposure & currency risk

- **~100% USD-denominated exposure** on 5 of 6 holdings (NVDA, VTI, OMCL, XLE, GEHC — all US-listed, US-domiciled).
- **VXUS (26.37% of pool / 30.32% of equity) is the only non-USD-currency-risk sleeve** — unhedged exposure to EUR, JPY, GBP, and EM currencies.
- Net effect: **~73.6% pure-USD / ~26.4% currency-diversified**, and that slice remains the *only* currency diversifier in the book while still being plain equity beta. Unchanged since this morning.

---

## 6. Interest rate sensitivity

| Position | Rate sensitivity | Why |
|---|---|---|
| NVDA | **High** | Long-duration growth multiple; AI-capex narrative is financing/credit-condition dependent, now compounded by the disclosure-controls overhang and a binary event two days out |
| OMCL | **High** | Small-cap growth-rated health-IT; hospital capex is itself rate-sensitive |
| VTI | Moderate | Broad market with a meaningful tech tilt pushing effective duration up |
| GEHC | Moderate | Diversified large-cap med-device, recurring service revenue, but carries post-spinoff net debt |
| VXUS | Low-Moderate | More value/financials-tilted internationally than VTI |
| XLE | Low | Driven primarily by commodity price, not discount rate |

**Live catalyst cluster, confirmed and tightened this run:** FOMC lands this week (sources still split 12/8-12/9 vs. 12/9-12/10 — treat the exact date as unverified, the fact of a meeting this week as confirmed), and **NVDA's 10-Q extension deadline and AVGO's earnings print both land Wednesday 12/9** — three distinct, dated catalysts inside a roughly 48-72 hour window, hitting this book's highest-duration name (NVDA, directly) and its most-discussed unheld name (AVGO, indirectly, via sentiment spillover to the whole semis complex VTI/VXUS also carry). Rule 6a's standing rate-shock pause remains in force and correctly continues to gate new core adds regardless.

---

## 7. Recession stress test — estimated drawdown

| Position | Pool weight | Est. recession drawdown | Pool-weighted drag |
|---|---|---|---|
| NVDA | 6.87% | -45% to -55% | ~3.43pp |
| VTI | 27.84% | -30% to -35% | ~9.05pp |
| VXUS | 26.37% | -30% to -35% | ~8.57pp |
| OMCL | 7.75% | -35% to -45% | ~3.10pp |
| XLE | 11.63% | -40% to -50% | ~5.23pp |
| GEHC | 6.53% | -15% to -25% | ~1.31pp |
| Cash | 13.01% | 0% | 0pp |

**Blended estimate: pool could draw down roughly 31% from here in a moderate-to-severe recession**, which — layered on today's already-realized -6.09% accumulated loss — would take total account value from $96.95 to roughly **$80-85**. GEHC remains the book's most defensive single holding by a clear margin. This math is unchanged from this morning; today's price moves shifted weights by fractions of a point.

---

## 8. Liquidity risk by holding

| Holding | Liquidity rating | Note |
|---|---|---|
| NVDA | Very High | Mega-cap, deep volume; bid/ask $129.89/$129.91, ~0.02% spread |
| VTI | Very High | Massive AUM ETF; bid/ask $356.34/$356.36, penny-wide |
| VXUS | Very High | Massive AUM ETF; bid/ask $80.12/$80.13, penny-wide |
| XLE | Very High | Large sector-SPDR AUM; bid/ask $62.92/$62.93, penny-wide |
| GEHC | High | Large-cap, ample volume; bid/ask $84.23/$84.28, ~0.06% spread |
| **OMCL** | **High, but still the book's one watch item** | Live bid/ask is $34.10/$34.24, a ~0.41% spread this run — narrower than this morning's ~1.41% read but it has now swung between ~0.2% and ~2.6% across the last week-plus of checks. The direction keeps changing; this desk is not calling it normalized, just quieter right now. |

---

## 9. Single stock risk & position sizing

- **NVDA (6.87% pool / 7.89% equity):** Still below BR's 7% pool target purely because the position fell, not a sizing decision. No add warranted on sizing grounds; the live issue is risk category and event-timing (§10-11), not size.
- **OMCL (7.75% pool / 8.91% equity):** Running **2.25pp under** BR's 10% pool target, again from the unrealized loss, not design. An underweight created by a loss is not a buy signal, and liquidity (§8) is still choppy enough to resist "catching up" to target.
- **GEHC (6.53% pool / 7.51% equity):** Running **2.53pp over** BR's 4% pool target, and **~0.97pp below** the 7.5% drift-trim trigger — essentially unchanged from this morning's ~0.98-1.01pp reads. This desk has flagged this gap across many consecutive cycles; naming the repetition again, not a new concern.
- **XLE (11.63% pool / 13.37% equity):** **~1.37pp from the 13% hard ceiling** on a +9.21% unrealized gain. This recommendation (lock in the gain, trim toward 10-11%) is now overdue across four-plus consecutive BW reports with zero action. See §11.
- **NVDA+OMCL combined (14.62% pool / 16.80% equity):** Both soft (20%) and hard (25%) combined-concentration triggers remain comfortably clear.

---

## 10. Tail risk scenarios

| Scenario | Est. probability (6-12mo) | Rationale |
|---|---|---|
| **PwC issues an adverse ICFR opinion / Nvidia's 10-Q delay drags past Wednesday's extension** | **~15-20%** | Unchanged from this morning — the extension deadline is now a confirmed, dated event (Wednesday 12/9), not an estimate, which sharpens the timing of this risk without changing its probability. |
| AI-capex "circular financing" unwind deepens into a structural AI-trade de-rating (NVDA -50%+ from here) | **~17-22%** | Unchanged — NVDA still carries two distinct, compounding negative catalysts (the demand scare and the disclosure-controls overhang), now with a specific near-term resolution date attached. |
| OMCL structural break confirmed beyond the already-priced bookings trim | **~18-23%** | Unchanged — no fresh structural fact found this run. |
| Broad US recession (S&P -25%+ bear market) | **~20-25%** | Carried forward, stale-sourced — this run's searches again hit the chronic same-day dateline wall on macro prints. |
| Energy demand-destruction scenario (XLE -40%+) | **~10-15%** | Unchanged. |
| NVDA three-leg governance disqualifier fires | **~5-8%** | Unchanged — both existing legs remain unmet; this line is distinct from the ICFR-opinion risk above. |
| **New: a disappointing or volatile AVGO print (12/9 AMC) spills over into sector-wide semis sentiment, pressuring NVDA further the same week it's already managing its own 10-Q resolution** | **~25-30%** | Not previously carried as its own line. AVGO is unheld and rule-6-blocked, so this book has no direct exposure to the print itself, but a ~9.5-10.8% implied move in either direction on the same week as NVDA's own binary event is a realistic co-movement risk for the book's largest position via sector sentiment alone — named explicitly rather than folded silently into the existing demand-scare line. |

These are directional estimates for risk-awareness, not trade signals — this desk places no trades.

---

## 11. Hedging strategies — equities-only toolbox, no options (top 3 risks)

1. **NVDA concentration, compounding a demand shock, a governance/disclosure-integrity overhang, and now a dated binary event landing Wednesday:** The only equities-only lever remains *dilution, not offset* — direct the next deployable dollar to VXUS (BR's own standing instruction) rather than any further single-name tech exposure. Do not average into any bounce ahead of Wednesday's 10-Q resolution.
2. **XLE/energy cyclical-commodity risk — overdue for a fourth-plus consecutive cycle.** XLE's unrealized gain (+9.21%) and its distance to the 13% ceiling (~1.37pp) have both sat in essentially this same tight band for days. **Repeating again: lock in the gain while it exists.** The cost of waiting for a forced trim after a reversal erases the gain is not shrinking.
3. **Zero genuine non-equity diversifier — the gap this desk has now named for four-plus straight reports, with a concrete near-term catalyst cluster (FOMC + NVDA 10-Q + AVGO earnings, all inside ~72 hours) sitting on top of it with no action taken.** This book still holds no bonds, no gold, no duration hedge of any kind. At $50-100 of total capital the dollar cost of a BIL/SHV or GLD starter position is trivial; the point, repeated plainly per this desk's mandate, is that the precedent and the gap keep widening every cycle this goes unactioned, and the next 72 hours are a specific, dated window where that gap is most exposed.

---

## 12. Rebalancing suggestions (pool-basis, vs. BR's IPS targets)

| Position | Target | Current | Gap | Suggestion |
|---|---|---|---|---|
| VTI | 26% | 27.84% | +1.84pp | Modest trim candidate; fund to VXUS or cash |
| VXUS | 27% | 26.37% | -0.63pp | Next incremental dollar destination (per BR's standing policy) |
| NVDA | 7% | 6.87% | -0.13pp | Essentially at target; no sizing action — the live issue is risk category and event timing, not size |
| XLE | 12% | 11.63% | -0.37pp (but only 1.37pp from its 13% *ceiling*) | Pre-emptive trim per §11 rec #2 — overdue |
| GEHC | 4% | 6.53% | **+2.53pp** | Hold per rule 14 until a true drift-trigger or structural catalyst fires — gap named again |
| OMCL | 10% | 7.75% | -2.25pp | **Do not chase to target** — underweight-by-loss is not a buy signal |
| Cash | 14% | 13.01% | -0.99pp | Fine, but this remains the book's only de facto shock absorber heading into a 72-hour binary-event window (§11 rec #3) |

---

*No trades placed or recommended for execution by this desk — research and risk analysis only, per mandate. This desk does not place, modify, or cancel orders.*

*Sources this run: Robinhood MCP (`get_portfolio`, `get_equity_positions`, `get_equity_quotes`, account 424593861, live ~13:41 ET) — primary ground truth, independently pulled by this desk. WebSearch: "Nvidia 10-Q delinquent filing material weakness update December 7 2026" (confirmed the Wednesday 12/9 extension deadline via AJC/The National, corroborating Friday's Axios/stockanalysis.com/dealroom.co reporting — no post-12/4 update found, consistent with every other desk's chronic same-day dateline wall today); "FOMC meeting December 2026 date rate decision this week" (confirmed a meeting lands this week, exact date still split 12/8-12/9 vs. 12/9-12/10 across sources — unresolved, not newly so); "stock market today December 7 2026 VIX S&P 500 chip stocks" (no same-day figures found, same dateline wall). Internal: trading-experiment/state.md (positions and run notes through 13:36 ET), analysts/gs-stock-screener.md (12/7 11:42 ET), analysts/ms-dcf-valuation.md (12/7 09:14 ET), analysts/jpm-earnings-analyzer.md (12/7 08:15 ET — source of the AVGO 12/9 options-implied-move figure), analysts/br-portfolio-builder.md (12/4 ~15:12 ET, now stale) — all read fresh this run.*
