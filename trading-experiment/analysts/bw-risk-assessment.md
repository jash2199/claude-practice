# BW Risk Assessment — 2026-12-24 ~09:41 ET

**Overall portfolio risk grade: D+** (unchanged from 12/23's 13:41 ET read. Nothing structurally resolved since then — GEHC's overweight is now six-plus weeks stale, the chip-export package is still unsigned, and today's web check finally surfaced a dated VIX print: 16.94 at Monday 12/21's close, a two-month low. A complacent tape sitting under an unresolved binary legislative catalyst is not an improvement, it's the same risk with a more precisely documented backdrop.)

**Single biggest risk right now: the chip-export-control package (AI OVERWATCH Act, MATCH Act, Chip Security Act — formally the Export Controls Modernization Act, S.6088) is still sitting unsigned at the President's desk, now three-plus days after the Senate's unanimous 12/20 vote and the House's 331-0 12/21 vote.** A fresh search this run found reporting split on whether a holiday-recess signature was ever actually the plan — one source says that was the intent, another says the White House has given no indication either way — and no signature or veto has been confirmed anywhere. This sits directly on NVDA, this book's largest position, in an equities-only, no-options account with zero capacity to hedge it. It is now compounded by a second, independently-sourced fact this run: the VIX closed at **16.94 on 12/21**, its lowest level since early November — a genuinely complacent options-market backdrop sitting under a live, unresolved, multi-sector legislative catalyst. Low implied volatility pricing in ahead of a binary policy event is a setup for an outsized realized move if the signature (or its absence) surprises in either direction, not a sign the risk has faded.

---

## 1. Live portfolio snapshot (ground truth via Robinhood, ~09:41 ET, Thursday 12/24 — Christmas Eve half-day session, 1:00pm ET close)

| Holding | Qty | Live price | Value | Avg cost | Unrealized | % of pool |
|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $141.670 | $3.517 | $201.40 | **-29.66%** | 7.49% |
| VTI | 0.036690 | $364.080 | $13.358 | $370.40 | -1.71% | 28.43% |
| VXUS | 0.154525 | $78.355 | $12.108 | $84.13 | -6.85% | 25.77% |
| OMCL | 0.106405 | $31.885 | $3.393 | $46.99 | **-32.15%** | 7.22% |
| XLE | 0.052715 | $61.930 | $3.265 | $57.67 | +7.39% | 6.95% |
| GEHC | 0.036393 | $79.415 | $2.890 | $68.69 | +15.61% | 6.15% |
| SGOV | 0.081551 | $100.370 | $8.185 | $100.31 | +0.06% | 17.42% |

Pool (equity + deployable cash above the $50 reserve) ≈ **$46.98**, a **-$3.02 (-6.03%)** accumulated loss vs. the $50 trading-capital base — a modest improvement vs. 12/23's -6.71%, on broad-based green across every held name except SGOV (flat, as designed). Cash sits at $50.27 (essentially the reserve floor; ~$0.27, 0.58% of pool, deployable outside SGOV). NVDA+OMCL combined ≈ **14.71% of pool / 14.79% of equity** — clear of both the 18-20% single-name and 25% combined triggers; no mechanical gate is fired as of this snapshot (`get_portfolio`, `get_equity_positions`, `get_equity_quotes`, all seven holdings, live ~09:41 ET). All seven holdings are green on the session (NVDA +0.61%, VTI +0.54%, VXUS +0.51%, OMCL +1.22%, XLE +0.63%, GEHC +0.45%), consistent with a quiet pre-holiday drift, not a dated catalyst.

## 2. Correlation analysis between holdings

| Pair | Correlation character | Note |
|---|---|---|
| NVDA ↔ VTI | **Positive and understated by the headline weight.** NVDA is roughly 6-7% of total US market cap today, embedded inside VTI's 28.43%-of-pool line — an estimated additional **~1.8pp of pool** of uncounted NVDA exposure. True look-through NVDA exposure is closer to **~9.3% of pool**, not the 7.49% the position list shows — unchanged finding, restated because nothing has changed it. |
| OMCL ↔ NVDA/VTI | Low-to-moderate by sector label, but NVDA and OMCL remain the book's two largest percentage losers (-29.66%/-32.15%) and both are high-beta, sentiment-sensitive growth names that co-move harder in a risk-off tape than "AI capex" vs. "healthcare IT" would suggest on paper. |
| GEHC ↔ VTI/VXUS | Moderate. Real defensive characteristics (recurring consumables/service revenue) partially offset by meaningful China/tariff revenue exposure, tying it to the same trade-policy risk factor as NVDA on a longer lag. |
| XLE ↔ everything else | Still a watch item, not resolved: XLE is green again today on no oil-specific news while MS's last read had it trading above its own bull case. BR's 7.0%/8.5% band cut is the right structural response, and XLE sits essentially on that new 7.0% target today (6.95%) — the sizing question is closed even if the correlation-character question (hedge vs. decoupled bet) isn't. |
| VXUS ↔ VTI | High (both broad, long-only equity beta; diversifies single-country risk, not systematic risk). |
| SGOV ↔ everything | Near-zero — the one genuinely uncorrelated asset in the book, exactly as designed. |

## 3. Sector concentration (% of pool)

| Sector / role | Holdings | % of pool |
|---|---|---|
| AI/semiconductor (direct) | NVDA | 7.49% |
| AI/semiconductor (look-through, embedded in VTI) | VTI | ~1.8pp additional (see §2) |
| Broad US equity (multi-sector, mega-cap/tech-tilted) | VTI | 28.43% |
| Broad international equity | VXUS | 25.77% |
| Healthcare — IT/software (growth, impaired) | OMCL | 7.22% |
| Healthcare — medtech/devices | GEHC | 6.15% |
| Energy | XLE | 6.95% |
| Cash-equivalent / reserve | SGOV + cash | 17.42% + 0.58% ≈ 18.00% |

Healthcare (OMCL+GEHC) totals **13.37% of pool** — the book's largest single-sector satellite bet outside core, split almost evenly between a position down -32% and one up +16%, a materially different risk profile than the blended number implies. Equity beta overall (everything except SGOV and loose cash) is **~82.0% of pool** — still well below an all-equity book thanks to the SGOV sleeve, which remains the single most constructive structural change this book has made.

## 4. Geographic exposure and currency risk

- **US-domiciled, US-revenue-weighted:** NVDA (Taiwan/China supply-chain and export-policy exposure is real, but it's a geopolitical risk, not a currency one), OMCL, SGOV. No direct FX translation risk.
- **US-domiciled, meaningful foreign revenue:** GEHC (global medtech sales, real China/tariff exposure); XLE's underlying majors carry global, USD-priced but demand-sensitive integrated-oil exposure.
- **Unhedged foreign-currency exposure:** VXUS is the one direct currency play in the book — a developed+EM currency basket that moves the USD return independent of the underlying equities. At 25.77% of pool it remains the single largest currency-risk line item, and it is not hedged.
- **Net assessment:** moderate, diversified currency risk (a basket, not a single bet), but real and entirely uncompensated — nothing in this book is positioned to benefit from a dollar move in either direction.

## 5. Interest rate sensitivity (per position)

| Position | Rate sensitivity | Why |
|---|---|---|
| NVDA | **High.** MS's DCF is explicitly WACC-driven (stressed well into double digits post-governance-premium) — the most discount-rate-sensitive cash-flow stream in the book. |
| OMCL | **High.** Small-cap growth, already -32% underwater; further multiple compression from rate pressure hits forward-growth names disproportionately. |
| VTI | **Moderate-high.** Broad market but mega-cap/tech-weighted, inheriting a diluted share of NVDA-style duration risk. |
| VXUS | **Moderate.** International equities plus a currency overlay — foreign central-bank divergence matters as much as US rates. |
| GEHC | **Moderate.** More mature cash-flow profile than OMCL/NVDA; still equity duration, less extreme. |
| XLE | **Low-moderate, asymmetric.** Commodity price drives energy earnings more than discount rate does — but at a valuation that's traded above even MS's bull case for weeks, there is little margin of safety left to absorb a rate-driven compression on top of an oil-driven one. |
| SGOV | **Inverse/positive.** The one position in the book that benefits from, rather than suffers from, a higher-for-longer regime. |

**New dated data point this run** (ending an 8+-cycle chronic dateline-wall gap on rates/vol): the 10-year Treasury closed at **~5.0-5.02% on Monday 12/21**, its first close above 5% since 12/8. Rule 6a's rate-shock pause (triggered at a 10yr close above 4.75% on two consecutive sessions) is unambiguously still in effect at this level — materially above the trigger, not a borderline read — and continues to block any new core/NVDA capital. This is the freshest confirmation this desk has had of that pause's own trigger condition in weeks; treat the 12/21 figure as 3 days stale pending a same-week reconfirmation, not as today's live level.

## 6. Recession stress test

Applying rough historical-analog drawdowns (2008/2022-style demand-and-multiple shock) to each position's actual beta character:

| Position | Weight | Stress drawdown assumption | Pool-weighted impact |
|---|---|---|---|
| NVDA | 7.49% | -55% (AI capex is the most discretionary, most cyclical corporate spend line in the economy) | -4.12pp |
| VTI | 28.43% | -30% | -8.53pp |
| VXUS | 25.77% | -30% | -7.73pp |
| OMCL | 7.22% | -30% (hospital/health-system capex gets deferred first) | -2.17pp |
| GEHC | 6.15% | -18% (more defensive, recurring-revenue mix) | -1.11pp |
| XLE | 6.95% | -35% (demand destruction, partially offset if the recession is itself supply-shock-driven) | -2.43pp |
| SGOV | 17.42% | 0% (possibly slightly positive on rate cuts) | 0.00pp |
| **Total** | | | **≈ -26.1pp of pool** |

A full recession-grade shock would take the pool from today's **$46.98 (-6.03%)** down to roughly **$34.7, a -30.6% accumulated loss from the $50 base** — materially worse than anything this book has actually lived through (its worst reading to date is a single-position intraday drawdown, not a portfolio-wide one). The SGOV sleeve absorbs about 17.4% of the blow for free; it remains the only thing standing between this book and a full-beta recession outcome. This stress estimate does not yet price in the complacency signal in §0/5 (a VIX at a two-month low ahead of an unresolved binary catalyst) — a shock arriving from today's low-vol starting point would plausibly gap faster and deeper than the steady-state historical analogs above assume.

## 7. Liquidity risk rating (per holding)

| Holding | Liquidity rating | Note |
|---|---|---|
| NVDA | Very High | Mega-cap, billions in daily volume, penny-wide spreads. |
| VTI | Very High | Massive-AUM broad-market ETF. |
| VXUS | Very High | Massive-AUM international ETF. |
| XLE | Very High | Large sector-SPDR ETF, deep book. |
| SGOV | Very High | $40B+ AUM T-bill ETF, built for exactly this use case. |
| GEHC | High | Large-cap, liquid, but thinner than the mega-caps; spreads widen modestly in stress. |
| OMCL | **Moderate.** | Small-cap; this book has directly observed pre-market spreads as wide as ~20% on this name — a genuine fast-exit risk even though today's regular-session spread ($31.55/$31.73) is normal. |

**The real liquidity constraint in this book isn't market depth — every underlying security here is institutionally liquid — it's Robinhood's own $1 fractional-order minimum**, discovered the hard way on 12/21 when a precisely-sized $0.33-0.35 trim had to be rounded up to $1.00. At this account's ~$47 pool size, that mechanical floor remains a bigger practical constraint than any bid/ask spread on the sheet, and it will bind again the next time any gate's remedy is sized under $1. Note also: today is a holiday half-day (1:00pm ET close) — liquidity and spreads should be expected to thin further into the close, a minor but real added friction for any trade attempted late in today's session specifically.

## 8. Single stock risk and position sizing

- **NVDA (7.49% direct / ~9.3% true look-through) is still this book's largest idiosyncratic single-name risk**, full stop. The risk stack hasn't shrunk: a governance history (resignation/reinstatement), an unresolved board investigation, a disclosed internal-controls material weakness with a delinquent 10-Q, and now a chip-export bill sitting unsigned at the President's desk — all simultaneously live on one name. The position is appropriately small by the book's own 18-20% trigger standard; it is not obviously appropriately small given the sheer number of unresolved, name-specific tail risks stacked on it at once. That gap between "passes the trigger" and "is actually prudent given everything else pending" is this desk's standing concern, restated because it hasn't been addressed, not because it's new.
- **OMCL (7.22%) remains a single-stock bet at -32.15% unrealized with zero diversification benefit.** The standing DCA gate (pool ≥ $52.50, currently ~$5.52 away) would, if it fires, **add to this already-impaired name** rather than trim it. This desk continues to flag that averaging down into a structurally-unchanged thesis is defensible, but it is a decision to make with eyes open that it increases single-stock risk on the book's biggest percentage loser — not a decision that should be framed purely as "it's cheaper."
- **GEHC (6.15%) is the one single-stock position that's working, and it is also still visibly overweight its own target** (BR's 4.0% target vs. today's 6.15%, a persistent +2.15pp gap that has now sat essentially unmoved for six-plus consecutive weeks). This desk has flagged this across many consecutive cycles; repeating it again is the entire point of a falsifiable gate that technically hasn't fired — a position can be "not yet mechanically triggered" and "worth an explicit decision anyway" at the same time.
- **Recommendation:** no change to the 18-20%/25% NVDA/combined triggers — still well-calibrated. This desk again recommends treating NVDA's *qualitative* risk stack (governance + legislative + accounting-control findings, simultaneously live) as a reason to hold the position at the low end of its historical range rather than let any future rally pull it passively back up, and again recommends the allocation owner close the GEHC drift question with an explicit decision — even "hold it here, no action" — rather than let an uncrossed numeric threshold stand in for one indefinitely.

## 9. Tail risk scenarios with rough probability estimates

*(Illustrative ranges from this desk's own judgment, not a statistical model — stated with appropriate humility.)*

| Scenario | Rough probability (near-term window) | Estimated impact |
|---|---|---|
| Chip-export bill signed as-is within the next ~1-2 weeks | ~55-65% (unanimous Senate + 331-0 House passage, multiple reports of intent to sign, but no confirmed action after 3+ days and conflicting reporting on timing) | NVDA single-session move of -5% to -15% on confirmation; smaller but real drag on VTI via look-through |
| NVDA governance probe produces a new substantiated finding (board investigation, export-control violation) within 1 month | ~10-15% | NVDA -15% to -30% if substantiated; fires the standing governance-disqualifier re-read either way |
| OMCL structural break (guidance cut, contract loss) at next catalyst | ~10-15% (base rate for a single name per quarter; no print inside the next ~2 weeks per JPM) | OMCL -20%+, fires the pre-committed trim framework |
| XLE mean-reversion toward MS's fair value (traded above even MS's bull case for weeks) | ~30-40% within 3 months, given how far and how persistently it's extended | -15% to -25% on XLE; ~-1.0 to -1.7pp pool impact given its ~7% weight |
| Low-vol-regime unwind (VIX at a 2-month low snaps higher on a surprise, policy or otherwise) | ~15-20% of a VIX >25 spike within 60 days — a generic base rate for a multi-week volatility low, not a name-specific call | Would hit every held equity simultaneously; SGOV (18.0% of pool) is the only ballast, equity sleeve (~82%) would absorb the full brunt |
| Recession-grade broad drawdown (AI-capex air pocket, 2022-style rate shock, or a genuine macro recession) | ~15-20% over the next 12 months | See §6 — roughly -26.1pp of pool, -30.6% accumulated loss from the $50 base |

## 10. Hedging strategies for the top 3 risks (equities-only toolbox — no options)

1. **Chip-export/legislative signature risk (NVDA).** Still unhedgeable directly with no options or shorting available. The only real lever remains dry powder and discipline: keep the SGOV sleeve untouched as the shock absorber, and explicitly do not average into NVDA or any NVDA-adjacent screener idea (AMAT, MU, AVGO, etc.) ahead of a confirmed signature, whichever way the price moves in the meantime — buying or selling the rumor are the same mistake.
2. **Low-vol-regime / complacency risk (new this run, §0/§9).** No options-based vol hedge is available, so the only equities-only mitigant is the same one as #1: don't let a quiet tape invite drift back up in NVDA, OMCL, or any other idiosyncratic name, and treat a calm week as the *worst* time to let position sizing creep, not the safest.
3. **Recession/broad-market risk.** SGOV at 17.42% (+0.58% loose cash, ≈18.0% total) remains the correct equities-only answer and continues to deserve real credit, sitting comfortably inside BR's 15-19% band. If further de-risking capacity is ever wanted, the marginal dollar belongs in SGOV (within the band) or a genuinely defensive/low-beta equity sector (utilities, staples) rather than in any form of growth-equity beta.

## 11. Rebalancing suggestions

| Position | Current (% pool) | Target/band | Action |
|---|---|---|---|
| NVDA | 7.49% (~9.3% true look-through) | ≤18-20% (existing trigger) | Hold — well inside trigger, but resist passive drift back up; qualitative risk stack argues for staying low in the range |
| VTI | 28.43% | 26% (BR's core tilt) | Minor drift (+2.43pp), not material; no action |
| VXUS | 25.77% | 27% (BR's core tilt) | Minor drift (-1.23pp), not material; no action |
| OMCL | 7.22% | 10% target; DCA gate at pool ≥$52.50 | Hold — gate ~$5.52 away; flag again the "adds to a loser" sizing concern (§8) for the record |
| XLE | 6.95% | 7.0% target / 8.5% ceiling | Essentially on target — hold, resist re-drift on any further rally |
| GEHC | 6.15% | 4.0% target (BR) | **Over target by 2.15pp, now a multi-cycle, repeatedly-flagged gap that hasn't moved in six-plus weeks.** This desk again recommends either trimming toward 4.0-4.5% now or an explicit affirmative decision to hold it wider — not another cycle of waiting on a threshold the position keeps closing just under. |
| SGOV (+ cash) | 17.42% + 0.58% ≈ 18.00% | 15-19% band | Inside band; no action, credit given for staying there. |

---

*BW Risk Assessment — radical transparency stance: credit where it's earned (the SGOV band remains intact and today's broad green tape across six of seven holdings is real), and no softening where it isn't: NVDA's true look-through concentration is still meaningfully higher than its headline 7.49% suggests, GEHC's drift is now a six-plus-week-stale, repeatedly-unaddressed gap, OMCL's DCA mechanism would still add to the book's worst-performing single name if it ever fires, and the single largest live risk on the sheet — a presidential signature on chip-export legislation — remains one this equities-only, options-free book cannot hedge at all, only absorb. This run adds a second, independently-sourced fact that compounds rather than offsets that risk: implied volatility (VIX 16.94, 12/21 close) is sitting at a two-month low directly underneath it. Sources this run: Robinhood (`get_portfolio`, `get_equity_positions`, `get_equity_quotes` on all seven holdings, live ~09:41 ET); trading-experiment/state.md (positions, gates, trade/balance history — read via targeted offsets given file size); analysts/br-portfolio-builder.md, ms-dcf-valuation.md, gs-stock-screener.md, jpm-earnings-analyzer.md — all freshest-on-disk as of this run (all dated 12/23); WebSearch (standard): "Trump sign chip export bill MATCH Act Chip Security Act AI OVERWATCH December 24 2026" and "10 year treasury yield VIX stock market today December 24 2026" — both found genuinely new dated facts (the unsigned-bill status confirmed through 12/22-dated reporting, and the first non-stale VIX/10yr print in 8+ cycles, dated 12/21) rather than hitting the usual same-day dateline wall; no search found anything dated 12/23 or 12/24 specifically, so today's live figures for VIX/10yr remain unconfirmed and are flagged as 2-3 days stale above.*
