# BW Risk Assessment — 2026-12-21, ~09:41 ET / 14:41 UTC

## Overall portfolio risk grade: **D-** (held — tenth consecutive report at this level)

Live Robinhood pull this run (`get_portfolio` / `get_equity_positions` / `get_equity_quotes`, ~09:41 ET / 14:41 UTC, Monday regular session, third run of the day) shows the pool at **-7.11% vs. the $50 base** ($46.445 of $50) — essentially flat vs. this morning's two prior reads (-7.16% premarket, -7.09% at 09:36 ET) and a modest improvement from Friday's -7.55%/-7.59% close-basis reads. Five fresh WebSearches this run (OMCL, XLE/oil/Hormuz, NVDA/Huang, 10-year Treasury/Fed, recession-probability forecasts) hit the now-chronic same-day dateline wall for four of five topics — nothing dated 2026-12-21 found. The one genuine exception: **Goldman Sachs raised its own 12-month US recession probability from 15% to 20% (Bloomberg, reported 2026-12-14)** — a dated, sourced tightening of the institutional estimate range this desk has carried for weeks. See §8.

## Single biggest risk right now: **An action BR already authorized three days ago still hasn't executed — and Monday's own runs told the file the sign-off doesn't exist.**

BR's 2026-12-18 ~15:13 ET report gave an explicit, written sign-off: *"Action item from this report: trim XLE ~$0.33 toward its 10.5% target at the next opportunity (proceeds to cash) — this desk's affirmative sign-off, closing the process gap BW/GS have flagged across multiple cycles."* That was the allocation owner's own authorization, in writing, on file. It landed at 15:13 ET Friday — after the trader's last run of the day (14:36 ET) — so no execution window existed before the weekend close. But **both of Monday's trader runs (08:36 ET and 09:36 ET) explicitly stated the opposite of what the file actually says**: both wrote that "BW's/GS's repeated discretionary ask to trim XLE toward 10.5%... remains unauthorized absent BR's own sign-off," and the 08:36 ET run went further, counting "BR's silence on this specific question" at "~65+ hours." BR was not silent. BR spoke, in writing, with a specific dollar figure, three days ago. GS's own fresh 2026-12-21 report caught this exact gap this morning too — noting the sign-off exists and that "this desk has no visibility into whether that executed; that's a trader/state.md question for the next run." **Nobody has executed it, and two consecutive trader runs have now actively mischaracterized an authorized trade as unauthorized.** This is a materially worse failure mode than the one this desk named on 12/18 (a gate that fired and wasn't acted on) — that was a process gap in deciding; this is a process gap in *reading the file's own record of a decision already made*. The dollar stakes (≈$0.32-0.35) are trivial. The mechanism failure is not: if a written, dated, specific sign-off from the one desk whose job is to give it can sit unexecuted for three days while two subsequent runs independently conclude it was never given, radical transparency requires saying plainly that this book's cross-vetting discipline just failed on its own terms, not on an ambiguous edge case. **Recommended immediate action: execute the ~$0.32-0.35 XLE trim toward 10.5% at the next run, explicitly citing BR's 12/18 ~15:13 ET sign-off rather than re-opening the question.**

Separately and still live: **NVDA's zero-hedge-capacity whipsaw pattern and XLE's own valuation extreme are both exactly where they were on 12/18** — XLE is trading $59.915, still **+4.38% above MS's $57.4 bull-case fair value** (base-case gap ≈-38.7%, essentially unchanged), and NVDA remains the book's largest unhedged single-name tail risk with its governance overhang still open. Neither has deepened; neither has resolved.

---

## Live portfolio snapshot (ground truth, Robinhood `get_portfolio` / `get_equity_positions` / `get_equity_quotes`, this run, ~09:41 ET / 14:41 UTC, regular session)

| Symbol | Qty (sh) | Avg cost | Last price | Value ($) | vs. 12/18 close | Unrealized P&L | % of equity | % of pool* |
|---|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $142.000 | $3.525 | +0.55% | **-29.47%** | 8.74% | 7.59% |
| VTI | 0.036690 | $370.40 | $361.705 | $13.271 | +0.53% | -2.35% | 32.90% | 28.58% |
| VXUS | 0.154525 | $84.13 | $77.265 | $11.939 | +0.45% | -8.17% | 29.60% | 25.71% |
| OMCL | 0.106405 | $46.99 | $33.245 | $3.537 | +1.79% | **-29.26%** | 8.77% | 7.62% |
| XLE | 0.086775 | $57.62 | $59.915 | $5.199 | -0.22% raw / **+0.44% ex-div-adjusted** | **+3.98%** | 12.89% | 11.20% |
| GEHC | 0.036393 | $68.69 | $78.630 | $2.862 | +0.91% | **+14.42%** | 7.09% | 6.16% |
| **Equity total** | | | | **$40.333** | | | **100%** | **86.84%** |
| Cash (deployable, above $50 reserve) | | | | **$6.110** | — | — | — | **13.16%** |
| **Pool total** | | | | **$46.445** | | **-7.11% vs. $50 base** | | **100%** |

*Pool = equity + deployable cash (total account $96.4448 per `get_portfolio`: total_value $96.44483698, cash $56.11, equity $40.33483698; pool = equity + deployable cash − $50 reserve). **XLE's `adjusted_previous_close` ($59.6519) differs from its raw `previous_close` ($60.05) — a likely ex-dividend distribution** this desk hasn't seen flagged by any other desk yet; using the adjusted figure, XLE is actually up on the day, not down. Worth a fresh dividend-calendar check next cycle (mirrors the standing VXUS ex-div discipline).

---

## 1. Correlation analysis between holdings

- **NVDA and OMCL** remain the book's largest same-direction cluster by sector logic — combined **15.21% of pool / 17.51% of equity**, clear of the 25%/20% thresholds. Both green today (NVDA +0.55%, OMCL +1.79%, both vs. 12/18 close), a mild risk-on tilt, not a meaningful co-movement signal either way.
- **VTI and VXUS** both modestly green (+0.53% / +0.45%), unremarkable broad-tape co-movement.
- **XLE's hedge value remains compromised.** Once the ex-dividend adjustment is accounted for, XLE is up a touch today (+0.44%) in a broadly flat-to-mildly-green tape — not moving against the market the way a geopolitical/oil-shock hedge should on a quiet day. No fresh Hormuz/Brent catalyst found this run either. The position continues to behave like a pro-cyclical equity, not a diversifier.
- **GEHC remains the book's best true diversifier** on a relative-correlation basis; its own drift problem (see §7) is separate and unresolved.
- **Net read, unchanged for weeks running:** this book behaves like fewer than six independent return streams on sentiment-driven days, with XLE's drift the main reason the count keeps narrowing.

## 2. Sector concentration risk (pool-basis breakdown)

| Sector / sleeve | Pool % | Note |
|---|---|---|
| Diversified US equity (VTI) | 28.58% | Includes meaningful internal mega-cap-tech weighting (look-through, not broken out separately) |
| Diversified ex-US equity (VXUS) | 25.71% | Same look-through tech caveat, smaller weight |
| Energy (XLE) | 11.20% | **Above BR's own 10.5% target**, 0.80pp from the 12% ceiling, and the single most overvalued name on the book — see headline risk |
| Healthcare-tech/automation (OMCL) | 7.62% | Tech-adjacent, distinct end-market from NVDA |
| AI/semiconductors (NVDA) | 7.59% | Direct single-name AI/semis exposure |
| Healthcare equipment (GEHC) | 6.16% | Still below the 6.5% proximity-clock threshold and 1.34pp from the 7.5% hard trim line |
| Cash | 13.16% | Reserve/dry powder |

**Blended look-through tech/AI exposure stays at roughly ~27% of the pool** (direct NVDA 7.59% + OMCL as tech-adjacent 7.62% + ~28% of VTI's mega-cap-tech weighting ≈8.00pp + ~15% of VXUS's tech weighting ≈3.86pp). Same flagged-as-approximate method as prior cycles; still no dedicated cap on this blended figure.

## 3. Geographic exposure and currency risk factors

- **~25.71% of pool (VXUS) is unhedged ex-US equity exposure** — the only deliberate non-US allocation, carrying the usual international-equity risk premium plus direct, unhedged FX risk. No ex-dividend artifact distorting today's VXUS read (unlike XLE's — see snapshot note above).
- The remaining ~74.3% (NVDA, VTI, OMCL, XLE, GEHC, cash) is USD-denominated/domiciled, though NVDA and GEHC both carry meaningful non-US revenue exposure not captured by domicile alone.
- Unchanged assessment: **Low-Moderate** geographic/currency risk, deliberate and acknowledged in scale.

## 4. Interest rate sensitivity by position

| Position | Rate sensitivity | Why |
|---|---|---|
| NVDA | **High** | Long-duration growth cash flows; most rate-sensitive single name on the book |
| OMCL | **High** | Small-cap turnaround story; both its own cost of capital and hospital-customer capex budgets are rate-sensitive |
| VTI | Moderate-High | Broad market discount-rate sensitivity, diluted by index breadth |
| VXUS | Moderate | Diluted like VTI, plus foreign central-bank policy divergence |
| GEHC | Moderate | Large, more mature medtech; partially defensive, not rate-immune |
| XLE | Low-Moderate | Commodity/macro-demand-driven more than discount-rate-driven; mild bond-proxy sensitivity via the dividend yield |

**Standing data-quality gap, partially addressed for the first time in 10+ cycles.** BR's 12/18 report cited Advisor Perspectives' par-yield data confirming the 10-year at **~4.85% as of 12/14** — the first independently-corroborated, dated secondary source any desk has logged for this input in over a month, though still not a direct treasury.gov primary pull. Fed funds remains confirmed at **4.00-4.25%** post the 12/9 hawkish hike. Nothing here has moved enough to lift rule 6a's rate-shock pause, which remains in continuous effect.

## 5. Recession stress test — estimated drawdown

Applying this desk's standing position-specific recession-beta assumptions (unchanged) to today's live weights:

| Position | Pool weight | Assumed recession drawdown | Weighted contribution |
|---|---|---|---|
| NVDA | 7.59% | -45% (high-beta, capex-cyclical AI/semis) | -3.42% |
| VTI | 28.58% | -30% (broad US market beta ≈1) | -8.57% |
| VXUS | 25.71% | -32% (global beta + EM/FX stress) | -8.23% |
| OMCL | 7.62% | -35% (small-cap, credit/capex sensitive) | -2.67% |
| XLE | 11.20% | -40% (oil demand collapses in a recession) | -4.48% |
| GEHC | 6.16% | -25% (defensive, but not immune) | -1.54% |
| Cash | 13.16% | 0% | 0.00% |
| **Total incremental drawdown** | | | **≈-28.90%** |

**On top of today's already-realized -7.11%, a modeled recession scenario would take the pool from ≈$46.45 to roughly $33.02 — a cumulative ≈-33.96% loss from the original $50 base.** Essentially unchanged from every prior cycle's estimate. **The probability input moved for the first time in weeks, though:** Goldman Sachs raised its own 12-month US recession probability from 15% to 20% (Bloomberg, 12/14), RSM holds at 15%, a Kalshi prediction-market read shows ~21%, and the NY Fed's yield-spread model sits lower at ~12.4% — a tightening and modest upward drift of the institutional range's center since this desk's last check, not a dramatic shift, but a real one. Recession sensitivity remains rated **🔴 Severe** and entirely unhedged.

## 6. Liquidity risk rating by holding

| Holding | Liquidity rating | Note |
|---|---|---|
| NVDA | 🟢 Low | Mega-cap, deep market, tight spreads ($142.02/$142.04 this run) |
| VTI | 🟢 Low | Massive AUM index ETF, tightest spreads on the book |
| VXUS | 🟢 Low | Large AUM index ETF, tight spreads |
| XLE | 🟢 Low | Large sector ETF, tight spreads |
| GEHC | 🟢 Low | Large-cap, adequate liquidity |
| OMCL | 🟡 Low-Moderate | Visibly wider bid/ask ($33.10/$33.29 this run, ~0.57% spread) than the other five names — immaterial at this account's size, the one name to watch if sizing ever scaled up |

## 7. Single stock risk and position sizing recommendations

- **NVDA (7.59% pool):** small in dollar terms, still the largest volatility and the only open governance tail risk on the book. No fresh whipsaw today (quiet session so far), but the underlying risk profile — zero hedging capacity, a still-unresolved congressional-SEC-disclosure-consistency question (Rep. Maxine Waters' letter, known since 12/11-12) — is unchanged. No trim recommended; the drawdown-review gate's $114.00 line remains ~22%+ below the live price.
- **OMCL (7.62% pool, -29.26% unrealized):** the deepest underwater position on the book; cushion to MS's $29.00 bear floor is **~14.6%** on today's live tick, continuing to widen on today's green session. No action — the half-size entry remains this desk's view of the ceiling, not the floor.
- **GEHC (6.16% pool, best performer at +14.42% unrealized):** still drift, not conviction — now essentially flat vs. 12/18's 6.15% read, still 0.34pp from even the 6.5% threshold needed to start the 10-run proximity-persistence clock. This desk repeats its standing recommendation: **trim toward the 4% target now** rather than let a clock that has never started substitute for a decision.
- **XLE (11.20% pool):** see headline risk. **This is no longer a recommendation to ask BR for — BR already gave it.** Execute the ~$0.32-0.35 trim toward 10.5% at the next run.

## 8. Tail risk scenarios with probability estimates

| Scenario | Rough probability (near-term) | Potential impact |
|---|---|---|
| A written, dated sign-off from the allocation owner continues to go unexecuted because subsequent runs don't find it in the file | **Already realized once (XLE, this cycle)** — the live question is whether it recurs | Erodes the entire cross-vetting discipline this book depends on; the dollar cost here is trivial, the precedent cost is not |
| NVDA's intraday whipsaw pattern resumes (no sourced catalyst) | **~55-65%** of continued elevated single-day volatility over the next few sessions, unchanged | Could erase or restore several pp of pool value on no information content either way |
| XLE's valuation extreme mean-reverts (oil premium unwinds or price re-prices toward MS's base case) | **~20-25%** over the next quarter, unchanged, now compounded by the unexecuted trim sitting at a slightly worse entry point for any eventual reversal | Could erase XLE's entire +3.98% unrealized gain and then some; base case already reads ≈-38.7% at today's live price |
| NVDA governance disqualifier fires for real (confirmed national-security/trade-secret finding, new board action, or a substantiated outside-counsel finding) | **~5-8%** over the next quarter, unchanged | Severe, single-day; the 11/12 precedent showed an intraday drop as deep as ~13% on a confirmed board action |
| OMCL trades through MS's $29.00 bear floor on a confirmed close | **~10-12%** over the next month, slightly lower given today's cushion widening to ~14.6% | Fires the standing structural-break review; no automatic sell, but forces a same-day decision |
| Broad recession materializes (rate-driven, post-12/9 hawkish hold) | **~12-21%** over 12 months, per Goldman's (20%, raised from 15% on 12/14), RSM's (15%), Kalshi's (~21%), and the NY Fed's (~12.4%) current reads — a modestly firmer, slightly narrower range than this desk's last check | See §5 — an incremental ~-28.9% pool drawdown on top of today's already-realized -7.11% |

## 9. Hedging strategies to reduce the top 3 risks (equities-only toolbox — no options)

1. **Top risk — a BR sign-off sitting unexecuted while two trader runs mischaracterized it as missing:** the fix has nothing to do with hedging and everything to do with discipline — **execute the already-authorized $0.32-0.35 XLE trim at the next run, citing BR's 12/18 ~15:13 ET report by name**, and separately, every run's own process should include actually re-reading BR's latest report's substantive content (not just its timestamp/staleness) before concluding a sign-off doesn't exist.
2. **Second risk — NVDA's unhedged, governance-overhung volatility:** unchanged recommendation — **size discipline over synthetic hedging**, since this book has no equities-only tool that would meaningfully dampen single-name, no-news whipsaws. The honest framing remains that this risk is carried uninsured by choice, not because a cheap hedge was missed.
3. **Third risk — GEHC's drift compounding the book's AI/tech-cluster weight without a decision:** the hedge is, again, **actually executing the trim this book's own rules already contemplate** — using GEHC's drift to de-risk the largest organic overweight on the book and rebuild the deployable-cash buffer simultaneously.

## 10. Rebalancing suggestions with allocation percentages

| Position | Current (pool) | Suggested target band | Action implied |
|---|---|---|---|
| XLE | 11.20% | 10.5% target / 12% ceiling | **Execute the already-authorized trim now** — BR signed off 12/18, nobody has acted on it |
| GEHC | 6.16% | 4.0% (±3.5pp band, i.e. 0.5-7.5%) | **Trim toward target now** rather than waiting for the 7.5% line or the 10-run clock to even start counting |
| NVDA | 7.59% | 7% target (reaffirmed by BR 12/17) | Essentially on target by weight; this desk's concern is governance/volatility risk, not sizing drift |
| OMCL | 7.62% | 10% target (DCA-gated) | By-design underweight; no action — the gate exists precisely to prevent adding here without more cushion |
| VTI | 28.58% | 26% target | Modestly overweight, inside band; no urgent action |
| VXUS | 25.71% | 27% target | Modestly underweight, inside band; still the designated recipient of the next core dollar once the rate-shock pause lifts |
| Cash | 13.16% | 15.5% target | Below target; both suggested trims above (XLE, GEHC) would help close this gap directly |

---

## Heat map summary

| Risk category | Level | Note |
|---|---|---|
| Correlation | 🟡 **Elevated** | XLE's hedge value continues to erode — tracking the broad tape rather than moving against it once the ex-div artifact is corrected for |
| Sector concentration | 🟡 **Elevated** | ~27% estimated blended AI/tech look-through exposure; XLE above its own target, GEHC still below its proximity-clock threshold |
| Geographic / currency | 🟢 **Low-Moderate** | Unchanged — ~25.7% unhedged ex-US via VXUS, deliberate and acknowledged |
| Interest rate sensitivity | 🟡 **Data gap, first partial fix in 10+ cycles** | Fed funds confirmed 4.00-4.25%; 10yr independently corroborated ~4.85% (12/14) via a secondary, dated source — still no primary treasury.gov pull |
| Recession stress (modeled) | 🔴 **Severe** | ≈-28.9% incremental pool drawdown modeled on top of today's already-realized -7.11%; institutional recession-odds estimates now span ~12-21%, with Goldman's own estimate raised to 20% this month |
| Liquidity | 🟢 **Low** (all names) | OMCL rated Low-Moderate on spread width, immaterial at this size |
| Single-stock / governance tail (NVDA) | 🔴 **Severe, unhedged** | Zero capacity to hedge against a no-news whipsaw or a governance-disqualifier fire |
| Valuation-extreme / mechanism-failure risk (XLE) | 🔴 **Severe, now compounded by an execution failure** | BR authorized the remedy three days ago; it has not been executed, and two trader runs since have actively stated the authorization doesn't exist |
| Position-sizing discipline (GEHC drift) | 🟡 **Process risk, unresolved, unchanged** | Still deferred via the 10-run sub-rule, which has not started counting |

---

*BW Risk Assessment — radical transparency stance: nothing above is softened. On 12/18 this desk said a risk-management process that builds a gate, watches it fire, and then stalls on its own sign-off is functionally no different from having no process at all. Today's finding is worse, not better: the sign-off arrived, in writing, with a dollar figure attached — and the next two runs told the file it hadn't. A three-dollar-cent mechanism failure that reveals a hole in how carefully this book reads its own record is not a rounding error; it is the single most important thing in this report, regardless of how trivial the underlying trade is.*
