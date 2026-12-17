# BW Risk Assessment — 2026-12-17, ~13:42 ET

## Overall portfolio risk grade: **D-** (held — seventh-plus consecutive report at this level)

Live Robinhood pull this run (`get_portfolio` / `get_equity_positions` / `get_equity_quotes`, ~13:41-13:42 ET / 18:41 UTC, regular session) shows the pool at **-8.18% vs. the $50 base — the best reading of the week** (prior intraday bests today were -8.30%, -8.42%, -8.76%, -9.08%, -9.27% premarket). The entire improvement is concentration-driven: **NVDA is now +11.60% intraday vs. yesterday's close**, the single largest cumulative move logged on this sheet all week, while the rest of the book is mixed-to-flat (VTI +2.91%, VXUS +1.91%, XLE +2.33% also green; OMCL -0.80%, GEHC -0.58% red). Three fresh WebSearches this run (NVDA/Huang-board, 10-year Treasury, "Nvidia stock rally today") again found **nothing dated 2026-12-17** — no NVDA-specific catalyst, no confirmed governance development, no primary-source Treasury print. This is now the better part of a full trading day of a double-digit, unexplained single-name move with no sourced reason found by any desk on this team. Per rule 4 (apply the same skepticism to an unexplained rally as an unexplained selloff), that is not a reason to upgrade the grade — if anything it is the same complacency risk in a more advanced stage. The grade holds at D- for that reason, plus the standing structural gaps named below, none of which have been resolved.

## Single biggest risk right now: **A governance-overhung, zero-hedge single-name position has now moved +11.6% in one session with no identified cause — and the team's standing answer to "what happens when it reverses just as fast" is still nothing.**

This has been building all week and today is the sharpest version of it yet. NVDA still carries the live three-leg governance disqualifier framework from the 11/11 addendum underneath it (board investigation opened 11/8, unresolved; congressional scrutiny ongoing since; Huang resigned 11/12 and was reinstated 11/23, but the underlying inquiry was never closed) — a position with that kind of open tail risk swinging **+11.6% in a single session on zero identified news** is exactly the setup where the reversal, whenever it comes, will also arrive on zero identified news, and this book has **no options, no shorts, no inverse exposure, and no defensive sleeve** to do anything but absorb it. Compounding this: the team's own cross-checks (GS, JPM, MS) all independently confirm the same dateline wall today — nobody has found a reason for the move after a full session of searching. A rally nobody can explain, sitting on top of a risk nobody has closed out, held with zero hedging capacity, is the textbook definition of an unpriced tail. Separately, and still unresolved from yesterday: BR's answer to this desk's direct question about whether GEHC's 7.5%-pool drift-trim line is still correctly calibrated (after eight-plus straight weeks camped within ~1-1.4pp of it) was a "proximity-persistence sub-rule" that defers any actual re-examination for **ten more runs** — a deferral dressed as a decision, and GEHC's buffer has only widened since (now ~1.42pp, not narrowing), making it easier for that clock to run out quietly. This desk is logging the count explicitly so it doesn't go stale the way the original line did.

---

## Live portfolio snapshot (ground truth, Robinhood `get_portfolio` / `get_equity_positions` / `get_equity_quotes`, this run, ~13:41-13:42 ET / 18:41 UTC, regular session)

| Symbol | Qty (sh) | Avg cost | Last price | Value ($) | vs. 12/16 close | Unrealized P&L | % of equity | % of pool* |
|---|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $137.58 | $3.415 | **+11.60%** | **-31.68%** | 8.58% | 7.44% |
| VTI | 0.036690 | $370.40 | $353.825 | $12.984 | +2.91% | -4.48% | 32.62% | 28.27% |
| VXUS | 0.154525 | $84.13 | $78.38 | $12.112 | +1.91% | -6.83% | 30.43% | 26.38% |
| OMCL | 0.106405 | $46.99 | $32.20 | $3.426 | -0.80% | -31.47% | 8.61% | 7.46% |
| XLE | 0.086775 | $57.62 | $58.52 | $5.078 | +2.33% | **+1.56%** | 12.76% | 11.06% |
| GEHC | 0.036393 | $68.69 | $76.73 | $2.793 | -0.58% | **+11.71%** | 7.02% | 6.08% |
| **Equity total** | | | | **$39.802** | | | **100%** | **86.69%** |
| Cash (deployable, above $50 reserve) | | | | **$6.110** | — | — | — | **13.31%** |
| **Pool total** | | | | **$45.912** | | **-8.18% vs. $50 base** | | **100%** |

*Pool = equity + deployable cash (total account $95.912 per `get_portfolio`: total_value $95.912114615, cash $56.11, equity $39.802114615; pool = equity + deployable cash − $50 reserve). Per-position dollar values above are recomputed from live quotes and sum to $39.81, a one-cent rounding difference from the official equity figure due to the few seconds between quote pulls — immaterial.

---

## 1. Correlation analysis between holdings

- **NVDA and OMCL** are the two names this book's own standing concentration trigger already treats as correlated ("AI/growth-adjacent but distinct businesses") — combined they sit at **14.90% of pool / 17.19% of equity**, clear of the 25%/20% thresholds but still the book's largest same-direction cluster on a bad AI-sentiment day.
- **VTI and VXUS** are both diversified equity baskets and move together on global risk-on/risk-off days (both up ~2-3% today); VXUS adds only partial diversification since it still carries meaningful look-through exposure to many of the same mega-cap tech names VTI holds, just at different weights, plus unhedged FX.
- **XLE is normally this book's one genuine diversifier** (energy/commodity-driven, historically decoupled from tech/AI sentiment) — but today it moved *with* the rally (+2.33%), not against it, which is itself a data point: on broad risk-on sessions XLE's correlation to the rest of the book has been running positive for over a week now, reducing its hedge value exactly when a hedge would be tested.
- **GEHC remains the book's best true diversifier today** — the only name red while everything else is green, consistent with its lower correlation to the NVDA/OMCL/tech-sentiment cluster.
- **Net read:** five of six holdings (everything but GEHC) are currently moving on the same macro/risk-sentiment factor, not six independent return streams. The portfolio has less effective diversification on a day like today than the position count suggests.

## 2. Sector concentration risk (pool-basis breakdown)

| Sector / sleeve | Pool % | Note |
|---|---|---|
| Diversified US equity (VTI) | 28.27% | Includes meaningful internal mega-cap-tech weighting (look-through, not broken out separately) |
| Diversified ex-US equity (VXUS) | 26.38% | Same look-through tech caveat, smaller weight |
| Energy (XLE) | 11.06% | **0.94pp from BR's 12% pool ceiling** — closest weight-based gate on the book after GEHC |
| AI/semiconductors (NVDA) | 7.44% | Direct single-name AI/semis exposure |
| Healthcare-tech/automation (OMCL) | 7.46% | Tech-adjacent, distinct end-market from NVDA |
| Healthcare equipment (GEHC) | 6.08% | **1.42pp from BR's 7.5%-pool drift-trim gate** — closest weight-based gate on the book |
| Cash | 13.31% | Reserve/dry powder |

**Blended look-through tech/AI exposure is materially higher than the 7.44% direct NVDA line suggests.** Using a rough-and-flagged-as-approximate look-through (VTI/VXUS mega-cap tech weightings carried forward from this book's own prior look-through work, not independently rebuilt this run): direct NVDA (7.44%) + OMCL as tech-adjacent (7.46%) + an estimated ~28% of VTI's weight in mega-cap tech (≈7.9pp) + an estimated ~15% of VXUS's weight in tech (≈4.0pp) ≈ **~27% of the pool has meaningful exposure to the same AI/tech-sentiment factor that drove today's entire rally.** That is a single-factor concentration this book has never formally capped — only the direct NVDA+OMCL line has a trigger.

## 3. Geographic exposure and currency risk factors

- **~26.4% of pool (VXUS) is unhedged ex-US equity exposure** — the only deliberate non-US allocation, carrying both the usual international-equity risk premium and direct FX risk (yen, euro, and other currency moves flow straight through to USD-denominated returns, unhedged by design).
- The remaining ~73.6% (NVDA, VTI, OMCL, XLE, GEHC, cash) is USD-denominated/domiciled, though several of the underlying businesses (NVDA, GEHC especially) have substantial non-US revenue exposure that isn't captured by domicile alone — a secondary, smaller currency-translation risk this desk has not separately quantified.
- No change from prior cycles; this remains a Low-Moderate geographic/currency risk given the account's size and the deliberate, acknowledged nature of the VXUS exposure.

## 4. Interest rate sensitivity by position

| Position | Rate sensitivity | Why |
|---|---|---|
| NVDA | **High** | Long-duration growth cash flows; most rate-sensitive single name on the book |
| OMCL | **High** | Small-cap turnaround story; both its own cost of capital and hospital-customer capex budgets are rate-sensitive |
| VTI | Moderate-High | Broad market discount-rate sensitivity, diluted by index breadth |
| VXUS | Moderate | Diluted like VTI, plus an added layer of foreign central-bank policy divergence risk |
| GEHC | Moderate | Large, more mature medtech; partially defensive, but not rate-immune |
| XLE | Low-Moderate | Driven more by commodity/macro-demand factors than discount rates directly; the dividend-yield component has mild bond-proxy sensitivity |

**Standing data-quality gap, now 8+ consecutive cycles unresolved:** no analyst on this team has pulled a primary-source (treasury.gov) 10-year yield in over a week. This run's own fresh WebSearch again could not find a treasury.gov figure for today; the best available secondary-source read is **~4.85-4.88%** (AP-cited, for the 12/11-12/15 window), consistent with — not an improvement on — every prior cycle's figure. Fed funds remains confirmed at **4.00-4.25%** (12/9 hawkish hold, no meeting since). Nothing here has moved enough to constitute a fresh rate-shock per rule 6a, but the fact that this team has gone over a week without a single primary-source yield pull is itself a process risk worth naming again.

## 5. Recession stress test — estimated drawdown

Applying position-specific recession-beta assumptions (consistent with this desk's prior modeling, not rebuilt from scratch this run) to today's live weights:

| Position | Pool weight | Assumed recession drawdown | Weighted contribution |
|---|---|---|---|
| NVDA | 7.44% | -45% (high-beta, capex-cyclical AI/semis) | -3.35% |
| VTI | 28.27% | -30% (broad US market beta ≈1) | -8.48% |
| VXUS | 26.38% | -32% (global beta + EM/FX stress) | -8.44% |
| OMCL | 7.46% | -35% (small-cap, credit/capex sensitive) | -2.61% |
| XLE | 11.06% | -40% (oil demand collapses in a recession) | -4.42% |
| GEHC | 6.08% | -25% (defensive, but not immune) | -1.52% |
| Cash | 13.31% | 0% | 0.00% |
| **Total incremental drawdown** | | | **≈-28.8%** |

**On top of today's already-realized -8.18%, a modeled recession scenario would take the pool from ≈$45.91 to roughly $32.7 — a cumulative ≈-34.6% loss from the original $50 base.** This is consistent with this desk's prior ~-29.1% incremental estimate and has not materially improved: the book's recession sensitivity is still rated **🔴 Severe**, and remains entirely unhedged.

## 6. Liquidity risk rating by holding

| Holding | Liquidity rating | Note |
|---|---|---|
| NVDA | 🟢 Low | Mega-cap, deep market, tight spreads |
| VTI | 🟢 Low | Massive AUM index ETF, tightest spreads on the book |
| VXUS | 🟢 Low | Large AUM index ETF, tight spreads |
| XLE | 🟢 Low | Large sector ETF, tight spreads |
| GEHC | 🟢 Low | Large-cap, adequate liquidity |
| OMCL | 🟡 Low-Moderate | Small/mid-cap, visibly wider bid/ask than the other five names historically — immaterial at this account's size, but the one name to watch if sizing ever scaled up materially |

## 7. Single stock risk and position sizing recommendations

- **NVDA (7.44% pool):** small in dollar terms, but carries by far the largest volatility and the only open governance tail risk on the book. Today's +11.6% catalyst-free move is itself a sizing signal, not just a valuation one — a name that can gap double digits on no news in either direction is not a "small position" in risk-budget terms even if it's small in dollars. No trim recommended today (no gate fired, no fresh BW/BR cross-vet basis to act on price alone), but this desk repeats its standing view: the governance overhang alone justifies a tighter ceiling than the 12% satellite band GEHC/XLE share.
- **OMCL (7.46% pool, -31.47% unrealized):** the deepest underwater position on the book and now only **~11.0% cushion** above MS's $29.00 bear floor. The half-size original entry was the right call and should be treated as the ceiling, not the floor, until the cushion widens materially — this desk does not support adding here even opportunistically without a much wider buffer.
- **GEHC (6.08% pool, best performer at +11.71%):** this position has grown from a 4% target to 6.08% **purely through price appreciation**, not conviction-driven sizing. Radical transparency requires saying this plainly even though the gate hasn't technically fired: **this is drift, not a decision**, and the ten-run deferral just adopted doesn't change that fact, it only postpones addressing it.
- **XLE (11.06% pool):** now trading above MS's own bull-case fair value intraday (not yet a confirmed close) while sitting within 1pp of BR's pool ceiling — two independent signals (valuation and weight) converging on the same name at the same time. This is the single most asymmetric live number on the book today from a pure risk-management lens, not just a GS idea-generation lens.

## 8. Tail risk scenarios with probability estimates

| Scenario | Rough probability (near-term) | Potential impact |
|---|---|---|
| Today's unexplained NVDA rally partially or fully reverses on no fresh news | **~40-50%** over the next few sessions | Could erase much of today's ~1pp pool improvement; NVDA alone has round-tripped double digits before (11/12 resignation, 11/23 reinstatement) |
| NVDA governance disqualifier fires for real (confirmed national-security/trade-secret finding, new board action, or substantiated Wachtell-Lipton finding) | **~5-8%** over the next quarter | Severe, single-day; the 11/12 precedent showed an intraday drop as deep as ~13% on a confirmed board action of this kind |
| OMCL trades through MS's $29.00 bear floor | **~15-20%** over the next month, given an ~11% cushion and OMCL's demonstrated volatility | Would fire the standing structural-break review; no automatic sell, but forces a same-day decision |
| XLE's Hormuz/oil-shock premium unwinds (de-escalation or supply resumption) | **~20%** over the next quarter | Could reverse XLE's entire +1.56% unrealized gain and then some, given MS's base-case DCF already reads -36%+ overvalued ex-premium |
| Broad recession materializes (rate-driven, post-12/9 hawkish hold) | **~15-25%** over 12 months (general macro consensus range, not this desk's own model) | See §5 — an incremental ~-28.8% pool drawdown on top of today's realized loss |

## 9. Hedging strategies to reduce the top 3 risks (equities-only toolbox — no options)

This book's account type genuinely has no options access, so every hedge below is an equity-only substitute:

1. **Top risk — NVDA's unhedged, governance-overhung volatility:** the cleanest equities-only hedge is simply **trimming NVDA's gross dollar exposure** rather than trying to manufacture a synthetic hedge at this account size — a $3.42 position cannot meaningfully support a separate offsetting ETF position without doubling the number of tickers the team has to track for a few cents of notional benefit. If a dedicated hedge is wanted despite the size, a small allocation to a broad inverse-equity or low-beta defensive ETF (e.g., an inverse S&P/Nasdaq product, or a staples/utilities sleeve) would partially offset a reversal, but the cost (added complexity, tracking-error drag in a continued rally) likely exceeds the benefit at this account size. **Recommendation: size discipline over synthetic hedging.**
2. **Second risk — GEHC/NVDA+OMCL drift pushing the book's AI-tech-cluster weight higher without a decision:** the hedge here isn't a new position, it's **enforcing the trims this book's own rules already contemplate** — using GEHC's drift (now 2.08pp above its 4% target) to fund the deployable-cash buffer, which simultaneously (a) de-risks the single largest organic overweight on the book and (b) narrows the OMCL DCA-gate's remaining ~$6.59 gap, turning a passive drift problem into an active risk-reduction one.
3. **Third risk — XLE's oil-shock/valuation-gap reversal:** a natural, in-mandate equities-only hedge for oil-price-driven risk is a modest allocation to a transportation/airline-sector ETF (which tends to move inversely to oil prices) funded from trimming XLE back toward BR's target rather than its ceiling — this converts a single-sided commodity bet into a partially self-hedging pair, without needing derivatives.

## 10. Rebalancing suggestions with allocation percentages

| Position | Current (pool) | Suggested target band | Action implied |
|---|---|---|---|
| GEHC | 6.08% | 4.0% (±3.5pp band, i.e. 0.5-7.5%) | Trim toward target now rather than waiting for the 7.5% line or the 10-run sub-rule clock; even a partial trim (e.g., to ~5%) would meaningfully rebuild the cushion to the hard gate |
| XLE | 11.06% | 10.5% target / 12% ceiling | No hard breach, but given it's now trading above MS's own bull case, a modest trim toward the 10.5% target (not waiting for the 12% ceiling) would lock in gains while the valuation signal is live |
| NVDA | 7.44% | 7% target (unchanged) | Essentially on target by weight; this desk's concern is governance/volatility risk, not sizing drift — no rebalancing action implied by weight alone |
| OMCL | 7.46% | 10% target (DCA-gated) | By-design underweight; no action — the gate exists precisely to prevent adding here without more cushion |
| VTI | 28.27% | 26% target | Modestly overweight, inside band; no urgent action |
| VXUS | 26.38% | 27% target | Modestly underweight, inside band; still the designated recipient of the next core dollar once the rate-shock pause lifts |
| Cash | 13.31% | 15.5% target | Below target; both suggested trims above (GEHC, XLE) would help close this gap directly |

---

## Heat map summary

| Risk category | Level | Note |
|---|---|---|
| Correlation | 🟡 **Elevated, single-factor today** | 5 of 6 holdings moved together on an unexplained risk-on day; XLE's usual diversification value didn't show up today |
| Sector concentration | 🟡 **Elevated** | ~27% estimated blended AI/tech look-through exposure; GEHC 1.42pp and XLE 0.94pp from their respective weight gates |
| Geographic / currency | 🟢 **Low-Moderate** | Unchanged — ~26.4% unhedged ex-US via VXUS, deliberate and acknowledged |
| Interest rate sensitivity | 🟡 **Data gap now 8+ cycles unresolved** | Fed funds confirmed 4.00-4.25%; 10yr still no primary-source pull, secondary read ~4.85-4.88% unchanged |
| Recession stress (modeled) | 🔴 **Severe** | ≈-28.8% incremental pool drawdown modeled on top of today's already-realized -8.18% |
| Liquidity | 🟢 **Low** (all names) | OMCL rated Low-Moderate on spread width, immaterial at this size |
| Single-stock / governance tail (NVDA) | 🔴 **Severe, unhedged** | +11.6% catalyst-free move today on top of an unresolved governance overhang, zero hedge capacity |
| Position-sizing discipline (GEHC drift) | 🟡 **Process risk** | Gate deferred via a 10-run sub-rule rather than re-examined; this desk is now counting the clock explicitly |

---

*BW Risk Assessment — radical transparency stance: nothing above is softened. The pool's best weekly reading is driven entirely by an unexplained rally in the book's single riskiest, governance-overhung position, held with zero hedging capacity — that is not a reason for comfort, and this desk is not treating it as one.*
