# BW Risk Assessment — 2026-12-28, ~13:42 ET

**Overall portfolio risk grade: D+** (held, unchanged from every read since 12/23). Nothing has newly broken, but nothing has been fixed either — this is a grade held on inertia, not earned by improvement.

**Single biggest risk right now: the one open question this desk itself raised this morning — whether the chip-export-bill "reversal" headline was real — is now resolved and cross-corroborated, and it resolved to the worst case, with zero offramp left, landing on a book that still hasn't addressed any of the structural issues this desk has flagged for weeks.** This morning (09:42 ET) this desk named a genuine sourcing-chain risk: GS, then MS, then this desk's own fresh search all independently reported the same thing — nobody but GS's original five outlets could confirm Trump's reported 12/27 reversal (won't sign, won't veto the Export Controls Modernization Act). As of the trader's 10:36 ET run, that gap closed: a fourth independent search (NBC, ABC, Gizmodo, Fox Business, The Hill, all quoting Trump's own words directly) confirms it decisively. **That is good process hygiene, and it should be logged as such — but the underlying fact it confirms is not good news.** The bill becomes law automatically on 2027-01-01 in its full as-passed, most-restrictive form, with no presidential signing-statement or discretionary-softening mechanism left in play — the one upside tail every desk had been carrying since mid-December is now closed for good. **Meanwhile, every structural risk this desk has named in the last two weeks is exactly where it was:** NVDA and OMCL — this book's two largest positions by original dollar commitment — are still sitting on unrealized losses of -30.2% and -31.0% respectively; the look-through AI/mega-cap-tech factor exposure running through VTI+VXUS (54.0% of pool) alongside NVDA (7.4%) is unaddressed; and XLE, bought as a supply-shock hedge, now trades **+8.47% above even MS's own bull-case fair value** — the widest gap on record, and it widened again intraday today while the rest of the book was mixed-to-flat. A grade held steady through a resolved sourcing question and an unresolved pile of structural flags is itself the finding.

---

## Portfolio snapshot (ground truth, `get_portfolio`/`get_equity_positions`/`get_equity_quotes`, live quotes ~13:41 ET, account 424593861)

| Holding | Qty | Avg cost | Last price (live, ~13:41 ET) | Position value | % of pool ($47.02) | Unrealized P&L |
|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $140.585 | ~$3.49 | 7.42% | **-30.2%** |
| VTI | 0.036690 | $370.40 | $363.85 | ~$13.35 | 28.39% | -1.8% |
| VXUS | 0.154525 | $84.13 | $77.93 | ~$12.04 | 25.61% | -7.4% |
| OMCL | 0.106405 | $46.99 | $32.4101 | ~$3.45 | 7.33% | **-31.0%** |
| XLE | 0.052715 | $57.67 | $62.26 | ~$3.28 | 6.98% | +8.0% |
| GEHC | 0.036393 | $68.69 | $80.13 | ~$2.92 | 6.20% | +16.7% |
| SGOV | 0.081551 | $100.31 | $100.375 | ~$8.19 | 17.41% | +0.06% |
| Cash (deployable) | — | — | — | $0.31 | 0.66% | — |
| **Pool total** | | | | **~$47.02** | **100%** | **≈ -5.95% accumulated (cost-basis)** |

($50.00 of the $97.02 account total is Jash's untouchable reserve, excluded from every weight below. Pool = total account value minus the $50 base.)

## 1. Correlation analysis between holdings

Unchanged structurally, reinforced by today's live tape:

- **VTI and VXUS are not independent of NVDA.** Both are cap-weighted index funds; NVDA and its mega-cap-AI peer set sit in the top-10 constituents of both. A chip-policy shock doesn't just hit the 7.42%-weighted NVDA position directly — it leaks into **54.0% of the pool** (VTI 28.39% + VXUS 25.61%) through index composition. **Effective AI/mega-cap-tech single-factor exposure remains closer to 15-20% of pool than the headline 7.42% NVDA number suggests**, once that look-through is counted.
- **XLE's correlation has inverted from its original design, and the gap is now the widest it has ever been.** Bought as a Hormuz/supply-shock hedge, it now trades **+8.47% above even MS's own bull-case DCF** ($62.26 vs. $57.4), up from +8.14% three days ago and +8.1% as of this morning — the opposite of what a hedge should do, and it is still widening on a day the rest of the book is mixed.
- **OMCL and GEHC remain the only two names with a defensible claim to low correlation to the core**, 7.33%+6.20% = **13.53% of pool combined** — still too small to offset the ~54-70% of pool riding the same broad-equity/AI-sentiment factor.
- **SGOV (17.41% of pool) remains the only true zero-beta holding.**

**Net read, unchanged: roughly two-thirds of this pool's risk is one correlated bet on US/global mega-cap equity sentiment with an AI-sector tilt, a sliver of healthcare diversification, a broken hedge, and a fifth of the pool in cash-like insurance.**

## 2. Sector concentration risk

| Sector / asset class | % of pool | Notes |
|---|---|---|
| Broad equity index (effectively mega-cap/tech-tilted) | 54.00% (VTI+VXUS) | Index-level AI/tech concentration embedded inside "diversified" wrappers |
| Semiconductors / AI compute (NVDA, direct) | 7.42% | Single name; chip-export law now confirmed to take effect 1/1/2027 with zero presidential discretion |
| Energy (XLE) | 6.98% | Broken-hedge, valuation-extreme, still widening |
| Healthcare IT (OMCL) | 7.33% | Book's largest % loser, cushion to MS's bear floor still compressed |
| Healthcare equipment (GEHC) | 6.20% | Book's largest % gainer |
| Cash/T-bill reserve (SGOV + cash) | 18.07% | True defensive sleeve |

No single direct-equity satellite exceeds ~7.4% of pool; both combined-weight triggers (NVDA+OMCL 25% cap, currently ~14.76%; single-name 18-20% cap) remain comfortably clear. **The real concentration is still look-through, not headline — unchanged finding, now in its fourth-plus consecutive week of being named without a policy response.**

## 3. Geographic exposure and currency risk factors

- **US exposure: ~83.3% of pool** (VTI 28.39% + NVDA 7.42% + OMCL 7.33% + XLE 6.98% + GEHC 6.20% + SGOV 17.41%).
- **Ex-US exposure: VXUS, 25.61% of pool** — unhedged currency exposure. A USD rally in a risk-off scenario compounds VXUS's downside rather than offsetting it; **not** a currency diversifier against the book's own primary risk scenario.
- **China-linked policy risk is embedded, not geographic.** The chip-export law's primary transmission channel runs into NVDA's own revenue assumptions (MS's model has carried zero incremental China data-center compute revenue for months, so the base case doesn't move) and into VTI/VXUS's mega-cap-tech weighting — not something a geographic rebalance can diversify away. The law's confirmed no-discretion form also directly names ASML's China-servicing business (unheld, GS's top rebuild priority) — this book has no direct exposure there, but it is the clearest read available on how the statute will actually bite in practice.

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
| NVDA | 7.42% | -40% | -2.97% |
| VTI | 28.39% | -30% | -8.52% |
| VXUS | 25.61% | -32% | -8.20% |
| OMCL | 7.33% | -35% | -2.57% |
| XLE | 6.98% | -45% | -3.14% |
| GEHC | 6.20% | -20% | -1.24% |
| SGOV | 17.41% | 0% | 0.00% |
| **Total estimated pool drawdown** | | | **≈ -26.6%** |

A moderate recession scenario would take the ~$47.02 pool to roughly **$34.50**, compounding on top of the book's existing ~-5.95% accumulated loss to a cumulative drawdown in the low-30s percent from deployed capital. Essentially unchanged from every prior read — the reserve sleeve (18.07%) remains the only line item that doesn't make this worse.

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
| OMCL | **B-** | Pre-market/after-hours spreads have repeatedly blown out to 14-20%+; the one holding where a forced off-hours exit would realize a materially worse price than the quoted mid |

## 7. Single-stock risk and position-sizing recommendations

- **NVDA (7.42% of pool, -30.2% unrealized):** Still carrying the active governance/national-security overhang (outside-counsel investigation, Huang's admitted chip-diversion testimony, delinquent 10-Q, S&P governance-cited downgrade) stacked on top of a chip-export law now confirmed to take effect 1/1/2027 in its most restrictive form, with no presidential discretion to soften it going forward. Size remains appropriately contained (well under the 18-20% trigger). **Recommendation unchanged: hold the sizing discipline exactly as-is; do not add on any rally while the three-leg governance disqualifier remains open, and do not treat today's now-confirmed chip-law resolution as de-risking — a confirmed-restrictive law with zero discretion left is not better news than an unresolved one, just more certain news, and the certainty cuts against the position, not for it.**
- **OMCL (7.33% of pool, -31.0% unrealized):** Still the single largest percentage loser in the book, still a disciplined hold on "no structural break found" rather than a vindicated thesis. No change to the pre-committed 50% trim trigger (fires only on a confirmed structural break — guidance cut, contract loss, or margin/bookings deterioration). Size is appropriate; do not add without a far more skeptical bar than the existing DCA gate applies.
- **XLE (6.98% of pool, +8.0% unrealized) and GEHC (6.20% of pool, +16.7% unrealized):** Both sit at or near BR-assigned target weights. XLE's valuation gap to its own hedge-thesis has widened to a new all-time high (+8.47% above MS's bull case) — see Correlation analysis; this is the book's single most mispriced holding by any DCF measure on the sheet. GEHC's extended gain means it remains the position most exposed to a sharp mean-reversion if its re-rating thesis stalls.
- **General sizing observation, unchanged: no single equity position exceeds ~7.4% of pool.** The risk this book should keep treating as decided, not re-litigated, is the look-through concentration documented above — but "decided" should mean a policy choice was actually made, not that it keeps getting named and nothing happens.

## 8. Tail risk scenarios with probability estimates

| Scenario | Rough probability (next 1-3 months) | Estimated impact |
|---|---|---|
| Chip-export law's enforcement mechanics (GPU location-tracking, ASML servicing-license denials, raised violation penalties) prove harsher in practice than the already-confirmed text implies | ~20-25% | NVDA -5-15% further; spillover into VTI/VXUS via index weight |
| NVDA governance disqualifier fires for real (confirmed national-security/trade-secret finding, or a board action limiting Huang's authority) | ~10-15% | NVDA -30-50% single-session gap; the book's most severe single-event tail |
| Broad recession / hard landing | ~20-25% | Pool -25-30% (see Section 5) |
| Oil demand-shock / price collapse | ~12-15% | XLE -30-40%, with zero offsetting rally elsewhere given the broken hedge correlation |
| OMCL-specific structural break (guidance cut, contract loss, margin deterioration) | ~8-10% | Triggers the pre-committed 50% trim |
| GEHC mean-reversion from its extended gain with no fresh catalyst | ~15-20% | GEHC -8-12% |
| XLE mean-reverts toward its own base case ($36.7) now that it sits further above its bull case than ever | ~15-20% | XLE -30-40% from current price, with no portfolio offset since the hedge correlation is already broken |
| A full, clean resolution of the Huang/governance situation (favorable tail) | ~15-20% | NVDA +15-25% |

## 9. Hedging strategies for the top 3 risks (equities-only toolbox — no options)

1. **Look-through AI/tech concentration (VTI+VXUS+NVDA ≈ 54-70% effective factor exposure):** No clean equities-only hedge exists short of trimming the index funds themselves, which conflicts with the core-sleeve mandate. **Raise the reserve sleeve (SGOV+cash) toward the top of its 15-19% band**, explicitly earmarked against this factor risk — cash is the only asset in the book with zero correlation to it. Today's news (a confirmed, no-discretion chip-export law, with the enforcement-mechanics tail still live per Section 8) is exactly the kind of development this reserve exists to buffer.
2. **XLE's broken hedge, now at its widest-ever gap:** Either (a) accept XLE as a standalone, valuation-stretched energy bet rather than a hedge — it already sits at BR's 7.0% target, the right direction on sizing — or (b) if a genuine supply-shock hedge is still wanted, consider a low-beta/defensive-sector equity (consumer staples or utilities) with a longer, more consistent record of outperforming in broad equity drawdowns than energy, without the commodity whipsaw. **This desk has now made this recommendation for over a month with no policy change; repeating it again without a different ask would itself be the kind of noise rule 14 exists to prevent — so the explicit ask this time is for BR to either formally re-confirm XLE's role as "standalone bet, not hedge" (already effectively true by sizing) or name a concrete replacement candidate, closing the loop one way or the other.**
3. **NVDA governance and policy tail:** Cannot be hedged directly in an equities-only, no-options book. The only real mitigant remains strict adherence to the 18-20% single-name cap and the 25% combined NVDA+OMCL cap. Recommend treating any future NVDA rally as an opportunity to trim toward the lower end of its historical weight band, not to let concentration drift back up on price appreciation alone.

## 10. Rebalancing suggestions

| Position | Current weight (pool) | Suggested direction |
|---|---|---|
| VTI | 28.39% | Trim ~1-2pp toward BR's 26% target; proceeds split between VXUS top-up and reserve sleeve |
| VXUS | 25.61% | Modest top-up toward BR's 27% target, funded from the VTI trim above |
| NVDA | 7.42% | Hold size; no add while the governance disqualifier is open, regardless of price action or the now-confirmed chip-law resolution |
| OMCL | 7.33% | Hold size; maintain the existing structural-break trim trigger |
| XLE | 6.98% | Hold at BR's 7.0% target by weight; but this desk flags the valuation gap (+8.47% above bull case) is now wide enough that "hold the weight" and "the position is fine" are two different conclusions — the former is true, the latter is not |
| GEHC | 6.20% | Hold; watch for mean-reversion risk given the extended +16.7% gain |
| SGOV + cash | 18.07% | Nudge toward the top of the 15-19% band now that the chip-export law's confirmed, most-restrictive form is locked in with real enforcement-mechanics tail risk still open (Section 8) |

---

## Heat map summary

| Risk factor | NVDA | VTI | VXUS | OMCL | XLE | GEHC | SGOV |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Concentration / look-through factor risk | 🔴 High | 🟠 Med-High | 🟠 Med-High | 🟢 Low | 🟡 Med | 🟢 Low | 🟢 None |
| Correlation to core equity risk | 🔴 High | 🔴 High | 🔴 High | 🟢 Low | 🟠 Med-High* | 🟢 Low | 🟢 None |
| Interest rate sensitivity | 🔴 High | 🟠 Med-High | 🟡 Med | 🟠 Med-High | 🟢 Low | 🟡 Med | 🟢 Low (price) |
| Liquidity risk | 🟢 A | 🟢 A | 🟢 A | 🟠 B- | 🟢 A | 🟡 B+ | 🟢 A |
| Single-name/idiosyncratic risk | 🔴 Severe (governance + policy) | 🟢 Low | 🟢 Low | 🟠 High (DCA/bear floor) | 🔴 High (valuation extreme, widest-ever) | 🟡 Med (reversion) | 🟢 None |
| Recession-scenario drawdown | 🔴 -40% | 🟠 -30% | 🟠 -32% | 🟠 -35% | 🔴 -45% | 🟡 -20% | 🟢 ~0% |
| Current unrealized P&L | 🔴 -30.2% | 🟡 -1.8% | 🟡 -7.4% | 🔴 -31.0% | 🟢 +8.0% | 🟢 +16.7% | 🟢 +0.1% |

*XLE's correlation is flagged Med-High despite being designed as a hedge — this is the finding itself, not an error in the table. Its single-name/idiosyncratic risk is upgraded to 🔴 this run — a valuation gap this wide (+8.47% above even the bull case) on a position whose original thesis has already been conceded broken is no longer a "medium" watch item.

**Bottom line, stated plainly per mandate: today resolved a genuine sourcing-confidence question this desk itself raised — good process, logged as such — but the fact it confirmed is the worst-case form of the book's largest open policy catalyst, arriving with zero presidential discretion left to soften it. That is not a reason to panic; it is a reason to stop treating "the news resolved" as itself reassuring. Nothing else has structurally changed: the look-through concentration is the same, XLE's broken hedge is now at its widest gap ever recorded, and OMCL and NVDA are both still sitting on ~30%+ losses with their respective contingency triggers intact and unfired. Grade: D+, held, not drifting — and the specific, actionable ask this cycle is for BR to close the loop on XLE's role (confirm standalone-bet framing or name a replacement hedge candidate) rather than let this desk repeat the same flag a sixth time with no resolution either way.**
