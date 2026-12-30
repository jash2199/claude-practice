# BW Risk Assessment — 2026-12-30, ~13:41 ET

**Overall portfolio risk grade: D+** (held, unchanged since 2026-12-23 — the eighth consecutive read at this grade).

**Single biggest risk right now: two of this book's three price-based mechanical review gates are compressing simultaneously, in the same session, with zero structural fact behind either move.** OMCL's cushion to MS's $29.00 bear-case floor has narrowed to **7.03%** (floor-basis) this run — down from 11.69% at this morning's premarket open, 11.36% at 09:36 ET, 8.62% at 11:37 ET, 7.76% at 12:36 ET, and 7.10% at 13:36 ET. That is six consecutive intraday readings, each tighter than the last, with no dated OMCL-specific news found at any point today (confirmed again by this run's own fresh search). At the same time, NVDA's drawdown-review buffer continues to compress into the chip-export law's confirmed, zero-presidential-discretion effective date — now **2 days out** (2027-01-01) — at **19.86%** on a live-tick, floor-basis read (vs. this morning's 09:41 ET read of ~20.3% on the same basis; narrower still, not wider). Neither gate has fired. Both require a confirmed close, not a live tick, before either can trigger a mandatory re-read. But a book whose two tightest-watched price lines are both narrowing on the same day, heading into a hard legal deadline, deserves to have that stated plainly rather than folded into a routine "nothing changed" note.

---

## Portfolio snapshot (ground truth, `get_portfolio`/`get_equity_positions`/`get_equity_quotes`, live ~13:41 ET, account 424593861)

| Holding | Qty | Avg cost | Last price (live) | Position value | % of pool ($46.573) | Unrealized P&L |
|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $136.635 | ~$3.392 | 7.28% | **-32.16%** |
| VTI | 0.036690 | $370.40 | $359.70 | ~$13.197 | 28.34% | -2.89% |
| VXUS | 0.154525 | $84.13 | $77.675 | ~$12.003 | 25.77% | -7.67% |
| OMCL | 0.106405 | $46.99 | $31.04 | ~$3.303 | 7.09% | **-33.94%** |
| XLE | 0.052715 | $57.67 | $62.675 | ~$3.304 | 7.09% | +8.68% |
| GEHC | 0.036393 | $68.69 | $79.045 | ~$2.877 | 6.18% | +15.08% |
| SGOV | 0.081551 | $100.31 | $100.4001 | ~$8.188 | 17.58% | +0.09% |
| Cash (deployable) | — | — | — | $0.31 | 0.67% | — |
| **Pool total** | | | | **~$46.573** | **100%** | **≈ -6.85% accumulated (cost-basis)** |

($50.00 of the $96.5732 account total is Jash's untouchable reserve, excluded from every weight below. Pool = total account value minus the $50 base.) `get_portfolio` confirms total_value $96.5732482331 / equity_value $46.2632482331 / cash $50.31, cross-checking to the penny-equivalent against the position-level build above. Pool has deepened from -6.12% at this morning's 09:43 ET report to -6.85% now — a continuation of today's broad, catalyst-free decline, not a new fact (NVDA/OMCL leading; XLE/GEHC/VTI/VXUS all down a further touch; SGOV flat).

## 1. Correlation analysis between holdings

Structurally unchanged — same pattern named every read since 12/23, now an eleventh-plus consecutive cycle with no portfolio response:

- **VTI and VXUS are not independent of NVDA.** Both are cap-weighted index funds; NVDA and its mega-cap-AI peer set sit in the top-10 constituents of both. Combined VTI+VXUS = **54.11% of pool**; add direct NVDA (7.28%) and headline mega-cap/AI-adjacent exposure is **~61.4% of pool**. Effective single-factor exposure remains closer to 15-20% of pool than the headline NVDA number suggests, and that factor's defining catalyst (the chip-export law) is now 2 days out.
- **XLE's correlation to its own original hedge thesis remains inverted**, though it has now pulled back for a **second consecutive session** rather than resuming its climb: live gap to MS's own bull-case fair value ($57.4) is **+9.19%**, down from 12/29's record +9.84% and this morning's +9.17%. Two sessions of retreat is a slightly more credible data point than one, but still not confirmation per rule 9's own evidentiary bar (needs a dated catalyst, not just a favorable tick).
- **OMCL and GEHC remain the only two names with a defensible claim to low correlation to the core**, 7.09%+6.18% = **13.27% of pool combined** — still too small to offset the ~54%+ of pool riding the same broad-equity/AI-sentiment factor, and OMCL's own price-based gate is the one actively deteriorating today (see Top of report).
- **SGOV (17.58% of pool) remains the only true zero-beta holding.**

**Net read, unchanged: roughly two-thirds of this pool's risk is one correlated bet on US/global mega-cap equity sentiment with an AI-sector tilt, a sliver of healthcare diversification, an energy bet that has now pulled back for two sessions without reverting, and a fifth of the pool in cash-like insurance.**

## 2. Sector concentration risk

| Sector / asset class | % of pool | Notes |
|---|---|---|
| Broad equity index (effectively mega-cap/tech-tilted) | 54.11% (VTI+VXUS) | Index-level AI/tech concentration embedded inside "diversified" wrappers |
| Semiconductors / AI compute (NVDA, direct) | 7.28% | Single name; chip-export law takes effect by statutory default in 2 days, zero presidential discretion; drawdown-review buffer the narrowest live-tick reading yet |
| Energy (XLE) | 7.09% | "Standalone bet" per BR's reclassification; second consecutive pullback off record valuation gap, still +9.19% above MS's bull case |
| Healthcare IT (OMCL) | 7.09% | Book's largest % loser (-33.94%); bear-floor cushion compressed to 7.03%, the tightest reading this cycle has logged |
| Healthcare equipment (GEHC) | 6.18% | Book's largest % gainer (+15.08%); gain leg of the proximity-persistence clock clears, weight leg (6.5% threshold) still doesn't |
| Cash/T-bill reserve (SGOV + cash) | 18.25% | True defensive sleeve, within BR's 15-19% band (at the upper edge) |

No single direct-equity satellite exceeds ~7.3% of pool; both combined-weight triggers (NVDA+OMCL 25% cap, currently **14.47% of equity / 14.38% of pool**; single-name 18-20% cap) remain comfortably clear. **The real concentration is still look-through, not headline — now flagged for nearly two weeks without a weight-level policy response.**

## 3. Geographic exposure and currency risk factors

- **US exposure: ~74.0% of pool** (VTI 28.34% + NVDA 7.28% + OMCL 7.09% + XLE 7.09% + GEHC 6.18% + SGOV+cash 18.25% minus VXUS already excluded).
- **Ex-US exposure: VXUS, 25.77% of pool** — unhedged currency exposure. A USD rally in a risk-off scenario compounds VXUS's downside rather than offsetting it.
- **China-linked policy risk, update since this morning's report: the ~1/10/2027 trade-truce-expiry date is now retired, not just flagged as a correction candidate.** GS independently cross-confirmed this morning's finding (truce extended to ~7/10/2027) across eight further, distinct outlets this afternoon — the two-headed "compressed 1/1-1/10 catalyst window" this desk carried through 12/29-12/30 collapses back to a single date: the chip-export law's 1/1/2027 effective date, 2 days out. This is a genuine, if modest, de-escalation of one risk this desk was tracking. **It does not touch the separate, newly-specified China retaliation mechanism**: Reuters reporting (relayed via GS) says China is weighing an outright rare-earth export ban plus curbs on chipmaking-equipment manufacturers using Chinese rare earths — a supply-chain-input risk that targets ASML/AMAT directly (unheld names), not this book's holdings, but one more reason to expect continued AI/semis-sector sentiment volatility that spills into NVDA and, via index weight, VTI/VXUS.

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
| NVDA | 7.28% | -40% | -2.91% |
| VTI | 28.34% | -30% | -8.50% |
| VXUS | 25.77% | -32% | -8.25% |
| OMCL | 7.09% | -35% | -2.48% |
| XLE | 7.09% | -45% | -3.19% |
| GEHC | 6.18% | -20% | -1.24% |
| SGOV | 17.58% | 0% | 0.00% |
| **Total estimated pool drawdown** | | | **≈ -26.57%** |

A moderate recession scenario would take the ~$46.573 pool to roughly **$34.20**, compounding on top of the book's existing ~-6.85% accumulated loss to a cumulative drawdown in the low-30s percent from deployed capital. Essentially unchanged from every prior read — the reserve sleeve (18.25%) remains the only line item that doesn't make this worse.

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

- **NVDA (7.28% of pool, -32.16% unrealized):** Buffer to the $114.00 drawdown-review gate has narrowed again on a floor-basis live-tick read (19.86%, vs. ~20.3% this morning) heading into the chip-export law's zero-discretion effective date, now 2 days out. Size remains appropriately contained (well under the 18-20% trigger). No add on any rally while the governance overhang and the imminent legal change are both live; this desk's standing escalation line (off-cycle review if the live tick approaches a ~10% buffer, roughly $125-126) still stands.
- **OMCL (7.09% of pool, -33.94% unrealized):** Still the single largest percentage loser in the book, and today's live story: cushion to MS's $29.00 bear floor has compressed every hour today, now at 7.03% — the tightest reading this cycle has logged. No change to the pre-committed trim trigger (fires only on a confirmed structural break, and none has been found today or any day this week). The DCA re-entry gate (pool ≥$52.50, ~$5.93 away) remains the only path for fresh capital here, and the pool is moving the wrong direction today, not closer to it.
- **XLE (7.09% of pool, +8.68% unrealized):** Second consecutive session pulling back off its valuation-extreme record (live gap to MS's bull case: +9.19%, down from 12/29's +9.84% and this morning's +9.17%). This desk's standing ask holds: a fresh bull-case re-underwrite is still owed, and two sessions of retreat without a sourced catalyst is not yet confirmation the broken-hedge/valuation-extreme problem is resolving.
- **GEHC (6.18% of pool, +15.08% unrealized):** Gain leg of the proximity-persistence clock already clears (>10% threshold); weight leg (6.5%) has not (6.18%, and today's modest pullback moved it slightly further away, not closer). Still the mechanical gate structurally closest to firing on the book, even though today's drift is mildly away from it.
- **General sizing observation, unchanged: no single equity position exceeds ~7.3% of pool.** The risk this book should keep treating as decided, not re-litigated, is look-through concentration — but a decision named repeatedly without a weight change is not the same as a decision acted on.

## 8. Tail risk scenarios with probability estimates

| Scenario | Rough probability (next 1-3 months) | Estimated impact |
|---|---|---|
| Chip-export law's enforcement mechanics (GPU location-tracking, ASML servicing-license denials, penalty actions) prove harsher in practice than the confirmed text implies, effective in 2 days | ~20-25% | NVDA -5-15% further; spillover into VTI/VXUS via index weight |
| China's now-specified rare-earth-export-curb-on-chipmaking-equipment retaliation becomes concrete (targets ASML/AMAT directly, unheld; sentiment spillover to held AI/semis exposure) | ~20-25% | NVDA/semis-adjacent -5-10% single-session on confirmation; no direct hit to OMCL/GEHC/XLE |
| NVDA governance disqualifier fires for real (confirmed national-security/trade-secret finding, or a board action limiting Huang's authority) | ~10-15% | NVDA -30-50% single-session gap; the book's most severe single-event tail |
| OMCL trades through MS's $29.00 bear floor on a confirmed close, given today's cushion compression trend | ~15-20% if today's rate of narrowing continues one more session; otherwise lower | Fires the mandatory 5-analyst re-read (not an automatic trim — structural break still required to act) |
| Broad recession / hard landing | ~20-25% | Pool -25-30% (see Section 5) |
| XLE resumes its climb toward a fresh valuation-extreme record rather than continuing its two-session pullback | ~35-45% given no fundamental re-underwrite has occurred | XLE -30-40% eventual mean-reversion risk unchanged, just deferred |
| Oil demand-shock / price collapse | ~12-15% | XLE -30-40%, zero offsetting rally elsewhere |
| OMCL-specific structural break (guidance cut, contract loss, margin deterioration) | ~8-10% | Triggers the pre-committed trim |
| GEHC mean-reversion from its extended gain | ~15-20% | GEHC -8-12% |

## 9. Hedging strategies for the top 3 risks (equities-only toolbox — no options)

1. **The twin-gate compression (OMCL's cushion and NVDA's buffer narrowing simultaneously, 2 days before a zero-discretion legal change):** No equities-only hedge directly offsets this. The only real mitigant is strict adherence to the existing gates themselves — this desk recommends treating today's rate of compression, not just an eventual confirmed-close fire, as the trigger for an off-cycle re-read if either line narrows meaningfully further before Friday's close.
2. **Look-through AI/tech concentration (VTI+VXUS+NVDA ≈ 61% headline, ~15-20% effective single-factor exposure):** No clean equities-only hedge exists short of trimming the index funds themselves, which conflicts with the core-sleeve mandate. The reserve sleeve (SGOV+cash, 18.25% of pool) is already near the top of its 15-19% band — there is essentially no further room to raise it without a fresh capital event, a genuine constraint on this mitigant at this account's size.
3. **XLE's broken hedge, now on a second session of pullback without resolution:** The relabeling to "standalone bet" (BR) remains the correct process step but does not reduce risk by itself. Equities-only alternative still on the table: a low-beta/defensive-sector swap (consumer staples or utilities) with a longer, more consistent record in broad equity drawdowns than energy. Renewed ask: two sessions of pullback is the window for MS's overdue bull-case re-underwrite, before the gap potentially resumes widening.

## 10. Rebalancing suggestions

| Position | Current weight (pool) | Suggested direction |
|---|---|---|
| VTI | 28.34% | Trim ~1-2pp toward BR's 26% target; blocked for now by rule 6a's rate-shock pause |
| VXUS | 25.77% | Modest top-up toward BR's 27% target, once the rate-shock pause lifts |
| NVDA | 7.28% | Hold size; no add while the buffer narrows into the 1/1 effective date; watch closely |
| OMCL | 7.09% | Hold size; maintain the existing structural-break trim trigger; next capital only via the DCA gate |
| XLE | 7.09% | Hold at BR's 7.0% target by weight; use this pullback as the window for a fresh bull-case re-underwrite |
| GEHC | 6.18% | Hold; watch closely — the gain leg of the proximity-persistence clock already clears |
| SGOV + cash | 18.25% | At the upper edge of the 15-19% band; little further room to raise without fresh capital |

---

## Heat map summary

| Risk factor | NVDA | VTI | VXUS | OMCL | XLE | GEHC | SGOV |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Concentration / look-through factor risk | 🔴 High | 🟠 Med-High | 🟠 Med-High | 🟢 Low | 🟡 Med | 🟢 Low | 🟢 None |
| Correlation to core equity risk | 🔴 High | 🔴 High | 🔴 High | 🟢 Low | 🟠 Med-High* | 🟢 Low | 🟢 None |
| Interest rate sensitivity | 🔴 High | 🟠 Med-High | 🟡 Med | 🟠 Med-High | 🟢 Low | 🟡 Med | 🟢 Low (price) |
| Liquidity risk | 🟢 A | 🟢 A | 🟢 A | 🟠 B- | 🟢 A | 🟡 B+ | 🟢 A |
| Single-name/idiosyncratic risk | 🔴 Severe (buffer narrowing, 2 days to zero-discretion law) | 🟢 Low | 🟢 Low | 🔴 Severe (bear-floor cushion at its tightest reading this cycle) | 🟠 High (second-session pullback, not resolved) | 🟡 Med (proximity-clock live) | 🟢 None |
| Recession-scenario drawdown | 🔴 -40% | 🟠 -30% | 🟠 -32% | 🟠 -35% | 🔴 -45% | 🟡 -20% | 🟢 ~0% |
| Current unrealized P&L | 🔴 -32.16% | 🟡 -2.89% | 🟡 -7.67% | 🔴 -33.94% | 🟢 +8.68% | 🟢 +15.08% | 🟢 +0.09% |

*XLE's correlation is flagged Med-High despite being designed as a hedge — this is the finding itself, not an error in the table. **OMCL's single-name/idiosyncratic risk is upgraded from High to Severe this run** — the one concrete change in today's heat map — reflecting six consecutive intraday readings of a narrowing bear-floor cushion with zero structural cause found, the tightest this line has been since MS rebuilt the floor.

**Bottom line, stated plainly per mandate: grade holds at D+ — the structural concentration problem is exactly as unaddressed as it was a week ago, and today adds a genuine, if still-unfired, new wrinkle.** Two of this book's three price-based mechanical gates — OMCL's bear-floor cushion and NVDA's drawdown-review buffer — compressed in the same session, with no dated fact behind either move, while the chip-export law's zero-discretion effective date closed to 2 days out. Against that, this desk's own 1/10/2027 trade-truce-expiry concern from this morning is now resolved favorably (independently cross-confirmed by GS across eight further outlets) — a real, if modest, de-escalation that keeps the grade from moving to a flat D. **Radical transparency cuts both ways: credit the team when a tracked risk resolves cleanly, and name the compression plainly when two gates move the wrong way on the same day, even though neither has actually fired.** Next cycle's job: watch whether OMCL's cushion keeps narrowing into a confirmed sub-7% or sub-floor close, and whether NVDA's buffer holds or deepens further as 1/1/2027 arrives.
