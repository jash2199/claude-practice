# BW Risk Assessment — 2026-12-23 ~13:41 ET

**Overall portfolio risk grade: D+** (unchanged from this morning's 09:42 ET read and from 12/22 — today's further green tape in NVDA/VTI is price noise against an unresolved risk stack, not risk resolution. One genuine piece of credit this run: BR's 12/22 ~15:12 ET report finally set an explicit SGOV band (15-19% of pool) — the exact gap this desk flagged in its last two reports — so that specific ask is now closed. Everything else below is unchanged or worse.)

**Single biggest risk right now: the chip-export-control package (AI OVERWATCH Act, MATCH Act, Chip Security Act) is still sitting unsigned at the President's desk, now two full days after the House's 331-0 vote, and the market has already given it a real one-day price (Tuesday 12/22's broad chip-sector selloff: NVDA -4.6%, AMD -5.8%, AVGO -2.7%).** A fresh search this run again found nothing dated 12/23 that resolves it — no signature, no veto, no stated final position, reporting still split on whether a signature lands before the holiday recess at all. NVDA is this book's largest idiosyncratic single-name risk and this is a binary, days-away catalyst sitting on it in an equities-only, no-options book. Today's NVDA rally (+3.06% vs. 12/22's close) does not resolve this — it is the market oscillating around the same unresolved fact, not new information.

---

## 1. Live portfolio snapshot (ground truth via Robinhood, ~13:41 ET)

| Holding | Qty | Live price | Value | Avg cost | Unrealized | % of pool |
|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $139.061 | $3.452 | $201.40 | **-30.96%** | 7.40% |
| VTI | 0.036690 | $361.25 | $13.254 | $370.40 | -2.47% | 28.42% |
| VXUS | 0.154525 | $77.735 | $12.012 | $84.13 | -7.60% | 25.75% |
| OMCL | 0.106405 | $31.845 | $3.389 | $46.99 | **-32.23%** | 7.27% |
| XLE | 0.052715 | $61.615 | $3.248 | $57.67 | +6.84% | 6.96% |
| GEHC | 0.036393 | $78.905 | $2.872 | $68.69 | +14.87% | 6.16% |
| SGOV | 0.081551 | $100.315 | $8.181 | $100.31 | ~flat | 17.54% |

Pool (equity + deployable cash above the $50 reserve) ≈ **$46.64**, a **-$3.36 (-6.71%)** accumulated loss vs. the $50 trading-capital base — a further modest improvement vs. this morning's -6.83% and 12/22's -7.54%, driven entirely by NVDA's continued green tape. Cash sits at $50.24 (essentially the reserve floor; ~$0.24, 0.52% of pool, deployable outside SGOV). NVDA+OMCL combined ≈ **14.67% of pool / 14.74% of equity** — clear of both the 20%-adjacent and 25% combined triggers. No mechanical gate is fired as of this snapshot (confirmed via `get_portfolio`, `get_equity_positions`, `get_equity_quotes`, all seven holdings, live ~13:41 ET).

## 2. Correlation analysis between holdings

| Pair | Correlation character | Note |
|---|---|---|
| NVDA ↔ VTI | **Positive and understated by the headline weight.** NVDA is roughly 6-7% of total US market cap today, embedded inside VTI's 28.42%-of-pool line — an estimated additional **~1.8pp of pool** of uncounted NVDA exposure. True look-through NVDA exposure is closer to **~9.2% of pool**, not the 7.40% the position list shows — this finding is unchanged for weeks because nothing has changed it. |
| OMCL ↔ NVDA/VTI | Low-to-moderate by sector label, but NVDA and OMCL remain the book's two largest percentage losers (-30.96%/-32.23%) and both are high-beta, sentiment-sensitive growth names that co-move harder in a risk-off tape than "AI capex" vs. "healthcare IT" would suggest on paper. |
| GEHC ↔ VTI/VXUS | Moderate. Real defensive characteristics (recurring consumables/service revenue) partially offset by meaningful China/tariff revenue exposure, tying it to the same trade-policy risk factor as NVDA on a longer lag. |
| XLE ↔ everything else | **Still the book's most important correlation finding, and still unresolved.** XLE is up again today (+0.27%) on no oil-specific news while trading at a valuation MS puts above even its own bull case (+6.10% above the $57.4 bull-case figure, per MS's 09:13 ET carry). The pattern (rallying on quiet AI-selloff-adjacent days, not on oil catalysts) remains a broken-correlation signal, not a working hedge. BR's 7.0%/8.5% target cut is the right structural response; XLE is essentially exactly on that new target today (6.96%). |
| VXUS ↔ VTI | High (both broad, long-only equity beta; diversifies single-country risk, not systematic risk). |
| SGOV ↔ everything | Near-zero — the one genuinely uncorrelated asset in the book, exactly as designed. |

## 3. Sector concentration (% of pool)

| Sector / role | Holdings | % of pool |
|---|---|---|
| AI/semiconductor (direct) | NVDA | 7.40% |
| AI/semiconductor (look-through, embedded in VTI) | VTI | ~1.8pp additional (see §2) |
| Broad US equity (multi-sector, mega-cap/tech-tilted) | VTI | 28.42% |
| Broad international equity | VXUS | 25.75% |
| Healthcare — IT/software (growth, impaired) | OMCL | 7.27% |
| Healthcare — medtech/devices | GEHC | 6.16% |
| Energy | XLE | 6.96% |
| Cash-equivalent / reserve | SGOV | 17.54% |

Healthcare (OMCL+GEHC) totals **13.43% of pool** — the book's largest single-sector satellite bet outside core, split almost evenly between a position down -32% and one up +15%, a materially different risk profile than the blended number implies. Equity beta overall (everything except SGOV, plus the ~0.5% loose cash) is **~81.9% of pool** — still well below an all-equity book thanks to the SGOV sleeve, which remains the single most constructive structural change this book has made.

## 4. Geographic exposure and currency risk

- **US-domiciled, US-revenue-weighted:** NVDA (Taiwan/China supply-chain and export-policy exposure is real, but it's a geopolitical risk, not a currency one), OMCL, SGOV. No direct FX translation risk.
- **US-domiciled, meaningful foreign revenue:** GEHC (global medtech sales, real China/tariff exposure); XLE's underlying majors carry global, USD-priced but demand-sensitive integrated-oil exposure.
- **Unhedged foreign-currency exposure:** VXUS is the one direct currency play in the book — a developed+EM currency basket that moves the USD return independent of the underlying equities. At 25.75% of pool it remains the single largest currency-risk line item, and it is not hedged.
- **Net assessment:** moderate, diversified currency risk (a basket, not a single bet), but real and entirely uncompensated — nothing in this book is positioned to benefit from a dollar move in either direction.

## 5. Interest rate sensitivity (per position)

| Position | Rate sensitivity | Why |
|---|---|---|
| NVDA | **High.** MS's DCF is explicitly WACC-driven (stressed to 13.9%+ post-governance-premium) — the most discount-rate-sensitive cash-flow stream in the book. |
| OMCL | **High.** Small-cap growth, already -32% underwater; further multiple compression from rate pressure hits forward-growth names disproportionately. |
| VTI | **Moderate-high.** Broad market but mega-cap/tech-weighted, inheriting a diluted share of NVDA-style duration risk. |
| VXUS | **Moderate.** International equities plus a currency overlay — foreign central-bank divergence matters as much as US rates. |
| GEHC | **Moderate.** More mature cash-flow profile than OMCL/NVDA; still equity duration, less extreme. |
| XLE | **Low-moderate, asymmetric.** Commodity price drives energy earnings more than discount rate does — but at today's priced-above-its-own-bull-case valuation there is zero margin of safety left to absorb a rate-driven compression on top of an oil-driven one. |
| SGOV | **Inverse/positive.** The one position in the book that benefits from, rather than suffers from, a higher-for-longer regime. |

Rule 6a's rate-shock pause (10yr closed above 4.75% on two consecutive sessions, last reconfirmed via the 12/9 Fed hike to 4.00-4.25%) remains in effect, still blocking any new core/NVDA capital. A fresh search this run again found no primary-source 10yr/VIX print dated 12/23 — the same chronic dateline-wall data-access gap this book has logged for 8+ consecutive cycles (the only dated figure surfaced was a stale September reading). Flagging again rather than letting it pass unmentioned: this desk cannot independently verify whether the pause condition itself still holds, only that nothing has surfaced to lift it.

## 6. Recession stress test

Applying rough historical-analog drawdowns (2008/2022-style demand-and-multiple shock) to each position's actual beta character:

| Position | Weight | Stress drawdown assumption | Pool-weighted impact |
|---|---|---|---|
| NVDA | 7.40% | -55% (AI capex is the most discretionary, most cyclical corporate spend line in the economy) | -4.07pp |
| VTI | 28.42% | -30% | -8.53pp |
| VXUS | 25.75% | -30% | -7.73pp |
| OMCL | 7.27% | -30% (hospital/health-system capex gets deferred first) | -2.18pp |
| GEHC | 6.16% | -18% (more defensive, recurring-revenue mix) | -1.11pp |
| XLE | 6.96% | -35% (demand destruction, partially offset if the recession is itself supply-shock-driven) | -2.44pp |
| SGOV | 17.54% | 0% (possibly slightly positive on rate cuts) | 0.00pp |
| **Total** | | | **≈ -26.1pp of pool** |

A full recession-grade shock would take the pool from today's **$46.64 (-6.71%)** down to roughly **$34.5, a -31.0% accumulated loss from the $50 base** — materially worse than anything this book has actually lived through (its worst reading to date is a single-position intraday drawdown, not a portfolio-wide one). The SGOV sleeve absorbs about 17.5% of the blow for free; it remains the only thing standing between this book and a full-beta recession outcome.

## 7. Liquidity risk rating (per holding)

| Holding | Liquidity rating | Note |
|---|---|---|
| NVDA | Very High | Mega-cap, billions in daily volume, penny-wide spreads. |
| VTI | Very High | Massive-AUM broad-market ETF. |
| VXUS | Very High | Massive-AUM international ETF. |
| XLE | Very High | Large sector-SPDR ETF, deep book. |
| SGOV | Very High | $40B+ AUM T-bill ETF, built for exactly this use case. |
| GEHC | High | Large-cap, liquid, but thinner than the mega-caps; spreads widen modestly in stress. |
| OMCL | **Moderate.** | Small-cap; this book has directly observed pre-market spreads as wide as ~20% on this name — a genuine fast-exit risk even though the regular-session spread (today: $31.82/$31.92) is normal. |

**The real liquidity constraint in this book isn't market depth — every underlying security here is institutionally liquid — it's Robinhood's own $1 fractional-order minimum**, discovered the hard way on 12/21 when a precisely-sized $0.33-0.35 trim had to be rounded up to $1.00. At this account's ~$47 pool size, that mechanical floor remains a bigger practical constraint than any bid/ask spread on the sheet, and it will bind again the next time any gate's remedy is sized under $1.

## 8. Single stock risk and position sizing

- **NVDA (7.40% direct / ~9.2% true look-through) is still this book's largest idiosyncratic single-name risk**, full stop. The risk stack hasn't shrunk: a governance history (resignation/reinstatement), an unresolved board investigation, a disclosed internal-controls material weakness with a delinquent 10-Q, and now a chip-export bill sitting unsigned at the President's desk — all simultaneously live on one name. The position is appropriately small by the book's own 18-20% trigger standard; it is not obviously appropriately small given the sheer number of unresolved, name-specific tail risks stacked on it at once. That gap between "passes the trigger" and "is actually prudent given everything else pending" is this desk's standing concern, restated because it hasn't been addressed, not because it's new.
- **OMCL (7.27%) remains a single-stock bet at -32.23% unrealized with zero diversification benefit.** The standing DCA gate (pool ≥ $52.50, currently ~$5.86 away) would, if it fires, **add to this already-impaired name** rather than trim it. This desk continues to flag that averaging down into a structurally-unchanged thesis is defensible, but it is a decision to make with eyes open that it increases single-stock risk on the book's biggest percentage loser — not a decision that should be framed purely as "it's cheaper."
- **GEHC (6.16%) is the one single-stock position that's working, and it is also still visibly overweight its own target** (BR's 4.0% target vs. today's 6.16%, a persistent +2.16pp gap that has now sat essentially unmoved for five-plus consecutive weeks). The proximity-persistence clock (3 consecutive closes ≥6.5% of pool with ≥10% unrealized gain) has still not started — today's live reading (6.16%) again sits below the 6.5% weight leg, even though the gain leg (+14.87%) has cleared its bar for weeks. This desk has flagged this across many consecutive cycles; repeating it again is the entire point of a falsifiable gate that technically hasn't fired — a position can be "not yet mechanically triggered" and "worth an explicit decision anyway" at the same time.
- **Recommendation:** no change to the 18-20%/25% NVDA/combined triggers — still well-calibrated. This desk again recommends treating NVDA's *qualitative* risk stack (governance + legislative + accounting-control findings, simultaneously live) as a reason to hold the position at the low end of its historical range rather than let any future rally pull it passively back up, and again recommends the allocation owner close the GEHC drift question with an explicit decision — even "hold it here, no action" — rather than let an uncrossed numeric threshold stand in for one indefinitely.

## 9. Tail risk scenarios with rough probability estimates

*(Illustrative ranges from this desk's own judgment, not a statistical model — stated with appropriate humility.)*

| Scenario | Rough probability (near-term window) | Estimated impact |
|---|---|---|
| Chip-export bill signed as-is within the next ~1-2 weeks | ~55-65% (bipartisan 331-0 House vote, unanimous Senate passage, reported intent to sign before the holiday recess — but no confirmed signature after 2+ days, and Tuesday's real -4.6% NVDA selloff shows the market is already partially pricing a signing) | NVDA single-session move of -5% to -15% on confirmation (smaller than a cold signing shock now that Tuesday gave it a partial dry run); smaller but real drag on VTI via look-through |
| NVDA governance probe produces a new substantiated finding (Wachtell report, export-control violation) within 1 month | ~10-15% | NVDA -15% to -30% if substantiated; fires the standing governance-disqualifier re-read either way |
| OMCL structural break (guidance cut, contract loss) at next catalyst | ~10-15% (base rate for a single name per quarter; no print inside the next ~2 weeks per JPM) | OMCL -20%+, fires the pre-committed 50% trim |
| XLE mean-reversion toward MS's fair value (currently trading +6.10% above even MS's bull case) | ~30-40% within 3 months, given how far and how persistently it's extended | -15% to -25% on XLE; ~-1.0 to -1.7pp pool impact given its now-smaller 7% weight |
| Recession-grade broad drawdown (AI-capex air pocket, 2022-style rate shock, or a genuine macro recession) | ~15-20% over the next 12 months (institutional recession-odds estimates cited 15-21% per BR's 12/22 research) | See §6 — roughly -26.1pp of pool, -31.0% accumulated loss from the $50 base |
| 2027 "everyone's bullish" consensus proves wrong-footed (per BR's 12/22 finding: every tracked Wall Street strategist calls for 2027 gains, a near-unanimous read that's been wrong in 12 of the last 14 years) | Not independently scored — flagged as a contrarian caution signal on the broad-market (VTI/VXUS, 54% of pool) sleeve, not a specific-event tail risk | If it fails, the failure mode is most likely AI-concentration-driven (per the same research) — i.e., it would compound, not diversify away from, this book's single largest existing risk factor |

## 10. Hedging strategies for the top 3 risks (equities-only toolbox — no options)

1. **Chip-export/legislative signature risk (NVDA).** Still unhedgeable directly with no options or shorting available. The only real lever remains dry powder and discipline: keep the SGOV sleeve untouched as the shock absorber, and explicitly do not average into NVDA or any NVDA-adjacent screener idea (AMAT, MU, AVGO, etc.) ahead of a confirmed signature, whichever way the price moves in the meantime — buying or selling the rumor are the same mistake. Tuesday's -4.6% NVDA session is a useful data point: the market is already capable of pricing this risk in real time without this book needing to front-run it.
2. **XLE's broken-hedge/valuation-extreme risk.** The only honest equities-only hedge against a position whose correlation has decoupled from its intended purpose is *not holding more of it and not relying on it to offset anything else.* BR's 7.0%/8.5% target cut is the right call and XLE is sitting almost exactly on the new 7.0% target today — this desk's addition is simply to hold that line against the next green-day drift, and to keep withholding the word "hedge" for this position until a fresh MS/GS read shows the correlation has actually re-established on sourced evidence, not just price direction.
3. **Recession/broad-market risk.** SGOV at 17.54% remains the correct equities-only answer and continues to deserve real credit — and BR's 12/22 report finally gave it an explicit 15-19% band, closing the exact gap this desk flagged in its last two reports. If further de-risking capacity is ever wanted, the marginal dollar belongs in SGOV (within the new band) or a genuinely defensive/low-beta equity sector (utilities, staples) rather than in any form of growth-equity beta.

## 11. Rebalancing suggestions

| Position | Current (% pool) | Target/band | Action |
|---|---|---|---|
| NVDA | 7.40% (~9.2% true look-through) | ≤18-20% (existing trigger) | Hold — well inside trigger, but resist passive drift back up; qualitative risk stack argues for staying low in the range |
| VTI | 28.42% | 26% (BR's 12/22 core tilt) | Minor drift (+2.42pp), not material; no action |
| VXUS | 25.75% | 27% (BR's 12/22 core tilt) | Minor drift (-1.25pp), not material; no action |
| OMCL | 7.27% | 10% target; DCA gate at pool ≥$52.50 | Hold — gate ~$5.86 away; flag again the "adds to a loser" sizing concern (§8) for the record |
| XLE | 6.96% | 7.0% target / 8.5% ceiling (set 12/22) | Essentially on target — hold, resist re-drift on any further rally |
| GEHC | 6.16% | 4.0% target (BR) | **Over target by 2.16pp, now a multi-cycle, repeatedly-flagged gap that hasn't moved in five-plus weeks.** This desk again recommends either trimming toward 4.0-4.5% now or an explicit affirmative decision to hold it wider — not another cycle of waiting on a 6.5%-close threshold the position keeps closing just under. |
| SGOV (+ cash) | 17.54% + 0.52% ≈ 18.05% | 15-19% band (set by BR 12/22 — this desk's ask resolved) | Inside band, near the top; no action, credit given for closing this gap |

---

*BW Risk Assessment — radical transparency stance: credit where it's earned (BR finally set the SGOV band this desk asked for twice, and today's continued green tape in NVDA/VTI/XLE is real), and no softening where it isn't: NVDA's true look-through concentration is still meaningfully higher than its headline 7.40% suggests, GEHC's drift is now a five-plus-week-stale, repeatedly-unaddressed gap, OMCL's DCA mechanism would still add to the book's worst-performing single name if it ever fires, and the single largest live risk on the sheet — a presidential signature on chip-export legislation — remains one this equities-only, options-free book cannot hedge at all, only absorb, and it has not gotten any closer to resolved since this morning's report, Tuesday's real selloff notwithstanding. Sources this run: Robinhood (`get_portfolio`, `get_equity_positions`, `get_equity_quotes` on all seven holdings, live ~13:41 ET); trading-experiment/state.md (positions, gates, trade/balance history — read via targeted offsets given file size); analysts/br-portfolio-builder.md (12/22 15:12 ET, freshest on disk), ms-dcf-valuation.md (12/23 09:13 ET), gs-stock-screener.md (12/23 11:45 ET), jpm-earnings-analyzer.md (12/23 08:12 ET) — all freshest-on-disk as of this run; WebSearch (standard): "Trump sign chip export bill MATCH Act Chip Security Act December 23 2026", "10 year treasury yield VIX today December 23 2026", "Nvidia Jensen Huang news December 23 2026" — all three hit the same chronic same-day dateline wall this book has logged for weeks; no signature, no new governance finding, and no fresh 12/23-dated rate/vol print was found, so none of those is treated as a new fact.*
