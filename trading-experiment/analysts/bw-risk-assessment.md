# BW Risk Assessment — 2026-12-29, ~13:45 ET

**Overall portfolio risk grade: D+** (held, unchanged since 12/23 — the sixth consecutive read at this grade).

**Single biggest risk right now: XLE just set a fresh all-time valuation-extreme record for the fourth consecutive session — and it widened again intraday, inside this very run, with zero team response.** Live quote this run: **$63.005**, which is **+9.77% above MS's own bull-case fair value ($57.4)** — wider than this morning's +8.96% (BW, 09:45 ET), wider still than GS's own 11:41 ET intraday tick of +9.52%. That is three successive, same-day readings (09:45 → 11:41 → now) all setting new highs, not noise around a plateau. BR formally reclassified XLE from "hedge" to "standalone conviction satellite bet" on 12/28 — a defensible process fix this desk endorsed — but a label change was never going to stop the number from moving, and it hasn't. Nobody has re-underwritten the bull case itself since. **Second-order risk worth naming plainly today: the book now faces a compressed, two-headed catalyst window — the chip-export law takes effect automatically on 2027-01-01 (3 days out) with zero presidential discretion, and China's own trade truce expires 2027-01-10 (12 days out) — both landing inside the same 10-day stretch, with Beijing's own commerce ministry still only at the rhetoric stage ("resolute countermeasures," no confirmed concrete action as of this run's fresh search).** Neither is a trade signal today. Both deserve to be named as a calendar fact, not buried in "no new development" framing, because the first real test of either is now single-digit days away, not an abstract future event.

---

## Portfolio snapshot (ground truth, `get_portfolio`/`get_equity_positions`/`get_equity_quotes`, live ~13:41 ET, account 424593861)

| Holding | Qty | Avg cost | Last price (live) | Position value | % of pool ($46.96) | Unrealized P&L |
|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $139.51 | ~$3.464 | 7.38% | **-30.73%** |
| VTI | 0.036690 | $370.40 | $362.13 | ~$13.287 | 28.30% | -2.23% |
| VXUS | 0.154525 | $84.13 | $77.9195 | ~$12.041 | 25.65% | -7.38% |
| OMCL | 0.106405 | $46.99 | $32.42 | ~$3.450 | 7.35% | **-31.01%** |
| XLE | 0.052715 | $57.67 | $63.005 | ~$3.321 | 7.07% | +9.25% |
| GEHC | 0.036393 | $68.69 | $79.62 | ~$2.898 | 6.17% | +15.91% |
| SGOV | 0.081551 | $100.31 | $100.385 | ~$8.187 | 17.44% | +0.08% |
| Cash (deployable) | — | — | — | $0.31 | 0.66% | — |
| **Pool total** | | | | **~$46.96** | **100%** | **≈ -6.09% accumulated (cost-basis)** |

($50.00 of the $96.96 account total is Jash's untouchable reserve, excluded from every weight below. Pool = total account value minus the $50 base.) `get_portfolio` confirms total_value $96.9563 / equity_value $46.6463 / cash $50.31, cross-checking to the penny-equivalent against the position-level build above.

## 1. Correlation analysis between holdings

Unchanged structurally — same pattern named every read since 12/23, now extending into a ninth-plus consecutive cycle with no portfolio response:

- **VTI and VXUS are not independent of NVDA.** Both are cap-weighted index funds; NVDA and its mega-cap-AI peer set sit in the top-10 constituents of both. A chip-policy shock doesn't just hit the 7.38%-weighted NVDA position directly — it leaks into **53.95% of the pool** (VTI 28.30% + VXUS 25.65%) through index composition. **Effective AI/mega-cap-tech single-factor exposure remains closer to 15-20% of pool than the headline 7.38% NVDA number suggests** — and that factor is about to be tested by the 1/1-1/10 catalyst window named above.
- **XLE's correlation to its own original hedge thesis has now inverted for the longest continuous stretch on record, and the gap widened a third time intraday today.** Bought as a Hormuz/supply-shock hedge, it now trades **+9.77% above even MS's own bull-case DCF** ($63.005 vs. $57.4) — up from +8.96% this morning and +8.54%/+8.14% the two sessions before that. Four consecutive widening reads, three of them inside today's own trading session.
- **OMCL and GEHC remain the only two names with a defensible claim to low correlation to the core**, 7.35%+6.17% = **13.52% of pool combined** — still too small to offset the ~54%+ of pool riding the same broad-equity/AI-sentiment factor.
- **SGOV (17.44% of pool) remains the only true zero-beta holding.**

**Net read, unchanged: roughly two-thirds of this pool's risk is one correlated bet on US/global mega-cap equity sentiment with an AI-sector tilt, a sliver of healthcare diversification, a now-formally-unhedging energy bet at a record valuation stretch that keeps getting more record, and a fifth of the pool in cash-like insurance.**

## 2. Sector concentration risk

| Sector / asset class | % of pool | Notes |
|---|---|---|
| Broad equity index (effectively mega-cap/tech-tilted) | 53.95% (VTI+VXUS) | Index-level AI/tech concentration embedded inside "diversified" wrappers |
| Semiconductors / AI compute (NVDA, direct) | 7.38% | Single name; chip-export law takes effect by statutory default in 3 days, zero presidential discretion |
| Energy (XLE) | 7.07% | Formally a "standalone bet," not a hedge — at a fresh record +9.77% above its own DCF bull case, widening intraday |
| Healthcare IT (OMCL) | 7.35% | Book's largest % loser (-31.01%); bear-floor cushion ~11.79% |
| Healthcare equipment (GEHC) | 6.17% | Book's largest % gainer (+15.91%); gain leg of the proximity-persistence clock already clears, weight leg (6.5%) does not yet |
| Cash/T-bill reserve (SGOV + cash) | 18.10% | True defensive sleeve, within BR's 15-19% band |

No single direct-equity satellite exceeds ~7.4% of pool; both combined-weight triggers (NVDA+OMCL 25% cap, currently **14.72%**; single-name 18-20% cap) remain comfortably clear. **The real concentration is still look-through, not headline — now in its ninth-plus consecutive cycle of being named by this desk without a weight-level policy response.**

## 3. Geographic exposure and currency risk factors

- **US exposure: ~74.35% of pool** (VTI 28.30% + NVDA 7.38% + OMCL 7.35% + XLE 7.07% + GEHC 6.17% + SGOV+cash 18.10%; note: a prior BW report cited ~83.3% for this figure — rechecking the underlying arithmetic this run finds that number does not reconcile against its own stated table and ~74.3-74.4% is the correct sum; flagging the correction rather than silently carrying a bad number forward).
- **Ex-US exposure: VXUS, 25.65% of pool** — unhedged currency exposure. A USD rally in a risk-off scenario compounds VXUS's downside rather than offsetting it; this is not a currency diversifier against the book's own primary risk scenario (a US-centric AI/policy shock).
- **China-linked policy risk is embedded, not geographic.** The chip-export law's transmission channel runs through NVDA's own revenue assumptions and VTI/VXUS's mega-cap-tech weighting, not through a holding domiciled in China. This run's own fresh WebSearches ("NVDA Nvidia stock news December 29 2026," "XLE energy sector oil price news December 29 2026," "chip export control bill China retaliation reaction December 29 2026") found **nothing dated past 12/25** — the same chronic same-day dateline wall every desk has hit for over a week, independently reconfirmed here rather than assumed. China's Commerce Ministry rhetoric ("resolutely take measures," trade-group talk of "targeted sanctions") remains unconfirmed as concrete action.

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
| NVDA | 7.38% | -40% | -2.95% |
| VTI | 28.30% | -30% | -8.49% |
| VXUS | 25.65% | -32% | -8.21% |
| OMCL | 7.35% | -35% | -2.57% |
| XLE | 7.07% | -45% | -3.18% |
| GEHC | 6.17% | -20% | -1.23% |
| SGOV | 17.44% | 0% | 0.00% |
| **Total estimated pool drawdown** | | | **≈ -26.64%** |

A moderate recession scenario would take the ~$46.96 pool to roughly **$34.46**, compounding on top of the book's existing ~-6.09% accumulated loss to a cumulative drawdown in the low-30s percent from deployed capital. Essentially unchanged from every prior read — the reserve sleeve (18.10%) remains the only line item that doesn't make this worse.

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

- **NVDA (7.38% of pool, -30.73% unrealized):** Still carrying the open governance/national-security overhang stacked on top of a chip-export law that becomes law in 3 days with zero presidential discretion, followed 9 days later by the China trade-truce expiry. Size remains appropriately contained (well under the 18-20% trigger). **Recommendation unchanged: hold sizing discipline exactly as-is; no add on any rally while the governance disqualifier remains open; treat 1/1-1/10/2027 as a live window to watch closely, not a reason to pre-position either way.**
- **OMCL (7.35% of pool, -31.01% unrealized):** Still the single largest percentage loser in the book. No change to the pre-committed trim trigger (fires only on a confirmed structural break). Size is appropriate; the DCA re-entry gate (pool ≥$52.50, ~$5.54 away) should stay the only path for fresh capital here.
- **XLE (7.07% of pool, +9.25% unrealized):** At a fresh record valuation extreme vs. MS's own bull case (+9.77%, now widening within the same trading session as well as across sessions). **This desk's specific, repeated ask stands and sharpens: if BR is treating XLE as a conviction satellite bet, that conviction needs a fresh bull-case re-underwrite the next time this gap sets a new record — which it just did, again, today.** A position cannot indefinitely be "fine to hold at target weight" purely because its size isn't growing, while its valuation gap grows without limit.
- **GEHC (6.17% of pool, +15.91% unrealized):** Gain leg of the proximity-persistence clock already clears (>10% threshold); weight leg (6.5%) has not (6.17%). Watch closely — this remains the mechanical gate closest to firing on the book, and today's modest pullback (-1.0% vs. 12/28's close) actually moved the weight leg slightly further from the trigger, not closer.
- **General sizing observation, unchanged: no single equity position exceeds ~7.4% of pool.** The risk this book should keep treating as decided, not re-litigated, is look-through concentration — but a decision named repeatedly without a weight change is not the same as a decision acted on.

## 8. Tail risk scenarios with probability estimates

| Scenario | Rough probability (next 1-3 months) | Estimated impact |
|---|---|---|
| Chip-export law's enforcement mechanics (GPU location-tracking, ASML servicing-license denials, raised violation penalties) prove harsher in practice than the confirmed text implies, inside the newly compressed 1/1-1/10 window | ~20-25% | NVDA -5-15% further; spillover into VTI/VXUS via index weight |
| China announces concrete retaliation (named sanctions, tariff reassessment) before or at the 1/10/2027 trade-truce expiry, rather than continuing rhetoric-only | ~25-30% (raised from "watch item" to a dated, 12-day-out catalyst this run) | NVDA/semis-adjacent -5-10% single-session; ASML/AMAT/equipment names (unheld) likely worse per GS/MS coverage |
| NVDA governance disqualifier fires for real (confirmed national-security/trade-secret finding, or board action limiting Huang's authority) | ~10-15% | NVDA -30-50% single-session gap; the book's most severe single-event tail |
| Broad recession / hard landing | ~20-25% | Pool -25-30% (see Section 5) |
| XLE mean-reverts toward its own base case ($36.7) now that the bull-case gap has hit a fresh all-time record (+9.77%), widening within the same session for the first time this cycle | ~15-20%, rising each cycle this gap widens without reverting | XLE -30-40% from current price, with no portfolio offset since the hedge correlation is already broken |
| Oil demand-shock / price collapse | ~12-15% | XLE -30-40%, zero offsetting rally elsewhere |
| OMCL-specific structural break (guidance cut, contract loss, margin deterioration) | ~8-10% | Triggers the pre-committed trim |
| GEHC mean-reversion from its extended gain | ~15-20% | GEHC -8-12% |
| A full, clean resolution of the Huang/governance situation (favorable tail) | ~15-20% | NVDA +15-25% |

## 9. Hedging strategies for the top 3 risks (equities-only toolbox — no options)

1. **Look-through AI/tech concentration (VTI+VXUS+NVDA ≈ 54-61% headline, ~15-20% effective single-factor exposure), now facing a dated 10-day catalyst window:** No clean equities-only hedge exists short of trimming the index funds themselves, which conflicts with the core-sleeve mandate. **Raise the reserve sleeve (SGOV+cash) toward the top of its 15-19% band before 1/1/2027** — cash is the only asset in the book with zero correlation to this factor, and the band has room (currently 18.10%, ceiling 19%). With a dated, two-part catalyst now inside a two-week window, this stops being a generic "someday" suggestion and becomes a specific, time-boxed one.
2. **XLE's broken hedge, now at a fresh all-time-wide gap that widened inside this very session:** The relabeling to "standalone bet" (BR, 12/28) is the correct process step but does not by itself reduce risk, and the gap has not stopped growing since the relabel. Equities-only alternative still on the table: a low-beta/defensive-sector swap (consumer staples or utilities) with a longer, more consistent record of outperforming in broad equity drawdowns than energy, without the commodity whipsaw — this desk reiterates the option exists even though BR declined it in favor of SGOV already serving the defensive role. Renewed, sharper ask this cycle: a fresh MS bull-case re-underwrite, given the gap has now set a record on three of this desk's last three reads.
3. **NVDA governance and policy tail:** Cannot be hedged directly in an equities-only, no-options book. The only real mitigant remains strict adherence to the 18-20% single-name cap and the 25% combined NVDA+OMCL cap (currently 14.72%, comfortable room). With the law's effective date and the trade-truce expiry both now inside a 12-day window, recommend the team treat any sharp NVDA move in that window as a forced full cross-desk re-read per the existing contingency-plan design — not a reason to pre-position today, but a reason to be ready to convene fast once it lands.

## 10. Rebalancing suggestions

| Position | Current weight (pool) | Suggested direction |
|---|---|---|
| VTI | 28.30% | Trim ~1-2pp toward BR's 26% target; proceeds split between VXUS top-up and reserve sleeve (blocked for now by rule 6a's rate-shock pause) |
| VXUS | 25.65% | Modest top-up toward BR's 27% target, funded from the VTI trim above, once the rate-shock pause lifts |
| NVDA | 7.38% | Hold size; no add while the governance disqualifier is open; watch closely through the 1/1-1/10 window |
| OMCL | 7.35% | Hold size; maintain the existing structural-break trim trigger; next capital only via the DCA gate |
| XLE | 7.07% | Hold at BR's 7.0% target by weight; but "hold the weight" and "the position is fine" remain two different conclusions — the valuation gap just set its fourth consecutive record, the third widening within a single session |
| GEHC | 6.17% | Hold; watch closely — the gain leg of the proximity-persistence clock already clears |
| SGOV + cash | 18.10% | Nudge toward the top of the 15-19% band ahead of the 1/1-1/10 catalyst window (Section 8/9) |

---

## Heat map summary

| Risk factor | NVDA | VTI | VXUS | OMCL | XLE | GEHC | SGOV |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Concentration / look-through factor risk | 🔴 High | 🟠 Med-High | 🟠 Med-High | 🟢 Low | 🟡 Med | 🟢 Low | 🟢 None |
| Correlation to core equity risk | 🔴 High | 🔴 High | 🔴 High | 🟢 Low | 🟠 Med-High* | 🟢 Low | 🟢 None |
| Interest rate sensitivity | 🔴 High | 🟠 Med-High | 🟡 Med | 🟠 Med-High | 🟢 Low | 🟡 Med | 🟢 Low (price) |
| Liquidity risk | 🟢 A | 🟢 A | 🟢 A | 🟠 B- | 🟢 A | 🟡 B+ | 🟢 A |
| Single-name/idiosyncratic risk | 🔴 Severe (governance + policy, dated window opening) | 🟢 Low | 🟢 Low | 🟠 High (DCA/bear floor) | 🔴 Severe (record valuation extreme, still widening) | 🟡 Med (proximity-clock live) | 🟢 None |
| Recession-scenario drawdown | 🔴 -40% | 🟠 -30% | 🟠 -32% | 🟠 -35% | 🔴 -45% | 🟡 -20% | 🟢 ~0% |
| Current unrealized P&L | 🔴 -30.73% | 🟡 -2.23% | 🟡 -7.38% | 🔴 -31.01% | 🟢 +9.25% | 🟢 +15.91% | 🟢 +0.08% |

*XLE's correlation is flagged Med-High despite being designed as a hedge — this is the finding itself, not an error in the table. Its single-name/idiosyncratic risk stays **Severe** this run: the valuation gap set a fresh all-time record for the fourth consecutive session, and for the first time widened measurably *within* a single trading session across three consecutive reads today (09:45 → 11:41 → 13:45 ET). A gap this dynamic, on a position the team itself just relabeled from "hedge" to "bet" without re-underwriting the valuation case, is the single most stretched, least-anchored number on this entire sheet.

**Bottom line, stated plainly per mandate: grade holds at D+ — nothing on this book has newly broken today, but two things got measurably worse and one calendar fact got measurably closer.** XLE's gap to MS's own bull case widened a third time within this single session (+8.96% → +9.52% → +9.77%), the fastest same-day deterioration this desk has logged on that metric. NVDA ticked down intraday to $139.51 (still well clear of the $114.00 drawdown gate, no gate fired) while the book's two dated macro catalysts — the chip-export law's 2027-01-01 effective date and China's 2027-01-10 trade-truce expiry — moved from "sometime in January" to inside a 12-day window starting in 3 days. **None of this demands a trade today under the book's own rules.** All of it demands that the team stop treating "no new dated fact" as equivalent to "nothing changed" — the XLE number moved three times today without a single new headline behind it, and the calendar moved the chip-policy catalyst from the horizon to next week without anyone having to find a new fact at all. A risk desk that only reacts to fresh news, while a valuation gap compounds and a catalyst window closes in real time underneath it, is doing exactly the kind of quiet, incremental drift this book's entire contingency-plan architecture was built to catch.
