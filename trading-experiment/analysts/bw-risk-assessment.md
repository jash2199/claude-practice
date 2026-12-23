# BW Risk Assessment — 2026-12-23 ~09:42 ET

**Overall portfolio risk grade: D+** (unchanged from 12/22 — today's modest green tape across NVDA/OMCL/GEHC/XLE is price noise, not risk resolution; the single biggest open risk on the sheet hasn't moved, and the days ticking by without a resolution are arguably making it *more* acute, not less, as the window to a thin-liquidity holiday-week tape narrows.)

**Single biggest risk right now: the chip-export-control package (AI OVERWATCH Act, MATCH Act, Chip Security Act) is still sitting unsigned at the President's desk, two full days after the House's 331-0 vote sent it there, with reporting split on whether a signature comes before the holiday recess at all.** A fresh search this run found nothing dated 12/23 that moves this forward — no signature, no veto, no stated intent beyond "the plan was to sign before the holiday recess." NVDA is this book's largest idiosyncratic single-name risk and this is a binary, days-away catalyst on it, equities-only, no options. The only lever this book has is dry powder, not price action — and that hasn't changed since yesterday's report.

---

## 1. Live portfolio snapshot (ground truth via Robinhood, ~09:41 ET)

| Holding | Qty | Live price | Value | Avg cost | Unrealized | % of pool |
|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $136.01 | $3.377 | $201.40 | **-32.47%** | 7.25% |
| VTI | 0.036690 | $360.19 | $13.217 | $370.40 | -2.76% | 28.37% |
| VXUS | 0.154525 | $77.625 | $11.996 | $84.13 | -7.73% | 25.75% |
| OMCL | 0.106405 | $32.60 | $3.469 | $46.99 | **-30.62%** | 7.45% |
| XLE | 0.052715 | $61.55 | $3.245 | $57.67 | +6.73% | 6.96% |
| GEHC | 0.036393 | $78.83 | $2.869 | $68.69 | +14.76% | 6.16% |
| SGOV | 0.081551 | $100.315 | $8.182 | $100.31 | ~flat | 17.56% |

Pool (equity + deployable cash above the $50 reserve) ≈ **$46.59**, a **-$3.41 (-6.83%)** accumulated loss vs. the $50 trading-capital base — a touch better than yesterday afternoon's -7.48% read, purely on today's green tape across NVDA/OMCL/GEHC/XLE. Cash sits essentially at the $50.00 reserve floor; zero deployable cash outside SGOV. NVDA+OMCL combined ≈ **14.69% of pool** — clear of both the 20% single-name-adjacent and 25% combined triggers. No mechanical gate is fired as of this snapshot (confirmed via `get_portfolio`/`get_equity_positions`/`get_equity_quotes`, all seven holdings).

## 2. Correlation analysis between holdings

| Pair | Correlation character | Note |
|---|---|---|
| NVDA ↔ VTI | **Positive and understated by the headline weight.** VTI's single largest constituent is Nvidia itself (~5-6% of total US market cap today). That embeds an estimated **~$0.73-0.78 (≈1.6-1.7% of pool) of uncounted NVDA exposure** inside the VTI line. True look-through NVDA exposure is closer to **~8.8-8.9% of pool**, not the 7.25% the position list shows — unchanged from yesterday's finding, restated because nothing has changed it. |
| OMCL ↔ NVDA/VTI | Low-to-moderate by sector label, but both NVDA and OMCL remain the book's two largest percentage losers and both are high-beta, sentiment-sensitive growth names — they co-move harder than "AI capex" vs. "healthcare IT" would suggest in a risk-off tape. |
| GEHC ↔ VTI/VXUS | Moderate. Real defensive characteristics (recurring consumables/service revenue) partially offset by meaningful China/tariff revenue exposure, which ties it to the same trade-policy risk factor as NVDA on a longer lag. |
| XLE ↔ everything else | **Still the book's most important correlation finding.** XLE is nominally the supply-shock/inflation hedge, but it is up again today (+0.16%) on no oil-specific news while trading at a valuation MS puts above even its own bull case. The recent pattern (rallying on quiet days, not on oil catalysts) remains a broken-correlation signal, not a working hedge — BR's 7.0%/8.5% target cut (effective this week) is the right structural response; nothing today changes that. |
| VXUS ↔ VTI | High (both broad, long-only equity beta; diversifies single-country risk, not systematic risk). |
| SGOV ↔ everything | Near-zero — the one genuinely uncorrelated asset in the book, exactly as designed. |

## 3. Sector concentration (% of pool)

| Sector / role | Holdings | % of pool |
|---|---|---|
| AI/semiconductor (direct) | NVDA | 7.25% |
| AI/semiconductor (look-through, embedded in VTI) | VTI | ~1.6-1.7% additional (see §2) |
| Broad US equity (multi-sector, mega-cap/tech-tilted) | VTI | 28.37% |
| Broad international equity | VXUS | 25.75% |
| Healthcare — IT/software (growth, impaired) | OMCL | 7.45% |
| Healthcare — medtech/devices | GEHC | 6.16% |
| Energy | XLE | 6.96% |
| Cash-equivalent / reserve | SGOV | 17.56% |

Healthcare (OMCL+GEHC) totals **13.61% of pool** — the book's largest single-sector satellite bet outside core, split almost evenly between a position down -31% and one up +15%, a materially different risk profile than the blended number implies. Equity beta overall (everything except SGOV, plus the sliver of loose cash) is **~81.9% of pool** — still well below an all-equity book thanks to the SGOV sleeve, the single most constructive structural change on this book to date.

## 4. Geographic exposure and currency risk

- **US-domiciled, US-revenue-weighted:** NVDA (Taiwan/China supply-chain and export-policy exposure is real, but it's a geopolitical risk, not a currency one), OMCL, SGOV. No direct FX translation risk.
- **US-domiciled, meaningful foreign revenue:** GEHC (global medtech sales, real China/tariff exposure); XLE's underlying majors carry global, USD-priced but demand-sensitive integrated-oil exposure.
- **Unhedged foreign-currency exposure:** VXUS is the one direct currency play in the book — a developed+EM currency basket that moves the USD return independent of the underlying equities. At 25.75% of pool it remains the single largest currency-risk line item, and it is not hedged.
- **Net assessment:** moderate, diversified currency risk (a basket, not a single bet), but real and entirely uncompensated — nothing in this book is positioned to benefit from a dollar move either direction.

## 5. Interest rate sensitivity (per position)

| Position | Rate sensitivity | Why |
|---|---|---|
| NVDA | **High.** MS's DCF is explicitly WACC-driven (stressed to 13.9%+ post-governance-premium) — the most discount-rate-sensitive cash-flow stream in the book. |
| OMCL | **High.** Small-cap growth, already -31% underwater; further multiple compression from rate pressure hits forward-growth names disproportionately. |
| VTI | **Moderate-high.** Broad market but mega-cap/tech-weighted, inheriting a diluted share of NVDA-style duration risk. |
| VXUS | **Moderate.** International equities plus a currency overlay — foreign central-bank divergence matters as much as US rates. |
| GEHC | **Moderate.** More mature cash-flow profile than OMCL/NVDA; still equity duration, less extreme. |
| XLE | **Low-moderate, asymmetric.** Commodity price drives energy earnings more than discount rate does — but at today's priced-for-perfection valuation there is zero margin of safety left to absorb a rate-driven compression on top of an oil-driven one. |
| SGOV | **Inverse/positive.** The one position in the book that benefits from, rather than suffers from, a higher-for-longer regime. |

Rule 6a's rate-shock pause (10yr closed above 4.75% on two consecutive sessions, last reconfirmed via the 12/9 Fed hike to 4.00-4.25% with a hawkish dot plot) remains in effect, still blocking any new core/NVDA capital. This run's own fresh search again found no primary-source 10yr/VIX print dated 12/23 — the same data-access gap this book has logged for 8+ consecutive cycles. Flagging again rather than letting it go unmentioned: this desk cannot independently verify whether the pause condition itself still holds, only that nothing has surfaced to lift it.

## 6. Recession stress test

Applying rough historical-analog drawdowns (2008/2022-style demand-and-multiple shock) to each position's actual beta character:

| Position | Weight | Stress drawdown assumption | Pool-weighted impact |
|---|---|---|---|
| NVDA | 7.25% | -55% (AI capex is the most discretionary, most cyclical corporate spend line in the economy) | -3.99pp |
| VTI | 28.37% | -30% | -8.51pp |
| VXUS | 25.75% | -30% | -7.72pp |
| OMCL | 7.45% | -30% (hospital/health-system capex gets deferred first) | -2.23pp |
| GEHC | 6.16% | -18% (more defensive, recurring-revenue mix) | -1.11pp |
| XLE | 6.96% | -35% (demand destruction, partially offset if the recession is itself supply-shock-driven) | -2.44pp |
| SGOV | 17.56% | 0% (possibly slightly positive on rate cuts) | 0.00pp |
| **Total** | | | **≈ -26.0pp of pool** |

A full recession-grade shock would take the pool from today's **$46.59 (-6.83%)** down to roughly **$34.5, a -31.0% accumulated loss from the $50 base** — materially worse than anything this book has actually lived through (its worst single-session reading to date is a single-position intraday drawdown, not a portfolio-wide one). The SGOV sleeve absorbs about 17.6% of the blow for free; it remains the only thing standing between this book and a full-beta recession outcome.

## 7. Liquidity risk rating (per holding)

| Holding | Liquidity rating | Note |
|---|---|---|
| NVDA | Very High | Mega-cap, billions in daily volume, penny-wide spreads. |
| VTI | Very High | Massive-AUM broad-market ETF. |
| VXUS | Very High | Massive-AUM international ETF. |
| XLE | Very High | Large sector-SPDR ETF, deep book. |
| SGOV | Very High | $40B+ AUM T-bill ETF, built for exactly this use case. |
| GEHC | High | Large-cap, liquid, but thinner than the mega-caps; spreads widen modestly in stress. |
| OMCL | **Moderate.** | Small-cap; this book has directly observed pre-market spreads as wide as ~20% on this name — a genuine fast-exit risk even though the regular-session spread (today: $32.52/$32.81) is normal. |

**The real liquidity constraint in this book isn't market depth — every underlying security here is institutionally liquid — it's Robinhood's own $1 fractional-order minimum**, discovered the hard way on 12/21 when a precisely-sized $0.33-0.35 trim had to be rounded up to $1.00. At this account's ~$46 pool size, that mechanical floor remains a bigger practical constraint than any bid/ask spread on the sheet, and it will bind again the next time any gate's remedy is sized under $1.

## 8. Single stock risk and position sizing

- **NVDA (7.25% direct / ~8.9% true look-through) is still this book's largest idiosyncratic single-name risk**, full stop. The risk stack hasn't shrunk, it's grown a layer: a governance history (resignation/reinstatement), an unresolved board investigation, a disclosed internal-controls material weakness with a delinquent 10-Q, and now a chip-export bill sitting unsigned at the President's desk — all simultaneously live on one name. The position is appropriately small by the book's own 18-20% trigger standard; it is not obviously appropriately small given the sheer number of unresolved, name-specific tail risks stacked on it at once. That gap between "passes the trigger" and "is actually prudent given everything else pending" is this desk's standing concern, restated because it hasn't been addressed, not because it's new.
- **OMCL (7.45%) remains a single-stock bet at -30.6% unrealized with zero diversification benefit.** The standing DCA gate (pool ≥ $52.50, currently ~$5.91 away) would, if it fires, **add to this already-impaired name** rather than trim it. This desk continues to flag that averaging down into a structurally-unchanged thesis is defensible, but it is a decision to make with eyes open that it increases single-stock risk on the book's biggest percentage loser — not a decision that should be framed purely as "it's cheaper."
- **GEHC (6.16%) is the one single-stock position that's working, and it is also still visibly overweight its own target** (BR's 4.0% target vs. today's 6.16%, a persistent +2.16pp gap that has now sat essentially unmoved for five-plus consecutive weeks). The proximity-persistence clock (3 consecutive closes ≥6.5% of pool) has still not started — today's live reading (6.16%) sits below that line again, continuing the pattern of closing just under it. This desk has now flagged this across many consecutive cycles; repeating it again is the entire point of a falsifiable gate that technically hasn't fired — a position can be "not yet mechanically triggered" and "worth an explicit decision anyway" at the same time.
- **Recommendation:** no change to the 18-20%/25% NVDA/combined triggers — still well-calibrated. This desk again recommends treating NVDA's *qualitative* risk stack (governance + legislative + accounting-control findings, simultaneously live) as a reason to hold the position at the low end of its historical range rather than let any future rally pull it passively back up, and recommends the allocation owner close the GEHC drift question with an explicit decision — even "hold it here, no action" — rather than let an uncrossed numeric threshold stand in for one indefinitely.

## 9. Tail risk scenarios with rough probability estimates

*(Illustrative ranges from this desk's own judgment, not a statistical model — stated with appropriate humility.)*

| Scenario | Rough probability (near-term window) | Estimated impact |
|---|---|---|
| Chip-export bill signed as-is within the next ~1-2 weeks | ~55-65% (bipartisan 331-0 House vote, unanimous Senate passage, reported intent to sign before the holiday recess — but no confirmed signature after 2 days, and real EU/Netherlands pushback plus reported administration lobbying against the MATCH Act's scope) | NVDA single-session move of -10% to -20% depending on final text/carve-outs; smaller but real drag on VTI via look-through |
| NVDA governance probe produces a new substantiated finding (Wachtell report, export-control violation) within 1 month | ~10-15% | NVDA -15% to -30% if substantiated; fires the standing governance-disqualifier re-read either way |
| OMCL structural break (guidance cut, contract loss) at next catalyst | ~10-15% (base rate for a single name per quarter) | OMCL -20%+, fires the pre-committed 50% trim |
| XLE mean-reversion toward MS's fair value (currently trading above even MS's bull case) | ~30-40% within 3 months, given how far and how persistently it's extended | -15% to -25% on XLE; ~-1.0 to -1.7pp pool impact given its now-smaller 7% weight |
| Recession-grade broad drawdown (AI-capex air pocket, 2022-style rate shock, or a genuine macro recession) | ~15-20% over the next 12 months | See §6 — roughly -26pp of pool, -31.0% accumulated loss from the $50 base |

## 10. Hedging strategies for the top 3 risks (equities-only toolbox — no options)

1. **Chip-export/legislative signature risk (NVDA).** Still unhedgeable directly with no options or shorting available. The only real lever remains dry powder and discipline: keep the SGOV sleeve untouched as the shock absorber, and explicitly do not average into NVDA or any NVDA-adjacent screener idea (AMAT, MU, AVGO, etc.) ahead of a confirmed signature, whichever way the price moves in the meantime — buying or selling the rumor are the same mistake.
2. **XLE's broken-hedge/valuation-extreme risk.** The only honest equities-only hedge against a position whose correlation has decoupled from its intended purpose is *not holding more of it and not relying on it to offset anything else.* BR's 7.0%/8.5% target cut is the right call and XLE is now sitting almost exactly on the new 7.0% target — this desk's addition is simply to hold that line against the next green-day drift, and to keep withholding the word "hedge" for this position until a fresh MS/GS read shows the correlation has actually re-established on sourced evidence, not just price direction.
3. **Recession/broad-market risk.** SGOV at 17.56% remains the correct equities-only answer and continues to deserve real credit. If further de-risking capacity is ever wanted, the marginal dollar belongs in SGOV or a genuinely defensive/low-beta sector (utilities, staples) rather than in any form of equity beta. This desk repeats last report's ask: BR should set an explicit target/band for the SGOV sleeve now that it's a real, non-trivial position, rather than letting it float the way GEHC floated for weeks before anyone named a number.

## 11. Rebalancing suggestions

| Position | Current (% pool) | Target/band | Action |
|---|---|---|---|
| NVDA | 7.25% (~8.9% true look-through) | ≤18-20% (existing trigger) | Hold — well inside trigger, but resist passive drift back up; qualitative risk stack argues for staying low in the range |
| VTI | 28.37% | ~26% (BR's core tilt) | Minor drift (+2.37pp), not material; no action |
| VXUS | 25.75% | ~27% (BR's core tilt) | Minor drift (-1.25pp), not material; no action |
| OMCL | 7.45% | No formal target; DCA gate at pool ≥$52.50 | Hold — gate ~$5.91 away; flag again the "adds to a loser" sizing concern (§8) for the record |
| XLE | 6.96% | 7.0% target / 8.5% ceiling (set 12/22) | Essentially on target — hold, resist re-drift on any further rally |
| GEHC | 6.16% | 4.0% target (BR) | **Over target by 2.16pp, now a multi-cycle, repeatedly-flagged gap that hasn't moved in five-plus weeks.** This desk again recommends either trimming toward 4.0-4.5% now or an explicit affirmative decision to hold it wider — not another cycle of waiting on a 6.5%-close threshold the position keeps closing just under. |
| SGOV | 17.56% | No formal target set | Recommend BR set one explicitly now, before it drifts the way GEHC did |

---

*BW Risk Assessment — radical transparency stance: credit where it's earned (today's green tape and the SGOV sleeve's continued ballast are both real), and no softening where it isn't: NVDA's true look-through concentration is still meaningfully higher than its headline 7.25% suggests, GEHC's drift is now a five-plus-week-stale, repeatedly-unaddressed gap, OMCL's DCA mechanism would still add to the book's worst-performing single name if it ever fires, and the single largest live risk on the sheet — a presidential signature on chip-export legislation — remains one this equities-only, options-free book cannot hedge at all, only absorb, and it has not gotten any closer to resolved since yesterday's report. Sources this run: Robinhood (`get_portfolio`, `get_equity_positions`, `get_equity_quotes` on all seven holdings, live ~09:41 ET); trading-experiment/state.md (positions, gates, trade/balance history — read via targeted offsets given file size); analysts/br-portfolio-builder.md (12/22 15:12 ET), ms-dcf-valuation.md (12/23 09:13 ET), gs-stock-screener.md (12/23 08:42 ET), jpm-earnings-analyzer.md (12/23 08:12 ET) — all freshest-on-disk as of this run; WebSearch (standard): "Trump sign chip export bill MATCH Act Chip Security Act December 23 2026", "Nvidia Jensen Huang news December 23 2026", "10 year treasury yield VIX stock market today December 23 2026" — all three hit the same chronic same-day dateline wall this book has logged for weeks; no signature, no new governance finding, and no fresh 12/23-dated rate/vol print was found, so none of those is treated as a new fact.*
