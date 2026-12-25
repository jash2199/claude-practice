# BW Risk Assessment — 2026-12-25 ~09:43 ET

**Overall portfolio risk grade: D+** (unchanged from yesterday's 09:41/13:41 ET reads. Nothing has structurally resolved: the chip-export package is still unsigned, the rate-shock pause is still in effect, and the book is now sitting *inside* its longest dead-air window of the year rather than merely heading toward it.)

**Single biggest risk right now: today is not a warning about the closure — today IS the closure.** Markets are fully shut for Christmas Day, with the weekend immediately behind it — four calendar days (Thursday's 1pm ET half-day close through Monday's open) during which this book cannot react to anything, while the single largest open catalyst on its largest position (the chip-export-control package sitting at the President's desk) remains genuinely live. A fresh search this run confirms the picture is unchanged in substance from yesterday: as of a Wall Street Journal interview published 12/23, Trump has still not signed or vetoed, and CNBC's own reporting puts the statutory deadline at **~January 1, 2027** (a 10-day clock, excluding Sundays, that started when the bill was presented 12/21). **Genuinely new since my last report: the signing-intent discrepancy the trader flagged this morning is now reconciled — GS's re-sourced search confirms both of Trump's quotes are real and chronological, not contradictory (noncommittal 12/22 → "I'm going to sign it" 12/24, per NBC/ABC/WaPo/UPI/The Hill/Yahoo) — and GS surfaced a genuinely new wrinkle nobody had flagged before today: WaPo frames Trump's own added caveat ("a lot of the details are up to the president") as a signal he may sign but soften implementation.** That is a real, if unconfirmed, *narrowing* of the worst-case tail (a hard-line-enforcement shock is now less likely than a clean binary suggested), which is why the grade isn't worse today — but it is not a signature, it widens the distribution of possible outcomes rather than closing it, and it does nothing to change the structural fact that whatever actually happens will be priced in all at once on an open this desk cannot see coming or react to in real time. No new signature, veto, or NVDA/Huang-specific news dated 12/25 was found in a dedicated fresh search this run.

---

## 0. Live portfolio snapshot (ground truth via Robinhood, ~09:43 ET, Friday 12/25 — Christmas Day, full market closure, zero new ticks)

| Holding | Qty | Price (frozen at 12/24 close) | Value | Avg cost | Unrealized | % of pool |
|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $141.830 | $3.521 | $201.40 | **-29.58%** | ~7.48% |
| VTI | 0.036690 | $364.785 | $13.384 | $370.40 | -1.52% | ~28.43% |
| VXUS | 0.154525 | $78.465 | $12.125 | $84.13 | -6.73% | ~25.75% |
| OMCL | 0.106405 | $32.170 | $3.423 | $46.99 | **-31.56%** | ~7.27% |
| XLE | 0.052715 | $62.075 | $3.272 | $57.67 | +7.64% | ~6.95% |
| GEHC | 0.036393 | $79.610 | $2.897 | $68.69 | +15.90% | ~6.15% |
| SGOV | 0.081551 | $100.370 | $8.185 | $100.31 | +0.06% | ~17.39% |

`get_portfolio`/`get_equity_positions`/`get_equity_quotes` (all seven holdings) confirm total value **$97.08105132** (cash $50.31 + equity $46.77105132), every last-trade timestamp still 2026-12-24T17:59:5x UTC — zero new ticks anywhere, a clean full-holiday read. `get_equity_orders` (today): confirmed zero. Pool (equity + deployable cash above the untouchable $50 reserve) ≈ **$47.08, a -$2.92 (-5.838%) accumulated loss** — essentially flat vs. yesterday's final close-of-session read (-5.923%), pure settling noise, not a new fact. Deployable cash outside SGOV is ~$0.31 (~0.66% of pool, at the reserve floor). NVDA+OMCL combined ≈ **14.75% of pool / ~14.85% of equity** — clear of both the 18-20% single-name and 25% combined triggers; no mechanical gate is fired as of this snapshot.

## 1. Heat map summary (per holding, at-a-glance — 🟢 Low / 🟡 Moderate / 🔴 High)

| Holding | Weight/concentration risk | Valuation risk | Rate sensitivity | Liquidity risk | Correlation/diversification | Tail-event risk | **Overall** |
|---|---|---|---|---|---|---|---|
| NVDA | 🟡 (7.48% direct, ~9.3% true look-through, below the 18-20% trigger) | 🟢 (+10.2% undervalued per MS) | 🔴 (WACC-driven DCF, the most discount-rate-sensitive name on the sheet) | 🟢 (mega-cap, deep book) | 🔴 (governance history + unresolved board probe + accounting-control finding + a live legislative signature, all stacked at once) | 🔴 (binary legislative outcome pending inside a 4-day market closure) | **🔴 High** |
| VTI | 🟢 (28.43%, +2.4pp over BR's 26% target, inside tolerance) | 🟢 (diversified index, no DCF call) | 🟡 (mega-cap/tech-tilted, inherits diluted NVDA-style duration) | 🟢 (deepest book on the sheet) | 🟡 (embeds ~1.8pp of uncounted NVDA exposure) | 🟡 (broad-market beta) | **🟡 Moderate** |
| VXUS | 🟢 (25.75%, -1.2pp under BR's 27% target) | 🟢 (diversified index, no DCF call) | 🟡 (foreign-rate and currency-basket driven) | 🟢 (massive-AUM ETF) | 🟢 (the book's main diversifier against US/NVDA risk) | 🟡 (broad international beta, unhedged FX) | **🟢 Low-Moderate** |
| OMCL | 🟡 (7.27%, DCA-gated ~2.73pp under its 10% target — the gate itself is ~$5.46 away, on the wrong side of zero) | 🟢 (+32.1% undervalued, cheapest name on the sheet per MS) | 🔴 (small-cap growth, already -31.6% underwater, the most multiple-compression-sensitive name here) | 🟡 (today's quote carries a $31.85/$32.42 spread, ~1.8% — tighter than some prior thin-liquidity reads, but OMCL has shown spreads as wide as ~17% on other thin sessions this week — a real, recurring pattern, not a one-off) | 🟢 (genuinely low-correlation satellite vs. the AI/chip risk factor) | 🔴 (single-name turnaround, cushion to MS's $29.0 bear floor ~9.84%, a live line) | **🔴 High** |
| XLE | 🟢 (6.95%, essentially exactly on BR's 7.0% target) | 🔴 (-40.87% overvalued at base case, +8.14% above even MS's bull case — a new widest-ever margin, now 11+ consecutive sessions above its own bull case) | 🟢 (commodity-driven more than rate-driven) | 🟢 (large sector-SPDR, deep book) | 🔴 (BW's own standing finding, unresolved for weeks: it rallies hardest on quiet news days, the opposite of a supply-shock-hedge role — the sizing fix doesn't touch this) | 🟡 (mean-reversion risk, not a binary catalyst) | **🟡 Moderate-High (sizing is fine; the valuation/correlation story underneath it is not)** |
| GEHC | 🟢 (6.15%, below BR's 7.5%-close/10%-gain proximity-persistence clock; the gain leg clears, the weight leg doesn't) | 🟡 (-5.79% modestly overvalued at base case per MS) | 🟡 (more mature cash-flow profile, less extreme than NVDA/OMCL) | 🟢 (large-cap, liquid) | 🟢 (real diversifier — recurring medtech revenue, a different risk factor than chip/AI) | 🟡 (China/tariff revenue exposure, a slower-burn risk than NVDA's) | **🟢 Low-Moderate** |
| SGOV | 🟢 (17.39% + ~0.66% cash ≈ 18.05%, inside BR's 15-19% band) | 🟢 (T-bill proxy, not a valuation call) | 🟢 (benefits from, doesn't suffer from, a higher-for-longer regime) | 🟢 ($40B+ AUM, built for exactly this) | 🟢 (the one genuinely uncorrelated line in the book) | 🟢 (near risk-free by design) | **🟢 Low** |

## 2. Correlation analysis between holdings

| Pair | Correlation character | Note |
|---|---|---|
| NVDA ↔ VTI | **Positive and understated by the headline weight.** NVDA is roughly 6-7% of total US market cap today, embedded inside VTI's 28.43%-of-pool line — an estimated additional **~1.8pp of pool** of uncounted NVDA exposure. True look-through NVDA exposure is closer to **~9.3% of pool**, not the 7.48% the position list shows — a standing finding, restated because a four-day closure is exactly the wrong moment to let it drop out of the frame. |
| OMCL ↔ NVDA/VTI | Low-to-moderate by sector label, but NVDA and OMCL remain the book's two largest percentage losers (-29.58%/-31.56%) and both are high-beta, sentiment-sensitive growth names that co-move harder in a risk-off tape than "AI capex" vs. "healthcare IT" would suggest on paper. |
| GEHC ↔ VTI/VXUS | Moderate. Real defensive characteristics (recurring consumables/service revenue) partially offset by meaningful China/tariff revenue exposure, tying it to the same trade-policy risk factor as NVDA on a longer lag — a connection worth naming explicitly given today's chip-export-bill context: a signature with hard-line enforcement would touch GEHC's China exposure too, not just NVDA's, even though nobody on the team has modeled that linkage yet. |
| XLE ↔ everything else | Still unresolved, not improving: no fresh oil-specific catalyst exists to test it today (full holiday), but the standing pattern (rallies on quiet days, decouples on actual supply-shock days) remains unaddressed by BR's sizing fix, which solved the weight question, not the correlation-character question. |
| VXUS ↔ VTI | High (both broad, long-only equity beta; diversifies single-country risk, not systematic risk). |
| SGOV ↔ everything | Near-zero — the one genuinely uncorrelated asset in the book, exactly as designed. |

## 3. Sector concentration (% of pool)

| Sector / role | Holdings | % of pool |
|---|---|---|
| AI/semiconductor (direct) | NVDA | ~7.48% |
| AI/semiconductor (look-through, embedded in VTI) | VTI | ~1.8pp additional (see §2) |
| Broad US equity (multi-sector, mega-cap/tech-tilted) | VTI | ~28.43% |
| Broad international equity | VXUS | ~25.75% |
| Healthcare — IT/software (growth, impaired) | OMCL | ~7.27% |
| Healthcare — medtech/devices | GEHC | ~6.15% |
| Energy | XLE | ~6.95% |
| Cash-equivalent / reserve | SGOV + cash | ~17.39% + ~0.66% ≈ 18.05% |

Healthcare (OMCL+GEHC) totals **~13.42% of pool** — the book's largest single-sector satellite bet outside core, split almost evenly between a position down -31.6% and one up +15.9%, a materially different risk profile than the blended number implies. Equity beta overall (everything except SGOV and loose cash) is **~82.0% of pool** — still well below an all-equity book thanks to the SGOV sleeve, the single most constructive structural change this book has made, and the one thing standing between this four-day closure and a fully unhedged equity-only exposure through it.

## 4. Geographic exposure and currency risk

- **US-domiciled, US-revenue-weighted:** NVDA (Taiwan/China supply-chain and export-policy exposure is real, but it's a geopolitical risk, not a currency one), OMCL, SGOV. No direct FX translation risk.
- **US-domiciled, meaningful foreign revenue:** GEHC (global medtech sales, real China/tariff exposure); XLE's underlying majors carry global, USD-priced but demand-sensitive integrated-oil exposure.
- **Unhedged foreign-currency exposure:** VXUS is the one direct currency play in the book — a developed+EM currency basket that moves the USD return independent of the underlying equities. At ~25.75% of pool it remains the single largest currency-risk line item, and it is not hedged.
- **Net assessment:** moderate, diversified currency risk (a basket, not a single bet), but real and entirely uncompensated — nothing in this book is positioned to benefit from a dollar move in either direction.

## 5. Interest rate sensitivity (per position)

| Position | Rate sensitivity | Why |
|---|---|---|
| NVDA | **High.** MS's DCF is explicitly WACC-driven (governance-premium-stressed into the low-to-mid teens) — the most discount-rate-sensitive cash-flow stream in the book. |
| OMCL | **High.** Small-cap growth, already -31.6% underwater; further multiple compression from rate pressure hits forward-growth names disproportionately. |
| VTI | **Moderate-high.** Broad market but mega-cap/tech-weighted, inheriting a diluted share of NVDA-style duration risk. |
| VXUS | **Moderate.** International equities plus a currency overlay — foreign central-bank divergence matters as much as US rates. |
| GEHC | **Moderate.** More mature cash-flow profile than OMCL/NVDA; still equity duration, less extreme. |
| XLE | **Low-moderate, asymmetric.** Commodity price drives energy earnings more than discount rate does — but at a valuation that's traded above even MS's bull case for 11+ sessions, there is essentially no margin of safety left to absorb a rate-driven compression stacked on top of an oil-driven one. |
| SGOV | **Inverse/positive.** The one position in the book that benefits from, rather than suffers from, a higher-for-longer regime. |

**No fresher rate print found this run** — a dedicated search today found the 10-year still sitting in the high-4%-to-5% band as of the most recent sourced figures (~5.0-5.02% around 12/21-12/22, Treasury's own official par-yield read 4.99% on 12/17), unambiguously above rule 6a's 4.75% two-consecutive-close trigger, which remains in effect and continues to block any new core/NVDA conviction capital. Treat this as now several days stale pending a fresh confirmation once trading resumes — but there is no reason on file to believe it has fallen meaningfully, and it remains the operative number blocking new capital regardless.

## 6. Recession stress test

Applying rough historical-analog drawdowns (2008/2022-style demand-and-multiple shock) to each position's actual beta character, at today's weights:

| Position | Weight | Stress drawdown assumption | Pool-weighted impact |
|---|---|---|---|
| NVDA | 7.48% | -55% (AI capex is the most discretionary, most cyclical corporate spend line in the economy) | -4.11pp |
| VTI | 28.43% | -30% | -8.53pp |
| VXUS | 25.75% | -30% | -7.73pp |
| OMCL | 7.27% | -30% (hospital/health-system capex gets deferred first) | -2.18pp |
| GEHC | 6.15% | -18% (more defensive, recurring-revenue mix) | -1.11pp |
| XLE | 6.95% | -35% (demand destruction, partially offset if the recession is itself supply-shock-driven) | -2.43pp |
| SGOV | 17.39% | 0% (possibly slightly positive on rate cuts) | 0.00pp |
| **Total** | | | **≈ -26.1pp of pool** |

A full recession-grade shock would take the pool from today's **~$47.08 (-5.84%)** down to roughly **$34.8, a -30.4% accumulated loss from the $50 base** — materially worse than anything this book has actually lived through. The SGOV sleeve absorbs about 17.4% of the blow for free; it remains the only thing standing between this book and a full-beta recession outcome. **This estimate assumes normal reaction time to see the shock develop and respond — today's actual condition is worse than that assumption:** a shock landing during this specific four-day closure would gap straight past the entry point this table assumes, with zero opportunity to de-risk in between, exactly the scenario named in the headline risk above.

## 7. Liquidity risk rating (per holding)

| Holding | Liquidity rating | Note |
|---|---|---|
| NVDA | Very High | Mega-cap, billions in daily volume, penny-wide spreads in normal trading. |
| VTI | Very High | Massive-AUM broad-market ETF. |
| VXUS | Very High | Massive-AUM international ETF. |
| XLE | Very High | Large sector-SPDR ETF, deep book. |
| SGOV | Very High | $40B+ AUM T-bill ETF, built for exactly this use case. |
| GEHC | High | Large-cap, liquid, but thinner than the mega-caps; spreads widen modestly in stress. |
| OMCL | **Moderate.** | Today's frozen quote shows a $31.85/$32.42 spread (~1.8%) — tighter than the ~17% spread this book directly observed on a different thin session earlier this week. The underlying pattern (OMCL's spread widens unpredictably in low-volume windows, pre-market or post-close) is the real finding, not any single day's number — a name this book might want to trim or add to in a hurry should not assume a tight spread will be there when it needs it. |

**The real liquidity constraint in this book isn't market depth — every underlying security here is institutionally liquid — it's Robinhood's own $1 fractional-order minimum**, discovered the hard way on 12/21 when a precisely-sized $0.33-0.35 trim had to be rounded up to $1.00. At this account's ~$47 pool size, that mechanical floor remains a bigger practical constraint than any bid/ask spread on the sheet for a position this book might actually want to adjust in small increments.

## 8. Single stock risk and position sizing

- **NVDA (7.48% direct / ~9.3% true look-through) is still this book's largest idiosyncratic single-name risk**, full stop, and today's reconciliation of the signing-intent story doesn't change that — it only narrows one branch of the distribution. The risk stack hasn't shrunk: a recent governance history (resignation/reinstatement), an unresolved board investigation (export-control angle included per SCMP), a disclosed internal-controls material weakness with an auditor adverse-opinion warning attached, a split credit-rating read (S&P cut AA→AA- on 12/22 on governance/oversight grounds; Moody's held Aa1), and now a signature decision due within days — all simultaneously live on one name, heading into a window where none of it can be reacted to in real time. The position passes the book's own 18-20% trigger with plenty of room; that is a statement about position size, not about how many unresolved, name-specific tail risks are stacked on it at once, which remains a separate question worth naming every single time it's still true.
- **OMCL (7.27%) remains a single-stock bet at -31.56% unrealized with zero diversification benefit.** The standing DCA gate (pool ≥$52.50, currently ~$5.46 away on the wrong side of zero) would, if it ever fires, **add to this already-impaired name** rather than trim it. Averaging down into a structurally-unchanged, genuinely-cheap thesis (+32.1% undervalued per MS) is defensible — but it is a decision to make with eyes open that it increases single-stock risk on the book's biggest percentage loser, not a decision that should be framed purely as "it's cheaper."
- **GEHC (6.15%) remains the one single-stock position that's working**, and BR's 12/23 target revision (4.0%→5.5%) already closed this desk's multi-week overweight debate the right way — a position earning a bigger slot through performance and an unbroken thesis, not through passive drift. No further flag needed here.
- **Recommendation: no change to the 18-20%/25% NVDA/combined triggers** — still well-calibrated. This desk again recommends treating NVDA's *qualitative* risk stack (governance + legislative + accounting-control + a split credit rating, all simultaneously live, now sitting inside a four-day dead-air window) as a reason to hold the position at the low end of its historical range rather than let any future rally pull it passively back up.

## 9. Tail risk scenarios with rough probability estimates

*(Illustrative ranges from this desk's own judgment, not a statistical model — stated with appropriate humility.)*

| Scenario | Rough probability | Estimated impact |
|---|---|---|
| Chip-export bill signed (with or without softened-implementation language), vetoed, or publicly addressed during the 12/25-12/27 closure, reacted to in full on Monday's 12/28 open | ~55-65% that *some* resolution/comment lands over the long weekend specifically (unanimous Senate + 331-0 House passage, a ~Jan 1 statutory deadline, and Trump's own 12/24 stated intent to sign all push toward near-term resolution) | NVDA single-session gap of -5% to -15% on hard-line signature, or a relief move of similar magnitude on a signed-with-softened-enforcement outcome — concentrated entirely into Monday's open, zero intraday ability to react in between |
| A softened-implementation outcome specifically (the new branch GS surfaced today) | ~25-35% of the "signs" scenarios, genuinely uncertain — WaPo's framing is suggestive, not confirmed | Likely the most bullish near-term outcome for NVDA/AVGO/AMD if it lands; not yet modeled by MS, correctly, pending confirmation |
| NVDA governance probe produces a new substantiated finding (board investigation, export-control violation) within 1 month | ~10-15% | NVDA -15% to -30% if substantiated; fires the standing governance-disqualifier re-read either way |
| OMCL structural break (guidance cut, contract loss) at next catalyst | ~10-15% (base rate for a single name per quarter; no print inside the next ~2 weeks per JPM) | OMCL -20%+, fires the pre-committed trim framework |
| XLE mean-reversion toward MS's fair value (traded above even MS's bull case for 11+ sessions, the widest margin yet) | ~30-40% within 3 months, given how far and how persistently it's extended | -15% to -25% on XLE; ~-1.0 to -1.7pp pool impact given its ~7% weight |
| Recession-grade broad drawdown (AI-capex air pocket, 2022-style rate shock, or a genuine macro recession) | ~15-20% over the next 12 months | See §6 — roughly -26.1pp of pool, -30.4% accumulated loss from the $50 base |

## 10. Hedging strategies for the top 3 risks (equities-only toolbox — no options)

1. **Chip-export signature risk landing during the closure (NVDA, §headline/§9).** Unhedgeable directly with no options or shorting available. The only real lever is dry powder and discipline: keep the SGOV sleeve untouched as the shock absorber, make no size changes to NVDA on either side today (there's no session to trade in regardless), and treat Monday's first post-closure run as the one needing a full, unhurried re-read — not a same-minute reaction — exactly the book's own long-validated discipline. The softened-implementation wrinkle doesn't change this prescription; it just makes the eventual re-read's starting assumptions a notch less binary.
2. **XLE's broken hedge-correlation character, unresolved for weeks.** No options-based correlation hedge is available in this account. The only equities-only mitigant is what's already been done — the 12/21-12/22 weight cuts (10.5%→7.0% target) that reduced XLE from a load-bearing hedge to a smaller residual sector tilt — plus continuing to not treat any future "it's green again" session as confirmation that the correlation problem is fixed.
3. **Recession/broad-market risk.** SGOV at ~17.39% (+~0.66% loose cash, ≈18.05% total) remains the correct equities-only answer and continues to deserve real credit, sitting comfortably inside BR's 15-19% band. If further de-risking capacity is ever wanted, the marginal dollar belongs in SGOV (within the band) or a genuinely defensive/low-beta equity sector (utilities, staples) rather than in any form of growth-equity beta.

## 11. Rebalancing suggestions

| Position | Current (% pool) | Target/band | Action |
|---|---|---|---|
| NVDA | ~7.48% (~9.3% true look-through) | ≤18-20% (existing trigger) | Hold — well inside trigger, but resist passive drift back up; qualitative risk stack argues for staying low in the range, especially through this closure |
| VTI | ~28.43% | 26% (BR's core tilt) | Minor drift (+2.43pp), not material; no action |
| VXUS | ~25.75% | 27% (BR's core tilt) | Minor drift (-1.25pp), not material; no action |
| OMCL | ~7.27% | 10% target; DCA gate at pool ≥$52.50 | Hold — gate ~$5.46 away; flag again the "adds to a loser" sizing concern (§8) for the record |
| XLE | ~6.95% | 7.0% target / 8.5% ceiling | Essentially on target — hold, resist re-drift on any further rally |
| GEHC | ~6.15% | 5.5% target (BR, revised 12/23) | Inside the new band — no action |
| SGOV (+ cash) | ~17.39% + ~0.66% ≈ 18.05% | 15-19% band | Inside band; no action, credit given for staying there |

---

*BW Risk Assessment — radical transparency stance: credit where it's earned (GS's reconciliation of the signing-intent discrepancy, and its catch of the softened-implementation wrinkle, are both genuine, useful findings that modestly narrow the worst-case tail on this book's largest position), and no softening where it isn't: that narrowing is unconfirmed, NVDA's true look-through concentration is still meaningfully higher than its headline 7.48% suggests, OMCL's DCA mechanism would still add to the book's worst-performing single name if it ever fires, XLE's valuation/correlation story remains unresolved even though its sizing is fine, and the single largest live risk on the sheet — a presidential decision on chip-export legislation — is landing squarely inside this book's longest dead-air window of the year, with this book unable to do anything but wait it out. Sources this run: Robinhood (`get_portfolio`, `get_equity_positions`, `get_equity_quotes` on all seven holdings, ~09:43 ET); trading-experiment/state.md (positions, gates, trade/balance history — read via targeted offsets given file size); analysts/br-portfolio-builder.md (12/24 ~15:10 ET), analysts/ms-dcf-valuation.md (12/25 ~09:1x ET), analysts/gs-stock-screener.md (12/25 ~13:4x ET), analysts/jpm-earnings-analyzer.md (12/25 ~08:13 ET) — all freshest-on-disk as of this run; WebSearch (standard): "chip export control bill Trump sign AI OVERWATCH Act Chip Security Act December 25 2026" (confirmed still unsigned as of the 12/23 WSJ interview, ~Jan 1 2027 statutory deadline), "Nvidia Jensen Huang news December 25 2026" (no fresh dated development found), "10 year treasury yield December 24 2026" (no fresher confirmed print than ~12/17-12/22's ~4.99-5.02% readings — flagged as stale above, not fabricated as current).*
