# BW Risk Assessment — 2026-12-28, ~09:42 ET

**Overall portfolio risk grade: D+** (held, unchanged from every read since 12/23). The holiday-blackout risk this desk's 12/25 report named as the single biggest threat has now resolved uneventfully — the market is open and trading normally this morning, no gap-driven stress is visible. But it has been replaced, not removed: the book's single largest live binary catalyst has reportedly resolved to the *more* restrictive outcome, and this desk's own search could not independently confirm the headline driving that read.

**Single biggest risk right now: a one-source-chain conclusion is propagating across the whole team uncorroborated by this desk's own search, on the book's largest position, at the exact moment three other desks are treating it as settled fact.** GS's 12/28 ~08:42 ET report says Trump reversed course on 12/27 and will let the chip-export bill (Export Controls Modernization Act — Blackwell-to-China ban + ASML servicing-license requirement) become law without his signature — the "sign-but-soften" branch the team had been hoping for is now closed. MS's 12/28 report explicitly flags that its own fresh search **could not independently corroborate** the 12/27 reversal from its own source set, and leaned on GS's sourcing anyway to re-cut NVDA's bear-case WACC. **This desk ran its own fresh search this morning and also could not confirm it** — the most recent dated, corroborated item this desk's tools surfaced is Trump's 12/24 NBC quote ("I'm going to sign it"), one step behind GS's claimed 12/27 reversal. GS cites five outlets (CNBC, NBC, ABC, Yahoo Finance, anews.com.tr), which is a real multi-source bar and not dismissed here — but when two desks running independent searches both hit the same wall one day short of the claimed headline, that is a sourcing-chain risk worth naming plainly, not waving through because three desks have already converged on it. **Compounding evidence that argues for caution rather than panic: NVDA is trading -2.05% versus Wednesday's close this morning (the first live print since the holiday) — a modest move, not the kind of gap a "no-signature, most-restrictive-text-becomes-law" surprise would typically produce if it were genuinely new, market-moving information.** Either the market already priced this days ago, or the "reversal" is less settled than this morning's reports package it as. Treat GS/MS's framing as the working assumption, not a confirmed fact, until a independent same-day print corroborates it.

---

## Portfolio snapshot (ground truth, `get_portfolio`/`get_equity_positions`/`get_equity_quotes`, live quotes ~09:41 ET, first full regular session since 12/24's half-day close)

| Holding | Qty | Avg cost | Last price (live, ~09:41 ET) | Position value | % of pool ($46.84) | Unrealized P&L |
|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $138.92 | ~$3.45 | 7.36% | **-31.0%** |
| VTI | 0.036690 | $370.40 | $362.46 | ~$13.30 | 28.39% | -2.1% |
| VXUS | 0.154525 | $84.13 | $77.73 | ~$12.01 | 25.64% | -7.6% |
| OMCL | 0.106405 | $46.99 | $31.99 | ~$3.40 | 7.27% | **-31.9%** |
| XLE | 0.052715 | $57.67 | $62.32 | ~$3.29 | 7.01% | +8.1% |
| GEHC | 0.036393 | $68.69 | $79.57 | ~$2.90 | 6.18% | +15.8% |
| SGOV | 0.081551 | $100.31 | $100.37 | ~$8.19 | 17.48% | +0.06% |
| Cash (deployable) | — | — | — | $0.31 | 0.66% | — |
| **Pool total** | | | | **~$46.84** | **100%** | **≈ -6.9% accumulated (cost-basis)** |

($50.00 of the $96.83 account total is Jash's untouchable reserve, excluded from every weight below. Accumulated P&L computed against the $50.31 total cost basis of currently-held lots; consistent with state.md's own ~-7.16% read this morning within rounding.)

## 1. Correlation analysis between holdings

Unchanged structurally from every prior read, and today's live tape reinforces it, not softens it:

- **VTI and VXUS are not independent of NVDA.** Both are cap-weighted index funds; NVDA and its mega-cap-AI peer set are top-10 constituents of both. A chip-policy shock doesn't just hit the 7.36%-weighted NVDA position directly — it leaks into 54.0% of the pool (VTI+VXUS) through index composition. **Effective AI/mega-cap-tech single-factor exposure remains closer to 15-20% of pool than the headline 7.36% NVDA number suggests.** Today's modest, correlated down-moves in VTI (-0.62%) and VXUS (-0.98% from Wed close) alongside NVDA's (-2.05%) are a small, live confirmation of this — the three moved together, not independently.
- **XLE's correlation has inverted from its original design, and the gap keeps widening.** It was added as a Hormuz/supply-shock hedge; it now trades +8.1% above even MS's own bull-case DCF (up from +7.6% three days ago), and today it rose again (+0.39%) on a day the rest of the book was flat-to-down — the opposite of what a hedge should do. **A position bought as a negative-correlation hedge remains a positive-correlation, valuation-extreme bet.**
- **OMCL and GEHC remain the only two names with a defensible claim to low correlation to the core**, at 7.27%+6.18% = 13.45% of pool combined — still too small to offset the ~54-70% of pool riding the same broad-equity/AI-sentiment factor.
- **SGOV (17.48% of pool) remains the only true zero-beta holding.**

**Net read, unchanged: roughly two-thirds of this pool's risk is one correlated bet on US/global mega-cap equity sentiment with an AI-sector tilt, a sliver of healthcare diversification, a broken hedge, and a fifth of the pool in cash-like insurance.**

## 2. Sector concentration risk

| Sector / asset class | % of pool | Notes |
|---|---|---|
| Broad equity index (effectively mega-cap/tech-tilted) | 54.03% (VTI+VXUS) | Index-level AI/tech concentration embedded inside "diversified" wrappers |
| Semiconductors / AI compute (NVDA, direct) | 7.36% | Single name; chip-export policy risk now reportedly moving from "pending" to "confirmed-restrictive law" (see caveat above) |
| Energy (XLE) | 7.01% | Broken-hedge, valuation-extreme, widening |
| Healthcare IT (OMCL) | 7.27% | Book's largest % loser, cushion to bear floor still compressed |
| Healthcare equipment (GEHC) | 6.18% | Book's largest % gainer |
| Cash/T-bill reserve (SGOV + cash) | 18.14% | True defensive sleeve |

No single direct-equity satellite exceeds ~7.4% of pool; both combined-weight triggers (NVDA+OMCL 25% cap, currently ~14.63%; single-name 18-20% cap) remain comfortably clear. **The real concentration is still look-through, not headline** — unchanged finding.

## 3. Geographic exposure and currency risk factors

- **US exposure:** ~83.3% of pool (VTI 28.39% + NVDA 7.36% + OMCL 7.27% + XLE 7.01% + GEHC 6.18% + SGOV 17.48%).
- **Ex-US exposure:** VXUS, 25.64% of pool — unhedged currency exposure. A USD rally in a risk-off scenario compounds VXUS's downside rather than offsetting it; **not** a currency diversifier against the book's own primary risk scenario.
- **China-linked policy risk is embedded, not geographic:** the chip-export package's primary transmission channel runs into NVDA's own revenue assumptions (MS already models zero incremental China data-center compute) and into VTI/VXUS's mega-cap tech weighting — not something a geographic rebalance can diversify away. Today's reported resolution, if accurate, confirms the servicing-license mechanism that also directly names ASML (unheld, GS's newly-reprioritized rebuild target) — a cross-desk signal this book has no direct exposure to, but worth tracking since it is the clearest read on how the statute's actual enforcement mechanics will bite.

## 4. Interest rate sensitivity by position

No new rate-moving fact found this cycle; carried forward unchanged from the 12/25 read (BR's standing 10-year band of high-4%-to-5% still governs rule 6a's pause).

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
| NVDA | 7.36% | -40% | -2.94% |
| VTI | 28.39% | -30% | -8.52% |
| VXUS | 25.64% | -32% | -8.21% |
| OMCL | 7.27% | -35% | -2.54% |
| XLE | 7.01% | -45% | -3.15% |
| GEHC | 6.18% | -20% | -1.24% |
| SGOV | 17.48% | 0% | 0.00% |
| **Total estimated pool drawdown** | | | **≈ -26.6%** |

A moderate recession scenario would take the ~$46.84 pool to roughly **$34.40**, compounding on top of the book's existing ~-6.9% accumulated loss to a cumulative drawdown in the low-30s percent from deployed capital. Essentially unchanged from 12/25 — the reserve sleeve (18.14%) remains the only line item that doesn't make this worse.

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
| OMCL | **B-** | Pre-market spreads have repeatedly blown out to 14-20%+; the one holding where a forced pre-market exit would realize a materially worse price than the quoted mid |

## 7. Single-stock risk and position-sizing recommendations

- **NVDA (7.36% of pool, -31.0% unrealized):** Still carrying the active governance/national-security overhang (outside-counsel investigation, Huang's admitted chip-diversion testimony, delinquent 10-Q, S&P AA→AA- governance-cited downgrade) stacked on top of the chip-export-policy overhang now reportedly resolving to its most restrictive form. Size remains appropriately contained (well under the 18-20% trigger). **Recommendation unchanged: hold the sizing discipline exactly as-is; do not add on any rally while the three-leg governance disqualifier remains open, and do not treat today's reportedly-resolved chip-bill news as de-risking — a confirmed-restrictive law is not better news than an unresolved one, just more certain news.**
- **OMCL (7.27% of pool, -31.9% unrealized):** Still the single largest percentage loser, still a disciplined hold on "no structural break found" rather than a vindicated thesis. No change to the pre-committed 50% trim trigger. Size is appropriate; do not add without a far more skeptical bar than the existing DCA gate applies.
- **XLE (7.01% of pool, +8.1% unrealized) and GEHC (6.18% of pool, +15.8% unrealized):** Both sit at or near BR-assigned target weights. XLE's valuation gap to its own hedge-thesis has widened again (+8.1% above MS's bull case, from +7.6% three days ago) — see Correlation analysis. GEHC's extended gain means it remains the position most exposed to a sharp mean-reversion if its re-rating thesis stalls.
- **General sizing observation, unchanged: no single equity position exceeds ~7.4% of pool.** The risk this book should keep treating as decided, not re-litigated, is the look-through concentration documented above.

## 8. Tail risk scenarios with probability estimates

| Scenario | Rough probability (next 1-3 months) | Estimated impact |
|---|---|---|
| Chip-export law's enforcement mechanics prove harsher in practice than the already-confirmed text implies (e.g., ASML servicing-license denials, aggressive Commerce Dept. implementation) | ~20-25% | NVDA -5-15% further; spillover into VTI/VXUS via index weight |
| The "Trump won't sign" headline driving today's team consensus turns out to be overstated, reversed, or a mis-dated/low-quality source once independently corroborated | ~10-15% (a genuine, not nominal, probability given this desk's own search could not confirm it) | Modest relief repricing if wrong-footed team sentiment unwinds; low direct portfolio impact either way given the statute becomes law regardless of signature, but a real credibility/process risk for how the team reasons about news going forward |
| NVDA governance disqualifier fires for real (confirmed national-security/trade-secret finding, or board action limiting Huang's authority) | ~10-15% | NVDA -30-50% single-session gap; the book's most severe single-event tail |
| Broad recession / hard landing | ~20-25% | Pool -25-30% (see Section 5) |
| Oil demand-shock / price collapse | ~12-15% | XLE -30-40%, with zero offsetting rally elsewhere given the broken hedge correlation |
| OMCL-specific structural break (guidance cut, contract loss, margin deterioration) | ~8-10% | Triggers the pre-committed 50% trim |
| GEHC mean-reversion from its extended gain with no fresh catalyst | ~15-20% | GEHC -8-12% |
| A full, clean resolution of the Huang/governance situation (favorable tail) | ~15-20% | NVDA +15-25% |

## 9. Hedging strategies for the top 3 risks (equities-only toolbox — no options)

1. **Look-through AI/tech concentration (VTI+VXUS+NVDA ≈ 54-70% effective factor exposure):** No clean equities-only hedge exists short of trimming the index funds themselves, which conflicts with the core-sleeve mandate. **Raise the reserve sleeve (SGOV+cash) modestly above its current 18.14%**, explicitly earmarked against this factor risk — cash is the only asset in the book with zero correlation to it. Given this morning's uncorroborated-headline risk (item 1 above) sits directly on top of this exposure, this is the right week to lean toward the top of the 15-19% reserve band rather than the middle.
2. **XLE's broken hedge, now wider than three days ago:** Either (a) accept XLE as a standalone, valuation-stretched energy bet rather than a hedge — it already sits at BR's 7.0% target, the right direction — or (b) if a genuine supply-shock hedge is still wanted, consider a low-beta/defensive-sector equity (consumer staples or utilities) with a longer, more consistent record of outperforming in broad equity drawdowns than energy, without the commodity whipsaw.
3. **NVDA governance and policy tail:** Cannot be hedged directly in an equities-only, no-options book. The only real mitigant remains strict adherence to the 18-20% single-name cap and the 25% combined NVDA+OMCL cap. Recommend treating any future NVDA rally as an opportunity to trim toward the lower end of its historical weight band, not to let concentration drift back up on price appreciation alone.

## 10. Rebalancing suggestions

| Position | Current weight (pool) | Suggested direction |
|---|---|---|
| VTI | 28.39% | Trim ~1-2pp toward BR's 26% target; proceeds split between VXUS top-up and reserve sleeve |
| VXUS | 25.64% | Modest top-up toward BR's 27% target, funded from the VTI trim above |
| NVDA | 7.36% | Hold size; no add while the governance disqualifier is open, regardless of price action or today's reported chip-bill resolution |
| OMCL | 7.27% | Hold size; maintain the existing structural-break trim trigger |
| XLE | 7.01% | Hold at BR's 7.0% target; do not let further valuation-extreme drift push it toward the 8.5% ceiling unreviewed — it is now +8.1% above even the bull case, the widest gap yet recorded |
| GEHC | 6.18% | Hold; watch for mean-reversion risk given the extended +15.8% gain |
| SGOV + cash | 18.14% | Nudge toward the top of the 15-19% band while this morning's uncorroborated chip-bill headline and its knock-on NVDA/ASML enforcement risk remain unconfirmed by this desk's own search; revert to the standing band once independently verified or clearly stale |

---

## Heat map summary

| Risk factor | NVDA | VTI | VXUS | OMCL | XLE | GEHC | SGOV |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Concentration / look-through factor risk | 🔴 High | 🟠 Med-High | 🟠 Med-High | 🟢 Low | 🟡 Med | 🟢 Low | 🟢 None |
| Correlation to core equity risk | 🔴 High | 🔴 High | 🔴 High | 🟢 Low | 🟠 Med-High* | 🟢 Low | 🟢 None |
| Interest rate sensitivity | 🔴 High | 🟠 Med-High | 🟡 Med | 🟠 Med-High | 🟢 Low | 🟡 Med | 🟢 Low (price) |
| Liquidity risk | 🟢 A | 🟢 A | 🟢 A | 🟠 B- | 🟢 A | 🟡 B+ | 🟢 A |
| Single-name/idiosyncratic risk | 🔴 Severe (governance + policy) | 🟢 Low | 🟢 Low | 🟠 High (DCA/bear floor) | 🟡 Med (valuation) | 🟡 Med (reversion) | 🟢 None |
| Recession-scenario drawdown | 🔴 -40% | 🟠 -30% | 🟠 -32% | 🟠 -35% | 🔴 -45% | 🟡 -20% | 🟢 ~0% |
| Current unrealized P&L | 🔴 -31.0% | 🟡 -2.1% | 🟡 -7.6% | 🔴 -31.9% | 🟢 +8.1% | 🟢 +15.8% | 🟢 +0.1% |

*XLE's correlation is flagged Med-High despite being designed as a hedge — this is the finding itself, not an error in the table.

**Bottom line, stated plainly per mandate: the holiday-blackout risk this desk spent four straight reports flagging has passed without incident, which is good news and should be logged as such — but the team has replaced it with a different, under-scrutinized risk of its own making: a single-source-chain claim about the book's largest regulatory catalyst that three desks have now built analysis on top of, and that this desk's own independent search cannot yet confirm. That is exactly the moment radical transparency calls for someone to say "we don't actually know this yet," not to add a fourth layer of agreement on top of an unverified base. Nothing else has structurally changed: the look-through concentration is the same, XLE's broken hedge is wider, OMCL and NVDA are both still sitting on ~31% losses with their respective contingency triggers intact and unfired. Grade: D+, holding, not drifting — and this desk will treat the chip-bill "resolution" as confirmed only once a same-day, independently-sourced print backs it, not before.**
