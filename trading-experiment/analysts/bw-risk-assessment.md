# BW Risk Assessment — 2026-12-18, ~09:41 ET

## Overall portfolio risk grade: **D-** (held — eighth-plus consecutive report at this level, and this desk is on record that absent the account's trivial dollar scale, today's findings alone would justify an F)

Live Robinhood pull this run (`get_portfolio` / `get_equity_positions` / `get_equity_quotes`, ~09:41 ET / 14:41 UTC, regular session) shows the pool at **-8.46% vs. the $50 base** ($45.768 of $50), essentially flat versus this morning's earlier reads (-8.05% close-basis, -8.55%/-8.73% premarket/intraday). A dedicated fresh WebSearch sweep this run (Huang/board governance, 10-year Treasury, broad-market rally catalyst, OMCL, GEHC, Brent/Hormuz, recession-probability forecasts — six separate queries) again found **nothing dated 2026-12-18 for any of the six topics**. This is now the better part of two full weeks this team has been unable to source a same-day catalyst for anything — the chronic dateline wall is itself a standing process risk, not just a daily annoyance, because it means every live decision this book makes is necessarily made on stale cross-desk inputs plus the trader's own live price feed.

## Single biggest risk right now: **The one mechanical risk signal this book has ever built that actually fired — XLE's valuation-review gate — was resolved to zero action yesterday, and the overvaluation it flagged has not retreated. It has persisted at a record extreme while nothing was done about it.**

XLE closed 12/17 at $58.69, 2.25% above MS's own bull-case fair value ($57.4) — the valuation-review gate's condition (b) fired for the first time in this book's history on a confirmed close, exactly as this desk and GS had both been pressing for since adoption. The trader's review concluded **no trim**, on the reasoning that XLE's ~11.08% actual pool weight already sat inside BR's own named 10-11% destination band, so the gate's "remedy" was already satisfied. This desk flagged yesterday that it weighed and was outweighed on this point (this desk's own explicit recommendation was to lock in the gain now); today's live tick is the first real-world test of that call, and it is not reassuring: **XLE is now trading $59.31 live, +3.33% above MS's bull case — essentially unchanged from yesterday's own widest-ever intraday reading (+3.42%), not retreating.** The position's own fundamentals-side valuation gap (MS base case: -37.5%, the single most overvalued name on this desk's entire sheet) has not moved an inch. Put plainly: **this book built exactly one falsifiable, pre-committed mechanism to catch a position trading at an indefensible premium to its own modeled best case, that mechanism fired cleanly and unambiguously, and the actual decision taken was "do nothing" — and the position has since sat at the same extreme with zero hedge, zero trim, and zero fresh catalyst to justify it.** If this desk's own repeated recommendation (lock in the gain, trim toward 10.5%) continues to be outweighed every time the number comes up "close enough to the band," then the gate has no teeth in practice, which is a worse outcome than not having the gate at all — a mechanism nobody will act on is false comfort, not real risk management. Separately, and corroborating last cycle's standing complacency warning rather than a new finding: **NVDA, after rallying +11.6% intraday on zero identified catalyst through Thursday, is now down -1.35% vs. Thursday's close** — the exact reversal-on-no-news pattern this desk warned this book has zero capacity to hedge against. Both of this run's top findings point at the same root problem: **this book can correctly identify a risk, and even build a rule that fires on it, and still end up taking no action — because every available next step (hedge, trim, short) is either outside the equities-only mandate or judged "too small to matter" at this account's scale.**

---

## Live portfolio snapshot (ground truth, Robinhood `get_portfolio` / `get_equity_positions` / `get_equity_quotes`, this run, ~09:41 ET / 14:41 UTC, regular session)

| Symbol | Qty (sh) | Avg cost | Last price | Value ($) | vs. 12/17 close | Unrealized P&L | % of equity | % of pool* |
|---|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $135.915 | $3.374 | **-1.35%** | **-32.52%** | 8.51% | 7.37% |
| VTI | 0.036690 | $370.40 | $354.955 | $13.023 | +0.07% | -4.17% | 32.84% | 28.46% |
| VXUS | 0.154525 | $84.13 | $76.585 | $11.834 | -2.48% raw / **-0.54% ex-div-adjusted** | -8.97% | 29.84% | 25.86% |
| OMCL | 0.106405 | $46.99 | $32.59 | $3.468 | +1.69% | -30.65% | 8.74% | 7.58% |
| XLE | 0.086775 | $57.62 | $59.31 | $5.147 | +1.06% | **+2.93%** | 12.98% | 11.25% |
| GEHC | 0.036393 | $68.69 | $77.23 | $2.811 | +0.65% | **+12.43%** | 7.09% | 6.14% |
| **Equity total** | | | | **$39.658** | | | **100%** | **86.65%** |
| Cash (deployable, above $50 reserve) | | | | **$6.110** | — | — | — | **13.35%** |
| **Pool total** | | | | **$45.768** | | **-8.46% vs. $50 base** | | **100%** |

*Pool = equity + deployable cash (total account $95.768 per `get_portfolio`: total_value $95.7679321424, cash $56.11, equity $39.6579321424; pool = equity + deployable cash − $50 reserve). **VXUS's raw -2.48% is an ex-dividend distribution artifact, not a selloff** — the quote's `adjusted_previous_close` ($77.0008) implies the real same-day move is only -0.54%, consistent with the trader's own 12/18 09:36 ET finding; this desk uses the adjusted figure throughout this report.

---

## 1. Correlation analysis between holdings

- **NVDA and OMCL** remain the book's own standing concentration pairing (AI/growth-adjacent but distinct businesses) — combined **14.95% of pool / 17.25% of equity**, clear of the 25%/20% thresholds but still the book's largest same-direction cluster on an AI-sentiment-driven day. Today they diverge (NVDA -1.35%, OMCL +1.69%), a reminder that "correlated cluster" does not mean "moves in lockstep every session" — the correlation shows up on the big, sentiment-driven days (this week's rally, and the governance-crisis round trip), not every day.
- **VTI and VXUS** continue to move together on global risk sentiment, though today's VXUS figure is mechanically distorted by the ex-dividend adjustment above — the real-money co-movement (VTI +0.07%, VXUS -0.54% ex-div-adjusted) is modest and not informative either way today.
- **XLE's hedge value remains compromised.** For over a week now XLE has traded *with* the broader risk-on tape rather than against it, and today (+1.06%) is no exception — on a day the rest of the book is mixed-to-flat, XLE is still green. A position bought explicitly as a Hormuz/oil-supply-shock hedge that instead tracks the market's own risk appetite is not doing its job, and its simultaneous valuation extreme (see headline risk above) means it is now a source of risk concentration, not diversification.
- **GEHC remains the book's best true diversifier** on a relative basis (lower correlation to the NVDA/OMCL/tech-sentiment cluster), though its own drift (see §7) is a separate, unaddressed problem.
- **Net read, unchanged from yesterday:** on the sentiment-driving days that matter most for tail risk, this book behaves like fewer than six independent return streams — XLE's drift toward pro-cyclical behavior narrows the count further.

## 2. Sector concentration risk (pool-basis breakdown)

| Sector / sleeve | Pool % | Note |
|---|---|---|
| Diversified US equity (VTI) | 28.46% | Includes meaningful internal mega-cap-tech weighting (look-through, not broken out separately) |
| Diversified ex-US equity (VXUS) | 25.86% | Same look-through tech caveat, smaller weight |
| Energy (XLE) | 11.25% | **0.75pp from BR's 12% pool ceiling**, and now the book's single most overvalued name trading above its own analyst's bull case — see headline risk |
| Healthcare-tech/automation (OMCL) | 7.58% | Tech-adjacent, distinct end-market from NVDA |
| AI/semiconductors (NVDA) | 7.37% | Direct single-name AI/semis exposure |
| Healthcare equipment (GEHC) | 6.14% | **1.36pp from BR's 7.5%-pool drift-trim gate** — closest weight-based gate on the book after XLE's own (now-fired-but-unactioned) gate |
| Cash | 13.35% | Reserve/dry powder |

**Blended look-through tech/AI exposure remains materially higher than the 7.37% direct NVDA line suggests.** Same rough-and-flagged-as-approximate method as prior cycles: direct NVDA (7.37%) + OMCL as tech-adjacent (7.58%) + ~28% of VTI's mega-cap-tech weighting (≈7.97pp) + ~15% of VXUS's tech weighting (≈3.88pp) ≈ **~27% of the pool carries meaningful exposure to the same AI/tech-sentiment factor** that drove this week's entire rally and is now driving its partial unwind (NVDA -1.35% today). This single-factor concentration still has no dedicated cap — only the narrower direct NVDA+OMCL line does.

## 3. Geographic exposure and currency risk factors

- **~25.86% of pool (VXUS) is unhedged ex-US equity exposure** — the only deliberate non-US allocation, carrying the usual international-equity risk premium plus direct, unhedged FX risk. Today's apparent -2.48% move is a reminder that a distribution/ex-div event can look exactly like a selloff on a raw quote — this desk continues to insist on checking `adjusted_previous_close` before treating any VXUS move as information (the discipline validated again this run).
- The remaining ~74.1% (NVDA, VTI, OMCL, XLE, GEHC, cash) is USD-denominated/domiciled, though NVDA and GEHC both carry meaningful non-US revenue exposure not captured by domicile alone.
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

**Standing data-quality gap, now 9+ consecutive cycles unresolved.** This run's own dedicated fresh WebSearch again could not source a primary treasury.gov 10-year print for today; the best available secondary read remains the already-known **~4.85% (AP, 12/14, down from 4.88% on 12/11)**, with an unreconciled single-source 5.01% figure (12/8) still floating around and never resolved against a primary source. Fed funds remains confirmed at **4.00-4.25%** post the 12/9 hawkish hold. Nothing here has moved enough to constitute a fresh rate-shock per rule 6a, but nine-plus cycles without a single primary-source yield pull by any desk on this team is a process failure worth naming loudly, not quietly carrying forward again.

## 5. Recession stress test — estimated drawdown

Applying this desk's standing position-specific recession-beta assumptions (unchanged) to today's live weights:

| Position | Pool weight | Assumed recession drawdown | Weighted contribution |
|---|---|---|---|
| NVDA | 7.37% | -45% (high-beta, capex-cyclical AI/semis) | -3.32% |
| VTI | 28.46% | -30% (broad US market beta ≈1) | -8.54% |
| VXUS | 25.86% | -32% (global beta + EM/FX stress) | -8.28% |
| OMCL | 7.58% | -35% (small-cap, credit/capex sensitive) | -2.65% |
| XLE | 11.25% | -40% (oil demand collapses in a recession) | -4.50% |
| GEHC | 6.14% | -25% (defensive, but not immune) | -1.54% |
| Cash | 13.35% | 0% | 0.00% |
| **Total incremental drawdown** | | | **≈-28.8%** |

**On top of today's already-realized -8.46%, a modeled recession scenario would take the pool from ≈$45.77 to roughly $32.59 — a cumulative ≈-34.8% loss from the original $50 base.** Essentially unchanged from every prior cycle's estimate; the book's recession sensitivity remains rated **🔴 Severe** and entirely unhedged. One fresh, unverified data point this run's WebSearch surfaced (an undated Kalshi/Yahoo reference to 2026 recession odds having fallen to ~17.5% with 2027 odds at ~41%) is plausible but not independently confirmed as current — not used to adjust this desk's own estimate, flagged for the team to verify via a primary source rather than carried forward as fact.

## 6. Liquidity risk rating by holding

| Holding | Liquidity rating | Note |
|---|---|---|
| NVDA | 🟢 Low | Mega-cap, deep market, tight spreads |
| VTI | 🟢 Low | Massive AUM index ETF, tightest spreads on the book |
| VXUS | 🟢 Low | Large AUM index ETF, tight spreads |
| XLE | 🟢 Low | Large sector ETF, tight spreads |
| GEHC | 🟢 Low | Large-cap, adequate liquidity |
| OMCL | 🟡 Low-Moderate | Small/mid-cap, visibly wider bid/ask ($32.39/$32.73 this run) than the other five names — immaterial at this account's size, the one name to watch if sizing ever scaled up |

## 7. Single stock risk and position sizing recommendations

- **NVDA (7.37% pool):** small in dollar terms, still the largest volatility and the only open governance tail risk on the book. Today's partial reversal (-1.35% after the week's +11.6% unexplained peak) is exactly the pattern this desk warned about last cycle, now playing out in real time, on zero news either direction. No trim recommended today (no gate fired), but this desk repeats, again, that a name that can move double digits in either direction on no sourced news is not a "small position" in risk-budget terms.
- **OMCL (7.58% pool, -30.65% unrealized):** the deepest underwater position on the book; cushion to MS's $29.00 bear floor is **~10.5% on a confirmed-close basis, ~12.4% on today's live tick** — tight, though a touch wider than some recent reads. This desk continues to view the half-size entry as the ceiling, not the floor, absent a materially wider buffer.
- **GEHC (6.14% pool, best performer at +12.43%):** still drift, not conviction — grown from a 4% target to 6.14% purely through price appreciation, now ~1.36pp from the 7.5% hard trim line, still below the 6.5% threshold needed to even start the 10-run proximity-persistence clock BR adopted. Radical transparency requires restating this plainly every cycle until it is actually addressed, not merely deferred again: **this desk recommends trimming toward the 4-5% target now, rather than waiting on either the 7.5% line or a clock that has not even started counting.**
- **XLE (11.25% pool):** see headline risk. This is now the single highest-conviction risk-management recommendation on this desk's entire sheet: **trim toward BR's own 10.5% target today.** The valuation-review gate already did the hard work of identifying the problem; this desk's disagreement is narrowly with the "already close enough" conclusion that followed, not with the gate's design.

## 8. Tail risk scenarios with probability estimates

| Scenario | Rough probability (near-term) | Potential impact |
|---|---|---|
| NVDA's unexplained rally continues unwinding on no fresh news (already underway today, -1.35%) | **~50-60%** of a further partial give-back over the next few sessions | Could erase most of the week's ~1-2pp pool improvement; NVDA has round-tripped double digits before |
| XLE's valuation extreme mean-reverts (Hormuz/oil premium unwinds, or the market simply re-prices toward MS's base case) | **~20-25%** over the next quarter, raised from last cycle given the position is now sitting at a confirmed-close record extreme with no trim taken | Could erase XLE's entire +2.93% unrealized gain and then some; MS's base case already reads -37.5% |
| NVDA governance disqualifier fires for real (confirmed national-security/trade-secret finding, new board action, or substantiated Wachtell-Lipton finding) | **~5-8%** over the next quarter | Severe, single-day; the 11/12 precedent showed an intraday drop as deep as ~13% on a confirmed board action |
| OMCL trades through MS's $29.00 bear floor on a confirmed close | **~15-20%** over the next month, given a ~10.5% cushion and OMCL's demonstrated volatility | Fires the standing structural-break review; no automatic sell, but forces a same-day decision |
| Broad recession materializes (rate-driven, post-12/9 hawkish hold) | **~15-25%** over 12 months (general macro range; one unverified search result cited ~17.5%/~41% for 2026/2027, not used as this desk's own number) | See §5 — an incremental ~-28.8% pool drawdown on top of today's realized loss |

## 9. Hedging strategies to reduce the top 3 risks (equities-only toolbox — no options)

1. **Top risk — XLE's fired-but-unactioned valuation extreme:** the hedge here isn't a new instrument, it's **actually executing the trim the gate was built to trigger.** A token $0.25-0.50 trim toward BR's 10.5% target costs nothing in complexity and directly reduces the single largest valuation mismatch on the book; the "too small to matter" framing that justified no action is itself the risk — at this account's scale, every trim is small, and that has never previously been treated as a reason to skip one when a gate fires cleanly.
2. **Second risk — NVDA's unhedged, governance-overhung volatility, now actively reversing:** unchanged from last cycle's recommendation — **size discipline over synthetic hedging.** A dedicated inverse-equity or low-beta defensive sleeve remains disproportionate to a ~$3.37 position; the more honest acknowledgment is that this book has chosen to carry this risk uninsured, not that it lacks a way to insure it cheaply.
3. **Third risk — GEHC's drift compounding the book's AI/tech-cluster weight without a decision:** the hedge is, again, **enforcing the trim this book's own rules already contemplate** — using GEHC's drift to simultaneously de-risk the largest organic overweight on the book and rebuild the deployable-cash buffer (narrowing the OMCL DCA-gate's remaining ~$6.73 gap), converting a passive drift problem into an active risk-reduction one.

## 10. Rebalancing suggestions with allocation percentages

| Position | Current (pool) | Suggested target band | Action implied |
|---|---|---|---|
| XLE | 11.25% | 10.5% target / 12% ceiling | **Trim now** — the valuation-review gate already fired; this desk recommends treating "inside the band" as a floor for inaction only until the valuation extreme itself resolves, not a permanent pass |
| GEHC | 6.14% | 4.0% (±3.5pp band, i.e. 0.5-7.5%) | **Trim toward target now** rather than waiting for the 7.5% line or the 10-run sub-rule clock to even start counting |
| NVDA | 7.37% | 7% target (reaffirmed by BR 12/17) | Essentially on target by weight; this desk's concern is governance/volatility risk, not sizing drift — no rebalancing action implied by weight alone |
| OMCL | 7.58% | 10% target (DCA-gated) | By-design underweight; no action — the gate exists precisely to prevent adding here without more cushion |
| VTI | 28.46% | 26% target | Modestly overweight, inside band; no urgent action |
| VXUS | 25.86% | 27% target | Modestly underweight, inside band (today's apparent gap is mostly the ex-div artifact, not a real widening); still the designated recipient of the next core dollar once the rate-shock pause lifts |
| Cash | 13.35% | 15.5% target | Below target; both suggested trims above (XLE, GEHC) would help close this gap directly |

---

## Heat map summary

| Risk category | Level | Note |
|---|---|---|
| Correlation | 🟡 **Elevated** | XLE's hedge value continues to erode (tracking risk-on sentiment, not oil-shock-specific moves); NVDA/OMCL cluster diverges day-to-day but co-moves on the big sentiment days |
| Sector concentration | 🟡 **Elevated** | ~27% estimated blended AI/tech look-through exposure; GEHC 1.36pp and XLE 0.75pp from their respective weight gates |
| Geographic / currency | 🟢 **Low-Moderate** | Unchanged — ~25.9% unhedged ex-US via VXUS, deliberate and acknowledged |
| Interest rate sensitivity | 🟡 **Data gap now 9+ cycles unresolved** | Fed funds confirmed 4.00-4.25%; 10yr still no primary-source pull, secondary read ~4.85% unchanged |
| Recession stress (modeled) | 🔴 **Severe** | ≈-28.8% incremental pool drawdown modeled on top of today's already-realized -8.46% |
| Liquidity | 🟢 **Low** (all names) | OMCL rated Low-Moderate on spread width, immaterial at this size |
| Single-stock / governance tail (NVDA) | 🔴 **Severe, unhedged** | Already-flagged reversal risk playing out today (-1.35% after the week's unexplained +11.6% peak) |
| Valuation-extreme / mechanism-failure risk (XLE) | 🔴 **Severe, newly escalated** | The book's one fired mechanical gate was resolved to no action; the extreme it flagged has not retreated |
| Position-sizing discipline (GEHC drift) | 🟡 **Process risk, unresolved** | Still deferred via the 10-run sub-rule, which has not even started counting; this desk's trim recommendation remains unactioned |

---

*BW Risk Assessment — radical transparency stance: nothing above is softened. This book correctly built a mechanism to catch XLE's valuation extreme, that mechanism fired exactly as designed, and the result was no action at all — a risk-management process that identifies risk but never reduces it is not meaningfully different from having no process, and this desk is not going to describe it as progress just because the gate worked on paper.*
