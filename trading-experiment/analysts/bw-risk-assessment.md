# BW Risk Assessment — 2027-01-01, ~09:43 ET

**Overall portfolio risk grade: D** (held, unchanged from 12/31's downgrade). **Single biggest risk right now: the book is now one day into a three-day, fully unhedged holiday closure sitting directly under the chip-export law's live effective date, having explicitly declined the one risk-reducing action available to it.** Market is closed today (`get_market_hours` confirms `is_trading_day: false`, next session 2027-01-04) — nothing here is actionable until Monday, but the exposure this desk flagged on 12/31 is still fully live through the weekend regardless of whether anything is done about it.

---

## Radical transparency — grading the lapsed decision by its result, as promised last cycle

Last report (12/31, 13:41 ET) closed with an explicit instruction: "grade this decision by its result, not by how it was argued." One day in, the honest read:

- **No adverse event has materialized yet.** Today's own fresh WebSearch (chip-export-law enforcement/China-retaliation, dated query) found nothing dated to 2027-01-01 — no confirmed enforcement action, no concrete Chinese countermeasure beyond the same pre-12/31 rhetoric every desk has already logged. The law took effect at midnight with zero fanfare so far.
- **That is not the same as "the risk was overstated."** Two of the three non-trading days this desk's 12/31 09:41 ET report warned about are still ahead (today plus the weekend) before Monday's 1/4 reopen. A quiet New Year's Day morning tells this desk nothing about Saturday, Sunday, or the Sunday-night/Monday-premarket window where a confirmed Chinese retaliatory step, if one comes, would most plausibly land — precisely the gap-risk mechanism the declined trim was meant to shrink, not eliminate.
- **Correcting the record on a separate, adjacent fact this desk should have stated more precisely before now:** this book's own 12/7 entry characterized PwC as having "warned it would have to issue an adverse opinion" on NVDA's internal controls if unremediated. A dedicated fresh search this run finds that is an overstatement of the actual filing language: NVDA's 10-Q (quarter ended 10/25/2026) states management's FY2026 ICFR assessment and PwC's report on it **"should no longer be relied upon"** — a non-reliance determination, not a confirmed or promised adverse opinion. No misstatement of the financial statements themselves is alleged, and PwC's financial-statement audit opinion is explicitly outside that scope. Remediation (a new Chief Compliance Officer, expanded conflict-of-interest training) is underway but has no announced timeline and, by NVDA's own words, won't be treated as complete until the new controls "operate for a sufficient period and pass testing." **This matters for this book specifically because NVDA's fiscal year ends in roughly three to four weeks (~late January 2027)** — whoever is assessing ICFR effectiveness for FY2027 will have to reach a conclusion before then, and an unremediated weakness heading into that assessment is a nearer, sharper-dated tail risk than this book's prior framing conveyed. Flagged explicitly below in Section 8 with a corrected description and an approximate date.
- **Net grade assessment:** holding at D, not upgrading and not downgrading further. Nothing got worse today (a quiet holiday, as expected), but nothing the 12/31 report was actually worried about has been resolved either — the exposure sits through two more non-trading days before this book can react to anything that breaks over the weekend.

---

## Portfolio snapshot (ground truth, `get_portfolio`/`get_equity_positions`/`get_equity_quotes`, account 424593861, ~09:43 ET — prices are 12/31's confirmed closes, the only prices that exist; nothing has traded since)

| Holding | Qty | Avg cost | Last confirmed price (12/31 close) | Position value | % of pool ($46.386) | Unrealized P&L |
|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $134.78 | ~$3.346 | 7.21% | **-33.09%** |
| VTI | 0.036690 | $370.40 | $356.36 | ~$13.075 | 28.19% | -3.79% |
| VXUS | 0.154525 | $84.13 | $77.284 | ~$11.942 | 25.75% | -8.14% |
| OMCL | 0.106405 | $46.99 | $31.385 | ~$3.340 | 7.20% | **-33.21%** |
| XLE | 0.052715 | $57.67 | $62.77 | ~$3.309 | 7.13% | +8.84% |
| GEHC | 0.036393 | $68.69 | $79.07 | ~$2.878 | 6.20% | +15.11% |
| SGOV | 0.081551 | $100.31 | $100.459 | ~$8.193 | 17.67% | +0.15% |
| Cash (deployable) | — | — | — | ~$0.31 | 0.67% | — |
| **Pool total** | | | | **~$46.386** | **100%** | **-7.229% accumulated** |

($50.00 of the $96.386 account total is Jash's untouchable reserve, excluded throughout.) `get_portfolio` confirms total_value $96.3856858872 / equity_value $46.0756858872 / cash $50.31 — exact match to the trading routine's own 08:36 ET read and to state.md. No trade has executed since 2026-12-22, now an 11-day no-trade stretch, the longest of the book's history, driven by both a genuinely quiet catalyst stretch and (per the discussion above) one declined recommendation.

## 1. Correlation analysis between holdings

Structurally unchanged from every prior read:

- **VTI and VXUS are not independent of NVDA.** Combined VTI+VXUS = **53.94% of pool**; add direct NVDA (7.21%) and headline mega-cap/AI-adjacent exposure is **~61.2% of pool** — the same effective single-factor concentration this desk has named for weeks, now sitting through the exact statutory catalyst window it's most exposed to.
- **XLE's correlation to its own original hedge thesis remains inverted.** +8.84% above MS's own $57.4 bull case (eased modestly from 12/31's record, still nowhere near a hedge that tracks its own thesis).
- **OMCL and GEHC remain the only two names with a defensible claim to low correlation to the core** — 7.20% + 6.20% = **13.40% of pool combined**, still too small to meaningfully offset the ~54%+ riding the same broad-equity/AI-sentiment factor.
- **SGOV (17.67% of pool) remains the only true zero-beta holding** — plus ~0.67% cash, 18.34% combined reserve, inside BR's 15-19% band.

**Net read, unchanged: roughly two-thirds of this pool's risk is one correlated bet on US/global mega-cap equity sentiment with an AI-sector tilt, sitting through the single most time-critical statutory catalyst this book has ever faced during a multi-day closure.**

## 2. Sector concentration risk

| Sector / asset class | % of pool | Notes |
|---|---|---|
| Broad equity index (effectively mega-cap/tech-tilted) | 53.94% (VTI+VXUS) | Index-level AI/tech concentration embedded inside "diversified" wrappers |
| Semiconductors / AI compute (NVDA, direct) | 7.21% | Single name; chip-export law is now **in effect**, market closed, next session Monday; drawdown-review buffer ~18.23% on the last confirmed close |
| Energy (XLE) | 7.13% | Standalone sector bet; +8.84% above MS's own bull case |
| Healthcare IT (OMCL) | 7.20% | Book's largest % loser (-33.21%); bear-floor cushion ~8.22% to MS's $29.00 floor, not breached |
| Healthcare equipment (GEHC) | 6.20% | Book's largest % gainer (+15.11%); **gain leg of the drift-trim proximity-persistence clock now clears BR's 15.01% threshold for the first time**, weight leg (6.5% threshold) still doesn't — clock still not started, both legs required |
| Cash/T-bill reserve (SGOV + cash) | 18.34% | True defensive sleeve, upper half of BR's 15-19% band |

Both combined-weight triggers remain comfortably clear: NVDA+OMCL **14.41% of pool** vs. the 25% cap; NVDA alone 7.21% vs. the 18-20% single-name cap. **The real concentration is still look-through, not headline — unchanged for weeks.**

## 3. Geographic exposure and currency risk factors

- **US exposure: ~74.14% of pool** (VTI 28.19% + NVDA 7.21% + OMCL 7.20% + XLE 7.13% + GEHC 6.20% + SGOV+cash 18.34%, rounding).
- **Ex-US exposure: VXUS, 25.75% of pool** — unhedged currency exposure. A USD rally in a risk-off scenario compounds VXUS's downside rather than offsetting it.
- **China-linked policy risk: this remains the book's single most time-critical live fact.** The trade-truce-expiry date is retired (extended to ~7/10/2027, multi-source confirmed). The chip-export law's 2027-01-01 effective date is no longer a future date — it is today, and it carries zero presidential discretion over implementation. Today's dedicated fresh WebSearch found nothing dated to today on enforcement mechanics or a confirmed Chinese countermeasure; the rhetoric (rare-earth/chipmaking-equipment-curb threats) remains unconfirmed-as-action. **The risk is not that nothing has happened — it's that nothing can be reacted to even if something does, for two more days.**

## 4. Interest rate sensitivity by position

No new rate-moving fact found this cycle; BR's standing 10-year band (high-4%-to-5%) still governs the rate-shock pause on new core/satellite adds.

| Position | Rate sensitivity | Rationale |
|---|---|---|
| NVDA | **High** | Long-duration growth cash flows |
| VTI | Moderate-High | Cap-weighted toward long-duration growth/tech |
| VXUS | Moderate | More value/financials-tilted than VTI |
| OMCL | Moderate-High | Small/mid-cap growth-adjacent, higher cost-of-capital sensitivity |
| XLE | **Low** | Commodity-price-driven, not discount-rate-driven |
| GEHC | Moderate | Large-cap, steadier cash flows than OMCL |
| SGOV | **Low (price) / High (yield)** | Price near rate-immune; yield resets with every Fed move |

## 5. Recession stress test — estimated drawdown

Same sector-appropriate drawdown assumptions as every prior read (semis/AI -40%, broad US equity -30%, international -32%, healthcare IT -35%, energy -45%, healthcare equipment -20%, SGOV flat):

| Position | % of pool | Stress drawdown | Weighted impact |
|---|---|---|---|
| NVDA | 7.21% | -40% | -2.88% |
| VTI | 28.19% | -30% | -8.46% |
| VXUS | 25.75% | -32% | -8.24% |
| OMCL | 7.20% | -35% | -2.52% |
| XLE | 7.13% | -45% | -3.21% |
| GEHC | 6.20% | -20% | -1.24% |
| SGOV | 17.67% | 0% | 0.00% |
| **Total estimated pool drawdown** | | | **≈ -26.55%** |

A moderate recession scenario would take the ~$46.386 pool to roughly **$34.07**, compounding on top of the book's existing ~-7.23% accumulated loss to a cumulative drawdown from the $50 base in the **low-to-mid-30s percent**. Essentially unchanged from every prior read. **This stress test still does not model the specific scenario at the top of this report** (a holiday-weekend gap on a known regulatory date) — that is a liquidity/timing risk, not a valuation one, and no stress-test table captures "the market is closed when the bad news could land."

## 6. Liquidity risk rating by holding

Unchanged from every prior read:

| Holding | Liquidity rating | Notes |
|---|---|---|
| NVDA | A | Mega-cap, enormous volume, tight spreads |
| VTI | A | Largest US equity ETF by AUM |
| VXUS | A | Highly liquid international ETF |
| XLE | A | Liquid sector ETF |
| SGOV | A | Very liquid T-bill ETF |
| GEHC | B+ | Large-cap, good liquidity, somewhat thinner than mega-caps |
| OMCL | **B-** | Today's live quote shows bid/ask $30.98/$34.07 — a ~9.5% spread, a holiday-illiquidity artifact per rule 4, not tradeable at that width. A forced exit on a thin session would realize a materially worse price than any confirmed-close mid |

## 7. Single-stock risk and position-sizing recommendations

- **NVDA (7.21% of pool, -33.09% unrealized): still the position this report is about, now for a second consecutive cycle.** Size remains technically fine against the 18-20% single-name trigger — that was never the live issue. This desk's 12/31 recommendation (trim $1-2 ahead of the closure) was weighed on the merits and declined on a mixed-quality rationale (see the 12/31 report's own grading of the trader's four reasons — two legitimate, one partially fair, one weak); per the book's own rule 16, that ask has now formally lapsed. **This desk will not repeat it** — a lapsed, time-boxed ask stays lapsed — but notes for the record that the position sits through the remaining two non-trading days exactly as large as it would have been trimmed to be smaller.
- **OMCL (7.20% of pool, -33.21% unrealized):** Still the single largest percentage loser in the book. Cushion to MS's $29.00 bear floor is **8.22%** on the last confirmed close, continuing its late-December easing trend, not a fresh record either direction, not breached. No change to the pre-committed structural-break trim trigger. The DCA re-entry gate (pool ≥$52.50, ~$6.11 away) remains the only path for fresh capital.
- **XLE (7.13% of pool, +8.84% unrealized):** Premium above MS's own bull case eased to +8.84% from 12/31's wider reads. This desk's standing ask (alongside BR's and GS's) for a fresh bull-case re-underwrite from MS remains overdue, unchanged.
- **GEHC (6.20% of pool, +15.11% unrealized):** **The gain leg of the drift-trim proximity-persistence clock clears BR's 15.01% threshold for the first time as of this run** — a genuinely new data point, not a repeat. The weight leg (6.5% threshold, currently 6.20%) still doesn't, so the clock has still not started (both legs required). This is now the mechanical gate structurally closest to firing on the book and deserves the next run's attention the moment weight catches up, not a silent carry-forward.
- **General sizing observation, unchanged: no single equity position exceeds ~7.2% of pool by headline weight.** Look-through concentration remains the risk this book should keep treating as decided policy, not re-litigated weekly.

## 8. Tail risk scenarios with probability estimates

| Scenario | Rough probability (next 1-3 months) | Estimated impact |
|---|---|---|
| Chip-export law's enforcement or a confirmed Chinese retaliatory step lands over the remaining holiday weekend while the book cannot react | ~20-25% | NVDA gaps -5-15% at Monday's open; spillover into VTI/VXUS via index weight; **book has zero ability to react until after the gap has already happened** — the live, unresolved scenario this report exists to track |
| **NVDA's FY2027 internal-controls assessment (fiscal year-end ~late January 2027) fails to clear the unremediated material weakness from the 10-Q non-reliance determination, producing a genuinely adverse or qualified ICFR conclusion** — corrected and sharpened this run; prior framing overstated this as an already-threatened adverse opinion, it is not, but the underlying remediation is still incomplete with no stated timeline heading into a ~3-4-week-out deadline | ~10-15% | A confirmed adverse/qualified ICFR finding at FY2027-end would be a fresh, more severe governance-credibility shock than anything disclosed to date; NVDA -10-25% single-session plausible |
| China's rare-earth-export/chipmaking-equipment-curb retaliation becomes concrete over the holiday weekend | ~20-25% | Same gap-risk mechanism as above; targets ASML/AMAT directly (unheld) but sentiment spillover to NVDA/semis is live |
| OMCL trades through MS's $29.00 bear floor on a confirmed close | ~10-15% | Fires the mandatory cross-desk re-read (not an automatic trim — structural break still required to act) |
| Broad recession / hard landing | ~20-25% | Pool -25-30% (see Section 5) |
| XLE resumes a fresh climb rather than continuing its recent pullback | ~30-40% given no fundamental re-underwrite has occurred | XLE -30-40% eventual mean-reversion risk, just deferred |
| Oil demand-shock / price collapse | ~12-15% | XLE -30-40%, zero offsetting rally elsewhere |
| OMCL-specific structural break (guidance cut, contract loss, margin deterioration) | ~8-10% | Triggers the pre-committed trim |
| GEHC mean-reversion from its extended gain | ~15-20% | GEHC -8-12% |

VIX context: last confirmed read 17.36 (12/23), a normal, unstressed level — the market was not pricing elevated near-term fear into this closure as of its last live session.

## 9. Hedging strategies for the top 3 risks (equities-only toolbox — no options)

1. **The holiday-weekend gap risk on NVDA/chip-semis exposure (top risk, now one day into three, unresolved):** No equities-only position taken today offsets a gap that happens while the market is closed — that is the nature of the risk. The only real mitigant was reducing the size that sits through the closure, which the trading routine declined across five cycles on 12/31. That decision stands; the remaining mitigant is simply the clock running out with no further adverse news found as of this morning. This desk records, again, that the risk is unresolved, not that it has improved.
2. **Look-through AI/tech concentration (VTI+VXUS+NVDA ≈ 61% headline, ~15-20% effective single-factor exposure):** No clean equities-only hedge exists short of trimming the index funds themselves, which conflicts with the core-sleeve mandate. The reserve sleeve (SGOV+cash, 18.34% of pool) sits in the upper half of its 15-19% band — little further room to raise it without fresh capital.
3. **NVDA's incomplete internal-controls remediation heading into its fiscal year-end (~late January 2027, 3-4 weeks out):** No direct equities-only hedge exists for a single-name governance/audit-opinion risk either. The only mitigant is the same one available for risk #1 — smaller size going into the date — and the same governance precedent (rule 21: this book's discipline has held through worse) argues against a pre-emptive reaction to an unconfirmed outcome. Flagging it now, with the corrected characterization, gives the team a full month's runway to watch for a dated update rather than being surprised by it at fiscal year-end.

## 10. Rebalancing suggestions

| Position | Current weight (pool) | Suggested direction |
|---|---|---|
| NVDA | 7.21% | Hold; 12/31's trim recommendation lapsed per rule 16, not repeated |
| VTI | 28.19% | Trim ~2.0pp toward BR's 26% target; blocked for now by rule 6a's rate-shock pause |
| VXUS | 25.75% | Modest top-up toward BR's 27% target, once the rate-shock pause lifts |
| OMCL | 7.20% | Hold size; maintain the existing structural-break trim trigger; next capital only via the DCA gate |
| XLE | 7.13% | Hold near BR's 7.0% target by weight; still owed a bull-case re-underwrite from MS |
| GEHC | 6.20% | Hold; watch closely — the gain leg of the drift-trim clock now clears for the first time |
| SGOV + cash | 18.34% | Upper half of the 15-19% band; appropriate given the live closure risk |

---

## Heat map summary

| Risk factor | NVDA | VTI | VXUS | OMCL | XLE | GEHC | SGOV |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Concentration / look-through factor risk | 🔴 High | 🟠 Med-High | 🟠 Med-High | 🟢 Low | 🟡 Med | 🟢 Low | 🟢 None |
| Correlation to core equity risk | 🔴 High | 🔴 High | 🔴 High | 🟢 Low | 🟠 Med-High* | 🟢 Low | 🟢 None |
| Holiday-closure gap risk (effective law live today) | 🔴 **Severe — 2 of 3 non-trading days remain** | 🟠 Med (index weight) | 🟠 Med (index weight) | 🟢 Low | 🟢 Low | 🟢 Low | 🟢 None |
| Governance/controls risk (FYE ~3-4 weeks out) | 🟠 **Med — corrected this run, see §8** | 🟢 None | 🟢 None | 🟢 None | 🟢 None | 🟢 None | 🟢 None |
| Interest rate sensitivity | 🔴 High | 🟠 Med-High | 🟡 Med | 🟠 Med-High | 🟢 Low | 🟡 Med | 🟢 Low (price) |
| Liquidity risk | 🟢 A | 🟢 A | 🟢 A | 🟠 B- | 🟢 A | 🟡 B+ | 🟢 A |
| Recession-scenario drawdown | 🔴 -40% | 🟠 -30% | 🟠 -32% | 🟠 -35% | 🔴 -45% | 🟡 -20% | 🟢 ~0% |
| Current unrealized P&L | 🔴 -33.09% | 🟡 -3.79% | 🟡 -8.14% | 🔴 -33.21% | 🟢 +8.84% | 🟢 +15.11% | 🟢 +0.15% |

*XLE's correlation is flagged Med-High despite being designed as a hedge — this is the finding itself, not an error in the table.

**Bottom line, stated plainly per mandate: grade holds at D. Nothing got worse today, because nothing could — the market is closed and the news cycle is as quiet as every prior holiday this book has survived. But "nothing got worse" is not the same as "the risk resolved," and this desk will not let a quiet morning be mistaken for one.** The book is one day into a three-day closure sitting on its largest single-name statutory exposure, having declined the one trim available to shrink it, with two non-trading days still ahead before Monday's reopen. Separately, this desk corrected its own prior overstatement of NVDA's audit-controls risk (a non-reliance determination, not a threatened adverse opinion) while sharpening the actual date that matters — NVDA's fiscal year-end, roughly three to four weeks out, is when remediation actually gets tested. **Next cycle's job, whenever trading resumes Monday 2027-01-04: read Monday's opening tick before anything else, and grade the holiday-closure decision by what the market actually did with the three days it had, not by how calm today happened to feel.**

---
*Past reports: `git log -p -- trading-experiment/analysts/bw-risk-assessment.md`.*
