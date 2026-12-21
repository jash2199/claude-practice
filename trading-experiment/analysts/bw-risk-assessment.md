# BW Risk Assessment — 2026-12-21, ~13:45 ET / 18:45 UTC

## Overall portfolio risk grade: **D-** (held — eleventh consecutive report at this level)

Live Robinhood pull this run (`get_portfolio` / `get_equity_positions` / `get_equity_quotes`, ~13:45 ET / 18:45 UTC, Monday regular session) shows the pool at **-7.15% vs. the $50 base** ($46.427 of $50) — a continuation of today's range, not a new move. Three fresh WebSearches this run (NVDA/Huang, US recession-probability forecasts, 10-year Treasury) all hit the now-chronic same-day dateline wall: nothing dated 2026-12-21 found for any of the three. The Goldman 20% (raised from 15%, 12/14) recession read and the ~4.86% 10-year (confirmed 12/14-12/15 via AP/Treasury-par-yield sourcing) remain the freshest dated figures this desk can stand behind — unchanged since this morning's report.

## Single biggest risk right now: **GEHC is sitting in the exact unaddressed-recommendation hole XLE just climbed out of — and has been there longer.**

This morning's report (09:41 ET) named the single biggest risk as a written, dated BR sign-off to trim XLE that had sat unexecuted for three days while two trader runs told the file it didn't exist. **That is now resolved** — the trader's 10:38 ET run executed a $1.00 XLE sell, correcting the record and closing the loop. Credit where due: once the error was caught, it was fixed the same run, logged plainly, and escalated to Jash via push notification. That is exactly how this book's radical-transparency discipline is supposed to work when it works.

But look at what that resolution actually did and didn't do, and compare it to what's still sitting open. The $1.00 trade was sized up from BR's intended ~$0.33-0.35 purely by a mechanical constraint (the newly-discovered $1 fractional-order minimum) — it **overshot the 10.5% target band entirely**, landing XLE at ~9.15% of pool / 10.81% of equity, now **below** BR's 10-11% band rather than above it. The position's valuation extreme is untouched by a weight-only trim: XLE trades $60.555 this run, **+5.50% above MS's own $57.4 bull-case fair value — a new widest-ever margin, worse than this morning's +4.38%** — and -39.4% "overvalued" at MS's base case. Fixing the sizing did nothing for the price problem, which keeps getting worse on zero fundamental news.

Meanwhile, **GEHC has carried this desk's own explicit, repeated, named recommendation — trim toward BR's 4% target now, don't wait for the drift-trim gate's 7.5% line or a 10-run proximity clock that has never started counting — across multiple consecutive reports, unactioned, for far longer than XLE's sign-off sat unexecuted.** GEHC sits at **7.21% of equity / 6.10% of pool** this run, essentially flat for days, +2.10pp over BR's 4% target. No gate has fired (the drift-trim line is 7.5% pool-basis; the proximity-persistence sub-rule needs a 6.5% close first, and today's 6.10% doesn't clear it), so by this book's own mechanical design nothing *forces* a decision here — which is precisely the complacency problem. A recommendation that sits unactioned because no mechanical trigger has fired yet is not different in kind from a sign-off that sits unactioned because nobody re-read the file; it's the same failure mode wearing a different hat. **Recommended: stop waiting for GEHC's gate to force the question — trim toward the 4% target at the next opportunity, the same way today's XLE trade finally honored BR's standing authorization.**

---

## Live portfolio snapshot (ground truth, Robinhood `get_portfolio` / `get_equity_positions` / `get_equity_quotes`, this run, ~13:45 ET / 18:45 UTC, regular session)

| Symbol | Qty (sh) | Avg cost | Last price | Value ($) | vs. 12/18 close | Unrealized P&L | % of equity | % of pool* |
|---|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $141.765 | $3.519 | +0.39% | **-29.62%** | 8.95% | 7.58% |
| VTI | 0.036690 | $370.40 | $361.360 | $13.258 | +0.43% | -2.44% | 33.73% | 28.56% |
| VXUS | 0.154525 | $84.13 | $77.450 | $11.968 | +0.69% | -7.94% | 30.44% | 25.78% |
| OMCL | 0.106405 | $46.99 | $32.810 | $3.491 | +0.46% | **-30.18%** | 8.88% | 7.52% |
| XLE | 0.070175 | $57.57 | $60.555 | $4.249 | +0.84% raw / **+1.51% ex-div-adjusted** | **+5.19%** | 10.81% | 9.15% |
| GEHC | 0.036393 | $68.69 | $77.835 | $2.833 | -0.11% | **+13.31%** | 7.21% | 6.10% |
| **Equity total** | | | | **$39.317** | | | **100%** | **84.69%** |
| Cash (deployable, above $50 reserve) | | | | **$7.110** | — | — | — | **15.31%** |
| **Pool total** | | | | **$46.427** | | **-7.15% vs. $50 base** | | **100%** |

*Pool = equity + deployable cash (total account $96.4266 per `get_portfolio`: cash $57.11, equity $39.3166; pool = equity + (cash − $50 reserve)). This run's own trade: the 10:38 ET XLE sell ($1.00, 0.0166 sh) is already reflected in the share count above (0.070175 sh, down from 0.086775 pre-trade).

---

## 1. Correlation analysis between holdings

- **NVDA and OMCL** combined **15.10% of pool / 17.83% of equity**, clear of the 25%/20% thresholds. Both modestly green today (+0.39%/+0.46%), unremarkable co-movement.
- **VTI and VXUS** both modestly green (+0.43%/+0.69%), ordinary broad-tape drift, nothing distinguishing one from the other today.
- **XLE's hedge value remains broken, now in a new way.** Ex-div-adjusted, XLE is up +1.51% today — more than the broad market — in a session with no fresh Hormuz/Brent catalyst found. A supply-shock hedge that outperforms the tape hardest on a quiet news day is not confirming its own thesis; it's trading as a high-beta pro-cyclical name that happens to be in the energy sector.
- **GEHC remains the book's best true diversifier** on a relative-correlation basis — down 0.11% today while everything else is green, the kind of idiosyncratic, uncorrelated behavior a satellite position is supposed to provide. Its sizing problem (see headline) is separate from its diversification value, which is real.
- **Net read, unchanged for weeks:** this book behaves like fewer than six independent return streams on sentiment-driven days, with XLE's price-thesis decoupling the chronic reason the effective count keeps narrowing.

## 2. Sector concentration risk (pool-basis breakdown)

| Sector / sleeve | Pool % | Note |
|---|---|---|
| Diversified US equity (VTI) | 28.56% | Includes meaningful internal mega-cap-tech weighting (look-through, not broken out separately) |
| Diversified ex-US equity (VXUS) | 25.78% | Same look-through tech caveat, smaller weight |
| Energy (XLE) | 9.15% | **Now below BR's 10.5% target** (overshoot from today's trim), but still the single most overvalued name on the book by a widening margin — see headline |
| AI/semiconductors (NVDA) | 7.58% | Direct single-name AI/semis exposure |
| Healthcare-tech/automation (OMCL) | 7.52% | Tech-adjacent, distinct end-market from NVDA |
| Healthcare equipment (GEHC) | 6.10% | **+2.10pp over BR's 4% target** — the book's largest unaddressed sizing drift right now, see headline |
| Cash | 15.31% | Reserve/dry powder, above BR's 15.5% target by only 0.19pp |

**Blended look-through tech/AI exposure stays at roughly ~27% of the pool** (direct NVDA 7.58% + OMCL as tech-adjacent 7.52% + ~28% of VTI's mega-cap-tech weighting ≈8.00pp + ~15% of VXUS's tech weighting ≈3.87pp). Same approximate method as prior cycles; still no dedicated cap on this blended figure.

## 3. Geographic exposure and currency risk factors

- **~25.78% of pool (VXUS) is unhedged ex-US equity exposure** — the only deliberate non-US allocation, carrying the usual international-equity risk premium plus direct, unhedged FX risk.
- The remaining ~74.2% (NVDA, VTI, OMCL, XLE, GEHC, cash) is USD-denominated/domiciled, though NVDA and GEHC both carry meaningful non-US revenue exposure not captured by domicile alone.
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

Fed funds remains confirmed at **4.00-4.25%** post the 12/9 hawkish hike. The 10-year sits at **~4.86%** per the freshest independently-corroborated reads this desk can source (AP and a Treasury-par-yield-citing piece, both anchored to 12/14-12/15) — this run's own fresh WebSearch found nothing dated 12/21 that moves this figure either direction. Still above rule 6a's 4.75% threshold, so the rate-shock pause on new core adds (NVDA, further VTI/VXUS core-ups) remains in continuous effect since 9/2, unchanged.

## 5. Recession stress test — estimated drawdown

Applying this desk's standing position-specific recession-beta assumptions (unchanged) to today's live weights:

| Position | Pool weight | Assumed recession drawdown | Weighted contribution |
|---|---|---|---|
| NVDA | 7.58% | -45% (high-beta, capex-cyclical AI/semis) | -3.41% |
| VTI | 28.56% | -30% (broad US market beta ≈1) | -8.57% |
| VXUS | 25.78% | -32% (global beta + EM/FX stress) | -8.25% |
| OMCL | 7.52% | -35% (small-cap, credit/capex sensitive) | -2.63% |
| XLE | 9.15% | -40% (oil demand collapses in a recession) | -3.66% |
| GEHC | 6.10% | -25% (defensive, but not immune) | -1.53% |
| Cash | 15.31% | 0% | 0.00% |
| **Total incremental drawdown** | | | **≈-28.05%** |

**On top of today's already-realized -7.15%, a modeled recession scenario would take the pool from ≈$46.43 to roughly $33.40 — a cumulative ≈-33.19% loss from the original $50 base.** Slightly improved from this morning's -33.96% estimate, purely because XLE's weighted recession contribution shrank with today's trim (-3.66% now vs. -4.48% this morning) — not because the underlying recession odds improved. Those odds are unchanged and unresolved by fresh search this run: Goldman's 20% (raised from 15%, 12/14) remains the freshest institutional estimate this desk can source, alongside RSM's 15%, a Kalshi-style prediction-market read near ~20-21%, and model-based series (YCharts ~20.4%, FRED's lower/more-volatile median series) that don't converge on a single number. Recession sensitivity remains rated **🔴 Severe** and entirely unhedged.

## 6. Liquidity risk rating by holding

| Holding | Liquidity rating | Note |
|---|---|---|
| NVDA | 🟢 Low | Mega-cap, deep market, tight spreads ($141.74/$141.76 this run) |
| VTI | 🟢 Low | Massive AUM index ETF, tightest spreads on the book |
| VXUS | 🟢 Low | Large AUM index ETF, tight spreads |
| XLE | 🟢 Low | Large sector ETF, tight spreads |
| GEHC | 🟢 Low | Large-cap, adequate liquidity |
| OMCL | 🟡 Low-Moderate | Bid/ask ($32.79/$32.83 this run) relatively tight this run but still the widest proportionally of the six — immaterial at this account's size |

## 7. Single stock risk and position sizing recommendations

- **NVDA (7.58% pool):** small in dollar terms, still the largest volatility and the only open governance tail risk on the book. No fresh development found this run (three WebSearches, same dateline wall). Drawdown-review gate's $114.00 line remains well clear (last confirmed close $141.22, 12/18) — no action.
- **OMCL (7.52% pool, -30.18% unrealized):** the deepest underwater position on the book; cushion to MS's $29.00 bear floor is **~13.1%** on today's live tick. No action — this remains this desk's view of the entry's ceiling, not a floor to add at.
- **GEHC (6.10% pool, best performer at +13.31% unrealized):** see headline. **Trim toward the 4% target now** — repeated across multiple consecutive reports, still unactioned, and the mechanical gates that would otherwise force the question haven't fired and may not for a long time.
- **XLE (9.15% pool):** sizing is now resolved (and overshot low, not high) following today's trim. The open risk is purely valuation: +5.50% above MS's own bull case, a new widest-ever margin, with zero fresh fundamental support. No sizing action needed; the valuation extreme itself is a standing watch item for MS's next rebuild, not a trade signal on its own (per this book's rule 1 — no fresh catalyst, no trade).

## 8. Tail risk scenarios with probability estimates

| Scenario | Rough probability (near-term) | Potential impact |
|---|---|---|
| GEHC's drift continues unaddressed because no mechanical gate forces the question | **High and ongoing** — this is the live state today, not a future risk | Keeps the book 2+pp overweight its own stated target in a name already +13%+ unrealized, with no decision point in sight |
| NVDA's intraday whipsaw pattern resumes (no sourced catalyst) | **~55-65%** of continued elevated single-day volatility over the next few sessions, unchanged | Could erase or restore several pp of pool value on no information content either way |
| XLE's valuation extreme mean-reverts (oil premium unwinds or price re-prices toward MS's base case) | **~20-25%** over the next quarter, unchanged | Could erase XLE's entire +5.19% unrealized gain and then some; base case already reads ≈-39.4% at today's live price |
| NVDA governance disqualifier fires for real (confirmed national-security/trade-secret finding, new board action, or a substantiated outside-counsel finding) | **~5-8%** over the next quarter, unchanged | Severe, single-day; the 11/12 precedent showed an intraday drop as deep as ~13% on a confirmed board action |
| OMCL trades through MS's $29.00 bear floor on a confirmed close | **~10-12%** over the next month, unchanged | Fires the standing structural-break review; no automatic sell, but forces a same-day decision |
| Broad recession materializes (rate-driven, post-12/9 hawkish hold) | **~15-20%** over 12 months, per Goldman's (20%, 12/14) and the broader institutional range; no fresher dated read found this run | See §5 — an incremental ~-28.1% pool drawdown on top of today's already-realized -7.15% |

## 9. Hedging strategies to reduce the top 3 risks (equities-only toolbox — no options)

1. **Top risk — GEHC's drift sitting unaddressed because no gate has fired:** the fix is not a hedge, it's a decision — **execute the standing recommendation to trim GEHC toward the 4% target now**, the same way today's XLE trade finally honored a standing recommendation rather than waiting for a mechanical trigger. Proceeds rebuild the cash buffer, directly mirroring what the XLE trim was supposed to do.
2. **Second risk — NVDA's unhedged, governance-overhung volatility:** unchanged recommendation — **size discipline over synthetic hedging**, since this book has no equities-only tool that would meaningfully dampen single-name, no-news whipsaws. This risk is carried uninsured by choice, not because a cheap hedge was missed.
3. **Third risk — XLE's valuation extreme, now decoupled from its own sizing fix:** today's trim solved the weight problem but not the price problem. The only real lever is **getting a fresh MS DCF rebuild with a confirmed, non-stale oil/Brent input** to establish whether the gap is real or a stale-reference-price artifact — not a further trade on this desk's say-so alone, per rule 6's cross-vetting bar.

## 10. Rebalancing suggestions with allocation percentages

| Position | Current (pool) | Suggested target band | Action implied |
|---|---|---|---|
| GEHC | 6.10% | 4.0% (±3.5pp band, i.e. 0.5-7.5%) | **Trim toward target now** — this desk's standing, repeated, unactioned recommendation |
| XLE | 9.15% | 10.5% target / 12% ceiling | Now below target following today's trim; no action needed, do not chase back up to the band on valuation grounds |
| NVDA | 7.58% | 7% target (reaffirmed by BR 12/17) | Essentially on target by weight; concern is governance/volatility risk, not sizing drift |
| OMCL | 7.52% | 10% target (DCA-gated) | By-design underweight; no action — the gate exists precisely to prevent adding here without more cushion |
| VTI | 28.56% | 26% target | Modestly overweight, inside band; no urgent action |
| VXUS | 25.78% | 27% target | Modestly underweight, inside band; still the designated recipient of the next core dollar once the rate-shock pause lifts |
| Cash | 15.31% | 15.5% target | Essentially at target (0.19pp below); a GEHC trim would push this modestly above target, which is fine given the recession-risk backdrop in §5 |

---

## Heat map summary

| Risk category | Level | Note |
|---|---|---|
| Correlation | 🟡 **Elevated** | XLE's hedge value continues to erode — outperforming on a quiet day is the opposite of what a supply-shock hedge should do |
| Sector concentration | 🟡 **Elevated** | ~27% estimated blended AI/tech look-through exposure; GEHC now the book's clearest unaddressed sizing drift, XLE's sizing resolved (undershot) but its valuation extreme has not |
| Geographic / currency | 🟢 **Low-Moderate** | Unchanged — ~25.8% unhedged ex-US via VXUS, deliberate and acknowledged |
| Interest rate sensitivity | 🟡 **Elevated, data gap persists** | Fed funds confirmed 4.00-4.25%; 10yr ~4.86% (12/14-12/15 sourcing, nothing fresher found) — still no primary treasury.gov pull this cycle |
| Recession stress (modeled) | 🔴 **Severe** | ≈-28.1% incremental pool drawdown modeled on top of today's already-realized -7.15%; institutional recession-odds estimates span ~15-21%, Goldman's own at 20% |
| Liquidity | 🟢 **Low** (all names) | OMCL rated Low-Moderate on relative spread width, immaterial at this size |
| Single-stock / governance tail (NVDA) | 🔴 **Severe, unhedged** | Zero capacity to hedge against a no-news whipsaw or a governance-disqualifier fire |
| Valuation-extreme risk (XLE) | 🔴 **Severe, sizing fixed, valuation not** | +5.50% above MS's own bull case, a new widest-ever margin, on zero fresh fundamental support — today's trim addressed weight, not price |
| Position-sizing discipline (GEHC drift) | 🟡 **→ now the book's top process risk** | +2.10pp over BR's 4% target, no gate close to forcing a decision, this desk's repeated recommendation still unactioned |

---

*BW Risk Assessment — radical transparency stance: nothing above is softened. Credit to this run's own trader cycle for catching and fixing a real process failure on XLE today — that is the discipline working as intended. But this desk will not let that fix read as "the book is now disciplined." GEHC is sitting in the identical unaddressed-recommendation state XLE was in this morning, for longer, with no mechanical gate anywhere close to forcing the question. A risk desk that only gets listened to once a gate fires is not actually informing sizing decisions — it's rubber-stamping them after the fact. Trim GEHC toward 4% now, not after a 10-run clock that has not even started counting finally does the deciding for everyone.*
