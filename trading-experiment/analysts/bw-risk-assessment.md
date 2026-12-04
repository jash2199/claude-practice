# BW Risk Assessment — 2026-12-04, ~13:42 ET

## Overall portfolio risk grade: **C**

## Single biggest risk right now: **AI-capex demand-shock concentration in NVDA — now a full-session move, not a morning spike, with this book's only non-equity hedge still being the cash buffer itself**

NVDA is down **-7.69%** intraday (last $139.33, vs 12/3's $150.57 close) — this is *deeper*, not shallower, than this morning's -7.39% read at 09:44 ET. Five-plus hours into the session, the OpenAI-revenue-stall-driven AI-capex scare has not faded; it has held in the -7% to -9% band all day. NVDA's unrealized loss is now **-30.82%** against a $201.40 average cost — this book's largest paper loss by a wide margin, and it has sat there, structurally unchanged, through four separate OpenAI-demand headlines in 2026 (April, July, October, now December). Meanwhile OMCL (+3.46%) and GEHC (+1.48%) both held their own green session through midday — the same healthcare-decoupling pattern named 11/24, and a genuine, repeated diversification win *within a single-factor shock*. But that is the whole of the good news: this book still has no asset in it that would not fall if the shock broadened from "AI-capex demand" to "general risk-off," and that structural gap — not today's specific headline — is this desk's standing, unresolved flag (see §11.3). No mechanical trigger fired; no governance disqualifier (rules 21/22) is remotely close. This is a risk observation, not a trade call — this desk places no trades.

---

## 1. Ground-truth position snapshot (live, Robinhood-verified, 424593861, ~13:40 ET)

| Symbol | Qty | Avg cost | Live price | Mkt value | Unrealized P&L | % of equity | % of pool |
|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $139.33 | $3.46 | **-30.82%** | 8.39% | 7.31% |
| VTI | 0.036690 | $370.40 | $360.42 | $13.22 | -2.69% | 32.06% | 27.93% |
| VXUS | 0.154525 | $84.13 | $80.595 | $12.45 | -4.20% | 30.19% | 26.30% |
| OMCL | 0.106405 | $46.99 | $33.89 | $3.61 | -27.88% | 8.74% | 7.62% |
| XLE | 0.086775 | $57.62 | $62.74 | $5.44 | +8.89% | 13.20% | 11.50% |
| GEHC | 0.036393 | $68.69 | $84.045 | $3.06 | +22.35% | 7.42% | 6.46% |
| Cash (deployable, above $50 reserve) | — | — | — | $6.10 | — | — | 12.88% |

Total account value **$97.35** (equity $41.25 + cash $56.10). Pool (total − $50 base) ≈ **$47.35, a -5.31% accumulated loss** — a further modest deepening vs. this morning's -5.15% to -4.54% reads, almost entirely attributable to NVDA holding its slide while OMCL/GEHC's gains only partly offset it. No orders placed today (confirmed via `get_equity_orders` per state.md's own fresh pulls this run).

Git hygiene note: local repo was found in a **detached HEAD** state at the start of this run (matching `origin/main`'s tip exactly, no data at risk) — reattached via `git checkout main` and fast-forwarded cleanly via `git merge --ff-only origin/main` before writing this report. Flagging because this is now a recurring operational pattern across the team's recent runs (per state.md's own notes on 12/3 and 12/4) worth Jash's attention if it keeps happening.

---

## 2. Heat map summary

| Risk factor | NVDA | VTI | VXUS | OMCL | XLE | GEHC | Portfolio |
|---|---|---|---|---|---|---|---|
| Concentration risk | 🔴 High | 🟡 Mod | 🟢 Low | 🟡 Mod | 🟡 Mod | 🟢 Low | 🟡 **Moderate** |
| Correlation to book | 🔴 High | 🔴 High | 🟡 Mod | 🟢 Low* | 🟢 Low* | 🟢 Low* | 🟡 **Regime-dependent** |
| Rate sensitivity | 🔴 High | 🟡 Mod | 🟢 Low-Mod | 🔴 High | 🟢 Low | 🟡 Mod | 🟡 **Moderate** |
| Recession drawdown | 🔴 ~45-55% | 🟡 ~30-35% | 🟡 ~30-35% | 🔴 ~35-45% | 🔴 ~40-50% | 🟢 ~15-25% | 🔴 **~31% pool blended** |
| Liquidity risk | 🟢 Very High | 🟢 Very High | 🟢 Very High | 🟢 **High (normalized)** | 🟢 Very High | 🟢 High | 🟢 **Clean across the board right now** |
| Tail/structural risk | 🟡 Mod | 🟢 Low | 🟢 Low | 🟡 **Mod (easing)** | 🟡 Mod | 🟢 Low | 🟡 **Elevated but no longer a single hot spot** |

*Low-to-negative **today's regime only** (AI-capex-specific shock); converges toward High in a broad macro/recession risk-off — see §3.

**Change from this morning's 09:44 ET report:** Liquidity and tail-risk rows both ease. OMCL's bid/ask has normalized sharply — live spread is now **$33.88 / $33.95 (~0.21%)**, down from this morning's stressed ~2.6% — a real, verified improvement, not a guess (see §8). That doesn't erase the underlying bookings-guidance trim MS cut its floor over, but the acute liquidity-stress signal from earlier today is gone.

---

## 3. Correlation analysis (qualitative — no dedicated price-history pull this run; reasoning is sector/factor-based and regime-aware)

- **NVDA ↔ VTI: High.** NVDA is one of VTI's largest index constituents; moves together on broad tech sentiment.
- **NVDA ↔ VXUS: Moderate.** Shared global semis/AI exposure, diluted by VXUS's lower tech weight and non-US financials/industrials tilt.
- **NVDA ↔ OMCL/GEHC: Low today, not structurally.** Today's decoupling held through midday (NVDA -7.69% vs. OMCL +3.46% vs. GEHC +1.48%) — a real, repeatable pattern (11/24 precedent), and the longer it holds without reversing, the more it looks like a genuine regime feature rather than morning noise. But in a **broad risk-off/recession** (not a single-factor AI-capex scare), equity correlations converge toward 1 — this diversification is good against idiosyncratic AI-capex shocks specifically, not against systemic ones.
- **VTI ↔ VXUS: High.** Global equity beta; VXUS gives some relief from US-specific/NVDA-specific swings but is not an uncorrelated asset.
- **OMCL ↔ GEHC: Moderate.** Same healthcare tailwind, but OMCL's bookings/guidance risk is company-specific — GEHC's price action has been calmer than OMCL's all week.
- **XLE ↔ everything else: Low in an AI-capex-specific shock** (independent driver: oil supply/demand — XLE is flat-to-up today while NVDA sells off), **but converges upward in a demand-destruction recession** — rule 9's own "hedge-decoupling" history in state.md already flags this correlation as regime-dependent, not stable.

**Bottom line: this book's diversification works well against idiosyncratic, single-factor shocks (exactly what has played out all session today) and is much weaker against a systemic, broad-recession shock** — see §5 and §7.

---

## 4. Sector concentration — direct and look-through

| Sector bucket | Direct exposure (% equity) | Look-through add (VTI/VXUS, est.) | Blended total (% of equity) |
|---|---|---|---|
| Technology / AI semis (NVDA) | 8.39% | ~+15.1% (VTI ~32% tech wt., VXUS ~16%) | **~23.5%** |
| Healthcare (OMCL + GEHC) | 16.16% | ~+6.6% (VTI ~11%, VXUS ~10% healthcare wt.) | **~22.7%** |
| Energy (XLE) | 13.20% | ~+2.8% (VTI ~3%, VXUS ~6% energy wt.) | **~16.0%** |
| Everything else (financials, industrials, consumer, etc., via VTI/VXUS) | — | remainder | ~37.8% |

Look-through weights are estimates (fund sector weights drift slowly; not a same-day pull) but the conclusion from prior reports still holds, unchanged by today's intraday moves: **headline NVDA at 8.4% of equity understates true AI-chip exposure by roughly 3x once VTI/VXUS's own tech weight is counted.** Tech and healthcare remain roughly tied as this book's two largest blended sector bets, with energy a clear third concentrated sleeve sitting close to its own policy ceiling (see §9).

---

## 5. Geographic exposure & currency risk

- **~100% USD-denominated exposure** on 5 of 6 holdings (NVDA, VTI, OMCL, XLE, GEHC — all US-listed, US-domiciled).
- **VXUS (26.30% of pool / 30.19% of equity) is the only non-USD-currency-risk sleeve** — unhedged exposure to EUR, JPY, GBP, and EM currencies (China, India, Taiwan, Korea weightings typical of a total-ex-US fund).
- Net effect: this book is **~73.7% pure-USD / ~26.3% currency-diversified**, and that slice is genuinely useful as a USD-weakness hedge — but it is the *only* currency diversifier in the book and is itself still equity beta (see §3's VTI↔VXUS correlation). Nothing here has changed since this morning.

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

Rule 6a's standing rate-shock pause (fired 9/2, still in force) continues to correctly gate new core (VTI/VXUS/NVDA) adds. **This run's fresh rate research hit the team's chronic same-day dateline wall again** — WebSearch for a verified 12/4 10-year yield or VIX print returned nothing reliably dated to today (see Sources); one unverified snippet suggested markets were pricing a hike, not a cut, at the Fed's 12/8-12/9 meeting, but given the dateline problem this is flagged as low-confidence context, not a fact this desk will build a risk call on.

---

## 7. Recession stress test — estimated drawdown

Using standard sector-beta drawdown assumptions for a moderate-to-severe US recession scenario, applied to current pool weights (cash is unaffected):

| Position | Pool weight | Est. recession drawdown | Pool-weighted drag |
|---|---|---|---|
| NVDA | 7.31% | -45% to -55% | ~3.65pp |
| VTI | 27.93% | -30% to -35% | ~9.08pp |
| VXUS | 26.30% | -30% to -35% | ~8.55pp |
| OMCL | 7.62% | -35% to -45% | ~3.05pp |
| XLE | 11.50% | -40% to -50% | ~5.17pp |
| GEHC | 6.46% | -15% to -25% | ~1.29pp |
| Cash | 12.88% | 0% | 0pp |

**Blended estimate: pool could draw down roughly 31% from here in a moderate-to-severe recession**, which — layered on top of today's already-realized -5.31% accumulated loss — would take total account value from $97.35 to roughly **$80-85** (a further -13% to -18% on top of the current drawdown). In a severe/2008-style scenario this could run deeper still (energy and AI-capex-cyclical NVDA both have fat left tails; see §10). GEHC remains this book's most defensive single holding by a clear margin; XLE and NVDA remain the two biggest drawdown contributors despite being individually sub-13% positions, because their *sector betas* in a recession are the highest in the book. This estimate is essentially unchanged from this morning's — today's intraday moves shifted weights by fractions of a point, not the underlying stress-test math.

---

## 8. Liquidity risk by holding

| Holding | Liquidity rating | Note |
|---|---|---|
| NVDA | Very High | Mega-cap, deep multi-billion daily volume; bid/ask $139.32/$139.35, ~0.02% spread |
| VTI | Very High | Massive AUM ETF; bid/ask $360.40/$360.42, penny-wide |
| VXUS | Very High | Massive AUM ETF; bid/ask $80.59/$80.60, penny-wide |
| XLE | Very High | Large sector-SPDR AUM; bid/ask $62.73/$62.74, penny-wide |
| GEHC | High | Large-cap, ample volume; bid/ask $84.03/$84.07, ~0.05% spread |
| **OMCL** | **High — normalized, no longer today's outlier** | **Live bid/ask is $33.88 / $33.95, an ~0.21% spread** — a real, Robinhood-verified improvement from this morning's 09:44 ET report, which flagged a stressed ~2.6% spread ($33.01/$33.87). Two-sided interest has returned to a normal, liquid two-sided market even as the name trades mid-structural-event. This desk is not softening the underlying guidance-trim concern (see §4, §10) — only correcting the liquidity read with fresh data, per this desk's own transparency mandate: when a flagged risk eases, say so plainly, the same as when one worsens. |

---

## 9. Single stock risk & position sizing

- **NVDA (7.31% pool / 8.39% equity):** Roughly at BR's 7% pool target — sizing itself is fine; the risk here is concentration-via-correlation (§3-4), not raw position size.
- **OMCL (7.62% pool / 8.74% equity):** Running **2.38pp under** BR's 10% pool target — but that gap exists because the position is down -27.9%, not because it's underweight by design. Being underweight a name mid-structural-event, even one whose liquidity just normalized, is not itself a buy signal; resist the urge to "catch up" to target by adding into OMCL's bounce.
- **GEHC (6.46% pool / 7.42% equity):** Running **2.46pp over** BR's own 4% pool target, purely from its +22.35% unrealized gain, and still **1.04pp below the 7.5% drift-trim trigger** — essentially unchanged all day (this run's own state.md notes log it oscillating between ~0.96pp and ~1.05pp since this morning, never actually closing). **Flagging again, plainly: the gap between GEHC's 4% soft target and its 7.5% hard trigger is a 3.5pp tolerance band — wide enough that GEHC can run to nearly double its intended weight before any mechanical response is even considered.** That may be an intentional "let winners run" design choice, but at this point it has been raised across multiple cycles without Jash or BR revisiting the band itself — this desk is naming the repetition, not just the gap.
- **XLE (11.50% pool / 13.20% equity):** 1.50pp from the 13% hard ceiling — not fired, still the closest live mechanical gate in the book besides GEHC's drift trigger. See §11 for a pre-emptive recommendation this desk has now made more than once.
- **NVDA+OMCL combined (14.92% pool / 17.13% equity):** Both soft (20%) and hard (25%) combined-concentration triggers remain comfortably clear.

---

## 10. Tail risk scenarios

| Scenario | Est. probability (6-12mo) | Rationale |
|---|---|---|
| OMCL structural break confirmed beyond the already-priced Piper Sandler bookings trim (actual contract loss/margin deterioration) | **~18-23%** | Trimmed slightly from this morning's 20-25% — today's price action (+3.46%, spread normalized) is a mild, non-dispositive positive signal, but it does not undo the underlying guidance cut MS's $29 bear-floor rebuild was based on. Two consecutive confirmed sub-$33 closes this week remain the live fact on file. |
| AI-capex "circular financing" unwind deepens into a structural AI-trade de-rating (NVDA -50%+ from here) | **~15-20%** | Unchanged — fourth OpenAI-demand-driven chip selloff of 2026 (Apr/Jul/Oct/Dec), and today's move has now held for a full session rather than fading by midday, which if anything argues against lowering this estimate |
| Broad US recession (S&P -25%+ bear market, drags all sleeves down together) | **~20-25%** | This run's dedicated WebSearch hit the chronic same-day dateline wall again (see §6) and could not refresh this with a verified 12/4 figure; carried forward from prior reads, flagged as stale-sourced, not re-verified |
| Energy demand-destruction scenario (oil demand drops sharply, XLE -40%+) | **~10-15%** | Lower-probability but fattest-tail outcome for this book's single most cyclical direct sector bet; unchanged |
| NVDA governance disqualifier fires (confirmed national-security/compliance finding or board action limiting Huang) | **~5-8%** | Both rule 21/22 legs remain unmet per the team's own live tracking; subpoena/testimony noise is elevated but a hard compliance finding is a materially higher bar |

These are directional estimates for risk-awareness, not trade signals — this desk places no trades.

---

## 11. Hedging strategies — equities-only toolbox, no options (top 3 risks)

1. **AI-capex/NVDA demand-shock concentration:** Don't average into today's dip, which has now held through a full session, not just the open. The only equities-only lever available is *dilution, not offset* — direct the next deployable dollar to VXUS (BR's own standing instruction) rather than any further single-name tech exposure, mechanically shrinking the blended AI-capex weight over time without realizing the existing -30.8% loss.
2. **XLE/energy cyclical-commodity risk:** This desk recommended pre-committing to trim XLE back toward the 10-11% band on its next green session as early as this morning's report. XLE is *still* sitting on a +8.89% unrealized gain and is now only 1.50pp from its 13% hard ceiling — essentially unchanged from several hours ago. **Repeating the recommendation because it has not been actioned**: lock in the gain while it exists rather than risk a forced trim after a reversal has already erased it, and route proceeds to the cash buffer or the OMCL DCA gate.
3. **Zero genuine non-equity diversifier (structural gap):** This book still holds **no bonds, no gold, no duration hedge of any kind** — every sleeve, including the "diversifying" ones (VXUS, GEHC, XLE), is still equity beta that converges toward 1 in a systemic shock (§3, §7). The *only* available equities-only lever is the cash buffer itself (currently 12.88% of pool) — recommend treating it explicitly as this book's hedge and resisting pressure to deploy it opportunistically into already-concentrated sleeves. **Repeating this desk's direct flag to Jash, now across multiple consecutive cycles including this morning's 09:44 ET report, with zero action taken**: a short-duration Treasury ETF (e.g., BIL/SHV) or a small gold/commodity ETF (e.g., GLD) would still satisfy the "equities/ETFs only" capital rule while finally giving this book a genuinely uncorrelated asset class — something it has never had in its history. At $50-100 of total capital the dollar cost of waiting is trivial; the point being made is about the precedent and the gap, not the dollar amount.

---

## 12. Rebalancing suggestions (pool-basis, vs. BR's IPS targets)

| Position | Target | Current | Gap | Suggestion |
|---|---|---|---|---|
| VTI | 26% | 27.93% | +1.93pp | Modest trim candidate; fund to VXUS or cash |
| VXUS | 27% | 26.30% | -0.70pp | Next incremental dollar destination (per BR's standing policy) |
| NVDA | 7% | 7.31% | +0.31pp | At target; no action on sizing grounds |
| XLE | 12% | 11.50% | -0.50pp (but only 1.50pp from its 13% *ceiling*) | Pre-emptive trim per §11 rec #2 |
| GEHC | 4% | 6.46% | **+2.46pp** | Hold per rule 14 (no trim until a true drift-trigger or structural catalyst) — gap named explicitly again, unchanged from this morning |
| OMCL | 10% | 7.62% | -2.38pp | **Do not chase to target** — underweight-by-loss is not a buy signal; wait for MS's rebuilt floor/structural picture to actually stabilize beyond a few hours of favorable price action |
| Cash | 14% | 12.88% | -1.12pp | Fine; not urgent |

---

*No trades placed or recommended for execution by this desk — research and risk analysis only, per mandate. This desk does not place, modify, or cancel orders.*

*Sources this run: Robinhood MCP (`get_portfolio`, `get_equity_positions`, `get_equity_quotes`, account 424593861, live ~13:38-13:42 ET) — primary ground truth, including bid/ask spreads used in §8. WebSearch: "10-year Treasury yield VIX today December 4 2026" (hit the chronic same-day dateline wall — no verified 12/4 print for either series; one low-confidence, unverified snippet suggested a Fed hike, not a cut, was being priced for 12/8-12/9, flagged accordingly and not relied on); "recession probability forecast December 2026 Fed rate cut odds" (same dateline wall; nothing reliably dated to this week, prior ~20-25% recession-odds estimate carried forward unverified). Internal: trading-experiment/state.md (positions and run notes through 13:36 ET — source of the day's NVDA/OMCL intraday trajectory and mechanical-gate readings, rules 1-23), analysts/gs-stock-screener.md (12/4 11:43 ET), analysts/ms-dcf-valuation.md (12/4 09:14 ET, OMCL floor rebuild to $29.0, NVDA governance-premium WACC cut), analysts/jpm-earnings-analyzer.md (12/4 08:15 ET), analysts/br-portfolio-builder.md (12/3 ~15:12 ET, IPS targets used throughout §12) — all read fresh this run. git: local repo found detached at run start, reattached to `main` and fast-forwarded to `origin/main`'s tip before this report was written (see §1).*
