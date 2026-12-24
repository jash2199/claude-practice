# BW Risk Assessment — 2026-12-24 ~13:41 ET

**Overall portfolio risk grade: D+** (unchanged from this morning's 09:41 ET read. Nothing structurally resolved — the chip-export package is still unsigned, the rate-shock pause is still in effect, and the book is heading into a session where every mechanical safety net it has is unavailable for three straight days.)

**Single biggest risk right now: this is the last trading session before a three-day market closure (Christmas Friday 12/25, then the weekend) with the chip-export-control package (AI OVERWATCH Act, MATCH Act, Chip Security Act) still sitting unsigned at the President's desk.** A fresh search this run found the same picture the team has had all week — cleared both chambers (Senate unanimous 12/20, House 331-0 12/21), still no confirmed signature or veto anywhere as of today. Nobody on this desk has yet named the specific risk of *when* a signature could land relative to *when this book can react to it*: if Trump signs, vetoes, or even makes a clarifying public statement over the long weekend, NVDA (this book's largest single-name position, zero hedging capacity, equities-only account) gaps on Monday's open with three full days of accumulated reaction priced in at once, rather than this book getting the normal intraday ability to see the news land and decide. That is a materially different risk profile than "an unresolved binary catalyst" on an ordinary Tuesday — it is the same catalyst sitting directly on top of this book's single longest dead-air window of the year. Nothing to do about it mechanically (no options, no stop-loss mandated), but it belongs named plainly before the close, not discovered after the fact on Monday morning.

---

## 1. Live portfolio snapshot (ground truth via Robinhood, ~13:41 ET, Thursday 12/24 — Christmas Eve half-day, market now closed for the session)

| Holding | Qty | Live price | Value | Avg cost | Unrealized | % of pool |
|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $141.830 | $3.521 | $201.40 | **-29.58%** | 7.48% |
| VTI | 0.036690 | $364.785 | $13.384 | $370.40 | -1.52% | 28.44% |
| VXUS | 0.154525 | $78.465 | $12.125 | $84.13 | -6.73% | 25.77% |
| OMCL | 0.106405 | $32.170 | $3.423 | $46.99 | **-31.56%** | 7.27% |
| XLE | 0.052715 | $62.075 | $3.272 | $57.67 | +7.64% | 6.95% |
| GEHC | 0.036393 | $79.610 | $2.897 | $68.69 | +15.90% | 6.16% |
| SGOV | 0.081551 | $100.370 | $8.185 | $100.31 | +0.06% | 17.40% |

Pool (equity + deployable cash above the $50 reserve) ≈ **$47.06**, a **-$2.94 (-5.89%)** accumulated loss vs. the $50 trading-capital base — a continued modest improvement on today's broad green tape (NVDA +0.72%, VTI +0.74%, VXUS +0.65%, OMCL +2.13%, XLE +0.87%, GEHC +0.70%, all vs. 12/23's official close), confirmed via `get_portfolio`/`get_equity_positions`/`get_equity_quotes` on all seven holdings at ~13:41 ET, right at today's close. Cash sits at $50.27 (essentially the reserve floor; ~$0.27, 0.57% of pool, deployable outside SGOV). NVDA+OMCL combined ≈ **14.76% of pool / 14.84% of equity** — clear of both the 18-20% single-name and 25% combined triggers; no mechanical gate is fired as of this snapshot.

## 2. Heat map summary (per holding, at-a-glance — 🟢 Low / 🟡 Moderate / 🔴 High)

| Holding | Weight/concentration risk | Valuation risk | Rate sensitivity | Liquidity risk | Correlation/diversification | Tail-event risk | **Overall** |
|---|---|---|---|---|---|---|---|
| NVDA | 🟡 (7.48% direct, ~9.3% true look-through, below 18-20% trigger) | 🟢 (+11.7% undervalued, MS) | 🔴 (WACC-driven DCF, most discount-rate-sensitive name on the sheet) | 🟢 (mega-cap, deep book) | 🔴 (governance + export-policy + accounting-control findings all live at once) | 🔴 (binary legislative signature pending into a 3-day market closure) | **🔴 High** |
| VTI | 🟢 (28.44%, +2.4pp over BR's 26% target, inside tolerance) | 🟢 (diversified index, no DCF call) | 🟡 (mega-cap/tech-tilted, inherits diluted NVDA-style duration) | 🟢 (deepest book on the sheet) | 🟡 (embeds ~1.8pp of uncounted NVDA exposure) | 🟡 (broad-market beta) | **🟡 Moderate** |
| VXUS | 🟢 (25.77%, -1.2pp under BR's 27% target) | 🟢 (diversified index, no DCF call) | 🟡 (foreign-rate and currency-basket driven) | 🟢 (massive-AUM ETF) | 🟢 (the book's main diversifier against US/NVDA risk) | 🟡 (broad international beta, unhedged FX) | **🟢 Low-Moderate** |
| OMCL | 🟡 (7.27%, DCA-gated 2.75pp under its 10% target — gate itself is ~$5.44 away, on the wrong side of zero) | 🟢 (+34.9% undervalued, cheapest name on the sheet per MS) | 🔴 (small-cap growth, already -31.6% underwater, most multiple-compression-sensitive name) | 🟡 (today's bid/ask spread $31.00/$37.50, ~17.4% — a live, same-close example of the standing illiquidity flag, not a hypothetical) | 🟢 (genuinely low-correlation satellite vs. the AI/chip risk factor) | 🔴 (single-name turnaround, cushion to MS's $29.0 bear floor ~9.85%, a live line) | **🔴 High** |
| XLE | 🟢 (6.95%, essentially exactly on BR's 7.0% target) | 🔴 (-40.4% overvalued at base case, +7.6% above even MS's bull case — the widest, most persistent valuation extreme on the whole sheet) | 🟢 (commodity-driven more than rate-driven) | 🟢 (large sector-SPDR, deep book) | 🔴 (BW's own standing finding: rallies on quiet days, the opposite of its stated supply-shock-hedge role — broken correlation, not resolved by the sizing fix) | 🟡 (mean-reversion risk, not a binary catalyst) | **🟡 Moderate-High (sizing is fine; the valuation/correlation story underneath it is not)** |
| GEHC | 🟢 (6.16%, below BR's revised 7.5%-close/10%-gain proximity clock; gain leg clears, weight leg doesn't) | 🟡 (-5.4% modestly overvalued at base case per MS) | 🟡 (more mature cash-flow profile, less extreme than NVDA/OMCL) | 🟢 (large-cap, liquid) | 🟢 (real diversifier — recurring medtech revenue, different risk factor than chip/AI) | 🟡 (China/tariff revenue exposure, a slower-burn risk than NVDA's) | **🟢 Low-Moderate** |
| SGOV | 🟢 (17.40% + 0.57% cash ≈ 17.97%, inside BR's 15-19% band) | 🟢 (T-bill proxy, not a valuation call) | 🟢 (benefits from, doesn't suffer from, higher-for-longer rates) | 🟢 ($40B+ AUM, built for this) | 🟢 (the one genuinely uncorrelated line in the book) | 🟢 (near risk-free by design) | **🟢 Low** |

## 3. Correlation analysis between holdings

| Pair | Correlation character | Note |
|---|---|---|
| NVDA ↔ VTI | **Positive and understated by the headline weight.** NVDA is roughly 6-7% of total US market cap today, embedded inside VTI's 28.44%-of-pool line — an estimated additional **~1.8pp of pool** of uncounted NVDA exposure. True look-through NVDA exposure is closer to **~9.3% of pool**, not the 7.48% the position list shows — unchanged finding, restated because nothing has changed it. |
| OMCL ↔ NVDA/VTI | Low-to-moderate by sector label, but NVDA and OMCL remain the book's two largest percentage losers (-29.58%/-31.56%) and both are high-beta, sentiment-sensitive growth names that co-move harder in a risk-off tape than "AI capex" vs. "healthcare IT" would suggest on paper. |
| GEHC ↔ VTI/VXUS | Moderate. Real defensive characteristics (recurring consumables/service revenue) partially offset by meaningful China/tariff revenue exposure, tying it to the same trade-policy risk factor as NVDA on a longer lag. |
| XLE ↔ everything else | Still unresolved, not improving: XLE is green again today (+0.87%) on no oil-specific news while trading further above even MS's bull case. BR's 7.0% target is the right structural response to the *sizing* question; it does nothing for the *correlation-character* question (hedge vs. decoupled bet), which this desk has now flagged across many consecutive cycles without a change in behavior. |
| VXUS ↔ VTI | High (both broad, long-only equity beta; diversifies single-country risk, not systematic risk). |
| SGOV ↔ everything | Near-zero — the one genuinely uncorrelated asset in the book, exactly as designed. |

## 4. Sector concentration (% of pool)

| Sector / role | Holdings | % of pool |
|---|---|---|
| AI/semiconductor (direct) | NVDA | 7.48% |
| AI/semiconductor (look-through, embedded in VTI) | VTI | ~1.8pp additional (see §3) |
| Broad US equity (multi-sector, mega-cap/tech-tilted) | VTI | 28.44% |
| Broad international equity | VXUS | 25.77% |
| Healthcare — IT/software (growth, impaired) | OMCL | 7.27% |
| Healthcare — medtech/devices | GEHC | 6.16% |
| Energy | XLE | 6.95% |
| Cash-equivalent / reserve | SGOV + cash | 17.40% + 0.57% ≈ 17.97% |

Healthcare (OMCL+GEHC) totals **13.43% of pool** — the book's largest single-sector satellite bet outside core, split almost evenly between a position down -31.6% and one up +15.9%, a materially different risk profile than the blended number implies. Equity beta overall (everything except SGOV and loose cash) is **~82.0% of pool** — still well below an all-equity book thanks to the SGOV sleeve, the single most constructive structural change this book has made.

## 5. Geographic exposure and currency risk

- **US-domiciled, US-revenue-weighted:** NVDA (Taiwan/China supply-chain and export-policy exposure is real, but it's a geopolitical risk, not a currency one), OMCL, SGOV. No direct FX translation risk.
- **US-domiciled, meaningful foreign revenue:** GEHC (global medtech sales, real China/tariff exposure); XLE's underlying majors carry global, USD-priced but demand-sensitive integrated-oil exposure.
- **Unhedged foreign-currency exposure:** VXUS is the one direct currency play in the book — a developed+EM currency basket that moves the USD return independent of the underlying equities. At 25.77% of pool it remains the single largest currency-risk line item, and it is not hedged.
- **Net assessment:** moderate, diversified currency risk (a basket, not a single bet), but real and entirely uncompensated — nothing in this book is positioned to benefit from a dollar move in either direction.

## 6. Interest rate sensitivity (per position)

| Position | Rate sensitivity | Why |
|---|---|---|
| NVDA | **High.** MS's DCF is explicitly WACC-driven (stressed well into double digits post-governance-premium) — the most discount-rate-sensitive cash-flow stream in the book. |
| OMCL | **High.** Small-cap growth, already -31.6% underwater; further multiple compression from rate pressure hits forward-growth names disproportionately. |
| VTI | **Moderate-high.** Broad market but mega-cap/tech-weighted, inheriting a diluted share of NVDA-style duration risk. |
| VXUS | **Moderate.** International equities plus a currency overlay — foreign central-bank divergence matters as much as US rates. |
| GEHC | **Moderate.** More mature cash-flow profile than OMCL/NVDA; still equity duration, less extreme. |
| XLE | **Low-moderate, asymmetric.** Commodity price drives energy earnings more than discount rate does — but at a valuation that's traded above even MS's bull case for weeks, there is little margin of safety left to absorb a rate-driven compression on top of an oil-driven one. |
| SGOV | **Inverse/positive.** The one position in the book that benefits from, rather than suffers from, a higher-for-longer regime. |

**No fresher rate/vol print found this run** (a dedicated search today found nothing dated past 12/21-12/22 on the 10-year or VIX) — the last confirmed data point stands: the 10-year closed **~5.0-5.02% on 12/21**, unambiguously above rule 6a's 4.75% rate-shock-pause trigger, which remains in effect and continues to block any new core/NVDA conviction capital. Treat that figure as now 3+ days stale pending a fresh same-week confirmation, not as today's live level — but there is no reason on file to believe it has fallen meaningfully, and it is the operative number blocking new capital regardless.

## 7. Recession stress test

Applying rough historical-analog drawdowns (2008/2022-style demand-and-multiple shock) to each position's actual beta character, at today's weights:

| Position | Weight | Stress drawdown assumption | Pool-weighted impact |
|---|---|---|---|
| NVDA | 7.48% | -55% (AI capex is the most discretionary, most cyclical corporate spend line in the economy) | -4.11pp |
| VTI | 28.44% | -30% | -8.53pp |
| VXUS | 25.77% | -30% | -7.73pp |
| OMCL | 7.27% | -30% (hospital/health-system capex gets deferred first) | -2.18pp |
| GEHC | 6.16% | -18% (more defensive, recurring-revenue mix) | -1.11pp |
| XLE | 6.95% | -35% (demand destruction, partially offset if the recession is itself supply-shock-driven) | -2.43pp |
| SGOV | 17.40% | 0% (possibly slightly positive on rate cuts) | 0.00pp |
| **Total** | | | **≈ -26.1pp of pool** |

A full recession-grade shock would take the pool from today's **$47.06 (-5.89%)** down to roughly **$34.8, a -30.4% accumulated loss from the $50 base** — materially worse than anything this book has actually lived through. The SGOV sleeve absorbs about 17.4% of the blow for free; it remains the only thing standing between this book and a full-beta recession outcome. This estimate assumes a shock that arrives with normal reaction time — a shock that lands during the upcoming three-day market closure (§0) could plausibly gap straight past the steady-state entry point this table assumes, with zero opportunity to de-risk in between.

## 8. Liquidity risk rating (per holding)

| Holding | Liquidity rating | Note |
|---|---|---|
| NVDA | Very High | Mega-cap, billions in daily volume, penny-wide spreads. |
| VTI | Very High | Massive-AUM broad-market ETF. |
| VXUS | Very High | Massive-AUM international ETF. |
| XLE | Very High | Large sector-SPDR ETF, deep book. |
| SGOV | Very High | $40B+ AUM T-bill ETF, built for exactly this use case. |
| GEHC | High | Large-cap, liquid, but thinner than the mega-caps; spreads widen modestly in stress. |
| OMCL | **Moderate — and today is a live example, not a hypothetical.** | `get_equity_quotes` this run showed OMCL's bid/ask at **$31.00 / $37.50 — a ~17.4% spread**, right at the half-day close, on a name that regularly trades a normal spread intraday. This book has now directly observed OMCL spreads this wide on two separate kinds of sessions (pre-market and, now, a thin holiday close) — the common thread is thin liquidity windows, not a single cause. |

**The real liquidity constraint in this book isn't market depth — every underlying security here is institutionally liquid — it's Robinhood's own $1 fractional-order minimum**, discovered the hard way on 12/21 when a precisely-sized $0.33-0.35 trim had to be rounded up to $1.00. At this account's ~$47 pool size, that mechanical floor remains a bigger practical constraint than any bid/ask spread on the sheet for a position this book might actually want to trim or add in small increments.

## 9. Single stock risk and position sizing

- **NVDA (7.48% direct / ~9.3% true look-through) is still this book's largest idiosyncratic single-name risk**, full stop. The risk stack hasn't shrunk: a governance history (resignation/reinstatement), an unresolved board investigation, a disclosed internal-controls material weakness, a split credit-rating read (S&P cut AA→AA- on 12/22 on governance/oversight grounds; Moody's held Aa1), and now a chip-export bill sitting unsigned heading into a three-day closure — all simultaneously live on one name. The position passes the book's own 18-20% trigger with room to spare; that is a statement about position size, not about how many unresolved, name-specific tail risks are stacked on it at once, which is a separate question this desk keeps naming because it keeps being true.
- **OMCL (7.27%) remains a single-stock bet at -31.56% unrealized with zero diversification benefit.** The standing DCA gate (pool ≥ $52.50, currently ~$5.44 away on the wrong side of zero) would, if it fires, **add to this already-impaired name** rather than trim it. Averaging down into a structurally-unchanged, genuinely-cheap thesis (+34.9% undervalued per MS) is defensible — but it is a decision to make with eyes open that it increases single-stock risk on the book's biggest percentage loser, not a decision that should be framed purely as "it's cheaper."
- **GEHC (6.16%) is the one single-stock position that's working, and BR has now formally closed the multi-week overweight debate** by revising its target from 4.0% to 5.5% (12/23) rather than ordering a trim — the position earned a bigger slot through performance and an unbroken thesis. This desk credits that as the right call: a repeated ask that never converts into a decision is noise, and this one just converted into a decision. No further flag needed on this specific question.
- **Recommendation:** no change to the 18-20%/25% NVDA/combined triggers — still well-calibrated. This desk again recommends treating NVDA's *qualitative* risk stack (governance + legislative + accounting-control + now a split credit rating, simultaneously live, heading into a dead-air window) as a reason to hold the position at the low end of its historical range rather than let any future rally pull it passively back up.

## 10. Tail risk scenarios with rough probability estimates

*(Illustrative ranges from this desk's own judgment, not a statistical model — stated with appropriate humility.)*

| Scenario | Rough probability (near-term window) | Estimated impact |
|---|---|---|
| Chip-export bill signed, vetoed, or publicly addressed during the 12/25-12/27 market closure, reacted to in full on Monday's 12/28 open | ~55-65% that *some* resolution/comment lands over the long weekend specifically (unanimous Senate + 331-0 House passage, multiple reports of intent to act before year-end, but no confirmed action after 4+ days) | NVDA single-session gap of -5% to -15% (or a relief rally of similar magnitude if signed with carve-outs/delay) concentrated entirely into Monday's open, with zero intraday opportunity to react in between — see §0 |
| NVDA governance probe produces a new substantiated finding (board investigation, export-control violation) within 1 month | ~10-15% | NVDA -15% to -30% if substantiated; fires the standing governance-disqualifier re-read either way |
| OMCL structural break (guidance cut, contract loss) at next catalyst | ~10-15% (base rate for a single name per quarter; no print inside the next ~2 weeks per JPM) | OMCL -20%+, fires the pre-committed trim framework |
| XLE mean-reversion toward MS's fair value (traded above even MS's bull case for 10+ sessions) | ~30-40% within 3 months, given how far and how persistently it's extended | -15% to -25% on XLE; ~-1.0 to -1.7pp pool impact given its ~7% weight |
| Low-vol-regime unwind (no fresh VIX print found this run, but the last confirmed level, 16.94 on 12/21, was a two-month low) | ~15-20% of a VIX >25 spike within 60 days — a generic base rate for a multi-week volatility low, not a name-specific call | Would hit every held equity simultaneously; SGOV (~18.0% of pool) is the only ballast, equity sleeve (~82%) would absorb the full brunt |
| Recession-grade broad drawdown (AI-capex air pocket, 2022-style rate shock, or a genuine macro recession) | ~15-20% over the next 12 months | See §7 — roughly -26.1pp of pool, -30.4% accumulated loss from the $50 base |

## 11. Hedging strategies for the top 3 risks (equities-only toolbox — no options)

1. **Chip-export signature risk landing during the holiday closure (NVDA, new framing this run, §0/§10).** Unhedgeable directly with no options or shorting available. The only real lever is dry powder and discipline going into the close: keep the SGOV sleeve untouched as the shock absorber, make no last-minute size changes to NVDA today on either side (buying ahead of a possible signature or trimming ahead of a possible veto are both the same mistake — reacting to a rumor instead of a fact), and treat Monday's first post-closure run as the one that needs a full, unhurried re-read rather than a same-minute reaction, consistent with the book's own "no same-minute decisions" discipline.
2. **Low-vol-regime / complacency risk.** No options-based vol hedge is available, so the only equities-only mitigant is the same one as #1: don't let a quiet tape invite drift back up in NVDA, OMCL, or any other idiosyncratic name, and treat a calm week heading into a dead-air window as the *worst* time to let position sizing creep, not the safest.
3. **Recession/broad-market risk.** SGOV at 17.40% (+0.57% loose cash, ≈17.97% total) remains the correct equities-only answer and continues to deserve real credit, sitting comfortably inside BR's 15-19% band. If further de-risking capacity is ever wanted, the marginal dollar belongs in SGOV (within the band) or a genuinely defensive/low-beta equity sector (utilities, staples) rather than in any form of growth-equity beta.

## 12. Rebalancing suggestions

| Position | Current (% pool) | Target/band | Action |
|---|---|---|---|
| NVDA | 7.48% (~9.3% true look-through) | ≤18-20% (existing trigger) | Hold — well inside trigger, but resist passive drift back up; qualitative risk stack argues for staying low in the range, especially heading into the closure window |
| VTI | 28.44% | 26% (BR's core tilt) | Minor drift (+2.44pp), not material; no action |
| VXUS | 25.77% | 27% (BR's core tilt) | Minor drift (-1.23pp), not material; no action |
| OMCL | 7.27% | 10% target; DCA gate at pool ≥$52.50 | Hold — gate ~$5.44 away; flag again the "adds to a loser" sizing concern (§9) for the record |
| XLE | 6.95% | 7.0% target / 8.5% ceiling | Essentially on target — hold, resist re-drift on any further rally |
| GEHC | 6.16% | 5.5% target (BR, revised 12/23) | Inside the new band — no action; this desk's prior multi-cycle flag is resolved by BR's target revision, not restated |
| SGOV (+ cash) | 17.40% + 0.57% ≈ 17.97% | 15-19% band | Inside band; no action, credit given for staying there. |

---

*BW Risk Assessment — radical transparency stance: credit where it's earned (BR's GEHC target revision closes a genuine multi-week gap with an actual decision, not another repeated flag, and today's broad green tape across all seven holdings is real), and no softening where it isn't: NVDA's true look-through concentration is still meaningfully higher than its headline 7.48% suggests, OMCL's DCA mechanism would still add to the book's worst-performing single name if it ever fires, XLE's valuation/correlation story remains unresolved even though its sizing is fine, and the single largest live risk on the sheet — a presidential signature on chip-export legislation — is now sitting directly in front of this book's longest dead-air window of the year, a specific, dateable amplifier nobody on this team had named plainly before this run. Sources this run: Robinhood (`get_portfolio`, `get_equity_positions`, `get_equity_quotes` on all seven holdings, live ~13:41 ET); trading-experiment/state.md (positions, gates, trade/balance history — read via targeted offsets given file size); analysts/br-portfolio-builder.md (12/23 ~15:12 ET, GEHC target revision), ms-dcf-valuation.md (12/24 ~09:10 ET), gs-stock-screener.md (12/24 ~11:40 ET), jpm-earnings-analyzer.md (12/24 ~08:12 ET) — all freshest-on-disk as of this run; WebSearch (standard): "Trump chip export bill signed veto AI OVERWATCH MATCH Act Chip Security Act December 24 2026" (confirmed still unsigned, no fresher fact than 12/21-22) and "VIX 10 year treasury yield today December 24 2026 half day trading" (no fresher print found than 12/21's figures — flagged as stale above, not fabricated as current).*
