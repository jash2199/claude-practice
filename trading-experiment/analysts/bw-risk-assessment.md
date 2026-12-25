# BW Risk Assessment — 2026-12-25 ~13:43 ET

**Overall portfolio risk grade: D+** (unchanged from this morning's 09:43 ET read and from every read since 12/23 — nothing has structurally resolved, and holding a grade steady through four straight days of dead air is itself a finding, not an oversight: the risks haven't gone away, the market has just stopped pricing them for a long weekend.)

**Single biggest risk right now: the book is sitting inside a four-calendar-day blackout (Thu 1pm ET half-day close → Mon open) with its single largest live binary catalyst — the chip-export-control package on the President's desk, statutory deadline ~1/1/2027 — still genuinely unresolved, and zero ability to react to whatever happens over the weekend.** A fresh search this run again found no signature, veto, or new NVDA/Huang-dated development for 12/25 — the chronic dateline wall holds a seventh straight day. That is not nothing: every prior window like this (Thanksgiving) resolved quietly, but every prior window also had a smaller catalyst sitting on top of it than a presidential decision that gaps the book's largest position on Monday's open with three-plus days of reaction priced in at once, in an equities-only, no-stop-loss account that cannot react intraday. A close second, and the more persistent structural problem this report exists to keep surfacing: **this book's "diversification" is weaker than its headline sleeve labels suggest**, and its one dedicated hedge has stopped hedging (see Correlation analysis below).

---

## Portfolio snapshot (ground truth, `get_portfolio`/`get_equity_positions`/`get_equity_quotes`, 2026-12-24 confirmed close — market closed 12/25, no new session data)

| Holding | Qty | Avg cost | Last price (12/24 close) | Position value | % of pool ($47.08) | % of equity | Unrealized P&L |
|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $141.83 | ~$3.52 | 7.48% | 7.53% | **-29.6%** |
| VTI | 0.036690 | $370.40 | $364.785 | ~$13.38 | 28.43% | 28.62% | -1.5% |
| VXUS | 0.154525 | $84.13 | $78.465 | ~$12.12 | 25.75% | 25.93% | -6.7% |
| OMCL | 0.106405 | $46.99 | $32.17 | ~$3.42 | 7.27% | 7.32% | **-31.5%** |
| XLE | 0.052715 | $57.67 | $62.075 | ~$3.27 | 6.95% | 7.00% | +7.6% |
| GEHC | 0.036393 | $68.69 | $79.61 | ~$2.90 | 6.15% | 6.20% | +15.9% |
| SGOV | 0.081551 | $100.31 | $100.37 | ~$8.19 | 17.38% | 17.50% | +0.06% |
| Cash (deployable) | — | — | — | $0.31 | 0.66% | — | — |
| **Pool total** | | | | **~$47.08** | **100%** | | **-5.84% accumulated** |

($50.00 of the $97.08 account total is Jash's untouchable reserve and is excluded from every weight below.)

## 1. Correlation analysis between holdings

The book's real correlation structure is tighter than its seven-ticker, "six sleeves" appearance suggests:

- **VTI and VXUS are not independent of NVDA.** Both are cap-weighted index funds; NVDA, and the handful of mega-cap AI-adjacent names it trades alongside (MSFT, AAPL, AMZN, META, GOOG, AVGO), are top-10-weight constituents of VTI and increasingly material in VXUS's developed-market sleeve. A Huang-probe shock or a hard-line chip-export signing doesn't just hit the 7.5%-weighted NVDA position directly — it leaks into 54.2% of the pool (VTI+VXUS) through index composition. **Effective AI/mega-cap-tech single-factor exposure is materially above the 7.5% headline NVDA number — closer to 15-20% of pool when VTI/VXUS's own tech weighting is accounted for.**
- **XLE's correlation has inverted from its original design.** It was added as a Hormuz/supply-shock hedge — something that should rally when the rest of the book sells off on oil-shock fear. BR's and BW's own prior reports (independently, over several weeks) found the opposite: XLE now rallies hardest on quiet, catalyst-free days and sits priced above even MS's bull-case DCF (+7.6% above $57.4, -40%+ overvalued at base case) while the Hormuz/Red Sea premium that justified the entry has largely faded. **A position bought as a negative-correlation hedge is now a positive-correlation, valuation-extreme bet — that is strictly worse than having no hedge at all, because it fails exactly when it's needed.**
- **OMCL and GEHC are the only two names with a defensible claim to low correlation to the core.** Healthcare IT (OMCL) and healthcare equipment (GEHC) demand cycles run on hospital capex and reimbursement policy, not Nasdaq sentiment or oil prices — both should (and historically have) decoupled from NVDA-driven moves. But at 7.27%+6.15% = 13.4% of pool combined, they're too small to offset the ~54-70% of pool riding the same broad-equity/AI-sentiment factor.
- **SGOV is the only true zero-beta holding** (17.38% of pool) — it is cash-equivalent duration, not equity risk, and is the book's only genuine ballast today.

**Net read: roughly two-thirds of this pool's risk is one correlated bet on US/global mega-cap equity sentiment with an AI-sector tilt, a sliver of healthcare diversification, a broken hedge, and a fifth of the pool in cash-like insurance.** That is a materially different risk picture than "seven diversified holdings across sectors and geographies."

## 2. Sector concentration risk

| Sector / asset class | % of pool | Notes |
|---|---|---|
| Broad equity index (effectively mega-cap/tech-tilted) | 54.18% (VTI+VXUS) | Index-level AI/tech concentration embedded inside "diversified" wrappers |
| Semiconductors / AI compute (NVDA, direct) | 7.48% | Single name, active governance/espionage overhang |
| Energy (XLE) | 6.95% | Broken-hedge, valuation-extreme |
| Healthcare IT (OMCL) | 7.27% | Book's largest % loser, near a multiply-retested bear floor |
| Healthcare equipment (GEHC) | 6.15% | Only position with a clean double-digit gain |
| Cash/T-bill reserve (SGOV + cash) | 18.04% | True defensive sleeve |

Direct-equity sector concentration (ex-fund) looks fine on paper — no single satellite exceeds ~7.5% of pool, both combined-weight triggers (NVDA+OMCL 25% cap, currently ~14.75%; single-name 18-20% cap) are comfortably clear. **The real concentration is look-through, not headline: once VTI/VXUS's own tech weighting is added back in, "tech/AI" is not a 7.5% sector bet, it is closer to the single largest factor exposure in the book.**

## 3. Geographic exposure and currency risk factors

- **US exposure:** ~82.6% of pool (VTI 28.43% + NVDA 7.48% + OMCL 7.27% + XLE 6.95% + GEHC 6.15% + SGOV 17.38% — SGOV and the US-domiciled satellites all settle in USD with no direct FX translation risk).
- **Ex-US exposure:** VXUS, 25.75% of pool — developed + emerging international equities, unhedged currency exposure. A USD rally (plausible in a global risk-off/flight-to-the-dollar scenario, which is also exactly when VXUS's underlying equities would be falling) compounds VXUS's downside rather than offsetting it — this is **not** a currency diversifier against the book's own primary risk scenario, it's a second exposure to the same scenario.
- **China-linked policy risk is embedded, not geographic:** the unsigned chip-export package is a US-domestic policy action with its primary transmission channel into NVDA's own China-exposed revenue assumptions (already modeled at zero incremental China data-center compute by MS) and into VTI/VXUS's mega-cap tech weighting. This is a cross-cutting risk factor, not something a geographic rebalance can diversify away.

## 4. Interest rate sensitivity by position

| Position | Rate sensitivity | Rationale |
|---|---|---|
| NVDA | **High** | Long-duration growth cash flows; BW/MS have both already flagged the ~5.0% 10-yr level as keeping the rate-shock pause in effect |
| VTI | Moderate-High | Cap-weighted toward long-duration growth/tech names |
| VXUS | Moderate | More value/financials-tilted than VTI; still rate-sensitive via global discount rates |
| OMCL | Moderate-High | Small/mid-cap growth-adjacent name, higher cost-of-capital sensitivity |
| XLE | **Low** | Energy equities are commodity-price-driven, not discount-rate-driven, as a rule |
| GEHC | Moderate | Large-cap, moderate duration, steadier cash flows than OMCL |
| SGOV | **Low (price) / High (yield)** | 0-3mo T-bill fund — price is nearly rate-immune by design, but its ~4.0-4.5% yield resets with every Fed move; a cutting cycle lowers income on the reserve sleeve, not its principal |

## 5. Recession stress test — estimated drawdown

Applying sector-appropriate historical recession drawdown assumptions (semis/AI capex -40%, broad US equity -30%, international -32% given USD-strength compounding, small/mid-cap healthcare IT -35%, energy equities -45% on demand destruction — historically the sector that falls hardest despite its "inflation hedge" reputation, healthcare equipment -20% as the most defensive satellite, SGOV flat-to-slightly-positive as short rates get cut):

| Position | % of pool | Stress drawdown | Weighted impact |
|---|---|---|---|
| NVDA | 7.48% | -40% | -2.99% |
| VTI | 28.43% | -30% | -8.53% |
| VXUS | 25.75% | -32% | -8.24% |
| OMCL | 7.27% | -35% | -2.54% |
| XLE | 6.95% | -45% | -3.13% |
| GEHC | 6.15% | -20% | -1.23% |
| SGOV | 17.38% | 0% | 0.00% |
| **Total estimated pool drawdown** | | | **≈ -26.7%** |

A moderate recession scenario would take the ~$47.08 pool to roughly **$34.50**, compounding on top of the book's existing -5.84% accumulated loss to a cumulative drawdown in the low-30s percent from deployed capital. The reserve sleeve (SGOV+cash, 18.04%) is the only line item that doesn't make this worse — it is doing real work, but at under a fifth of the pool it caps the floor, it doesn't change the direction.

## 6. Liquidity risk rating by holding

| Holding | Liquidity rating | Notes |
|---|---|---|
| NVDA | A | Mega-cap, enormous regular-hours volume, tight spreads |
| VTI | A | Largest US equity ETF by AUM, extremely tight spreads |
| VXUS | A | Highly liquid international ETF |
| XLE | A | Liquid sector ETF, tight regular-hours spreads |
| SGOV | A | Very liquid T-bill ETF, minimal spread |
| GEHC | B+ | Large-cap, good regular-hours liquidity, somewhat thinner than the mega-caps |
| OMCL | **B-** | The book's one real liquidity outlier — regular-hours spreads are acceptable (~0.5-1%), but pre-market spreads have repeatedly blown out to 14-20%+ (logged multiple times in state.md) and have had to be discarded as unusable for valuation. This is the only holding where a forced pre-market exit would realize a materially worse price than the quoted mid. |

## 7. Single-stock risk and position-sizing recommendations

- **NVDA (7.48% of pool, -29.6% unrealized):** This is not an ordinary single-name risk. NVDA carries an *active, unresolved governance/national-security overhang* — a board-retained outside-counsel investigation, an admitted (per Huang's own congressional testimony) chip-diversion history, a delinquent 10-Q with disclosed internal-control material weaknesses and an auditor adverse-opinion warning, and a credit downgrade (S&P AA→AA-) explicitly citing governance risk — stacked on top of normal semiconductor-cycle and valuation risk. The position's own size is appropriately contained (well under the 18-20% single-name trigger), and that containment is doing real work. **Recommendation: hold the position-size discipline exactly as-is; do not let any future rally talk this book into adding size while the three-leg governance disqualifier remains unresolved.** The sizing framework is sound — the underlying risk is not going away on its own schedule.
- **OMCL (7.27% of pool, -31.5% unrealized):** The single largest percentage loser in the book, sitting with a cushion to MS's $29.0 bear floor that has compressed to single digits on multiple reads this month. The pre-committed trim mechanism (structural break → 50% trim) is the right design and remains the correct answer — **but note plainly: this is a losing position being held on "no structural break found" rather than on a thesis that is working.** That is a defensible, disciplined hold, not a vindicated one. Size is appropriate; do not add without a far more skeptical bar than the existing DCA gate currently applies.
- **XLE (6.95% of pool, +7.6% unrealized) and GEHC (6.15% of pool, +15.9% unrealized):** Both sit at or near their BR-assigned target weights. No sizing change is mechanically required. The risk here is not size, it's role — see Correlation analysis above for XLE, and note GEHC's extended gain (+15.9%) means it is the position most exposed to a sharp mean-reversion if its own re-rating thesis stalls.
- **General sizing observation:** No single equity position exceeds ~7.5% of pool — genuinely disciplined by small-account standards. The risk this book should stop re-litigating and start treating as decided is the *look-through* concentration documented above, not any one position's standalone size.

## 8. Tail risk scenarios with probability estimates

| Scenario | Rough probability (next 1-3 months) | Estimated impact |
|---|---|---|
| Chip-export bill signed in a maximally restrictive form (or vetoed, then overridden on harsher terms) | ~20-25% | NVDA -10-20%; spillover into VTI/VXUS via index weight |
| NVDA governance disqualifier fires for real — a confirmed national-security/trade-secret finding, or a further board action limiting Huang's authority | ~10-15% | NVDA -30-50% single-session gap; the book's most severe single-event tail, with real (if smaller) contagion into VTI/VXUS |
| Broad recession / hard landing | ~20-25% (standard base-rate for a late-cycle economy with an inverted-then-un-inverted curve history) | Pool -25-30% (see Section 5) |
| Oil demand-shock / price collapse | ~12-15% | XLE -30-40%, with zero offsetting rally elsewhere since the hedge correlation has already broken |
| OMCL-specific structural break (guidance cut, contract loss, margin deterioration) | ~8-10% | Triggers the pre-committed 50% trim; realizes the loss rather than compounding it further |
| GEHC mean-reversion from its current extended gain with no fresh catalyst | ~15-20% | GEHC -8-12%, giving back a meaningful share of the unrealized +15.9% |
| A full, clean resolution of the Huang/governance situation (favorable tail) | ~15-20% | NVDA +15-25%, the one upside tail worth naming for balance |

## 9. Hedging strategies for the top 3 risks (equities-only toolbox — no options)

1. **Look-through AI/tech concentration (VTI+VXUS+NVDA ≈ 54-70% effective factor exposure):** There is no clean equities-only hedge for index-embedded mega-cap-tech weight short of trimming the index funds themselves, which conflicts with the core-sleeve mandate. The most honest equities-only mitigant is to **raise the reserve sleeve (SGOV+cash) modestly above its current 18.04%**, explicitly earmarked against this factor risk rather than treated as generic dry powder — cash is the only asset in the book that has zero correlation to this exposure.
2. **XLE's broken hedge:** Either (a) accept XLE for what it now is — a standalone, valuation-stretched energy bet, not a hedge, and size it accordingly (it already sits at BR's reduced 7.0% target, which is the right direction), or (b) if a genuine supply-shock hedge is still wanted, consider a low-beta/defensive-sector equity (consumer staples or utilities) as a true alternative — these sectors have a longer, more consistent record of outperforming in broad equity drawdowns than energy does, without energy's commodity-price whipsaw.
3. **NVDA governance tail:** Cannot be hedged directly in an equities-only, no-options book. The only real mitigant is what's already in place — strict adherence to the 18-20% single-name cap and the 25% combined NVDA+OMCL cap, so a worst-case NVDA gap cannot inflict more than its contained share of the pool. Recommend treating any future NVDA rally as an opportunity to *trim toward the lower end* of its historical weight band, not to let concentration drift back up on pure price appreciation, exactly as the original 2026-07-22 concentration trigger was designed to prevent.

## 10. Rebalancing suggestions

| Position | Current weight (pool) | Suggested direction |
|---|---|---|
| VTI | 28.43% | Trim ~1-2pp toward BR's 26% target; proceeds split between VXUS top-up and reserve sleeve |
| VXUS | 25.75% | Modest top-up toward BR's 27% target, funded from the VTI trim above |
| NVDA | 7.48% | Hold size; no add while the governance disqualifier is open, regardless of price action |
| OMCL | 7.27% | Hold size; maintain the existing structural-break trim trigger, do not loosen it |
| XLE | 6.95% | Hold at BR's 7.0% target; do not let further valuation-extreme drift push it toward the 8.5% ceiling unreviewed |
| GEHC | 6.15% | Hold; watch for mean-reversion risk given the extended +15.9% gain |
| SGOV + cash | 18.04% | Nudge toward the top of the 15-19% band (or modestly above it) while the chip-export-bill binary and the holiday blackout remain unresolved; revert to the standing band once the bill resolves one way or the other |

---

## Heat map summary

| Risk factor | NVDA | VTI | VXUS | OMCL | XLE | GEHC | SGOV |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Concentration / look-through factor risk | 🔴 High | 🟠 Med-High | 🟠 Med-High | 🟢 Low | 🟡 Med | 🟢 Low | 🟢 None |
| Correlation to core equity risk | 🔴 High | 🔴 High | 🔴 High | 🟢 Low | 🟠 Med-High* | 🟢 Low | 🟢 None |
| Interest rate sensitivity | 🔴 High | 🟠 Med-High | 🟡 Med | 🟠 Med-High | 🟢 Low | 🟡 Med | 🟢 Low (price) |
| Liquidity risk | 🟢 A | 🟢 A | 🟢 A | 🟠 B- | 🟢 A | 🟡 B+ | 🟢 A |
| Single-name/idiosyncratic risk | 🔴 Severe (governance) | 🟢 Low | 🟢 Low | 🟠 High (DCA/bear floor) | 🟡 Med (valuation) | 🟡 Med (reversion) | 🟢 None |
| Recession-scenario drawdown | 🔴 -40% | 🟠 -30% | 🟠 -32% | 🟠 -35% | 🔴 -45% | 🟡 -20% | 🟢 ~0% |
| Current unrealized P&L | 🔴 -29.6% | 🟡 -1.5% | 🟡 -6.7% | 🔴 -31.5% | 🟢 +7.6% | 🟢 +15.9% | 🟢 +0.1% |

*XLE's correlation is flagged Med-High despite being designed as a hedge — this is the finding itself, not an error in the table.

**Bottom line, stated plainly per mandate: this is a small, disciplined book with good position-level hygiene (no single name breaches its cap, a real cash buffer exists, every trigger is pre-committed rather than reactive) sitting on top of a weaker-than-it-looks diversification picture (the "core" sleeves carry the same tech-sentiment risk as the satellite everyone watches) and one hedge that has quietly stopped doing its job. Neither of those two structural facts will be fixed by Monday's open, whatever the chip-export bill does. Grade: D+, holding, not drifting — and it should not improve until the look-through concentration or the XLE-hedge question actually gets addressed, not just logged again.**
