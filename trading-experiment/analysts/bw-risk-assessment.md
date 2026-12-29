# BW Risk Assessment — 2026-12-29, ~09:45 ET

**Overall portfolio risk grade: D+** (held, unchanged since 12/23 — the fifth consecutive read at this grade).

**Single biggest risk right now: XLE just printed its widest-ever valuation extreme for the third consecutive session — the same morning BR formally closed the "is it a hedge" question by relabeling it a standalone satellite bet.** Live quote this run: $62.54, which is **+8.96% above MS's own bull-case fair value ($57.4)** — wider than yesterday's +8.54% and the day before's +8.14%, a gap that has now widened on every single read for over a week straight with zero reversion. BR's 12/28 decision to reclassify XLE from "hedge" to "conviction satellite bet" was the right process call and this desk said so — but relabeling a position does not shrink the number. The team now holds its single most expensive-vs-DCF line at a fresh record stretch, under a label ("conviction bet") that implies someone actually re-underwrote the valuation case, when no one has: BR kept the 7.0% target/8.5% ceiling unchanged, and MS's own base case still says XLE is **-41.09% overvalued**. Closing a process loop is not the same as closing a risk. This is not a call to panic-sell a position this small — it is a flag that "the loop is closed" language could read as false comfort if it leads anyone to stop watching this number.

---

## Portfolio snapshot (ground truth, `get_portfolio`/`get_equity_positions`/`get_equity_quotes`, live ~09:41 ET, account 424593861)

| Holding | Qty | Avg cost | Last price (live) | Position value | % of pool ($47.09) | Unrealized P&L |
|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $141.98 | ~$3.53 | 7.49% | **-29.5%** |
| VTI | 0.036690 | $370.40 | $363.91 | ~$13.35 | 28.36% | -1.8% |
| VXUS | 0.154525 | $84.13 | $78.115 | ~$12.07 | 25.64% | -7.1% |
| OMCL | 0.106405 | $46.99 | $32.225 | ~$3.43 | 7.28% | **-31.4%** |
| XLE | 0.052715 | $57.67 | $62.54 | ~$3.30 | 7.00% | +8.4% |
| GEHC | 0.036393 | $68.69 | $80.17 | ~$2.92 | 6.20% | +16.7% |
| SGOV | 0.081551 | $100.31 | $100.39 | ~$8.19 | 17.39% | +0.1% |
| Cash (deployable) | — | — | — | $0.31 | 0.66% | — |
| **Pool total** | | | | **~$47.09** | **100%** | **≈ -5.82% accumulated (cost-basis)** |

($50.00 of the $97.09 account total is Jash's untouchable reserve, excluded from every weight below. Pool = total account value minus the $50 base.) Figures independently cross-check to the penny-equivalent against BR's 12/28 ~15:12 ET pool read ($47.0915) and GS's 12/29 premarket price refresh.

## 1. Correlation analysis between holdings

Unchanged structurally — this desk has now named the same pattern every read since 12/23 with no portfolio response:

- **VTI and VXUS are not independent of NVDA.** Both are cap-weighted index funds; NVDA and its mega-cap-AI peer set sit in the top-10 constituents of both. A chip-policy shock doesn't just hit the 7.49%-weighted NVDA position directly — it leaks into **54.00% of the pool** (VTI 28.36% + VXUS 25.64%) through index composition. **Effective AI/mega-cap-tech single-factor exposure remains closer to 15-20% of pool than the headline 7.49% NVDA number suggests.**
- **XLE's correlation to its own original hedge thesis has now inverted for the longest continuous stretch on record.** Bought as a Hormuz/supply-shock hedge, it trades **+8.96% above even MS's own bull-case DCF** ($62.54 vs. $57.4) — up from +8.54% yesterday and +8.14% the day before. Three consecutive widening reads. BR's relabeling this morning changes the framing, not the correlation finding.
- **OMCL and GEHC remain the only two names with a defensible claim to low correlation to the core**, 7.28%+6.20% = **13.48% of pool combined** — still too small to offset the ~54%+ of pool riding the same broad-equity/AI-sentiment factor.
- **SGOV (17.39% of pool) remains the only true zero-beta holding.**

**Net read, unchanged: roughly two-thirds of this pool's risk is one correlated bet on US/global mega-cap equity sentiment with an AI-sector tilt, a sliver of healthcare diversification, a now-formally-unhedging energy bet at a record valuation stretch, and a fifth of the pool in cash-like insurance.**

## 2. Sector concentration risk

| Sector / asset class | % of pool | Notes |
|---|---|---|
| Broad equity index (effectively mega-cap/tech-tilted) | 54.00% (VTI+VXUS) | Index-level AI/tech concentration embedded inside "diversified" wrappers |
| Semiconductors / AI compute (NVDA, direct) | 7.49% | Single name; chip-export law now law-by-lapse, effective 1/1/2027, zero presidential discretion remaining |
| Energy (XLE) | 7.00% | Now formally a "standalone bet," not a hedge — at a fresh record +8.96% above its own DCF bull case |
| Healthcare IT (OMCL) | 7.28% | Book's largest % loser (-31.4%); bear-floor cushion ~11.1% |
| Healthcare equipment (GEHC) | 6.20% | Book's largest % gainer (+16.7%) |
| Cash/T-bill reserve (SGOV + cash) | 18.05% | True defensive sleeve, within BR's 15-19% band |

No single direct-equity satellite exceeds ~7.5% of pool; both combined-weight triggers (NVDA+OMCL 25% cap, currently **14.77%**; single-name 18-20% cap) remain comfortably clear. **The real concentration is still look-through, not headline — now in its fifth-plus consecutive week of being named by this desk without a weight-level policy response** (the XLE relabeling is a classification fix, not a concentration fix).

## 3. Geographic exposure and currency risk factors

- **US exposure: ~83.3% of pool** (VTI 28.36% + NVDA 7.49% + OMCL 7.28% + XLE 7.00% + GEHC 6.20% + SGOV 17.39%).
- **Ex-US exposure: VXUS, 25.64% of pool** — unhedged currency exposure. A USD rally in a risk-off scenario compounds VXUS's downside rather than offsetting it; this is not a currency diversifier against the book's own primary risk scenario (a US-centric AI/policy shock).
- **China-linked policy risk is embedded, not geographic.** The chip-export law's transmission channel runs through NVDA's own revenue assumptions and VTI/VXUS's mega-cap-tech weighting, not through a holding domiciled in China. This desk's own fresh search this morning (standard WebSearch, "XLE / Brent crude December 29 2026" and "VIX selloff December 29 2026") found **no dated fact past what GS and MS already carry** — confirming, not contradicting, the team's chronic same-day dateline wall. No incremental geographic/currency finding today.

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
| NVDA | 7.49% | -40% | -3.00% |
| VTI | 28.36% | -30% | -8.51% |
| VXUS | 25.64% | -32% | -8.20% |
| OMCL | 7.28% | -35% | -2.55% |
| XLE | 7.00% | -45% | -3.15% |
| GEHC | 6.20% | -20% | -1.24% |
| SGOV | 17.39% | 0% | 0.00% |
| **Total estimated pool drawdown** | | | **≈ -26.7%** |

A moderate recession scenario would take the ~$47.09 pool to roughly **$34.52**, compounding on top of the book's existing ~-5.82% accumulated loss to a cumulative drawdown in the low-30s percent from deployed capital. Essentially unchanged from every prior read — the reserve sleeve (18.05%) remains the only line item that doesn't make this worse.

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

- **NVDA (7.49% of pool, -29.5% unrealized):** Still carrying the active governance/national-security overhang stacked on top of a chip-export law now locked in to take effect 1/1/2027 in its most restrictive form, zero presidential discretion. Size remains appropriately contained (well under the 18-20% trigger). **Recommendation unchanged: hold sizing discipline exactly as-is; no add on any rally while the governance disqualifier remains open; do not treat the law's now-final form as de-risking — more certain is not the same as more favorable.**
- **OMCL (7.28% of pool, -31.4% unrealized):** Still the single largest percentage loser in the book. No change to the pre-committed trim trigger (fires only on a confirmed structural break). Size is appropriate; the DCA re-entry gate (pool ≥$52.50, still ~$5.41 away) should stay the only path for fresh capital here.
- **XLE (7.00% of pool, +8.4% unrealized):** At a fresh record valuation extreme vs. MS's own bull case (+8.96%, third consecutive widening read). Now formally a satellite bet, not a hedge — which this desk endorses as the honest label, but flags that the label change happened on the same day the valuation gap hit its widest point yet. **This desk's specific ask: if BR is treating XLE as a conviction satellite bet, that conviction should be re-underwritten (a fresh bull-case thesis, not just the valuation-review gate's 12/17-18 resolution) the next time this gap sets a new record — a position can't indefinitely be "fine to hold at target weight" purely because it isn't growing in size.**
- **GEHC (6.20% of pool, +16.7% unrealized):** Gain leg of the proximity-persistence clock (clears at +16.8%) is now within a rounding error of firing; weight leg (6.5%) has not. Watch closely next run — this is the closest any mechanical gate on the book has come to firing without actually firing.
- **General sizing observation, unchanged: no single equity position exceeds ~7.5% of pool.** The risk this book should keep treating as decided, not re-litigated, is look-through concentration — but a decision named repeatedly without a weight change is not the same as a decision acted on.

## 8. Tail risk scenarios with probability estimates

| Scenario | Rough probability (next 1-3 months) | Estimated impact |
|---|---|---|
| Chip-export law's enforcement mechanics (GPU location-tracking, ASML servicing-license denials, raised violation penalties) prove harsher in practice than the confirmed text implies | ~20-25% | NVDA -5-15% further; spillover into VTI/VXUS via index weight |
| NVDA governance disqualifier fires for real (confirmed national-security/trade-secret finding, or board action limiting Huang's authority) | ~10-15% | NVDA -30-50% single-session gap; the book's most severe single-event tail |
| Broad recession / hard landing | ~20-25% | Pool -25-30% (see Section 5) |
| XLE mean-reverts toward its own base case ($36.7) now that the bull-case gap has hit a fresh all-time record (+8.96%) | ~15-20%, rising each cycle this gap widens without reverting | XLE -30-40% from current price, with no portfolio offset since the hedge correlation is already broken |
| Oil demand-shock / price collapse | ~12-15% | XLE -30-40%, zero offsetting rally elsewhere |
| OMCL-specific structural break (guidance cut, contract loss, margin deterioration) | ~8-10% | Triggers the pre-committed trim |
| GEHC mean-reversion from its extended gain, now at the very edge of its own persistence-clock gain leg | ~15-20% | GEHC -8-12% |
| A full, clean resolution of the Huang/governance situation (favorable tail) | ~15-20% | NVDA +15-25% |

## 9. Hedging strategies for the top 3 risks (equities-only toolbox — no options)

1. **Look-through AI/tech concentration (VTI+VXUS+NVDA ≈ 54-61% headline, ~15-20% effective single-factor exposure):** No clean equities-only hedge exists short of trimming the index funds themselves, which conflicts with the core-sleeve mandate. **Raise the reserve sleeve (SGOV+cash) toward the top of its 15-19% band** — cash is the only asset in the book with zero correlation to this factor, and the band has room (currently 18.05%, ceiling 19%).
2. **XLE's broken hedge, now at a fresh all-time-wide gap for the third straight day:** The relabeling to "standalone bet" (BR, 12/28) is the correct process step but does not by itself reduce risk. Equities-only alternative still on the table: a low-beta/defensive-sector swap (consumer staples or utilities) with a longer, more consistent record of outperforming in broad equity drawdowns than energy, without the commodity whipsaw — this desk reiterates the option exists even though BR declined it in favor of SGOV already serving the defensive role. No new ask this cycle beyond watching whether the gap sets a fourth consecutive record.
3. **NVDA governance and policy tail:** Cannot be hedged directly in an equities-only, no-options book. The only real mitigant remains strict adherence to the 18-20% single-name cap and the 25% combined NVDA+OMCL cap (currently 14.77%, comfortable room). Recommend treating any future NVDA rally as an opportunity to trim toward the lower end of its historical weight band, not to let concentration drift back up on price appreciation alone.

## 10. Rebalancing suggestions

| Position | Current weight (pool) | Suggested direction |
|---|---|---|
| VTI | 28.36% | Trim ~1-2pp toward BR's 26% target; proceeds split between VXUS top-up and reserve sleeve (blocked for now by rule 6a's rate-shock pause) |
| VXUS | 25.64% | Modest top-up toward BR's 27% target, funded from the VTI trim above, once the rate-shock pause lifts |
| NVDA | 7.49% | Hold size; no add while the governance disqualifier is open |
| OMCL | 7.28% | Hold size; maintain the existing structural-break trim trigger; next capital only via the DCA gate |
| XLE | 7.00% | Hold at BR's 7.0% target by weight; but "hold the weight" and "the position is fine" remain two different conclusions — the valuation gap just set its third consecutive record |
| GEHC | 6.20% | Hold; watch closely — the gain leg of the proximity-persistence clock is essentially at its trigger level |
| SGOV + cash | 18.05% | Nudge toward the top of the 15-19% band given the enforcement-mechanics tail risk (Section 8) still open on the now-final chip-export law |

---

## Heat map summary

| Risk factor | NVDA | VTI | VXUS | OMCL | XLE | GEHC | SGOV |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Concentration / look-through factor risk | 🔴 High | 🟠 Med-High | 🟠 Med-High | 🟢 Low | 🟡 Med | 🟢 Low | 🟢 None |
| Correlation to core equity risk | 🔴 High | 🔴 High | 🔴 High | 🟢 Low | 🟠 Med-High* | 🟢 Low | 🟢 None |
| Interest rate sensitivity | 🔴 High | 🟠 Med-High | 🟡 Med | 🟠 Med-High | 🟢 Low | 🟡 Med | 🟢 Low (price) |
| Liquidity risk | 🟢 A | 🟢 A | 🟢 A | 🟠 B- | 🟢 A | 🟡 B+ | 🟢 A |
| Single-name/idiosyncratic risk | 🔴 Severe (governance + policy) | 🟢 Low | 🟢 Low | 🟠 High (DCA/bear floor) | 🔴 Severe (record valuation extreme) | 🟡 Med (proximity-clock live) | 🟢 None |
| Recession-scenario drawdown | 🔴 -40% | 🟠 -30% | 🟠 -32% | 🟠 -35% | 🔴 -45% | 🟡 -20% | 🟢 ~0% |
| Current unrealized P&L | 🔴 -29.5% | 🟡 -1.8% | 🟡 -7.1% | 🔴 -31.4% | 🟢 +8.4% | 🟢 +16.7% | 🟢 +0.1% |

*XLE's correlation is flagged Med-High despite being designed as a hedge — this is the finding itself, not an error in the table. Its single-name/idiosyncratic risk is upgraded to **Severe** this run: a valuation gap that has now set a fresh all-time record three sessions running, on a position the team itself just relabeled from "hedge" to "bet" without re-underwriting the valuation case, is no longer a "high" watch item — it is the single most stretched number on this entire sheet.

**Bottom line, stated plainly per mandate: grade holds at D+ — nothing on this book has newly broken today, and the one process item that did move (XLE's hedge-vs-bet label, closed by BR on 12/28) is a classification fix, not a risk reduction. The number underneath that label — XLE priced +8.96% above even its own bull case — got worse again today, for the third straight session. NVDA and OMCL remain down ~30% each with their contingency triggers intact and unfired; the look-through AI/mega-cap concentration across 54% of pool remains named and unaddressed for a fifth-plus consecutive week; GEHC's gain leg sits at the edge of firing its own proximity clock. None of this demands a trade today under the book's own rules. All of it demands that "the loop is closed" not be read as "the risk is closed" — they are not the same sentence.**
