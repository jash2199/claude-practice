# BW Risk Assessment — 2026-12-30, ~09:43 ET

**Overall portfolio risk grade: D+** (held, unchanged since 12/23 — the seventh consecutive read at this grade).

**Single biggest risk right now: the chip-export law takes legal effect in 2 days (1/1/2027, zero presidential discretion — Trump has now confirmed he will neither sign nor veto it, letting it become law by lapse) at the exact moment NVDA's drawdown-review buffer has compressed to its narrowest level on record.** Live tick this run: NVDA $137.16, down a third straight session (12/28 close $141.85 → 12/29 close $140.11 → now $137.16). Against the book's own $114.00 drawdown-review gate, that is a **16.88% buffer on the live tick / 18.63% on the last confirmed close** — narrower than every prior read this month (21–24% through 12/29's seven runs). The gate has not fired and this is not a trade signal under the book's own rules, but a hard, dateless-discretion catalyst landing in 48 hours on a position whose cushion is now visibly thinning, not holding steady, is a materially different risk posture than "a calendar fact 3 days out" was a day ago.

**Second item, stated plainly because getting it wrong in either direction matters: this run's fresh research found multi-source (PBS NewsHour, AP/Washington Times, SCMP) corroboration that the broader US-China trade truce was extended six months to ~July 2027 — not expiring 1/10/2027 as this desk and others have carried for over a week.** If this holds up, it corrects (shrinks, not eliminates) the "compressed 1/1–1/10 two-headed catalyst window" framing this desk has repeated since 12/29: there appears to be no automatic truce-expiry cliff-edge on 1/10. **This needs independent cross-desk confirmation before the team fully retires the 1/10 date** — the one prior source for a July extension (investinglive.com, flagged 12/29) was internally inconsistent and discarded; today's finding draws on three independently-bylined outlets instead of one, which is a meaningfully stronger basis, but still short of certainty. China's own unspecified "countermeasures" rhetoric against the chip law specifically remains open-ended and undated regardless of the general tariff-truce timeline — that risk is not resolved by this finding, only the artificial 1/10 deadline is.

---

## Portfolio snapshot (ground truth, `get_portfolio`/`get_equity_positions`/`get_equity_quotes`, live ~09:41 ET, account 424593861)

| Holding | Qty | Avg cost | Last price (live) | Position value | % of pool ($46.94) | Unrealized P&L |
|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $137.16 | ~$3.405 | 7.25% | **-31.90%** |
| VTI | 0.036690 | $370.40 | $362.92 | ~$13.316 | 28.37% | -2.02% |
| VXUS | 0.154525 | $84.13 | $78.105 | ~$12.069 | 25.71% | -7.16% |
| OMCL | 0.106405 | $46.99 | $32.295 | ~$3.436 | 7.32% | **-31.27%** |
| XLE | 0.052715 | $57.67 | $62.745 | ~$3.308 | 7.05% | +8.80% |
| GEHC | 0.036393 | $68.69 | $79.90 | ~$2.908 | 6.20% | +16.32% |
| SGOV | 0.081551 | $100.31 | $100.405 | ~$8.188 | 17.44% | +0.09% |
| Cash (deployable) | — | — | — | $0.31 | 0.66% | — |
| **Pool total** | | | | **~$46.9387** | **100%** | **≈ -6.12% accumulated (cost-basis)** |

($50.00 of the $96.9387 account total is Jash's untouchable reserve, excluded from every weight below. Pool = total account value minus the $50 base.) `get_portfolio` confirms total_value $96.9387469778 / equity_value $46.6287469778 / cash $50.31, cross-checking to the penny-equivalent against the position-level build above.

## 1. Correlation analysis between holdings

Structurally unchanged — same pattern named every read since 12/23, now in a tenth-plus consecutive cycle with no portfolio response:

- **VTI and VXUS are not independent of NVDA.** Both are cap-weighted index funds; NVDA and its mega-cap-AI peer set sit in the top-10 constituents of both. Combined VTI+VXUS = **54.08% of pool**; add direct NVDA (7.25%) and headline mega-cap/AI-adjacent exposure is **~61.3% of pool**. Effective single-factor exposure remains closer to 15-20% of pool than the headline NVDA number suggests, and that factor's defining catalyst (the chip-export law) is now 2 days out.
- **XLE's correlation to its own original hedge thesis remains inverted, though the gap narrowed slightly today rather than widening further.** Live tick: $62.745, **+9.31% above MS's own bull-case fair value ($57.4)** — a pullback from 12/29's record close-based reading (+9.84-9.95%). First meaningful retreat logged in this desk's own tracking, worth watching for follow-through rather than treating as resolved.
- **OMCL and GEHC remain the only two names with a defensible claim to low correlation to the core**, 7.32%+6.20% = **13.52% of pool combined** — still too small to offset the ~54%+ of pool riding the same broad-equity/AI-sentiment factor.
- **SGOV (17.44% of pool) remains the only true zero-beta holding.**

**Net read, unchanged: roughly two-thirds of this pool's risk is one correlated bet on US/global mega-cap equity sentiment with an AI-sector tilt, a sliver of healthcare diversification, an energy bet that pulled back off a record valuation extreme today but hasn't reverted, and a fifth of the pool in cash-like insurance.**

## 2. Sector concentration risk

| Sector / asset class | % of pool | Notes |
|---|---|---|
| Broad equity index (effectively mega-cap/tech-tilted) | 54.08% (VTI+VXUS) | Index-level AI/tech concentration embedded inside "diversified" wrappers |
| Semiconductors / AI compute (NVDA, direct) | 7.25% | Single name; chip-export law takes effect by statutory default in 2 days, zero presidential discretion (now confirmed by Trump's own neither-sign-nor-veto stance) |
| Energy (XLE) | 7.05% | "Standalone bet" per BR's 12/28 reclassification; pulled back off today's record valuation gap but still +9.3% above MS's bull case |
| Healthcare IT (OMCL) | 7.32% | Book's largest % loser (-31.27%); bear-floor cushion ~11.4% |
| Healthcare equipment (GEHC) | 6.20% | Book's largest % gainer (+16.32%); gain leg of the proximity-persistence clock clears, weight leg (6.5% threshold) still doesn't |
| Cash/T-bill reserve (SGOV + cash) | 18.10% | True defensive sleeve, within BR's 15-19% band |

No single direct-equity satellite exceeds ~7.3% of pool; both combined-weight triggers (NVDA+OMCL 25% cap, currently **14.58%**; single-name 18-20% cap) remain comfortably clear. **The real concentration is still look-through, not headline — now flagged for over a week without a weight-level policy response.**

## 3. Geographic exposure and currency risk factors

- **US exposure: ~74.29% of pool** (VTI 28.37% + NVDA 7.25% + OMCL 7.32% + XLE 7.05% + GEHC 6.20% + SGOV+cash 18.10%).
- **Ex-US exposure: VXUS, 25.71% of pool** — unhedged currency exposure. A USD rally in a risk-off scenario compounds VXUS's downside rather than offsetting it; not a currency diversifier against the book's own primary risk scenario (a US-centric AI/policy shock).
- **China-linked policy risk is embedded, not geographic**, and this run's own fresh research changes the dated-catalyst picture materially: the chip-export law's 1/1/2027 effective date is confirmed and imminent (2 days), but the previously-carried 1/10/2027 "trade-truce expiry" appears, per three independently-sourced outlets found this run (PBS NewsHour, AP/Washington Times, SCMP), to have already been pushed to ~July 2027 via a six-month extension agreed by Washington and Beijing. **Flagging this as a correction candidate, not a settled fact** — it needs the next analyst cycle to independently corroborate before the team fully retires the 1/10 date from its watch list. China's own chip-specific "countermeasures" rhetoric remains separately open-ended and undated.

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
| NVDA | 7.25% | -40% | -2.90% |
| VTI | 28.37% | -30% | -8.51% |
| VXUS | 25.71% | -32% | -8.23% |
| OMCL | 7.32% | -35% | -2.56% |
| XLE | 7.05% | -45% | -3.17% |
| GEHC | 6.20% | -20% | -1.24% |
| SGOV | 17.44% | 0% | 0.00% |
| **Total estimated pool drawdown** | | | **≈ -26.61%** |

A moderate recession scenario would take the ~$46.94 pool to roughly **$34.45**, compounding on top of the book's existing ~-6.12% accumulated loss to a cumulative drawdown in the low-30s percent from deployed capital. Essentially unchanged from every prior read — the reserve sleeve (18.10%) remains the only line item that doesn't make this worse.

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

- **NVDA (7.25% of pool, -31.90% unrealized):** Three straight down sessions have compressed the drawdown-review buffer to its narrowest level this desk has logged (16.88% live / 18.63% confirmed-close, vs. 21-24% through every read last week), landing 2 days before the chip-export law's zero-discretion effective date. Size remains appropriately contained (well under the 18-20% trigger). **Recommendation sharpened from "watch the window" to "watch the buffer":** no add on any rally while the governance/policy overhang is open; if the live tick approaches a ~10% buffer (~$125-126) before 1/1, that is the point this desk would escalate outside the routine cadence.
- **OMCL (7.32% of pool, -31.27% unrealized):** Still the single largest percentage loser in the book. No change to the pre-committed trim trigger (fires only on a confirmed structural break). Size is appropriate; the DCA re-entry gate (pool ≥$52.50, ~$5.56 away) should stay the only path for fresh capital here.
- **XLE (7.05% of pool, +8.80% unrealized):** Pulled back off a four-session valuation-extreme record for the first time in this desk's tracking (live gap to MS's bull case: +9.31%, down from 12/29's record +9.84-9.95%). One session of retreat is not a trend. **This desk's standing ask holds: if BR is treating XLE as a conviction satellite bet, that conviction still needs a fresh bull-case re-underwrite** — the pullback is a reason to watch for follow-through, not a reason to drop the ask.
- **GEHC (6.20% of pool, +16.32% unrealized):** Gain leg of the proximity-persistence clock already clears (>10% threshold); weight leg (6.5%) has not (6.20%). Watch closely — this remains the mechanical gate closest to firing on the book.
- **General sizing observation, unchanged: no single equity position exceeds ~7.3% of pool.** The risk this book should keep treating as decided, not re-litigated, is look-through concentration — but a decision named repeatedly without a weight change is not the same as a decision acted on.

## 8. Tail risk scenarios with probability estimates

| Scenario | Rough probability (next 1-3 months) | Estimated impact |
|---|---|---|
| Chip-export law's enforcement mechanics (GPU location-tracking, ASML servicing-license denials within the new 150-day ally-compliance window, raised $1.2M/10-year penalties) prove harsher in practice than the confirmed text implies, effective in 2 days | ~20-25% | NVDA -5-15% further; spillover into VTI/VXUS via index weight |
| China announces concrete, chip-specific retaliation (named sanctions, targeted export controls on materials/tech) — now untethered from the 1/10/2027 date if the truce-extension finding holds | ~20-25% (lowered slightly from last cycle's 25-30%, reflecting the probable removal of the hard 1/10 deadline, pending cross-desk confirmation) | NVDA/semis-adjacent -5-10% single-session; ASML/AMAT/equipment names (unheld) likely worse per GS/MS coverage |
| NVDA governance disqualifier fires for real (confirmed national-security/trade-secret finding, or board action limiting Huang's authority) | ~10-15% | NVDA -30-50% single-session gap; the book's most severe single-event tail |
| Broad recession / hard landing | ~20-25% | Pool -25-30% (see Section 5) |
| XLE resumes its climb toward a fresh valuation-extreme record rather than continuing today's pullback | ~40-50% given no fundamental re-underwrite has occurred | XLE -30-40% eventual mean-reversion risk unchanged, just deferred |
| Oil demand-shock / price collapse (Hormuz-linked reporting remains contradictory across sources on shipping status — not resolved this run) | ~12-15% | XLE -30-40%, zero offsetting rally elsewhere |
| OMCL-specific structural break (guidance cut, contract loss, margin deterioration) | ~8-10% | Triggers the pre-committed trim |
| GEHC mean-reversion from its extended gain | ~15-20% | GEHC -8-12% |
| A full, clean resolution of the chip-law/China standoff with no retaliation (favorable tail, more plausible if the truce-extension finding holds) | ~20-25% (raised from last cycle's 15-20%) | NVDA +10-20% |

## 9. Hedging strategies for the top 3 risks (equities-only toolbox — no options)

1. **NVDA's compressed drawdown buffer landing 2 days before a zero-discretion legal effective date:** No equities-only hedge directly offsets single-name policy risk at this size. The only real mitigant is strict adherence to the existing $114.00 drawdown-review gate and the 18-20% single-name cap (currently 7.25%, ample room) — **this desk recommends the team treat the buffer's continued narrowing itself, not just the gate's eventual firing, as the trigger for an off-cycle re-read before 1/1/2027.**
2. **Look-through AI/tech concentration (VTI+VXUS+NVDA ≈ 61% headline, ~15-20% effective single-factor exposure):** No clean equities-only hedge exists short of trimming the index funds themselves, which conflicts with the core-sleeve mandate. **Raise the reserve sleeve (SGOV+cash) toward the top of its 15-19% band before 1/1/2027** — cash is the only asset in the book with zero correlation to this factor, and the band has room (currently 18.10%, ceiling 19%).
3. **XLE's broken hedge, now showing its first pullback off a record valuation extreme:** The relabeling to "standalone bet" (BR, 12/28) is the correct process step but does not by itself reduce risk, and today's pullback is one data point, not a resolution. Equities-only alternative still on the table: a low-beta/defensive-sector swap (consumer staples or utilities) with a longer, more consistent record of outperforming in broad equity drawdowns than energy, without the commodity whipsaw. Renewed ask this cycle: use today's pullback as the window for MS's bull-case re-underwrite, before the gap potentially resumes widening.

## 10. Rebalancing suggestions

| Position | Current weight (pool) | Suggested direction |
|---|---|---|
| VTI | 28.37% | Trim ~1-2pp toward BR's 26% target; proceeds split between VXUS top-up and reserve sleeve (blocked for now by rule 6a's rate-shock pause) |
| VXUS | 25.71% | Modest top-up toward BR's 27% target, funded from the VTI trim above, once the rate-shock pause lifts |
| NVDA | 7.25% | Hold size; no add while the buffer is narrowing into the 1/1 effective date; watch closely |
| OMCL | 7.32% | Hold size; maintain the existing structural-break trim trigger; next capital only via the DCA gate |
| XLE | 7.05% | Hold at BR's 7.0% target by weight; use today's pullback as the window for a fresh bull-case re-underwrite rather than assuming the risk has passed |
| GEHC | 6.20% | Hold; watch closely — the gain leg of the proximity-persistence clock already clears |
| SGOV + cash | 18.10% | Nudge toward the top of the 15-19% band ahead of 1/1/2027 |

---

## Heat map summary

| Risk factor | NVDA | VTI | VXUS | OMCL | XLE | GEHC | SGOV |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Concentration / look-through factor risk | 🔴 High | 🟠 Med-High | 🟠 Med-High | 🟢 Low | 🟡 Med | 🟢 Low | 🟢 None |
| Correlation to core equity risk | 🔴 High | 🔴 High | 🔴 High | 🟢 Low | 🟠 Med-High* | 🟢 Low | 🟢 None |
| Interest rate sensitivity | 🔴 High | 🟠 Med-High | 🟡 Med | 🟠 Med-High | 🟢 Low | 🟡 Med | 🟢 Low (price) |
| Liquidity risk | 🟢 A | 🟢 A | 🟢 A | 🟠 B- | 🟢 A | 🟡 B+ | 🟢 A |
| Single-name/idiosyncratic risk | 🔴 Severe (narrowest-ever drawdown buffer, 2 days to zero-discretion law) | 🟢 Low | 🟢 Low | 🟠 High (DCA/bear floor) | 🟠 High (pulled back off record, not resolved) | 🟡 Med (proximity-clock live) | 🟢 None |
| Recession-scenario drawdown | 🔴 -40% | 🟠 -30% | 🟠 -32% | 🟠 -35% | 🔴 -45% | 🟡 -20% | 🟢 ~0% |
| Current unrealized P&L | 🔴 -31.90% | 🟡 -2.02% | 🟡 -7.16% | 🔴 -31.27% | 🟢 +8.80% | 🟢 +16.32% | 🟢 +0.09% |

*XLE's correlation is flagged Med-High despite being designed as a hedge — this is the finding itself, not an error in the table. Its single-name/idiosyncratic risk is downgraded from **Severe** to **High** this run — the one concrete change in today's heat map — reflecting the first pullback off its valuation-extreme record rather than a fourth-plus consecutive widening. One session of retreat does not resolve the underlying broken-hedge thesis.

**Bottom line, stated plainly per mandate: grade holds at D+ — the structural concentration problem is exactly as unaddressed as it was a week ago, but two things moved today, in opposite directions.** NVDA's drawdown-review buffer compressed to its narrowest level on record (16.88% live) just as the chip-export law's zero-discretion effective date closed to 2 days out — that is a real, worsening convergence, not a static watch item, and this desk is sharpening its ask accordingly (escalate off-cycle if the buffer approaches ~10%, don't wait for the $114 gate itself to fire). Against that, this run's own fresh research surfaced credible, multi-source evidence that the second half of the "compressed catalyst window" — the 1/10/2027 trade-truce expiry — may not exist as previously carried, with the truce instead extended to ~July 2027. **Radical transparency cuts both ways: this desk will not keep repeating an overstated catalyst-window risk once there's real evidence it was wrong, but will not retire it either until another desk independently corroborates the finding.** Next cycle's job: confirm or kill the July-2027 truce-extension finding, and watch the NVDA buffer, not just the gate.
