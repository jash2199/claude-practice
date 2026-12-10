# BW Risk Assessment — 2026-12-10, ~13:45 ET

## Overall portfolio risk grade: **D-** (downgraded from D at 09:42 ET today — the correlated selloff this morning's report flagged as "not replaying" has, in fact, fully replayed and then some by midday)

## Single biggest risk right now: **Every single position in this six-name book is red today, at the same time Jensen Huang is sitting for a classified House Intelligence Committee hearing on Chinese-espionage risk at NVDA — his fourth government appearance in two weeks — and this book still has zero non-equity hedge against either the correlation or the headline risk.**

This morning's 09:42 ET report logged a real-time observation that today's tape was *not* replaying the FOMC-day correlated selloff — NVDA/VTI/VXUS flat, only OMCL/GEHC moving. That observation is now **stale and reversed**: by ~13:41 ET (close to 4.5 hours into the session), every position is down, several sharply, and the move looks like broad tech/AI-capex-driven risk-off (consistent with reporting of a global tech selloff tied to AI-spending/profitability worries and continued hawkish Fed positioning), not a name-specific story. **This is the clean falsification case, not the one logged this morning**: a six-name book with "diversifiers" (XLE, GEHC) that are supposed to decouple on a bad day, and on today's bad day, none of them did.

Separately — and this is new, not carried over from any prior BW/GS/MS report this week — **Jensen Huang is in a closed-door, classified House Intelligence Committee hearing today (Thu 12/10)** on whether Chinese espionage targeting NVDA poses a national-security risk (Chairman Rick Crawford's panel; no public transcript will be released). This is reportedly Huang's fourth appearance before a federal committee in roughly two weeks (House Foreign Affairs, House Select Committee on China, a public Senate Banking hearing, and now this). **This desk flags a factual correction to this week's team narrative**: MS/GS have been characterizing NVDA's 10-Q as filing "clean" within its extension. Pulling the actual EDGAR 10-Q text (filed under the 12/9 extension deadline) shows the opposite — Item 4 states explicitly that **management will not consider the material weaknesses remediated until the relevant controls have operated effectively for a sufficient period, and that the timing of remediation completion is uncertain and current remediation actions may not be sufficient.** "Filed on time" and "clean" are not the same claim; only the first is true. The governance disqualifier framework (confirmed national-security finding, or board action against Huang) stays unfired, but a classified hearing happening same-day, with no public readout possible, is itself a tail-risk event this book cannot price and cannot hedge.

---

## Live portfolio snapshot (ground truth, Robinhood `get_portfolio` / `get_equity_positions` / `get_equity_quotes`, this run, ~18:41 UTC / 13:41 ET)

| Symbol | Qty (sh) | Avg cost | Last price | Value | Today's move | Unrealized P&L | % of equity | % of pool* |
|---|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $125.63 | $3.12 | **-5.41%** | **-37.62%** | 7.89% | 6.83% |
| VTI | 0.036690 | $370.40 | $348.47 | $12.79 | -2.65% | -5.92% | 32.32% | 27.99% |
| VXUS | 0.154525 | $84.13 | $78.39 | $12.11 | -2.86% | -6.83% | 30.62% | 26.52% |
| OMCL | 0.106405 | $46.99 | $31.51 | $3.35 | **-5.32%** | **-32.94%** | 8.48% | 7.34% |
| XLE | 0.086775 | $57.62 | $61.73 | $5.36 | -1.73% | +7.14% | 13.55% | 11.73% |
| GEHC | 0.036393 | $68.69 | $77.74 | $2.83 | -3.47% | +13.17% | 7.15% | 6.19% |
| **Equity total** | | | | **$39.56** | | | 100% | 86.62% |
| Deployable cash | | | | ~$6.11 | | — | — | 13.38% |
| **Trading pool\*** | | | | **~$45.67** | | | | 100% |
| Off-limits reserve | | | | ~$50.00 | | | | n/a |
| **Account total** | | | | **$95.67** | | | | |

\*Pool = equity value + deployable cash above the ~$50 reserve floor, matching BR's basis (targets: VTI 26% / VXUS 27% / NVDA 7% / XLE 12% / GEHC 4% / OMCL 10% / Cash 14%). **Pool: -8.67% (base $50)**, materially worse than this morning's -6.62% at 09:42 ET and worse than GS's 11:36 ET read of -8.26% — the selloff deepened through the session rather than stabilizing. **Zero trades since 12/9** (confirmed via `get_equity_orders`, no activity 12/9–present). **GEHC sits at 6.19% of pool vs. the 4% target (+2.19pp) — ~1.31pp under BR's 7.5% trim-review gate**, essentially flat versus this morning (6.17%) because GEHC's dollar value and the pool denominator both shrank at similar rates. **Cash is ~0.62pp under its 14% target** — closer to target than this morning purely because the equity sleeve lost value, not because cash grew.

---

## Heat map summary

| Risk category | Level | Note |
|---|---|---|
| Correlation / diversification failure | 🔴 **Severe** | All 6 positions red simultaneously today — the "decoupling" thesis from this morning did not hold through the session |
| Sector concentration | 🟡 **Elevated** | Healthcare (OMCL+GEHC) 15.63% of equity; look-through tech/AI via VTI understates true AI exposure |
| Geographic / currency | 🟢 **Low** | VXUS is the only real diversifier; FX risk itself is modest |
| Interest rate sensitivity | 🟡 **Elevated** | NVDA/VTI/VXUS remain the high-duration bloc; today's move reads as tech/AI-capex risk-off layered on a still-hawkish Fed backdrop |
| Recession stress (modeled) | 🔴 **Severe** | NVDA/OMCL already near or past the low end of modeled recession drawdowns, outside of an actual recession |
| Liquidity | 🟢 **Low** (all names) | No change — see §6 |
| Single-stock / sizing risk | 🔴 **Severe** | NVDA -37.6% and OMCL -32.9% unrealized, both un-stopped, both un-trimmed |
| Tail risk (political/governance, NVDA) | 🔴 **Severe, live today** | Classified Huang hearing in session now; no public readout possible, no hedge available |
| Hedge effectiveness (XLE/GEHC) | 🔴 **Failed today** | Both "diversifiers" red alongside the core bloc |
| Rebalancing discipline | 🟡 **Elevated** | GEHC gate unfired; no equivalent gate exists for NVDA or OMCL despite larger drawdowns |

---

## 1. Correlation analysis between holdings

- **The NVDA/VTI/VXUS bloc and the OMCL/GEHC pair, and even XLE, all moved together today.** NVDA -5.41%, VTI -2.65%, VXUS -2.86%, OMCL -5.32%, GEHC -3.47%, XLE -1.73% — every single position red, in a session this desk's own research ties to a broad tech/AI-capex-driven global selloff plus continuing hawkish-Fed positioning, not an NVDA-specific or OMCL/GEHC-specific headline (fresh searches for both found no dated 12/10 company-specific news). **This is the opposite of what this morning's 09:42 ET report observed** (muted, non-correlated tape) — logged here as the clean real-time correction: the correlated-bloc hypothesis holds on bad macro days, and today was a bad macro day for the whole book, diversifiers included.
- **XLE's role as a decoupling hedge failed today.** -1.73% is the smallest move in the book, but it is still a loss on the one position explicitly held to zig when the rest zags. On a day the whole tape is red, "least red" is not the same as "hedge working."
- **GEHC/OMCL correlation:** both red again, but with no fresh same-sector catalyst found — today reads as both riding broad risk-off beta, not a repeat of yesterday's isolated sector-pair move.
- **NVDA political/headline risk is now live, not hypothetical.** The classified Huang hearing is in session as of this report. A book with no non-equity hedge has no instrument to express a view on, or protect against, an outcome that by design will never be publicly disclosed in detail.

## 2. Sector concentration risk

| Sector | Holdings | % of equity |
|---|---|---|
| Diversified broad equity (US + ex-US) | VTI, VXUS | **62.94%** |
| Healthcare (two single names) | OMCL, GEHC | **15.63%** |
| Semiconductors/AI | NVDA | **7.89%** (understated — embedded again inside VTI's own tech weight) |
| Energy | XLE | **13.55%** |

Unchanged in character from yesterday's reports. Today's move is a reminder that "diversified" sectors (VTI/VXUS) are not immune to the same AI-capex/tech selloff dynamic that hits NVDA directly — the sector table understates correlation because it only measures labels, not common macro drivers.

## 3. Geographic exposure and currency risk

- **VTI:** 100% US equity, USD.
- **VXUS:** ex-US developed + emerging — the book's only real FX diversification sleeve; it fell nearly as much as VTI today (-2.86% vs. -2.65%), underlining that a global tech-driven selloff doesn't respect geography either.
- **NVDA, OMCL, GEHC, XLE:** US-domiciled, USD — NVDA's cross-border exposure remains regulatory/political (export-control review, Taiwan shipment reassessment, and now a live classified espionage hearing), not currency.
- **Net assessment unchanged:** direct FX risk is modest. The geographic risk that matters is still regulatory/political, concentrated in NVDA, and it is actively playing out today.

## 4. Interest rate sensitivity by position

| Position | Rate sensitivity | Today's move, in context |
|---|---|---|
| NVDA | **High** | -5.41% — largest move in the book; AI-capex-sentiment and rate-sensitivity both cutting the same direction today |
| VTI | **Moderate-High** | -2.65% — broad market following the tech leg down |
| VXUS | **Moderate** | -2.86% — roughly tracking VTI today, not behaving as the lower-beta name |
| OMCL | **Moderate** | -5.32% — largest move after NVDA; no name-specific catalyst found, reads as high-beta-to-risk-off rather than a pure rate story |
| GEHC | **Moderate-Low** | -3.47% — again moving with the pack despite "defensive healthcare" framing |
| XLE | **Low** | -1.73% — smallest move, consistent with lower rate-beta, but still red |

**This desk's read:** the "shock absorbs, then the bloc decouples" pattern this morning's report tentatively credited did not hold through the full session. Today should be logged as the stronger, more complete evidence point — correlated downside risk is the base case on any day with a broad macro/sentiment catalyst, and partial-day snapshots (like this morning's) are not reliable enough to revise that framework on.

## 5. Recession stress test (estimated equity-sleeve drawdown) — unchanged basis, now closer to live

| Position | Est. peak-to-trough drawdown in a moderate-severe recession | Where it stands now |
|---|---|---|
| NVDA | -30% to -50% further | **Already at -37.6% unrealized** — inside the modeled recession range without an actual recession, on governance/overhang alone |
| VTI | -25% to -35% | -5.9% unrealized — well inside modeled range, headroom remains |
| VXUS | -30% to -40% | -6.8% unrealized — headroom remains |
| OMCL | -25% to -40% (healthcare-IT, single-name, no moat premium) | **Already at -32.9% unrealized** — also inside modeled recession range pre-recession |
| XLE | -20% to -35% (energy-demand-sensitive in a downturn, despite near-term hedge role) | +7.1% unrealized — most headroom in the book |
| GEHC | -15% to -25% (more defensive healthcare-equipment profile) | +13.2% unrealized — most cushion in the book |

**Flag, stated plainly:** NVDA and OMCL have both already drawn down to within (NVDA) or near (OMCL) this desk's full modeled recession range — in an economy that, per this week's FOMC action, is not yet in recession. That is not a diversification or macro problem; it is two single-name bets that went wrong, sitting unmanaged.

## 6. Liquidity risk rating

| Holding | Liquidity rating | Basis |
|---|---|---|
| VTI | **Very high** | Mega-cap broad-market ETF, tightest spreads in the book |
| VXUS | **Very high** | Mega-cap international ETF |
| XLE | **Very high** | Large sector ETF |
| NVDA | **Very high** | Mega-cap, among the most liquid single names on the market |
| GEHC | **High** | Large-cap, ample daily volume |
| OMCL | **Moderate-high** | Small/mid-cap, thinner book than the other five, but not illiquid |

No change from prior reports. Liquidity is not this book's risk; sizing and correlation are.

## 7. Single stock risk and position sizing recommendations

- **NVDA (7.89% of equity, -37.62% unrealized): un-stopped, un-trimmed, now with a live classified-hearing catalyst on top of the existing governance/disclosure overhang.** This desk has said for weeks there is no sizing rule here beyond "let it ride." With a federal hearing in session today whose outcome the market will not see, that stance deserves another look rather than a repeat carry.
- **OMCL (8.48% of equity, -32.94% unrealized): now a larger % of equity than NVDA, with a materially worse drawdown than GEHC's trim-gate framework would tolerate if OMCL had an equivalent gate — and it doesn't.** BR's rebalancing framework has a documented, pre-committed trim trigger for GEHC (7.5%-of-pool gate). No analogous discipline exists for OMCL or NVDA despite both carrying larger unrealized losses. **This is a real asymmetry in how risk is being managed across the book's single names, and it should be closed, not carried forward silently.**
- **GEHC (7.15% of equity, +13.17% unrealized): the one single name actually in profit, and the one with an explicit trim plan.** No new risk flag.
- **Recommendation, stated plainly per mandate:** extend a GEHC-style falsifiable, pre-committed sizing rule to NVDA and OMCL — e.g., a drawdown-based review gate (such as "next close below current level by another 10% triggers a mandatory review, not an automatic sell") rather than leaving both to run with no stated risk limit at all. This desk does not place trades; this is a recommendation for BR/the trader to formalize.

## 8. Tail risk scenarios with probability estimates

| Scenario | Rough probability (next 1-4 weeks) | Portfolio impact |
|---|---|---|
| Classified hearing produces a leak, referral, or follow-up subpoena with adverse framing for NVDA | **~15-20%** | NVDA -10% to -25% single-day gap risk; no public transcript means this would likely arrive via leak or a committee statement rather than a scheduled release — minimal advance warning |
| NVDA's remediation timeline extends into another disclosure event (per the 10-Q's own "uncertain timing" language) before being resolved | **~30-35%** | NVDA -10% to -20% on the news; also the most likely path given management's own wording |
| Board action against Huang personally (resignation, removal, or formal rebuke) | **~5%** | NVDA -25%+ single-day; would also trip this desk's governance disqualifier threshold outright |
| Broad tech/AI-capex selloff (today's pattern) repeats or extends over the next 1-2 weeks | **~30%** | Correlated hit across NVDA/VTI/VXUS/OMCL simultaneously, as seen today — the book has no hedge against this scenario specifically because it is the scenario the "diversified" sleeve is supposed to protect against and didn't |
| Fed holds a dovish line at the next opportunity, tech sentiment stabilizes, no fresh NVDA governance news | **~25-30%** | Partial relief rally across the correlated bloc; GEHC/XLE least affected either way |

These are this desk's qualitative estimates, not derived from options pricing (none available — equities-only account) or a formal model; treat as directional, not precise.

## 9. Hedging strategies for the top 3 risks (equities-only toolbox — no options)

1. **Correlated-bloc / broad-tech-selloff risk (today's realized risk):** Within an equities-only, ~$46 pool, there is no clean hedge — short selling is not implied as available on a cash account, and there is no capital for a meaningful uncorrelated add. The only real lever is **reducing the size of the correlated sleeve itself** (trim NVDA and/or OMCL rather than add to VTI/VXUS, which only concentrates the same risk further).
2. **NVDA governance/political tail risk:** No equity hedge exists for a classified-hearing outcome. The only mitigant available in this toolbox is **position-size reduction on NVDA directly** — there is nothing else in a 6-name, no-options, no-short book that moves inversely to "adverse finding against an AI-chip CEO in a closed congressional hearing."
3. **Single-stock drawdown risk (NVDA + OMCL, both un-gated):** Formalize the drawdown-review-gate recommendation in §7 as the closest equities-only equivalent to a stop-loss, given fractional-share mechanics make a true stop order impractical at this account size.

**Bottom line, stated plainly:** this is not a hedging problem this toolbox can solve. It is a sizing-and-discipline problem, and sizing/discipline is the only lever actually available.

## 10. Rebalancing suggestions with allocation percentages

Against BR's stated targets (VTI 26% / VXUS 27% / NVDA 7% / XLE 12% / GEHC 4% / OMCL 10% / Cash 14%, measured against the ~$45.67 pool):

| Position | Current % of pool | Target | Gap | Suggested action |
|---|---|---|---|---|
| NVDA | 6.83% | 7% | -0.17pp | Roughly on target by weight alone — but §7's sizing flag stands regardless of weight |
| VTI | 27.99% | 26% | +1.99pp | Modest overweight; no action needed |
| VXUS | 26.52% | 27% | -0.48pp | Roughly on target |
| OMCL | 7.34% | 10% | -2.66pp | Underweight vs. target by price decay, not by trim — do not add into an un-gated, large unrealized loss |
| XLE | 11.73% | 12% | -0.27pp | Roughly on target |
| GEHC | 6.19% | 4% | **+2.19pp** | Overweight; **1.31pp from the 7.5% trim-review gate** — unchanged instruction stands, execute the pre-committed trim if/when the gate fires |
| Cash | 13.38% | 14% | -0.62pp | Slightly underweight; a reasonable use of any new deployable cash this week is to hold it rather than add into today's red tape |

**No change to the standing GEHC trim order.** New this run: this desk's own recommendation (§7) to extend an equivalent falsifiable gate to NVDA and OMCL, given both now carry larger unrealized losses than GEHC carries in excess weight.
