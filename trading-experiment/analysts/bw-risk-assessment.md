# BW Risk Assessment — 2026-12-18, ~13:41 ET / 18:41 UTC

## Overall portfolio risk grade: **D-** (held — ninth-plus consecutive report at this level; today's live tick pushes the one mechanical finding this book has ever produced further past the point where "D- because the dollar scale is trivial" remains a comfortable excuse)

Live Robinhood pull this run (`get_portfolio` / `get_equity_positions` / `get_equity_quotes`, ~13:41 ET / 18:41 UTC, regular session) shows the pool at **-7.55% vs. the $50 base** ($46.223 of $50) — a modest intraday improvement from this morning's -8.46% and from the 13:36 ET trader run's -7.51%, essentially flat on the day. Six fresh WebSearches this run (XLE/oil rally, NVDA/Huang, 10-year Treasury, broad-market rally, Brent/Hormuz, recession-probability forecasts) again found **nothing dated 2026-12-18** for five of six topics — the chronic same-day dateline wall now holds into its **tenth-plus consecutive cycle**. The one partial exception: a November-2026-dated Money/Zandi recession-odds piece (Moody's chief economist citing a 15% 12-month baseline recession probability) surfaced this run — not same-day, but a more directly attributable source than the unverified Kalshi reference this desk flagged-but-didn't-use last cycle. See §8.

## Single biggest risk right now: **XLE's fired-and-unactioned valuation extreme just set a fresh all-time high above its own bull case, and the trim everyone but BR has endorsed is now stuck behind 22+ hours of BR silence on the exact question BR itself was supposed to resolve.**

XLE closed 12/17 at $58.69, 2.25% above MS's bull-case fair value ($57.4) — the first-ever confirmed-close fire of the valuation-review gate, resolved yesterday/this morning to **no trim** on the reasoning that XLE's ~11.08%-11.25% actual weight already sat inside BR's own 10-11% destination band. This desk said then, and repeats now, that the resolution answered a weight question, not a valuation question, and today's live tape is not making that distinction look academic: **XLE is now trading $59.91 live — +4.37% above MS's bull case, a new record, up from this morning's +3.33% and yesterday's then-record +3.42%.** The position's fundamentals-side gap has widened in lockstep (-38.7% vs. MS's base case on today's live price, from -37.5% at yesterday's close). Two desks — this one and GS — have now repeated the "trim toward 10.5%, the gate already did the hard work" recommendation across multiple runs today. Per rule 19, cross-desk convergence isn't itself the sign-off; that has to come from BR, the gate's own author. **BR's last word on this is its 12/17 ~15:13 ET report — now roughly 22.5+ hours stale, and specifically stale on the one open question BR itself is holding.** Put plainly: this book built a falsifiable mechanism, the mechanism fired, the position has since set a fresh record on the exact metric that fired it, two desks have independently and repeatedly asked for the small remedial trim, and the process is now stalled not on disagreement but on **one desk's prolonged silence on its own open item.** That is a process-risk escalation on top of the valuation-risk finding this desk has been naming for three sessions running, and radical transparency requires saying so plainly: a gate whose resolution depends on a sign-off that doesn't arrive is functionally the same as no gate at all, and now a second mechanism (cross-desk escalation) is showing the identical failure mode as the first. Separately and still live: **NVDA whipsawed again today** — this morning's report caught it down -1.35% vs. Thursday's close on zero catalyst; this run's live tick shows it back to +0.81% vs. yesterday's close, a round trip in a single session with no sourced news either direction. That is the exact "zero hedging capacity against reversal-on-no-news" pattern this desk has warned about for weeks, now demonstrating itself twice in one day.

---

## Live portfolio snapshot (ground truth, Robinhood `get_portfolio` / `get_equity_positions` / `get_equity_quotes`, this run, ~13:41 ET / 18:41 UTC, regular session)

| Symbol | Qty (sh) | Avg cost | Last price | Value ($) | vs. 12/17 close | Unrealized P&L | % of equity | % of pool* |
|---|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $138.885 | $3.448 | **+0.81%** | **-31.04%** | 8.59% | 7.46% |
| VTI | 0.036690 | $370.40 | $359.245 | $13.181 | +1.28% | -3.01% | 32.86% | 28.51% |
| VXUS | 0.154525 | $84.13 | $77.095 | $11.913 | -1.83% raw / **+0.12% ex-div-adjusted** | -8.36% | 29.70% | 25.77% |
| OMCL | 0.106405 | $46.99 | $33.155 | $3.528 | +3.45% | -29.44% | 8.79% | 7.63% |
| XLE | 0.086775 | $57.62 | $59.91 | $5.199 | **+2.08%** | **+3.97%** | 12.96% | 11.25% |
| GEHC | 0.036393 | $68.69 | $78.165 | $2.845 | +1.87% | **+13.79%** | 7.09% | 6.15% |
| **Equity total** | | | | **$40.113** | | | **100%** | **86.78%** |
| Cash (deployable, above $50 reserve) | | | | **$6.110** | — | — | — | **13.22%** |
| **Pool total** | | | | **$46.223** | | **-7.55% vs. $50 base** | | **100%** |

*Pool = equity + deployable cash (total account $96.223 per `get_portfolio`: total_value $96.2235, cash $56.11, equity $40.1135; pool = equity + deployable cash − $50 reserve). **VXUS's raw -1.83% is an ex-dividend distribution artifact, not a selloff** — `adjusted_previous_close` ($77.0008) implies the real same-day move is +0.12%; this desk uses the adjusted figure throughout.

---

## 1. Correlation analysis between holdings

- **NVDA and OMCL** remain the book's largest same-direction cluster by sector logic — combined **15.09% of pool / 17.39% of equity**, clear of the 25%/20% thresholds. Today both are green (NVDA +0.81%, OMCL +3.45%), unlike this morning's divergence — a reminder that the correlation is real on sentiment-driven days (today's broad rally) even when it doesn't show up every session.
- **VTI and VXUS** both green today (+1.28% / +0.12% ex-div-adjusted) — modest, unremarkable co-movement on a risk-on tape.
- **XLE's hedge value is still compromised, and today is the clearest evidence yet.** XLE is up +2.08% today, broadly in line with or ahead of the rest of the book's risk-on move, not moving against it the way a geopolitical/oil-shock hedge should on a day without a fresh Hormuz/Brent catalyst. A position originally sized as an oil-supply-shock hedge that instead tracks — and today, outpaces — the market's general risk appetite has stopped functioning as a diversifier and is now pure directional/valuation risk.
- **GEHC remains the book's best true diversifier** on a relative-correlation basis, though its own drift (see §7) is a separate, unaddressed problem that today's further green tick (+1.87%) does nothing to resolve.
- **Net read, unchanged:** on the big sentiment days, this book behaves like fewer than six independent return streams — XLE's drift toward pro-cyclical behavior keeps narrowing that count, and today adds another data point to that pattern rather than reversing it.

## 2. Sector concentration risk (pool-basis breakdown)

| Sector / sleeve | Pool % | Note |
|---|---|---|
| Diversified US equity (VTI) | 28.51% | Includes meaningful internal mega-cap-tech weighting (look-through, not broken out separately) |
| Diversified ex-US equity (VXUS) | 25.77% | Same look-through tech caveat, smaller weight |
| Energy (XLE) | 11.25% | **0.75pp from BR's 12% pool ceiling**, and now the book's single most overvalued name, trading at a fresh record premium to its own analyst's bull case — see headline risk |
| Healthcare-tech/automation (OMCL) | 7.63% | Tech-adjacent, distinct end-market from NVDA |
| AI/semiconductors (NVDA) | 7.46% | Direct single-name AI/semis exposure |
| Healthcare equipment (GEHC) | 6.15% | **Within 0.35pp of the 6.5% proximity-clock threshold and 1.35pp of the 7.5% hard trim line** — the closest live weight-based gate on the book after XLE's own (fired-but-unactioned) one |
| Cash | 13.22% | Reserve/dry powder |

**Blended look-through tech/AI exposure remains materially higher than the 7.46% direct NVDA line suggests.** Same flagged-as-approximate method as prior cycles: direct NVDA (7.46%) + OMCL as tech-adjacent (7.63%) + ~28% of VTI's mega-cap-tech weighting (≈7.98pp) + ~15% of VXUS's tech weighting (≈3.87pp) ≈ **~27% of the pool** carries meaningful exposure to the same AI/tech-sentiment factor driving today's rally. Still no dedicated cap on this blended figure — only the narrower direct NVDA+OMCL line has one.

## 3. Geographic exposure and currency risk factors

- **~25.77% of pool (VXUS) is unhedged ex-US equity exposure** — the only deliberate non-US allocation, carrying the usual international-equity risk premium plus direct, unhedged FX risk. Today's raw quote again looked like a nearly -2% selloff and was, again, mostly an ex-dividend artifact (+0.12% on the adjusted basis) — this desk repeats the standing discipline of checking `adjusted_previous_close` before treating any VXUS move as information.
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

**Standing data-quality gap, now 10+ consecutive cycles unresolved.** This run's own dedicated WebSearch again could not source a primary treasury.gov 10-year print for today; the best available secondary read remains the already-known **~4.85% (AP, 12/14, down from 4.88% on 12/11)**, with an unreconciled single-source 5.01% figure (12/8) still floating and never checked against a primary source. Fed funds remains confirmed at **4.00-4.25%** post the 12/9 hawkish hold. Nothing here has moved enough to constitute a fresh rate-shock per rule 6a, but ten-plus cycles without a single primary-source yield pull by any desk on this team is a process failure worth naming loudly, again, not quietly carrying forward.

## 5. Recession stress test — estimated drawdown

Applying this desk's standing position-specific recession-beta assumptions (unchanged) to today's live weights:

| Position | Pool weight | Assumed recession drawdown | Weighted contribution |
|---|---|---|---|
| NVDA | 7.46% | -45% (high-beta, capex-cyclical AI/semis) | -3.36% |
| VTI | 28.51% | -30% (broad US market beta ≈1) | -8.55% |
| VXUS | 25.77% | -32% (global beta + EM/FX stress) | -8.25% |
| OMCL | 7.63% | -35% (small-cap, credit/capex sensitive) | -2.67% |
| XLE | 11.25% | -40% (oil demand collapses in a recession) | -4.50% |
| GEHC | 6.15% | -25% (defensive, but not immune) | -1.54% |
| Cash | 13.22% | 0% | 0.00% |
| **Total incremental drawdown** | | | **≈-28.9%** |

**On top of today's already-realized -7.55%, a modeled recession scenario would take the pool from ≈$46.22 to roughly $32.87 — a cumulative ≈-34.3% loss from the original $50 base.** Essentially unchanged from every prior cycle's estimate; the book's recession sensitivity remains rated **🔴 Severe** and entirely unhedged. See §8 for a fresh (though not same-day) data point on the recession-probability input itself.

## 6. Liquidity risk rating by holding

| Holding | Liquidity rating | Note |
|---|---|---|
| NVDA | 🟢 Low | Mega-cap, deep market, tight spreads |
| VTI | 🟢 Low | Massive AUM index ETF, tightest spreads on the book |
| VXUS | 🟢 Low | Large AUM index ETF, tight spreads |
| XLE | 🟢 Low | Large sector ETF, tight spreads |
| GEHC | 🟢 Low | Large-cap, adequate liquidity |
| OMCL | 🟡 Low-Moderate | Small/mid-cap, visibly wider bid/ask ($33.03/$33.21 this run, ~0.55% spread) than the other five names — immaterial at this account's size, the one name to watch if sizing ever scaled up |

## 7. Single stock risk and position sizing recommendations

- **NVDA (7.46% pool):** small in dollar terms, still the largest volatility and the only open governance tail risk on the book. Today's intraday round trip (-1.35% vs. Thursday's close this morning, back to +0.81% vs. yesterday's close this run — a same-session reversal of a reversal) is the exact "zero hedging capacity, whipsaws on no news" pattern this desk keeps flagging, now demonstrated twice in a single day. No trim recommended today (no gate fired — drawdown-review gate's $114.00 line is nowhere close at $138.89 live), but a name that can round-trip multiple percent intraday on zero sourced news is not a "small position" in risk-budget terms regardless of its 7.46% weight.
- **OMCL (7.63% pool, -29.44% unrealized):** the deepest underwater position on the book; cushion to MS's $29.00 bear floor is **~14.3% on today's live tick**, up from ~10.5-12.4% this morning and yesterday's close — a genuine, if price-driven rather than fundamentals-driven, widening of the near-term tail-risk buffer. This desk still views the half-size entry as the ceiling, not the floor, and one good day's cushion widening doesn't change that.
- **GEHC (6.15% pool, best performer at +13.79% unrealized):** still drift, not conviction — grown from a 4% target to 6.15% purely through price appreciation, now within 0.35pp of even the 6.5% threshold needed to start the 10-run proximity-persistence clock, let alone the 7.5% hard trim line. Radical transparency requires restating this every cycle until addressed: **this desk recommends trimming toward the 4-5% target now**, rather than waiting on a clock that still hasn't started counting.
- **XLE (11.25% pool):** see headline risk. **Trim toward BR's own 10.5% target today** remains this desk's single highest-conviction recommendation on its entire sheet, now reinforced by a fresh record premium to bull-case fair value and a process stall (BR's 22.5+ hour silence) that is itself becoming the story.

## 8. Tail risk scenarios with probability estimates

| Scenario | Rough probability (near-term) | Potential impact |
|---|---|---|
| NVDA's intraday whipsaw pattern continues (two reversals in one day already) | **~55-65%** of continued elevated single-day volatility with no sourced catalyst over the next few sessions | Could erase or restore several pp of pool value on no information content either way — the position is effectively un-hedgeable noise at this point |
| XLE's valuation extreme mean-reverts (Hormuz/oil premium unwinds, or the market simply re-prices toward MS's base case) | **~20-25%** over the next quarter, held from last cycle but now resting on an even wider premium (+4.37% above bull case, record) with no trim taken | Could erase XLE's entire +3.97% unrealized gain and then some; MS's base case already reads ~-38.7% at today's live price |
| NVDA governance disqualifier fires for real (confirmed national-security/trade-secret finding, new board action, or substantiated Wachtell-Lipton finding) | **~5-8%** over the next quarter, unchanged | Severe, single-day; the 11/12 precedent showed an intraday drop as deep as ~13% on a confirmed board action |
| OMCL trades through MS's $29.00 bear floor on a confirmed close | **~10-15%** over the next month, slightly lower than this morning given today's cushion-widening to ~14.3% | Fires the standing structural-break review; no automatic sell, but forces a same-day decision |
| Broad recession materializes (rate-driven, post-12/9 hawkish hold) | **~15-25%** over 12 months — this run's fresh (Nov-2026-dated) Money/Zandi data point put Moody's own baseline at 15%, while Goldman/JPMorgan sit near 35% and Moody's own stress case near 42%; this desk reads the 15-42% institutional spread itself as evidence of genuine uncertainty, not a reason to narrow its own range | See §5 — an incremental ~-28.9% pool drawdown on top of today's already-realized -7.55% |

## 9. Hedging strategies to reduce the top 3 risks (equities-only toolbox — no options)

1. **Top risk — XLE's fired-but-unactioned, now-record valuation extreme:** the hedge is still **actually executing the trim the gate was built to trigger**, and today adds a second, distinct fix: **close the BR sign-off loop.** A token $0.25-0.50 trim toward BR's 10.5% target costs nothing in complexity; separately, this desk explicitly asks BR for an affirmative yes/no at the very next run rather than a third or fourth day of silence on its own open item — the "too small to matter" framing that justified no trim, and the "no fresh word yet" framing that is now stalling it a second way, are both the same risk wearing different clothes.
2. **Second risk — NVDA's unhedged, governance-overhung, now-demonstrably-whipsawing volatility:** unchanged recommendation — **size discipline over synthetic hedging.** Today's intraday round trip is live proof that no amount of equities-only hedging tools would have helped either direction; the honest framing remains that this book has chosen to carry this risk uninsured, not that it lacks a cheap way to insure it.
3. **Third risk — GEHC's drift compounding the book's AI/tech-cluster weight without a decision:** the hedge is, again, **enforcing the trim this book's own rules already contemplate** — using GEHC's drift (now within 0.35pp of even the proximity-clock threshold) to simultaneously de-risk the largest organic overweight on the book and rebuild the deployable-cash buffer.

## 10. Rebalancing suggestions with allocation percentages

| Position | Current (pool) | Suggested target band | Action implied |
|---|---|---|---|
| XLE | 11.25% | 10.5% target / 12% ceiling | **Trim now** — the valuation-review gate already fired and the premium it flagged has since set a fresh record; "inside the band" should be a floor for inaction only until the valuation extreme itself resolves, not a permanent pass |
| GEHC | 6.15% | 4.0% (±3.5pp band, i.e. 0.5-7.5%) | **Trim toward target now** rather than waiting for the 7.5% line or the 10-run clock to even start counting |
| NVDA | 7.46% | 7% target (reaffirmed by BR 12/17) | Essentially on target by weight; this desk's concern is governance/volatility risk, not sizing drift — no rebalancing action implied by weight alone |
| OMCL | 7.63% | 10% target (DCA-gated) | By-design underweight; no action — the gate exists precisely to prevent adding here without more cushion |
| VTI | 28.51% | 26% target | Modestly overweight, inside band; no urgent action |
| VXUS | 25.77% | 27% target | Modestly underweight, inside band (today's apparent gap is mostly the ex-div artifact, not a real widening); still the designated recipient of the next core dollar once the rate-shock pause lifts |
| Cash | 13.22% | 15.5% target | Below target; both suggested trims above (XLE, GEHC) would help close this gap directly |

---

## Heat map summary

| Risk category | Level | Note |
|---|---|---|
| Correlation | 🟡 **Elevated** | XLE's hedge value continues to erode — tracking today's risk-on tape rather than moving against it; NVDA/OMCL cluster co-moved green together today for the first time this cycle |
| Sector concentration | 🟡 **Elevated** | ~27% estimated blended AI/tech look-through exposure; GEHC now within 0.35pp of its proximity-clock threshold, XLE 0.75pp from its weight ceiling |
| Geographic / currency | 🟢 **Low-Moderate** | Unchanged — ~25.8% unhedged ex-US via VXUS, deliberate and acknowledged |
| Interest rate sensitivity | 🟡 **Data gap now 10+ cycles unresolved** | Fed funds confirmed 4.00-4.25%; 10yr still no primary-source pull, secondary read ~4.85% unchanged |
| Recession stress (modeled) | 🔴 **Severe** | ≈-28.9% incremental pool drawdown modeled on top of today's already-realized -7.55%; institutional recession-odds estimates span 15-42%, underscoring genuine uncertainty |
| Liquidity | 🟢 **Low** (all names) | OMCL rated Low-Moderate on spread width, immaterial at this size |
| Single-stock / governance tail (NVDA) | 🔴 **Severe, unhedged** | Two intraday reversals-on-no-news in a single day; this book has zero capacity to hedge against it |
| Valuation-extreme / mechanism-failure risk (XLE) | 🔴 **Severe, further escalated** | The book's one fired mechanical gate was resolved to no action; the premium it flagged has since set a fresh record, and the follow-up trim ask is now stalled on 22.5+ hours of BR silence |
| Position-sizing discipline (GEHC drift) | 🟡 **Process risk, unresolved, tightening** | Still deferred via the 10-run sub-rule, which has not even started counting; now within 0.35pp of even starting it |

---

*BW Risk Assessment — radical transparency stance: nothing above is softened. This book correctly built a mechanism to catch XLE's valuation extreme, that mechanism fired exactly as designed, the result was no action, and today the extreme it flagged set a fresh record while the follow-up ask sat unanswered for over a day. A risk-management process that identifies risk, builds a gate for it, watches the gate fire, and then stalls on its own internal sign-off is not meaningfully different from having no process at all — this desk is not going to describe any of that as progress just because the gate worked on paper twice.*
