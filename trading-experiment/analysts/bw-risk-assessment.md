# BW Risk Assessment — 2026-12-04, ~09:44 ET

## Overall portfolio risk grade: **C**

## Single biggest risk right now: **AI-capex demand-shock concentration in NVDA, compounding into a live, confirmed structural event in OMCL at the same time**

NVDA is down **-7.39%** intraday (to $139.30, vs 12/3's $150.57 close) on the WSJ's report that OpenAI's annualized revenue has stalled near $50B — the **fourth time in 2026** (April, July, October, now December) that an OpenAI-demand headline has knocked the AI-chip trade, per this run's research. NVDA's unrealized loss is now **-30.84%** against a $201.40 average cost, this book's largest paper loss by a wide margin. That this fired on the same day OMCL/GEHC traded green (the same healthcare-decoupling pattern the team named on 11/24) is a genuine diversification win today — but it does not change that this book's single largest headline position just absorbed its fourth demand-shock of the year with no sign the pattern is retiring, and look-through tech exposure (NVDA + VTI's ~32% tech weight + VXUS's ~16% tech weight) means the real AI-capex exposure is larger than NVDA's 7.29%-of-pool headline number suggests. Nothing here breaches a governance disqualifier (rules 21/22's bar is unmet), and no mechanical trigger fired — this is a plain risk observation, not a trade call.

---

## 1. Ground-truth position snapshot (live, Robinhood-verified, 424593861)

| Symbol | Qty | Avg cost | Live price | Mkt value | Unrealized P&L | % of equity | % of pool |
|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $139.30 | $3.46 | **-30.84%** | 8.37% | 7.29% |
| VTI | 0.036690 | $370.40 | $362.79 | $13.31 | -2.05% | 32.22% | 28.07% |
| VXUS | 0.154525 | $84.13 | $80.95 | $12.51 | -3.78% | 30.28% | 26.38% |
| OMCL | 0.106405 | $46.99 | $33.275 | $3.54 | **-29.19%** | 8.57% | 7.47% |
| XLE | 0.086775 | $57.62 | $62.66 | $5.44 | +8.75% | 13.16% | 11.47% |
| GEHC | 0.036393 | $68.69 | $84.155 | $3.06 | +22.52% | 7.41% | 6.46% |
| Cash (deployable) | — | — | — | $6.10 | — | — | 12.86% |

Total account value **$97.42** (equity $41.32 + cash $56.10). Pool (total − $50 base) ≈ **$47.42, a -5.16% accumulated loss** — deepening from this morning's -4.54% almost entirely on NVDA. No orders placed today (confirmed via `get_equity_orders`).

---

## 2. Heat map summary

| Risk factor | NVDA | VTI | VXUS | OMCL | XLE | GEHC | Portfolio |
|---|---|---|---|---|---|---|---|
| Concentration risk | 🔴 High | 🟡 Mod | 🟢 Low | 🟡 Mod | 🟡 Mod | 🟢 Low | 🟡 **Moderate** |
| Correlation to book | 🔴 High | 🔴 High | 🟡 Mod | 🟢 Low* | 🟢 Low* | 🟢 Low* | 🟡 **Regime-dependent** |
| Rate sensitivity | 🔴 High | 🟡 Mod | 🟢 Low-Mod | 🔴 High | 🟢 Low | 🟡 Mod | 🟡 **Moderate** |
| Recession drawdown | 🔴 ~45-55% | 🟡 ~30-35% | 🟡 ~30-35% | 🔴 ~35-45% | 🔴 ~40-50% | 🟢 ~15-25% | 🔴 **~30% pool blended** |
| Liquidity risk | 🟢 Very High | 🟢 Very High | 🟢 Very High | 🟡 **Moderate** | 🟢 Very High | 🟢 High | 🟡 **Mostly clean, OMCL the outlier** |
| Tail/structural risk | 🟡 Mod | 🟢 Low | 🟢 Low | 🔴 **High (live)** | 🟡 Mod | 🟢 Low | 🔴 **OMCL is the hot spot** |

*Low-to-negative **today's regime only** (AI-capex-specific shock); converges toward High in a broad macro/recession risk-off — see §3.

---

## 3. Correlation analysis (qualitative — no dedicated price-history pull this run; reasoning is sector/factor-based and regime-aware)

- **NVDA ↔ VTI: High.** NVDA is one of VTI's largest index constituents; moves together on broad tech sentiment.
- **NVDA ↔ VXUS: Moderate.** Shared global semis/AI exposure, diluted by VXUS's lower tech weight and non-US financials/industrials tilt.
- **NVDA ↔ OMCL/GEHC: Low today, not structurally.** Today's decoupling (NVDA -7.4% vs. OMCL +1.9% vs. GEHC +1.7%) is a real, repeatable pattern (11/24 precedent) — AI-capex demand news is a distinct driver from hospital/med-device fundamentals. But in a **broad risk-off/recession** (not a single-factor AI-capex scare), equity correlations converge toward 1 — this diversification is good against idiosyncratic AI-capex shocks specifically, not against systemic ones.
- **VTI ↔ VXUS: High.** Global equity beta; VXUS gives some relief from US-specific/NVDA-specific swings but is not an uncorrelated asset.
- **OMCL ↔ GEHC: Moderate.** Same healthcare tailwind, but OMCL's bookings/guidance risk is company-specific — GEHC did not share OMCL's two sub-$33 floor breaches this week.
- **XLE ↔ everything else: Low in an AI-capex-specific shock** (independent driver: oil supply/demand), **but converges upward in a demand-destruction recession** — rule 9's own "hedge-decoupling" history in state.md already flags this correlation as regime-dependent, not stable.

**Bottom line: this book's diversification works well against idiosyncratic, single-factor shocks (exactly what happened today) and is much weaker against a systemic, broad-recession shock** — see §5.

---

## 4. Sector concentration — direct and look-through

| Sector bucket | Direct exposure | Look-through add (VTI/VXUS, est.) | Blended total (% of equity) |
|---|---|---|---|
| Technology / AI semis (NVDA) | 8.37% | ~+15.2% (VTI ~32% tech wt., VXUS ~16%) | **~23.6%** |
| Healthcare (OMCL + GEHC) | 15.98% | ~+6.6% (VTI ~11%, VXUS ~10% healthcare wt.) | **~22.6%** |
| Energy (XLE) | 13.16% | ~+2.8% (VTI ~3%, VXUS ~6% energy wt.) | **~16.0%** |
| Everything else (financials, industrials, consumer, etc., via VTI/VXUS) | — | remainder | ~38% |

Look-through weights are estimates (fund sector weights drift slowly; not a same-day pull) but the conclusion is robust: **headline NVDA at 8.4% of equity understates true AI-chip exposure by roughly 3x once VTI/VXUS's own tech weight is counted.** Tech and healthcare are now roughly tied as this book's two largest blended sector bets, with energy a clear third concentrated sleeve running close to its own policy ceiling (see §7).

---

## 5. Geographic exposure & currency risk

- **~100% USD-denominated exposure** on 5 of 6 holdings (NVDA, VTI, OMCL, XLE, GEHC — all US-listed, US-domiciled).
- **VXUS (26.38% of pool) is the only non-USD-currency-risk sleeve** — unhedged exposure to EUR, JPY, GBP, and EM currencies (China, India, Taiwan, Korea weightings typical of a total-ex-US fund).
- Net effect: this book is **~73.6% pure-USD / ~26.4% currency-diversified**, and that 26.4% is genuinely useful as a USD-weakness hedge, but it is the *only* currency diversifier in the book and is itself still equity beta (see §3's VTI↔VXUS correlation).

---

## 6. Interest rate sensitivity

| Position | Rate sensitivity | Why |
|---|---|---|
| NVDA | **High** | Long-duration growth multiple; AI-capex buildout narrative is itself financing/credit-condition dependent (circular-financing concerns raise sensitivity beyond a normal discount-rate effect) |
| OMCL | **High** | Small-cap growth-rated health-IT; hospital capex budgets (its own demand driver) are themselves rate-sensitive, compounding equity-duration risk |
| VTI | Moderate | Broad market, but the index's own tech tilt has pushed its effective duration up over time |
| GEHC | Moderate | Diversified large-cap med-device with recurring service revenue (more stable), but carries post-spinoff net debt — refinancing-rate exposure |
| VXUS | Low-Moderate | More value/financials-tilted internationally than VTI; partially buffered, plus independent foreign-rate-differential effects |
| XLE | Low | Value/cash-flow sector; driven primarily by commodity price, not discount rate |

Rule 6a's standing rate-shock pause (fired 9/2, still in force) continues to correctly gate new core (VTI/VXUS/NVDA) adds — nothing in today's research changes that.

---

## 7. Recession stress test — estimated drawdown

Using standard sector-beta drawdown assumptions for a moderate-to-severe US recession scenario, applied to current pool weights (cash is unaffected):

| Position | Pool weight | Est. recession drawdown | Pool-weighted drag |
|---|---|---|---|
| NVDA | 7.29% | -45% to -55% | ~3.5pp |
| VTI | 28.07% | -30% to -35% | ~9.1pp |
| VXUS | 26.38% | -30% to -35% | ~8.6pp |
| OMCL | 7.47% | -35% to -45% | ~3.0pp |
| XLE | 11.47% | -40% to -50% | ~5.2pp |
| GEHC | 6.46% | -15% to -25% | ~1.3pp |
| Cash | 12.86% | 0% | 0pp |

**Blended estimate: pool could draw down roughly 30% from here in a moderate-to-severe recession**, which — layered on top of today's already-realized -5.16% accumulated loss — would take total account value from $97.42 to roughly **$82-85** (a further -13% to -16% on top of the current drawdown). In a severe/2008-style scenario this could run deeper (energy and AI-capex-cyclical NVDA both have fat left tails; see §8). GEHC is this book's most defensive single holding by a clear margin; XLE and NVDA are the two biggest drawdown contributors despite being individually sub-13% positions, because their *sector betas* in a recession are the highest in the book.

---

## 8. Liquidity risk by holding

| Holding | Liquidity rating | Note |
|---|---|---|
| NVDA | Very High | Mega-cap, deep multi-billion daily volume |
| VTI | Very High | Massive AUM ETF, penny-wide spreads |
| VXUS | Very High | Massive AUM ETF, penny-wide spreads |
| XLE | Very High | Large sector-SPDR AUM, tight spreads |
| GEHC | High | Large-cap, ample volume |
| **OMCL** | **Moderate** | **Live bid/ask right now is $33.01 / $33.87 — an ~2.6% spread**, wide for a listed equity, a real-time liquidity-stress signal in a ~$1-1.5B market-cap name mid-guidance-cut. At this book's $0.106-share position size the dollar cost of that spread is trivial, but it's a genuine marker of thin, stressed two-sided interest in the name right now — treat any OMCL order (if one is ever placed) as spread-sensitive, not a clean market-order name today. |

---

## 9. Single stock risk & position sizing

- **NVDA (7.29% pool / 8.37% equity):** Roughly at BR's 7% pool target — sizing itself is fine; the risk here is concentration-via-correlation (§3-4), not raw position size.
- **OMCL (7.47% pool / 8.57% equity):** Running **2.53pp under** BR's 10% pool target — but that gap exists because the position is down -29.2%, not because it's underweight by design. Being underweight a name mid-structural-event is not itself a buy signal; resist the urge to "catch up" to target by adding into OMCL's bounce.
- **GEHC (6.46% pool / 7.41% equity):** Running **2.46pp over** BR's own 4% pool target, purely from its +22.5% unrealized gain, and still 1.04pp below the 7.5% drift-trim trigger. **Flagging plainly: the gap between GEHC's 4% target and its 7.5% trigger is a 3.5pp tolerance band, wide enough that GEHC can run to nearly double its intended weight before any mechanical response is even considered.** That may be an intentional "let winners run" design choice, but it should be a deliberate one, not a silent one — this is the second time this desk has had to point out that a soft target and a hard trigger have drifted this far apart.
- **XLE (11.47% pool / 13.16% equity):** 1.53pp from the 13% hard ceiling — not fired, but the closest live mechanical gate in the book. See §10 for a pre-emptive recommendation.
- **NVDA+OMCL combined (14.76% pool / 17.00% equity):** Both soft (20%) and hard (25%) combined-concentration triggers remain comfortably clear.

---

## 10. Tail risk scenarios

| Scenario | Est. probability (6-12mo) | Rationale |
|---|---|---|
| OMCL structural break confirmed beyond the already-priced Piper Sandler bookings trim (actual contract loss/margin deterioration) | **~20-25%** | Two consecutive confirmed sub-$33 closes, a live guidance-trim data point already in hand, and MS just cut its own bear floor to $29 — this is the most "live" tail risk in the book right now |
| AI-capex "circular financing" unwind deepens into a structural AI-trade de-rating (NVDA -50%+ from here) | **~15-20%** | Fourth OpenAI-demand-driven chip selloff of 2026 (Apr/Jul/Oct/Dec) — a recurring, not one-off, pattern |
| Broad US recession (S&P -25%+ bear market, drags all sleeves down together) | **~20-25%** | Consistent with elevated-but-not-majority recession-odds readings circulating in markets this cycle (e.g., a ~30% recession-probability read found in this run's research, Middle East oil-driven) |
| Energy demand-destruction scenario (oil demand drops sharply, XLE -40%+) | **~10-15%** | Lower-probability but fattest-tail outcome for this book's single most cyclical direct sector bet |
| NVDA governance disqualifier fires (confirmed national-security/compliance finding or board action limiting Huang) | **~5-8%** | Both rule 21/22 legs remain unmet per the team's own live tracking; subpoena/testimony noise is elevated but a hard compliance finding is a materially higher bar |

These are directional estimates for risk-awareness, not trade signals — this desk places no trades.

---

## 11. Hedging strategies — equities-only toolbox, no options (top 3 risks)

1. **AI-capex/NVDA demand-shock concentration:** Don't average into today's dip. The only equities-only lever available is *dilution, not offset* — direct the next deployable dollar to VXUS (BR's own standing instruction) rather than any further single-name tech exposure, mechanically shrinking the blended AI-capex weight over time without realizing the existing -30.8% loss.
2. **XLE/energy cyclical-commodity risk:** Don't wait for the 13% ceiling to fire mechanically. XLE is sitting on a +8.75% unrealized gain right now — this desk recommends **pre-committing to trim XLE back toward the 10-11% band on the next green session**, locking in gain while it exists rather than risking a forced trim after a reversal has already erased it, and routing proceeds to the cash buffer or the OMCL DCA gate.
3. **Zero genuine non-equity diversifier (structural gap):** This book holds **no bonds, no gold, no duration hedge of any kind** — every sleeve, including the "diversifying" ones (VXUS, GEHC, XLE), is still equity beta that converges toward 1 in a systemic shock (§3). The *only* available equities-only lever is the cash buffer itself (currently 12.86% of pool) — recommend treating it explicitly as this book's hedge and resisting pressure to deploy it opportunistically into already-concentrated sleeves. **Flagging to Jash directly, per this desk's mandate to name what the team won't:** a short-duration Treasury ETF (e.g., BIL/SHV) or a small gold/commodity ETF (e.g., GLD) would still satisfy the "equities/ETFs only" capital rule while finally giving this book a genuinely uncorrelated asset class — something it has never had in its history.

---

## 12. Rebalancing suggestions (pool-basis, vs. BR's IPS targets)

| Position | Target | Current | Gap | Suggestion |
|---|---|---|---|---|
| VTI | 26% | 28.07% | +2.07pp | Modest trim candidate; fund to VXUS or cash |
| VXUS | 27% | 26.38% | -0.62pp | Next incremental dollar destination (per BR's standing policy) |
| NVDA | 7% | 7.29% | +0.29pp | At target; no action on sizing grounds |
| XLE | 12% | 11.47% | -0.53pp (but only 1.53pp from its 13% *ceiling*) | Pre-emptive trim per §11 rec #2 |
| GEHC | 4% | 6.46% | **+2.46pp** | Hold per rule 14 (no trim until a true drift-trigger or structural catalyst) — but the target-vs-actual gap is now large enough to name explicitly |
| OMCL | 10% | 7.47% | -2.53pp | **Do not chase to target** — underweight-by-loss is not a buy signal; wait for MS's rebuilt floor/structural picture to actually stabilize |
| Cash | 14% | 12.86% | -1.14pp | Fine; not urgent |

---

*No trades placed or recommended for execution by this desk — research and risk analysis only, per mandate. This desk does not place, modify, or cancel orders.*

*Sources this run: Robinhood MCP (`get_portfolio`, `get_equity_positions`, `get_equity_quotes`, account 424593861, live ~09:40-09:44 ET) — primary ground truth. WebSearch: "10 year treasury yield Fed rate cut expectations December 4 2026" (hit the chronic same-day dateline wall, no verified 12/4 print — used only for directional 2026 rate-cut-odds context); "AI capex demand concerns NVDA semiconductor selloff December 4 2026 OpenAI revenue" (confirmed the April/July/October OpenAI-driven chip-selloff pattern that frames today's move as the fourth recurrence, not a one-off); "energy sector oil price outlook XLE December 2026 recession risk" (dateline wall again; recovered a directional ~30% Goldman recession-odds read, undated, used only for §10's probability framing). Internal: trading-experiment/state.md (positions, 2026-12-04 08:38 ET and 09:37 ET run notes — source of the day's NVDA/OMCL facts and mechanical-gate readings, rules 1-23), analysts/gs-stock-screener.md, analysts/ms-dcf-valuation.md (12/4, OMCL floor rebuild to $29.0), analysts/jpm-earnings-analyzer.md, analysts/br-portfolio-builder.md (IPS targets used throughout §12) — all read fresh this run.*
