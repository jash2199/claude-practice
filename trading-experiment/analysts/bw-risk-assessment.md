# BW Risk Assessment — 2026-12-07, ~09:43 ET

## Overall portfolio risk grade: **C-**

## Single biggest risk right now: **NVDA just posted this book's all-time-worst unrealized loss (-36% to -37%) on a newly-disclosed financial-reporting-integrity failure — a genuinely new risk category, not a repeat of the familiar AI-capex demand scare — and this book still has zero non-equity hedge after three-plus consecutive cycles of this desk asking for one**

Nvidia missed Friday's SEC 10-Q deadline and disclosed **material weaknesses in internal controls over financial reporting** tied to the board's Huang investigation — senior management failed to report required relationships, and Speak Up hotline reports were reportedly not escalated. The company has withdrawn reliance on its prior internal-controls conclusion *and* on PwC's own opinion on those controls; PwC has separately warned it may issue an adverse ICFR opinion at Nvidia's late-January fiscal year-end if unremediated. This is a genuinely different flavor of risk than the leadership-continuity/espionage-adjacent story this book's rules 21/22 three-leg disqualifier was built to catch — and MS's own 09:14 ET report flags the same gap this desk is naming: **the existing governance test does not cover a disclosure-controls/financial-reporting-integrity break at all.** None of the three legs has fired (Huang remains CEO, no board action limiting his authority, no corroborated substantiation of the underlying allegations), so mechanically nothing trips — but radical transparency means saying plainly that "no leg fired" is not the same as "no incremental risk," and the team's own framework has a hole in it that everyone has now named and no one has closed.

Price action: NVDA traded as low as $126.81 this morning (-8.65% vs. Friday's $138.81 close) before a modest bounce to **$128.925** live (-7.12%), still a fresh unrealized loss of **-35.97%** against the $201.40 average cost — this book's deepest paper loss on any position, ever, surpassing every prior mark including 12/4's -31%. No mechanical trigger fired anywhere on the book. This desk's own standing hedging recommendations (trim XLE's unrealized gain, add a genuine non-equity diversifier) have now gone unactioned across at least three consecutive reports. That combination — a new worst-ever drawdown, a newly-identified gap in the governance framework itself, and a hedging ask repeated into silence — is why this desk is marking the grade down from C to **C-** this run, even though no single mechanical gate moved.

---

## 1. Ground-truth position snapshot (live, Robinhood-verified, 424593861, ~09:41 ET)

| Symbol | Qty | Avg cost | Live price | Mkt value | Unrealized P&L | % of equity | % of pool |
|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $128.925 | $3.20 | **-35.97%** | 7.83% | 6.81% |
| VTI | 0.036690 | $370.40 | $357.68 | $13.12 | -3.43% | 32.13% | 27.95% |
| VXUS | 0.154525 | $84.13 | $80.06 | $12.37 | -4.84% | 30.27% | 26.34% |
| OMCL | 0.106405 | $46.99 | $34.01 | $3.62 | -27.62% | 8.86% | 7.70% |
| XLE | 0.086775 | $57.62 | $63.2325 | $5.49 | +9.74% | 13.43% | 11.68% |
| GEHC | 0.036393 | $68.69 | $84.10 | $3.06 | +22.43% | 7.49% | 6.52% |
| Cash (deployable, above $50 reserve) | — | — | — | $6.11 | — | — | 13.00% |

Total account value **$96.974134114** (equity $40.864134114 + cash $56.11), independently pulled this run via `get_portfolio`/`get_equity_positions`/`get_equity_quotes` — **not relayed from state.md**, and cross-checked against it: consistent with (slightly better than) this morning's 09:38 ET run-note read of $96.936/-6.13%, reflecting NVDA's modest bounce off its $126.81 intraday low. Pool (total − $50 base) ≈ **$46.974, a -$3.026 (-6.07%) accumulated loss** — still a real, not-yet-recovered drawdown. `get_equity_orders` was not re-pulled by this desk (no order authority; state.md's own fresher pull this morning already confirmed zero trades today).

---

## 2. Heat map summary

| Risk factor | NVDA | VTI | VXUS | OMCL | XLE | GEHC | Portfolio |
|---|---|---|---|---|---|---|---|
| Concentration risk | 🔴 High | 🟡 Mod | 🟢 Low | 🟡 Mod | 🟡 Mod | 🟢 Low | 🟡 **Moderate** |
| Correlation to book | 🔴 High | 🔴 High | 🟡 Mod | 🟢 Low* | 🟢 Low* | 🟢 Low* | 🟡 **Regime-dependent** |
| Rate sensitivity | 🔴 High | 🟡 Mod | 🟢 Low-Mod | 🔴 High | 🟢 Low | 🟡 Mod | 🟡 **Moderate, FOMC this week** |
| Recession drawdown | 🔴 ~45-55% | 🟡 ~30-35% | 🟡 ~30-35% | 🔴 ~35-45% | 🔴 ~40-50% | 🟢 ~15-25% | 🔴 **~31% pool blended** |
| Liquidity risk | 🟢 Very High | 🟢 Very High | 🟢 Very High | 🟡 **Widened again (watch)** | 🟢 Very High | 🟢 High | 🟡 **Mostly clean, one watch item** |
| Tail/structural risk | 🔴 **Elevated, new category** | 🟢 Low | 🟢 Low | 🟡 Mod | 🟡 Mod | 🟢 Low | 🔴 **Elevated — governance-framework gap now explicit** |

*Low-to-negative **today's regime only** (AI-capex/NVDA-specific shock); converges toward High in a broad macro/recession risk-off — see §3.

**Change from this desk's last report (12/4, ~13:42 ET):** Tail/structural risk on NVDA moves from 🟡 Moderate to 🔴 Elevated — the 10-Q/material-weakness disclosure is a new, dated, multi-source-confirmed fact, not an extension of the already-priced demand scare. Liquidity moves from clean to one watch item — OMCL's bid/ask has **widened back out** to $34.02/$34.50 (~1.41% spread) this morning, reversing Friday's normalization to ~0.21%. Recession drawdown math is essentially unchanged (weights moved by fractions of a point).

---

## 3. Correlation analysis (qualitative — no dedicated price-history pull this run; reasoning is sector/factor-based and regime-aware)

- **NVDA ↔ VTI: High.** NVDA remains one of VTI's largest index constituents; moves together on broad tech sentiment, though today's driver (company-specific governance/disclosure) is more idiosyncratic than a broad tech move.
- **NVDA ↔ VXUS: Moderate.** Shared global semis/AI exposure, diluted by VXUS's lower tech weight and non-US financials/industrials tilt.
- **NVDA ↔ OMCL/GEHC: Low today, not structurally.** OMCL ($34.01, -0.44% vs. Friday) and GEHC ($84.10, +0.01%) are both flat-to-slightly-negative this morning while NVDA deepens — a continuation of the 11/24-named healthcare-decoupling pattern, genuine and repeatable against an *idiosyncratic* NVDA shock, but it converges toward 1 in a broad risk-off.
- **VTI ↔ VXUS: High.** Global equity beta; VXUS gives some relief from US-specific/NVDA-specific swings but is not an uncorrelated asset.
- **OMCL ↔ GEHC: Moderate.** Same healthcare tailwind, but OMCL carries its own structural bookings-guidance risk that GEHC does not.
- **XLE ↔ everything else: Low in an NVDA/AI-specific shock** (independent driver: oil supply/demand — XLE is up today while NVDA sells off), **but converges upward in a demand-destruction recession** — this correlation is regime-dependent, not stable, per the book's own rule-9 history.

**Bottom line, unchanged from this desk's last several reports: this book's diversification works against idiosyncratic, single-factor shocks (again on display this morning) and is materially weaker against a systemic, broad-recession shock.** Today is actually the clean textbook case of the *good* half of that story — but it does not change the *bad* half, which is the subject of this report's top-line warning.

---

## 4. Sector concentration — direct and look-through

| Sector bucket | Direct exposure (% equity) | Look-through add (VTI/VXUS, est.) | Blended total (% of equity) |
|---|---|---|---|
| Technology / AI semis (NVDA) | 7.83% | ~+15.1% (VTI ~32% tech wt., VXUS ~16%) | **~23.0%** |
| Healthcare (OMCL + GEHC) | 16.35% | ~+6.6% (VTI ~11%, VXUS ~10% healthcare wt.) | **~22.9%** |
| Energy (XLE) | 13.43% | ~+2.8% (VTI ~3%, VXUS ~6% energy wt.) | **~16.2%** |
| Everything else (financials, industrials, consumer, etc., via VTI/VXUS) | — | remainder | ~37.9% |

Look-through weights are estimates (fund sector weights drift slowly; not a same-day pull), but the conclusion is unchanged and worth restating plainly: **headline NVDA at 7.8% of equity understates true AI-chip exposure by roughly 3x once VTI/VXUS's own tech weight is counted.** Tech and healthcare remain roughly tied as this book's two largest blended sector bets, with energy a clear third concentrated sleeve.

---

## 5. Geographic exposure & currency risk

- **~100% USD-denominated exposure** on 5 of 6 holdings (NVDA, VTI, OMCL, XLE, GEHC — all US-listed, US-domiciled).
- **VXUS (26.34% of pool / 30.27% of equity) is the only non-USD-currency-risk sleeve** — unhedged exposure to EUR, JPY, GBP, and EM currencies (China, India, Taiwan, Korea weightings typical of a total-ex-US fund).
- Net effect: this book is **~73.7% pure-USD / ~26.3% currency-diversified**, and that slice is genuinely useful as a USD-weakness hedge — but it is the *only* currency diversifier in the book and is itself still equity beta (see §3). Nothing material here has changed since this desk's last report.

---

## 6. Interest rate sensitivity

| Position | Rate sensitivity | Why |
|---|---|---|
| NVDA | **High** | Long-duration growth multiple; AI-capex buildout narrative is itself financing/credit-condition dependent, now compounded by a governance/disclosure overhang that raises the discount rate a sophisticated market should apply independent of the Fed |
| OMCL | **High** | Small-cap growth-rated health-IT; hospital capex budgets (its own demand driver) are themselves rate-sensitive, compounding equity-duration risk |
| VTI | Moderate | Broad market, but the index's own tech tilt has pushed its effective duration up over time |
| GEHC | Moderate | Diversified large-cap med-device with recurring service revenue (more stable), but carries post-spinoff net debt — refinancing-rate exposure |
| VXUS | Low-Moderate | More value/financials-tilted internationally than VTI; partially buffered, plus independent foreign-rate-differential effects |
| XLE | Low | Value/cash-flow sector; driven primarily by commodity price, not discount rate |

**A live catalyst this week:** fresh WebSearch this run confirms an FOMC meeting lands this week (sources place it 12/9-12/10; the team's own prior reads cited 12/8-12/9 — treat the exact date as unverified, not the fact of a meeting this week). No verified today-dated 10-year yield or VIX print was found (the same chronic same-day dateline wall this team has hit repeatedly) — flagged as a real near-term rate-sensitivity event for the book's highest-duration names (NVDA, OMCL) rather than a priced-in non-event. Rule 6a's standing rate-shock pause remains in force and correctly continues to gate new core (VTI/VXUS/NVDA) adds regardless of this meeting's outcome.

---

## 7. Recession stress test — estimated drawdown

Using standard sector-beta drawdown assumptions for a moderate-to-severe US recession scenario, applied to current pool weights (cash is unaffected):

| Position | Pool weight | Est. recession drawdown | Pool-weighted drag |
|---|---|---|---|
| NVDA | 6.81% | -45% to -55% | ~3.41pp |
| VTI | 27.95% | -30% to -35% | ~9.08pp |
| VXUS | 26.34% | -30% to -35% | ~8.56pp |
| OMCL | 7.70% | -35% to -45% | ~3.08pp |
| XLE | 11.68% | -40% to -50% | ~5.26pp |
| GEHC | 6.52% | -15% to -25% | ~1.30pp |
| Cash | 13.00% | 0% | 0pp |

**Blended estimate: pool could draw down roughly 31% from here in a moderate-to-severe recession**, which — layered on top of today's already-realized -6.07% accumulated loss — would take total account value from $96.97 to roughly **$80-85** (a further -14% to -18% on top of the current drawdown). In a severe/2008-style scenario this could run deeper still: NVDA now carries a fat left tail from *two* distinct, compounding risk factors (AI-capex cyclicality and the fresh governance/disclosure overhang), and energy (XLE) remains this book's other high-beta cyclical. GEHC remains the book's most defensive single holding by a clear margin. This estimate is essentially unchanged from this desk's last report — today's moves shifted weights by fractions of a point, not the underlying stress-test math.

---

## 8. Liquidity risk by holding

| Holding | Liquidity rating | Note |
|---|---|---|
| NVDA | Very High | Mega-cap, deep multi-billion daily volume; bid/ask $128.87/$128.90, ~0.02% spread |
| VTI | Very High | Massive AUM ETF; bid/ask $357.58/$357.72, ~0.04% spread |
| VXUS | Very High | Massive AUM ETF; bid/ask $80.04/$80.05, penny-wide |
| XLE | Very High | Large sector-SPDR AUM; bid/ask $63.23/$63.24, penny-wide |
| GEHC | High | Large-cap, ample volume; bid/ask $84.00/$84.07, ~0.08% spread |
| **OMCL** | **High, but watch — spread widened back out this morning** | **Live bid/ask is $34.02 / $34.50, an ~1.41% spread** — Robinhood-verified this run, a real reversal from the normalized ~0.21% spread this desk reported Friday 12/4 afternoon. Not yet at Friday morning's stressed ~2.6% level, and the move is modest in dollar terms given the account's size, but it is the second time in a week this desk has had to call this spread's direction, and it is moving the wrong way again. Flagging plainly rather than assuming it will re-normalize on its own. |

---

## 9. Single stock risk & position sizing

- **NVDA (6.81% pool / 7.83% equity):** Below BR's 7% pool target — purely because the position fell further, not a sizing decision. No add is warranted here on sizing grounds; the live question is risk category (§10-11), not size.
- **OMCL (7.70% pool / 8.86% equity):** Running **2.30pp under** BR's 10% pool target, again purely from the unrealized loss, not design. Repeating this desk's standing caution: an underweight created by a loss is not itself a buy signal, and OMCL's liquidity just re-widened (§8) — resist "catching up" to target into a name showing fresh stress signs.
- **GEHC (6.52% pool / 7.49% equity):** Running **2.52pp over** BR's 4% pool target on its unrealized gain, and now **0.98pp below** the 7.5% drift-trim trigger — tighter than Friday's ~1.04-1.06pp reads, continuing to grind toward the trigger without crossing it. **This desk has now flagged the 4%-target/7.5%-trigger gap across multiple consecutive cycles; naming the repetition again, not a new concern.**
- **XLE (11.68% pool / 13.43% equity):** **1.32pp from the 13% hard ceiling** — tighter than Friday's 1.50pp, on a larger unrealized gain (+9.74%, up from +8.89%). This is the closest live mechanical gate on the book after GEHC's. See §11 — this desk's trim recommendation here is now overdue, not fresh.
- **NVDA+OMCL combined (14.51% pool / 16.69% equity):** Both soft (20%) and hard (25%) combined-concentration triggers remain comfortably clear — sizing discipline on the combined-risk-factor basis is not the live issue this morning; the NVDA risk *category* is (see top-line warning).

---

## 10. Tail risk scenarios

| Scenario | Est. probability (6-12mo) | Rationale |
|---|---|---|
| **New: PwC issues an adverse ICFR opinion / Nvidia is deemed a delinquent filer persisting past the extension** at Nvidia's late-January FY-end | **~15-20%** | PwC has already withdrawn its clean prior-period ICFR opinion and warned of a possible adverse opinion if unremediated; Nvidia has ~7 weeks to remediate before FY-end. This is a distinct, newly-identified tail risk this desk's own framework did not previously carry a line for — named explicitly per this desk's transparency mandate rather than folded silently into the existing governance-disqualifier line below. |
| AI-capex "circular financing" unwind deepens into a structural AI-trade de-rating (NVDA -50%+ from here) | **~17-22%** | Nudged up slightly from this desk's last 15-20% estimate: NVDA now carries two distinct, compounding negative catalysts (the demand scare *and* the disclosure-controls overhang) rather than one, even though neither alone has worsened dramatically today. |
| OMCL structural break confirmed beyond the already-priced bookings trim (actual contract loss/margin deterioration) | **~18-23%** | Unchanged — no fresh structural fact found this run; today's modest price recovery and the re-widened spread roughly offset as signals. |
| Broad US recession (S&P -25%+ bear market, drags all sleeves down together) | **~20-25%** | This run's dedicated WebSearch again hit the chronic same-day dateline wall (see §6) and could not refresh this with a verified today-dated figure; carried forward from prior reads, flagged as stale-sourced, not re-verified. |
| Energy demand-destruction scenario (oil demand drops sharply, XLE -40%+) | **~10-15%** | Lower-probability but fattest-tail outcome for this book's single most cyclical direct sector bet; unchanged. |
| NVDA three-leg governance disqualifier fires (confirmed national-security/compliance finding or board action limiting Huang) | **~5-8%** | Unchanged — both existing legs remain unmet. This line is now explicitly narrower than the new ICFR-opinion risk above; the two should not be conflated. |

These are directional estimates for risk-awareness, not trade signals — this desk places no trades.

---

## 11. Hedging strategies — equities-only toolbox, no options (top 3 risks)

1. **NVDA concentration, now compounding a demand shock with a governance/disclosure-integrity overhang:** The only equities-only lever available remains *dilution, not offset* — direct the next deployable dollar to VXUS (BR's own standing instruction) rather than any further single-name tech exposure. Do not average into today's bounce; the governance-framework gap named in this report's top line (§10) is not resolved by a one-day price recovery.
2. **XLE/energy cyclical-commodity risk — this recommendation is now overdue, not fresh.** This desk first flagged pre-committing to trim XLE back toward the 10-11% band several cycles ago. XLE's unrealized gain has since *grown* (+9.74%, up from +8.89% Friday) and its distance to the 13% hard ceiling has *shrunk* (1.32pp, down from 1.50pp). **Repeating for at least the third consecutive report: lock in the gain while it exists.** The risk of waiting for a forced trim after a reversal has already erased the gain gets larger, not smaller, every cycle this goes unactioned.
3. **Zero genuine non-equity diversifier — structural gap, now proven costly in real time.** This book still holds no bonds, no gold, no duration hedge of any kind. Every sleeve, including the "diversifying" ones (VXUS, GEHC, XLE), is equity beta that converges toward 1 in a systemic shock (§3, §7). Today's NVDA move is the clearest possible illustration of why this matters: the position just set an all-time-worst drawdown mark, and the only shock absorber in the entire book is the cash buffer (13.00% of pool), which was not purpose-built as a hedge. **This desk has now raised a short-duration Treasury ETF (BIL/SHV) or a small gold/commodity ETF (GLD) across multiple consecutive cycles with zero action taken.** At $50-100 of total capital the dollar cost of waiting is trivial; the point is the precedent and the gap, which both continue to widen with every cycle of inaction — this is now this desk's most repeated, least-actioned recommendation on file, and it is being named as such, plainly, per this desk's own mandate.

---

## 12. Rebalancing suggestions (pool-basis, vs. BR's IPS targets)

| Position | Target | Current | Gap | Suggestion |
|---|---|---|---|---|
| VTI | 26% | 27.95% | +1.95pp | Modest trim candidate; fund to VXUS or cash |
| VXUS | 27% | 26.34% | -0.66pp | Next incremental dollar destination (per BR's standing policy) |
| NVDA | 7% | 6.81% | -0.19pp | Essentially at target; no sizing action — the live issue is risk category, not size |
| XLE | 12% | 11.68% | -0.32pp (but only 1.32pp from its 13% *ceiling*, tightening) | Pre-emptive trim per §11 rec #2 — now overdue |
| GEHC | 4% | 6.52% | **+2.52pp** | Hold per rule 14 (no trim until a true drift-trigger or structural catalyst) — gap named again, tightening toward its trigger |
| OMCL | 10% | 7.70% | -2.30pp | **Do not chase to target** — underweight-by-loss is not a buy signal, and liquidity just re-widened (§8) |
| Cash | 14% | 13.00% | -1.00pp | Fine; not urgent, but this is the book's only de facto shock absorber right now (§11 rec #3) |

---

*No trades placed or recommended for execution by this desk — research and risk analysis only, per mandate. This desk does not place, modify, or cancel orders.*

*Sources this run: Robinhood MCP (`get_portfolio`, `get_equity_positions`, `get_equity_quotes`, account 424593861, live ~09:41 ET) — primary ground truth, independently pulled by this desk, including bid/ask spreads used in §8. WebSearch: "Nvidia 10-Q delinquent material weakness internal controls December 7 2026" (confirmed and cross-checked the 10-Q delay, the internal-controls material weaknesses, the withdrawn PwC opinion, and PwC's possible-adverse-opinion warning against multiple independent sources — Axios, stockanalysis.com, AJC/Reuters, the National); "recession probability December 2026 10-year Treasury yield VIX today" (hit the chronic same-day dateline wall — no verified today-dated figure for either series); "Fed FOMC meeting December 2026 rate decision expectations" (confirmed an FOMC meeting lands this week, exact date 12/9-12/10 per one source vs. the team's prior 12/8-12/9 reference — flagged as unverified which is correct, not the fact of a meeting this week). Internal: trading-experiment/state.md (positions and run notes through 09:38 ET — source of this morning's NVDA 10-Q discovery and governance-disqualifier analysis, rules 1-23), analysts/gs-stock-screener.md (12/7 08:50 ET), analysts/ms-dcf-valuation.md (12/7 09:14 ET — NVDA bear WACC nudge to 14.40%/$57.6, AVGO first build, XLE sensitivity haircut to -14.3%), analysts/jpm-earnings-analyzer.md (12/7 08:15 ET), analysts/br-portfolio-builder.md (12/4 ~15:12 ET, now ~3 days stale — IPS targets used throughout §12, no fresher BR file found) — all read fresh this run.*
