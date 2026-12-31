# BW Risk Assessment — 2026-12-31, ~09:41 ET

**Overall portfolio risk grade: D** (downgraded from D+, held since 2026-12-23 across eight prior reads). **This is a deliberate downgrade, not a reaction to a bigger loss — the loss is actually flat-to-slightly-better today. It is a downgrade on process: a known, dated, zero-discretion catalyst is about to remove this book's ability to react for three straight days, and nobody — this desk included, across weeks of flagging the same compressing buffer — has proposed reducing size ahead of it.**

**Single biggest risk right now: the chip-export law takes effect tomorrow (2027-01-01), a market holiday, and the next trading session is not until Monday 2027-01-04 — three full days with zero ability to place an equities-only hedge or trim if anything adverse breaks over the weekend.** NVDA's drawdown-review buffer (confirmed-close basis, $114.00 floor) sits at ~19.9% today — not tight in isolation — but "not tight today" is irrelevant to a gap-risk problem: the position will sit through the single most legally certain, most-flagged catalyst on this book's calendar while the market is simply closed. This desk has named the compressing buffer every cycle for weeks. Naming it again without naming the actual, available action — sell some NVDA before 16:00 ET today, while the market is still open, ahead of a date everyone has known for months — is the complacency this mandate exists to call out. That is today's finding, stated plainly rather than folded into another "watch and see."

---

## Portfolio snapshot (ground truth, `get_portfolio`/`get_equity_positions`/`get_equity_quotes`, live ~09:41 ET, account 424593861)

| Holding | Qty | Avg cost | Last price (live) | Position value | % of pool ($46.461) | Unrealized P&L |
|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $135.795 | ~$3.371 | 7.26% | **-32.58%** |
| VTI | 0.036690 | $370.40 | $357.46 | ~$13.115 | 28.23% | -3.49% |
| VXUS | 0.154525 | $84.13 | $77.590 | ~$11.990 | 25.81% | -7.78% |
| OMCL | 0.106405 | $46.99 | $30.904 | ~$3.288 | 7.08% | **-34.23%** |
| XLE | 0.052715 | $57.67 | $62.900 | ~$3.316 | 7.14% | +9.07% |
| GEHC | 0.036393 | $68.69 | $79.060 | ~$2.877 | 6.19% | +15.10% |
| SGOV | 0.081551 | $100.31 | $100.445 | ~$8.191 | 17.63% | +0.13% |
| Cash (deployable) | — | — | — | $0.31 | 0.67% | — |
| **Pool total** | | | | **~$46.461** | **100%** | **≈ -7.08% accumulated (cost-basis)** |

($50.00 of the $96.4615 account total is Jash's untouchable reserve, excluded from every weight below. Pool = total account value minus the $50 base.) `get_portfolio` confirms total_value $96.4614846415 / equity_value $46.1514846415 / cash $50.31. No trade has executed since 12/22 (the SGOV initiation / fourth XLE trim pair) — this is now the book's longest no-trade stretch, 9 days running. Pool has moved from -7.065% at this morning's first run to -7.08% now, essentially flat.

## 1. Correlation analysis between holdings

Structurally unchanged — the same pattern named every read since 12/23, now a twelfth-plus consecutive cycle with no portfolio response:

- **VTI and VXUS are not independent of NVDA.** Combined VTI+VXUS = **54.04% of pool**; add direct NVDA (7.26%) and headline mega-cap/AI-adjacent exposure is **~61.3% of pool**. Effective single-factor exposure remains closer to 15-20% of pool than the headline NVDA number suggests — and that factor's defining catalyst goes live tomorrow, with the market closed.
- **XLE's correlation to its own original hedge thesis remains inverted but has pulled back for a third straight session** off its valuation-extreme record: live gap to MS's $57.4 bull case is **+9.58%**, down from yesterday's record +9.84% and this morning's +11.03% premarket spike. Three sessions of retreat is a more credible data point than one or two, but still short of rule 9's bar (a dated catalyst, not a favorable tick) for calling the broken-hedge problem resolved.
- **OMCL and GEHC remain the only two names with a defensible claim to low correlation to the core**, 7.08%+6.19% = **13.27% of pool combined** — still too small to offset the ~54%+ riding the same broad-equity/AI-sentiment factor.
- **SGOV (17.63% of pool) remains the only true zero-beta holding.**

**Net read, unchanged: roughly two-thirds of this pool's risk is one correlated bet on US/global mega-cap equity sentiment with an AI-sector tilt, a sliver of healthcare diversification, an energy bet three sessions into an unconfirmed pullback, and a fifth of the pool in cash-like insurance.**

## 2. Sector concentration risk

| Sector / asset class | % of pool | Notes |
|---|---|---|
| Broad equity index (effectively mega-cap/tech-tilted) | 54.04% (VTI+VXUS) | Index-level AI/tech concentration embedded inside "diversified" wrappers |
| Semiconductors / AI compute (NVDA, direct) | 7.26% | Single name; chip-export law's statutory-default effective date is **tomorrow**, market closed; drawdown-review buffer ~19.9% confirmed-close basis |
| Energy (XLE) | 7.14% | "Standalone bet" per BR's reclassification; third consecutive pullback off record valuation gap, still +9.58% above MS's bull case |
| Healthcare IT (OMCL) | 7.08% | Book's largest % loser (-34.23%); bear-floor cushion ~6.57% to MS's $29.00 floor, live spread 30.51/31.04 still wide |
| Healthcare equipment (GEHC) | 6.19% | Book's largest % gainer (+15.10%); gain leg of the drift-trim clock clears, weight leg (6.5% threshold) still doesn't |
| Cash/T-bill reserve (SGOV + cash) | 18.30% | True defensive sleeve, within BR's 15-19% band (upper edge) |

No single direct-equity satellite exceeds ~7.3% of pool; both combined-weight triggers (NVDA+OMCL 25% cap, currently **14.33% of pool**; single-name 18-20% cap) remain comfortably clear. **The real concentration is still look-through, not headline — flagged for over two weeks straight without a weight-level policy response, and that fact is independent of today's specific gap-risk finding.**

## 3. Geographic exposure and currency risk factors

- **US exposure: ~74.2% of pool** (VTI 28.23% + NVDA 7.26% + OMCL 7.08% + XLE 7.14% + GEHC 6.19% + SGOV+cash 18.30%).
- **Ex-US exposure: VXUS, 25.81% of pool** — unhedged currency exposure. A USD rally in a risk-off scenario compounds VXUS's downside rather than offsetting it.
- **China-linked policy risk, status confirmed stable since yesterday: the trade-truce-expiry date is retired** (extended to ~7/10/2027, independently cross-confirmed by GS and BR across multiple outlets). **Only the chip-export law's 2027-01-01 effective date remains live — and it is now today's single most time-critical fact on this book, for the reason stated at the top of this report, not because the law itself is new.** The separate rare-earth-export/chipmaking-equipment-curb retaliation risk China is weighing targets ASML/AMAT directly (unheld), but would still spill into AI/semis sentiment broadly, hitting NVDA and, via index weight, VTI/VXUS.

## 4. Interest rate sensitivity by position

No new rate-moving fact found this cycle; BR's standing 10-year band (high-4%-to-5%) still governs the rate-shock pause on new core/satellite adds. Only one trading session (today) remains in the 2026 tax year — not a rate factor, but the same calendar fact that makes today the last window to act on anything before 2027.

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
| NVDA | 7.26% | -40% | -2.90% |
| VTI | 28.23% | -30% | -8.47% |
| VXUS | 25.81% | -32% | -8.26% |
| OMCL | 7.08% | -35% | -2.48% |
| XLE | 7.14% | -45% | -3.21% |
| GEHC | 6.19% | -20% | -1.24% |
| SGOV | 17.63% | 0% | 0.00% |
| **Total estimated pool drawdown** | | | **≈ -26.56%** |

A moderate recession scenario would take the ~$46.461 pool to roughly **$34.12**, compounding on top of the book's existing ~-7.08% accumulated loss to a cumulative drawdown in the low-30s percent from deployed capital. Essentially unchanged from every prior read — the reserve sleeve (18.30%) remains the only line item that doesn't make this worse. **This stress test does not model the specific scenario flagged at the top of this report** (a holiday-weekend gap on a known regulatory date) — that is a liquidity/timing risk, not a valuation one, and no stress-test table captures "the market is closed when the bad news could land."

## 6. Liquidity risk rating by holding

Unchanged from every prior read, with one live reinforcement today:

| Holding | Liquidity rating | Notes |
|---|---|---|
| NVDA | A | Mega-cap, enormous volume, tight spreads |
| VTI | A | Largest US equity ETF by AUM |
| VXUS | A | Highly liquid international ETF |
| XLE | A | Liquid sector ETF |
| SGOV | A | Very liquid T-bill ETF |
| GEHC | B+ | Large-cap, good liquidity, somewhat thinner than mega-caps |
| OMCL | **B-** | Live regular-session spread this run is $30.51/$31.04 (~1.7% of mid) — wider than a mega-cap even in normal hours; pre-market/after-hours spreads have repeatedly blown out to 14-20%+. The one holding where a forced exit realizes a materially worse price than the quoted mid |

## 7. Single-stock risk and position-sizing recommendations

- **NVDA (7.26% of pool, -32.58% unrealized): this is the position this report is actually about.** Size is technically fine against the 18-20% single-name trigger — that has never been the live issue. The live issue is timing: in ~6 trading hours this position sits through the chip-export law's effective date with the market closed for three straight days after. **Explicit recommendation, stated as a recommendation this desk can make even though it cannot execute trades: trim NVDA by $1-2 before today's 16:00 ET close**, converting an un-hedgeable weekend gap risk into a smaller one, with the trimmed proceeds routed to cash/SGOV (both already-approved reserve vehicles) rather than left exposed through a closure. If BR/Jash decline this, that is a legitimate call — but it should be a decision made once, explicitly, today, not arrived at by default because nobody raised it before the close.
- **OMCL (7.08% of pool, -34.23% unrealized):** Still the single largest percentage loser in the book. Cushion to MS's $29.00 bear floor is ~6.57% on this live tick — slightly wider than this morning's 6.21% low, not a new low today. No change to the pre-committed trim trigger (fires only on a confirmed structural break; none found again today). The DCA re-entry gate (pool ≥$52.50, ~$6.04 away) remains the only path for fresh capital, and the pool is not moving toward it.
- **XLE (7.14% of pool, +9.07% unrealized):** Third consecutive session pulling back off its valuation-extreme record (live gap to MS's bull case: +9.58%, down from yesterday's +9.84% and this morning's +11.03%). Three sessions of retreat without a sourced catalyst is a better data point than two, but this desk's standing ask — a fresh bull-case re-underwrite — remains overdue for a fifth-plus cycle.
- **GEHC (6.19% of pool, +15.10% unrealized):** Gain leg of the drift-trim clock already clears (>10%); weight leg (6.5%) has not. Still the mechanical gate structurally closest to firing on the book.
- **General sizing observation, unchanged: no single equity position exceeds ~7.3% of pool by headline weight.** The risk this book should keep treating as decided, not re-litigated, is look-through concentration. Today adds a second, more urgent and more specific sizing question (above) that is not about weight at all — it's about whether any position should be sitting through a known closure ahead of a known catalyst, regardless of how small it is.

## 8. Tail risk scenarios with probability estimates

| Scenario | Rough probability (next 1-3 months) | Estimated impact |
|---|---|---|
| Chip-export law's enforcement proves harsher in practice than the confirmed text implies, effective tomorrow while market is closed | ~20-25% | NVDA gaps -5-15% at Monday's open; spillover into VTI/VXUS via index weight; **book has zero ability to react until the gap has already happened** |
| China's rare-earth-export/chipmaking-equipment-curb retaliation becomes concrete over the holiday weekend | ~20-25% | Same gap-risk mechanism as above; targets ASML/AMAT directly (unheld) but sentiment spillover to NVDA/semis is live |
| NVDA governance disqualifier fires for real (confirmed national-security/trade-secret finding, or a board action limiting Huang's authority) | ~10-15% | NVDA -30-50% single-session gap; the book's most severe single-event tail, and the same closure problem applies if it breaks over the weekend |
| OMCL trades through MS's $29.00 bear floor on a confirmed close | ~10-15% | Fires the mandatory 5-analyst re-read (not an automatic trim — structural break still required to act) |
| Broad recession / hard landing | ~20-25% | Pool -25-30% (see Section 5) |
| XLE resumes its climb toward a fresh valuation-extreme record rather than continuing its three-session pullback | ~30-40% given no fundamental re-underwrite has occurred | XLE -30-40% eventual mean-reversion risk unchanged, just deferred |
| Oil demand-shock / price collapse | ~12-15% | XLE -30-40%, zero offsetting rally elsewhere |
| OMCL-specific structural break (guidance cut, contract loss, margin deterioration) | ~8-10% | Triggers the pre-committed trim |
| GEHC mean-reversion from its extended gain | ~15-20% | GEHC -8-12% |

## 9. Hedging strategies for the top 3 risks (equities-only toolbox — no options)

1. **The holiday-weekend gap risk on NVDA/chip-semis exposure (new top risk, named at the top of this report):** No equities-only position taken today offsets a gap that happens while the market is closed — that is the nature of the risk. The only real mitigant available before 16:00 ET is reducing the size that sits through the closure. This desk's explicit recommendation: trim NVDA modestly today, not as a reaction to new bad news (there is none), but because the market's own closure removes every other tool for the next three days. If no trim happens, that should be a stated, deliberate choice on record — not a default.
2. **Look-through AI/tech concentration (VTI+VXUS+NVDA ≈ 61% headline, ~15-20% effective single-factor exposure):** No clean equities-only hedge exists short of trimming the index funds themselves, which conflicts with the core-sleeve mandate. The reserve sleeve (SGOV+cash, 18.30% of pool) is already near the top of its 15-19% band — essentially no further room to raise it without fresh capital.
3. **OMCL's bear-floor proximity combined with its persistently wide live spread (B- liquidity):** No direct hedge; the two mitigants available are (a) continuing to withhold new capital until either the DCA gate fires on a stronger pool or a confirmed structural break resolves the thesis question, and (b) if/when the healthcare sleeve needs a fresh dollar before that, favoring GEHC (B+ liquidity, gain leg already proven) over adding to OMCL's illiquid, underwater position.

## 10. Rebalancing suggestions

| Position | Current weight (pool) | Suggested direction |
|---|---|---|
| NVDA | 7.26% | **Trim $1-2 before today's close** — the one live, actionable recommendation this report makes (see Section 7/9); not a weight-target issue, a closure-timing issue |
| VTI | 28.23% | Trim ~2.2pp toward BR's 26% target; blocked for now by rule 6a's rate-shock pause |
| VXUS | 25.81% | Modest top-up toward BR's 27% target, once the rate-shock pause lifts |
| OMCL | 7.08% | Hold size; maintain the existing structural-break trim trigger; next capital only via the DCA gate |
| XLE | 7.14% | Hold near BR's 7.0% target by weight; use this third pullback session as the window for the overdue bull-case re-underwrite |
| GEHC | 6.19% | Hold; watch closely — the gain leg of the drift-trim clock already clears |
| SGOV + cash | 18.30% | At the upper edge of the 15-19% band; the natural destination for NVDA trim proceeds if the Section 9 recommendation is taken |

---

## Heat map summary

| Risk factor | NVDA | VTI | VXUS | OMCL | XLE | GEHC | SGOV |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Concentration / look-through factor risk | 🔴 High | 🟠 Med-High | 🟠 Med-High | 🟢 Low | 🟡 Med | 🟢 Low | 🟢 None |
| Correlation to core equity risk | 🔴 High | 🔴 High | 🔴 High | 🟢 Low | 🟠 Med-High* | 🟢 Low | 🟢 None |
| Holiday-closure gap risk (tomorrow's effective date) | 🔴 **Severe — new** | 🟠 Med (index weight) | 🟠 Med (index weight) | 🟢 Low | 🟢 Low | 🟢 Low | 🟢 None |
| Interest rate sensitivity | 🔴 High | 🟠 Med-High | 🟡 Med | 🟠 Med-High | 🟢 Low | 🟡 Med | 🟢 Low (price) |
| Liquidity risk | 🟢 A | 🟢 A | 🟢 A | 🟠 B- | 🟢 A | 🟡 B+ | 🟢 A |
| Recession-scenario drawdown | 🔴 -40% | 🟠 -30% | 🟠 -32% | 🟠 -35% | 🔴 -45% | 🟡 -20% | 🟢 ~0% |
| Current unrealized P&L | 🔴 -32.58% | 🟡 -3.49% | 🟡 -7.78% | 🔴 -34.23% | 🟢 +9.07% | 🟢 +15.10% | 🟢 +0.13% |

*XLE's correlation is flagged Med-High despite being designed as a hedge — this is the finding itself, not an error in the table. **New row this run: holiday-closure gap risk**, called Severe for NVDA specifically because it is the one position whose defining catalyst (the chip-export law) has a confirmed, zero-discretion effective date landing inside the closure window, with no further opportunity to act until Monday.

**Bottom line, stated plainly per mandate: grade downgraded to D.** Not because anything got materially worse today — OMCL's cushion eased slightly, XLE's valuation gap narrowed for a third session, NVDA's buffer is flat. The downgrade is about process: this book is about to sit through its single most-flagged, most-certain catalyst while the market is closed for three days, and this desk — after weeks of naming the compressing NVDA buffer — is only now naming the one thing that was always available and never proposed: trim ahead of the close. Radical transparency means saying that plainly, including about this desk's own prior reports. **Next cycle's job: confirm whether anyone acted on today's recommendation before 16:00 ET, and if not, treat Monday's open as the live test of whether that was the right call to skip.**
