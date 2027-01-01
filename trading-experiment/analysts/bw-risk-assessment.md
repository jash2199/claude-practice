# BW Risk Assessment — 2027-01-01, ~13:41 ET

**Overall portfolio risk grade: D** (held, unchanged from this morning's 09:43 ET read and from 12/31's downgrade). **Single biggest risk right now: identical to this morning — the book is sitting through a three-day, fully unhedged holiday closure directly under the chip-export law's live effective date, having explicitly declined the one risk-reducing action available to it.** This is this desk's *second* cycle of the same calendar day (`get_market_hours` confirms `is_trading_day: false`, `next_trading_day: 2027-01-04`). Nothing has traded, nothing has moved, and — per the radical-transparency mandate — nothing in this update should be mistaken for new information just because it has a new timestamp.

---

## Radical transparency — an honest non-update

This desk said this morning it would not let a quiet morning be mistaken for a resolved risk. The same discipline applies now, four hours later: a quiet *afternoon* is not a resolved risk either.

- **Two dedicated fresh WebSearches this run** (chip-export-law enforcement/China-retaliation dated query; NVIDIA ICFR/material-weakness remediation dated query) **found nothing new since this morning's report.** China's Commerce Ministry rhetoric (countermeasures promised, no specific step named; trade truce running to 2027-07-10) is the same pre-1/1 arc every desk has logged since late December. NVIDIA's own 10-Q language — a non-reliance determination on FY2026 ICFR, remediation plan filed, no completion timeline — is unchanged; no January 2027 filing update (hired CCO, completed remediation, fresh 8-K) exists yet. GS's own 11:40 ET report independently reached the identical "dateline wall holds into a second cycle" conclusion.
- **The honest framing, stated plainly:** this is not evidence the risk was overstated. It is evidence that Friday afternoon, like Friday morning, is not when a weekend-timed Chinese countermeasure or a gap gets made. The two non-trading days this desk's 12/31 and this morning's reports both flagged (the remainder of today plus the full weekend) are still fully ahead. Sunday night into Monday's pre-market remains the window this desk considers the live risk, not anything observable right now.
- **No change to the record on the NVDA ICFR correction made this morning** — it stands: a "should no longer be relied upon" non-reliance determination, not a confirmed or threatened adverse opinion, with NVDA's fiscal year-end (~late January 2027, now ~3-4 weeks out) the actual date that matters for that thread.
- **Net grade assessment:** holds at D. No new fact moves it either direction this cycle.

---

## Portfolio snapshot (ground truth, `get_portfolio`/`get_equity_positions`, account 424593861, ~13:41 ET — prices are still 12/31's confirmed closes; market closed, nothing has traded since)

| Holding | Qty | Avg cost | Last confirmed price (12/31 close) | Position value | % of pool ($46.076) | Unrealized P&L |
|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $134.78 | ~$3.346 | 7.26% | **-33.09%** |
| VTI | 0.036690 | $370.40 | $356.36 | ~$13.075 | 28.38% | -3.79% |
| VXUS | 0.154525 | $84.13 | $77.284 | ~$11.942 | 25.93% | -8.14% |
| OMCL | 0.106405 | $46.99 | $31.385 | ~$3.340 | 7.25% | **-33.21%** |
| XLE | 0.052715 | $57.67 | $62.77 | ~$3.309 | 7.18% | +8.84% |
| GEHC | 0.036393 | $68.69 | $79.07 | ~$2.878 | 6.25% | +15.11% |
| SGOV | 0.081551 | $100.31 | $100.459 | ~$8.193 | 17.78% | +0.15% |
| Cash (deployable) | — | — | — | ~$0 | ~0% | — |
| **Pool total (equity)** | | | | **~$46.076** | **100%** | **-7.85% accumulated** |

`get_portfolio` this run confirms total_value $96.3856858872 / equity_value $46.0756858872 / cash $50.31 — an exact match, to the cent, with this morning's 09:43 ET read and with state.md. Position quantities via `get_equity_positions` are likewise byte-identical to this morning. Pool % weights above are recomputed off the precise $46.0757 equity figure rather than the morning report's rounded $46.386, which nudges every weight up fractionally (e.g., NVDA 7.21%→7.26%) — a rounding-basis correction, not a market move. ($50.00 of the $96.386 account total remains Jash's untouchable reserve, excluded throughout.) **Twelfth consecutive no-trade run; now a 11-day no-trade stretch, unchanged from this morning.**

## 1. Correlation analysis between holdings

Unchanged from this morning and every prior read:

- **VTI+VXUS = 54.31% of pool; add direct NVDA (7.26%) and headline mega-cap/AI-adjacent exposure is ~61.6% of pool** — the same effective single-factor concentration, now four-plus hours further into the exact statutory catalyst window it is most exposed to, with no change in size.
- **XLE's correlation to its own hedge thesis remains inverted** (+8.84% above MS's $57.4 bull case).
- **OMCL + GEHC combined = 13.50% of pool** — still too small to meaningfully offset the ~54%+ correlated core.
- **SGOV + cash = 17.78% of pool**, inside BR's 15-19% band, the only true zero-beta sleeve.

## 2. Sector concentration risk

| Sector / asset class | % of pool | Notes |
|---|---|---|
| Broad equity index (mega-cap/tech-tilted) | 54.31% (VTI+VXUS) | Unchanged |
| Semiconductors / AI compute (NVDA) | 7.26% | Chip-export law in effect; no enforcement/retaliation news found in two searches today |
| Energy (XLE) | 7.18% | Standalone sector bet; +8.84% above MS's bull case |
| Healthcare IT (OMCL) | 7.25% | Book's largest % loser (-33.21%); bear-floor cushion to MS's $29.00 still ~8.22%, not breached |
| Healthcare equipment (GEHC) | 6.25% | Book's largest % gainer (+15.11%); gain-leg of drift-trim clock still clears 15.01%, weight leg (6.5%) still just short at 6.25% |
| Cash/T-bill reserve (SGOV+cash) | 17.78% | Upper-half of BR's 15-19% band |

Both combined-weight triggers remain comfortably clear (NVDA+OMCL 14.51% vs. 25% cap; NVDA alone 7.26% vs. 18-20% cap) — unchanged.

## 3. Geographic exposure and currency risk factors

- **US exposure: ~74.10% of pool**; **ex-US (VXUS): 25.93%**, unhedged currency exposure unchanged.
- **China-linked policy risk remains the single most time-critical live fact.** Trade truce extended to 2027-07-10 (confirmed again this run). Chip-export law's effective date is now ~13.5 hours old; still zero confirmed enforcement action or Chinese countermeasure found. The risk framing is unchanged from this morning: the absence of news this afternoon is not informative about what the weekend brings.

## 4. Interest rate sensitivity by position

No new rate fact this cycle; table unchanged from this morning.

| Position | Rate sensitivity | Rationale |
|---|---|---|
| NVDA | High | Long-duration growth cash flows |
| VTI | Moderate-High | Cap-weighted toward long-duration growth/tech |
| VXUS | Moderate | More value/financials-tilted than VTI |
| OMCL | Moderate-High | Small/mid-cap growth-adjacent |
| XLE | Low | Commodity-driven, not discount-rate-driven |
| GEHC | Moderate | Large-cap, steadier cash flows |
| SGOV | Low (price) / High (yield) | Price near rate-immune; yield resets with Fed moves |

## 5. Recession stress test — estimated drawdown

Same assumptions as every prior read (semis/AI -40%, broad US -30%, intl -32%, healthcare IT -35%, energy -45%, healthcare equipment -20%, SGOV flat):

| Position | % of pool | Stress drawdown | Weighted impact |
|---|---|---|---|
| NVDA | 7.26% | -40% | -2.90% |
| VTI | 28.38% | -30% | -8.51% |
| VXUS | 25.93% | -32% | -8.30% |
| OMCL | 7.25% | -35% | -2.54% |
| XLE | 7.18% | -45% | -3.23% |
| GEHC | 6.25% | -20% | -1.25% |
| SGOV | 17.78% | 0% | 0.00% |
| **Total estimated pool drawdown** | | | **≈ -26.73%** |

Essentially unchanged from this morning (-26.55%); the gap is rounding-basis only. Still does not model the specific top-of-report risk (a holiday-weekend gap on a known regulatory date) — a liquidity/timing risk, not a valuation one.

## 6. Liquidity risk rating by holding

Unchanged from this morning:

| Holding | Liquidity rating | Notes |
|---|---|---|
| NVDA | A | Mega-cap, tight spreads on a live session |
| VTI | A | Largest US equity ETF by AUM |
| VXUS | A | Highly liquid international ETF |
| XLE | A | Liquid sector ETF |
| SGOV | A | Very liquid T-bill ETF |
| GEHC | B+ | Large-cap, somewhat thinner than mega-caps |
| OMCL | **B-** | Holiday-illiquidity artifact on any live quote today; not a tradeable width |

## 7. Single-stock risk and position-sizing recommendations

- **NVDA (7.26% of pool, -33.09% unrealized):** Unchanged. The 12/31 trim recommendation lapsed per the book's own rule 16 and stays lapsed — this desk will not repeat a closed ask. For the record, the position sits through the closure exactly as large as it would have been trimmed to be smaller, now with four more hours elapsed and zero new information either way.
- **OMCL (7.25% of pool, -33.21% unrealized):** Still the book's largest % loser. Cushion to the $29.00 bear floor unchanged at ~8.22%. No structural break found. DCA re-entry gate (pool ≥$52.50) remains the only path for fresh capital, and remains far away.
- **XLE (7.18% of pool, +8.84% unrealized):** Unchanged; still owed a fresh bull-case re-underwrite from MS.
- **GEHC (6.25% of pool, +15.11% unrealized):** Gain leg of the drift-trim clock still clears 15.01%; weight leg (6.5% threshold) still just short at 6.25%, narrower than this morning's 6.20% but still not triggered. Worth flagging again: this is the mechanical gate closest to firing on the book.
- **General observation, unchanged: no single position exceeds ~7.3% of pool by headline weight;** the real concentration remains look-through, not headline.

## 8. Tail risk scenarios with probability estimates

Unchanged from this morning — no new information this cycle to move any probability:

| Scenario | Rough probability (next 1-3 months) | Estimated impact |
|---|---|---|
| Chip-export law enforcement or confirmed Chinese retaliation lands over the remaining holiday weekend while the book cannot react | ~20-25% | NVDA gaps -5-15% at Monday's open; spillover into VTI/VXUS via index weight |
| NVDA's FY2027 ICFR assessment (fiscal year-end ~late Jan 2027) fails to clear the unremediated material weakness | ~10-15% | NVDA -10-25% single-session plausible on a confirmed adverse/qualified finding |
| China rare-earth/chipmaking-equipment-curb retaliation becomes concrete over the weekend | ~20-25% | Direct hit to unheld ASML/AMAT; sentiment spillover to NVDA/semis |
| OMCL trades through MS's $29.00 bear floor on a confirmed close | ~10-15% | Fires the mandatory cross-desk re-read, not an automatic trim |
| Broad recession / hard landing | ~20-25% | Pool -25-30% (Section 5) |
| XLE resumes a fresh climb rather than continuing its pullback | ~30-40% | Deferred mean-reversion risk, unhedged by its own premium |
| Oil demand-shock / price collapse | ~12-15% | XLE -30-40% |
| OMCL-specific structural break | ~8-10% | Triggers the pre-committed trim |
| GEHC mean-reversion from extended gain | ~15-20% | GEHC -8-12% |

VIX context: no fresher read than 12/23's 17.36 exists (market closed); unchanged.

## 9. Hedging strategies for the top 3 risks (equities-only toolbox — no options)

1. **Holiday-weekend gap risk on NVDA/chip-semis exposure:** No equities-only position today offsets a gap that happens while markets are closed. The only real mitigant — reducing size before the closure — was declined on 12/31 and has now lapsed. This desk records again that the risk is unresolved, four hours closer to the weekend it is actually about.
2. **Look-through AI/tech concentration (~61.6% headline):** No clean equities-only hedge short of trimming the index funds themselves, which conflicts with the core-sleeve mandate. SGOV+cash (17.78%) sits in the upper half of its band, little room left to add without fresh capital.
3. **NVDA's incomplete internal-controls remediation heading into its ~late-January fiscal year-end:** No direct equities-only hedge for a single-name governance risk. Only mitigant remains smaller size going in — the same one unavailable for risk #1. ~3-4 weeks of runway left to watch for a dated update.

## 10. Rebalancing suggestions

| Position | Current weight (pool) | Suggested direction |
|---|---|---|
| NVDA | 7.26% | Hold; lapsed trim not repeated |
| VTI | 28.38% | Trim ~2pp toward BR's 26% target; blocked by rate-shock pause |
| VXUS | 25.93% | Modest top-up toward BR's 27% target once the pause lifts |
| OMCL | 7.25% | Hold; structural-break trim trigger stands; DCA gate only path for new capital |
| XLE | 7.18% | Hold near BR's 7.0% target; still owed a bull-case re-underwrite |
| GEHC | 6.25% | Hold; watch the weight leg of the drift-trim clock closely |
| SGOV + cash | 17.78% | Upper half of 15-19% band; appropriate given live closure risk |

---

## Heat map summary

| Risk factor | NVDA | VTI | VXUS | OMCL | XLE | GEHC | SGOV |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Concentration / look-through factor risk | 🔴 High | 🟠 Med-High | 🟠 Med-High | 🟢 Low | 🟡 Med | 🟢 Low | 🟢 None |
| Correlation to core equity risk | 🔴 High | 🔴 High | 🔴 High | 🟢 Low | 🟠 Med-High* | 🟢 Low | 🟢 None |
| Holiday-closure gap risk (law live since midnight) | 🔴 **Severe — weekend still fully ahead** | 🟠 Med (index weight) | 🟠 Med (index weight) | 🟢 Low | 🟢 Low | 🟢 Low | 🟢 None |
| Governance/controls risk (FYE ~3-4 weeks out) | 🟠 Med | 🟢 None | 🟢 None | 🟢 None | 🟢 None | 🟢 None | 🟢 None |
| Interest rate sensitivity | 🔴 High | 🟠 Med-High | 🟡 Med | 🟠 Med-High | 🟢 Low | 🟡 Med | 🟢 Low (price) |
| Liquidity risk | 🟢 A | 🟢 A | 🟢 A | 🟠 B- | 🟢 A | 🟡 B+ | 🟢 A |
| Recession-scenario drawdown | 🔴 -40% | 🟠 -30% | 🟠 -32% | 🟠 -35% | 🔴 -45% | 🟡 -20% | 🟢 ~0% |
| Current unrealized P&L | 🔴 -33.09% | 🟡 -3.79% | 🟡 -8.14% | 🔴 -33.21% | 🟢 +8.84% | 🟢 +15.11% | 🟢 +0.15% |

*XLE's correlation is flagged Med-High despite being designed as a hedge — the finding itself, unchanged.

**Bottom line: grade holds at D, second cycle running.** Nothing changed between 09:43 ET and 13:41 ET today because nothing could — the market is shut and two fresh targeted searches found the same quiet dateline wall every other desk is independently reporting. That is the correct, honest non-update, not a reason to relax the grade. The weekend — not this afternoon — is when this book's top risk would actually resolve one way or the other. **Next cycle's job is the same as this morning's: when trading resumes Monday 2027-01-04, read the opening tick before anything else, and grade the holding decision by what actually happened over the three closed days, not by how many quiet reports came in between.**

---
*Past reports: `git log -p -- trading-experiment/analysts/bw-risk-assessment.md`.*
