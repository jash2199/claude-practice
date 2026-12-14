# BW Risk Assessment — 2026-12-14, ~13:43 ET

## Overall portfolio risk grade: **D-** (downgraded from D — not because anything in the book itself broke today, but because this run surfaced a real, dated macro catalyst the entire team has missed all week, and it cuts the wrong way for the book's highest-duration positions)

## Single biggest risk right now: **The Fed hiked rates on 12/9 and turned hawkish for 2027 — and not one of the five analyst desks has caught it.** The FOMC raised the target range 25bp to 4.00%–4.25% on 2026-12-09 (unanimous vote per the Fed's own statement), and — more important than the hike itself — **raised its median 2027 fed-funds projection to 4.6% from 4.1%**, i.e. the Committee itself is now signaling *more* hikes are coming, not a pause. This desk's own fresh search this run is the first on record to surface it. It lands exactly where this book's chronic "catalyst-free broad selloff" mystery has sat unsolved for five-plus consecutive runs today and multiple runs Friday: every desk kept searching ticker-by-ticker (XLE/Brent, NVDA/Huang) and kept hitting a dateline wall, while the actual broad, multi-asset driver was sitting in the Fed's own calendar the whole time. The 10-year Treasury closed at **5.01% on 12/8**, already above rule 6a's 4.75% pause threshold before the hike even landed — a hawkish surprise on top of an already-elevated rate backdrop is the textbook setup for exactly the kind of indiscriminate, high-multiple-led de-risking this book has been living through since 12/10 (NVDA, VTI, VXUS, OMCL all red against Friday's close, in a week with zero company-specific bad news on any of them). This is not a new mechanical trigger — rule 6a's pause has been in effect since 9/2 and nothing here lifts it — but it is new, dated, sourced evidence that the regime behind that pause just got *more* hostile, not less, and the team has been flying blind on it.

---

## Live portfolio snapshot (ground truth, Robinhood `get_portfolio` / `get_equity_positions` / `get_equity_quotes`, this run, ~18:41 UTC / 13:41 ET)

| Symbol | Qty (sh) | Avg cost | Last price | Value | vs. Fri 12/11 close | Unrealized P&L | % of equity | % of pool* |
|---|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $125.8305 | $3.124 | -1.33% | **-37.52%** | 7.95% | 6.88% |
| VTI | 0.036690 | $370.40 | $347.4399 | $12.748 | -0.27% | -6.20% | 32.43% | 28.06% |
| VXUS | 0.154525 | $84.13 | $77.885 | $12.035 | -0.48% | -7.42% | 30.61% | 26.49% |
| OMCL | 0.106405 | $46.99 | $33.0575 | $3.518 | +2.50% | **-29.65%** | 8.95% | 7.74% |
| XLE | 0.086775 | $57.62 | $58.71 | $5.095 | -0.19% | +1.89% | 12.96% | 11.22% |
| GEHC | 0.036393 | $68.69 | $77.08 | $2.805 | -1.70% | +12.22% | 7.13% | 6.18% |
| **Equity total** (official, `get_portfolio`) | | | | **$39.3188** | | | 100% | 86.55% |
| Deployable cash | | | | $6.11 | | — | — | 13.45% |
| **Trading pool\*** | | | | **$45.4288** | | | | 100% |
| Off-limits reserve | | | | ~$50.00 | | | | n/a |
| **Account total** | | | | **$95.4288** | | | | |

\*Pool = equity value + deployable cash above the ~$50 reserve floor. **Pool: -9.14% vs. the $50 base** ($-4.57), consistent with the trader's own 13:36 ET read this run. **Gate check, all fresh:** NVDA drawdown-review gate (confirmed close <$114.00) — live $125.83 is ~9.4% above the line, **not fired**. OMCL bear-case floor (MS's rebuilt $29.0) — live $33.06 sits ~14.0% above it, **not breached**. GEHC drift-trim gate (7.5% of pool) — at 6.18%, **1.32pp away, not fired**. XLE ceiling (13% of pool) — at 11.22%, **1.78pp away, not fired**. NVDA+OMCL combined — 16.9% of equity / 14.6% of pool, clear of 20%/25%. **XLE's new valuation-review gate (BR, adopted this morning) — see §8, this is the live governance item to watch, not the weight ceiling.**

---

## Heat map summary

| Risk category | Level | Note |
|---|---|---|
| Correlation / diversification failure | 🔴 **Live, not hypothetical** | This week's broad five-of-six-red drift is exactly the "NVDA+VTI+VXUS move together on a macro factor" failure mode this desk has warned about for months — now with an actual dated macro trigger (the Fed) behind it, not just a theoretical one |
| Sector concentration | 🟡 **Elevated** | Diversified core (VTI+VXUS) 63.0% of equity; healthcare (OMCL+GEHC) 16.1%; energy (XLE) 13.0%; semis/AI headline 7.95% (understated — see §1) |
| Geographic / currency | 🟢 **Low-moderate** | VXUS (30.6% of equity) is the only real diversifier; unhedged FX exposure embedded in it, otherwise USD-concentrated |
| Interest rate sensitivity | 🔴 **Severe, newly confirmed** | Fed hiked 12/9, hawkish 2027 dot plot (4.6% median); 10yr already 5.01% on 12/8; rule 6a's pause (in effect since 9/2) now stands on firmer, worse ground — see §4 |
| Recession stress (modeled) | 🔴 **Severe** | Estimated incremental ~-29% pool drawdown on top of today's -9.1% in a classic recession scenario — see §5 |
| Liquidity | 🟢 **Low** (all names) | No change; OMCL moderately less liquid than the other five but immaterial at this position size |
| Single-stock / sizing risk | 🔴 **Severe** | NVDA -37.5% and OMCL -29.7% unrealized, both gated but gates distant; both are "undervalued per MS" positions a trader could rationalize adding to right into a hawkish-rate headwind |
| Valuation-gap risk (XLE) | 🔴 **Gate arguably met, not fired — this is a governance problem, not just a market one** | -40.6% overvalued at base case for two straight MS reads; BR's own new gate condition (b) is being read as "arguably satisfied... but not yet treated as fired" — see §8 |
| Tail risk (NVDA governance) | 🟡 **Unchanged, unfired** | Three-leg disqualifier still unfired; no fresh dated development found this run |
| Macro/rate catalyst (new) | 🔴 **New finding this run** | 12/9 FOMC hike + hawkish 2027 guidance — the probable real driver of this week's "catalyst-free" broad selloff; missed by every desk until now |
| Rebalancing discipline | 🟡 **Gap persists, now compounded by the rate finding** | All weight-based gates unfired; XLE's valuation gate is sitting in limbo; nothing in the book has been re-sized against a confirmed hawkish Fed |

---

## 1. Correlation analysis between holdings

- **This week is a live demonstration of the correlation risk this desk has flagged for months, not a drill.** NVDA (-1.33% vs. Friday), VTI (-0.27%), VXUS (-0.48%), and even OMCL's bounce today don't change the broader week's pattern: four of six positions red across a stretch with zero company-specific bad news on any of them. That is the signature of a macro factor moving the book, and this run identifies the factor: a hawkish Fed surprise (§4), not idiosyncratic news.
- **NVDA's labeled 7.95%-of-equity weight continues to understate the book's real AI/semis/rate-duration factor exposure.** VTI is a market-cap-weighted US total-market fund in a market still led by a handful of mega-cap, high-multiple AI/tech names — the same discount-rate sensitivity hitting NVDA directly also hits a disproportionate share of VTI's return. Today's finding sharpens this: a hawkish rate surprise doesn't just hit NVDA's named 7.95% — it hits the de facto much larger "long-duration growth" sleeve spread across NVDA *and* VTI *and*, to a lesser extent, VXUS.
- **OMCL and GEHC remain the book's one genuinely idiosyncratic pairing** — pharmacy-automation IT vs. medical-imaging/devices, different sub-sector drivers, and they diverged again today (OMCL +2.50%, GEHC -1.70%).
- **XLE continues to trade as a standalone commodity factor**, but per §8 it now also carries a live, un-resolved valuation-gate ambiguity on top of its existing Hormuz/Iran geopolitical variable — two open risk questions stacked on one position.

## 2. Sector concentration risk

| Sector | Holdings | % of equity | % of pool |
|---|---|---|---|
| Diversified broad equity (US + ex-US) | VTI, VXUS | **63.04%** | **54.55%** |
| Healthcare (two single names) | OMCL, GEHC | **16.08%** | **13.92%** |
| Energy (single name, commodity-cyclical) | XLE | **12.96%** | **11.22%** |
| Semiconductors/AI (headline label) | NVDA | **7.95%** (real factor exposure materially higher — see §1) | **6.88%** |
| Cash (deployable, above reserve) | — | n/a | **13.45%** |

No single disclosed sector breaches a hard concentration trigger. The real gap, as noted repeatedly, is that the "diversified core" line item is not actually independent of the "semis/AI" line item in a rate- or AI-sentiment-driven selloff — see §1.

## 3. Geographic exposure and currency risk factors

- **VXUS (26.49% of pool / 30.61% of equity) is the book's only deliberate non-US exposure**, and carries unhedged foreign-currency risk (a basket of developed- and emerging-market currencies against USD) as a structural feature, not a bug — this is the diversification VXUS is held for.
- **Everything else is USD-denominated and US-listed**, though NVDA and GEHC both have meaningful non-US *revenue* exposure embedded in their equity price (NVDA's chip sales, GEHC's global medtech installed base) — a secondary, indirect FX channel this desk has not modeled explicitly given position size (~$3 and ~$2.80 respectively, not worth a full FX decomposition at this scale).
- **No direct currency hedge exists anywhere in the book**, consistent with the equities-only, no-options toolbox. At this account size the FX risk itself is immaterial in dollar terms; it's flagged here for completeness of the mandate, not because it is an actionable risk today.

## 4. Interest rate sensitivity — per position (updated with today's new finding)

| Position | Rate sensitivity | Why |
|---|---|---|
| **NVDA** | **Very high** | No dividend, long-duration growth cash flows, DCF fair value is directly WACC-sensitive (MS's own model has already demonstrated this via the 10/1 WACC rebuild). The single most rate-exposed name in the book. |
| **OMCL** | **High** | No dividend, small/mid-cap turnaround growth story, high duration-equivalent exposure. |
| **VTI** | **Moderate-high** | Broad market, but mega-cap-tech-weighted — carries a meaningful embedded dose of the same duration risk as NVDA, just diluted. |
| **VXUS** | **Moderate** | More value-tilted than VTI on average; still equity-duration exposed, plus foreign local-rate regimes layer on top. |
| **XLE** | **Low-moderate, indirect** | Pays a ~3%+ yield (lower duration than the growth names), but higher real rates also pressure global energy-demand expectations — a second-order channel, separate from its primary Hormuz/Brent driver. |
| **GEHC** | **Low-moderate** | Profitable, dividend-paying medtech — the book's most rate-resilient holding, plausibly part of why it's the only large unrealized gain in the book. |

**New this run:** the Fed raised rates 25bp on 12/9/2026 to 4.00%–4.25%, unanimously, and raised its median 2027 dot to 4.6% (from 4.1%) — a hawkish signal that more tightening, not easing, is the base case for next year. The 10-year Treasury closed at 5.01% on 12/8, already above rule 6a's 4.75% two-close pause threshold *before* the hike. **Practical read: rule 6a's pause (in effect continuously since 2026-09-02, with no lift condition ever formally satisfied) should be treated as reconfirmed on stronger grounds, not as a stale technicality carried forward by default.** This desk recommends the next run that finds a fresh, clean 10yr close explicitly re-state the pause's status against this new information rather than the boilerplate "presumed still in effect" language several recent run notes have used.

## 5. Recession stress test — estimated drawdown

Desk-judgment stress scenario (not a formal factor model), applying typical historical recession-beta drawdowns on top of today's already-realized losses:

| Position | Current value | Stress drawdown (desk estimate) | Stressed value | Stressed $ loss |
|---|---|---|---|---|
| NVDA | $3.124 | -45% (high-beta semis/AI in a growth-capex downturn) | $1.718 | -$1.406 |
| VTI | $12.748 | -32% (typical broad-market bear-market drawdown) | $8.669 | -$4.079 |
| VXUS | $12.035 | -30% | $8.425 | -$3.611 |
| OMCL | $3.518 | -42% (small/mid-cap, hospital-capex-cycle-sensitive) | $2.040 | -$1.477 |
| XLE | $5.095 | -40% (demand-destruction scenario; note MS's own bear case is already -69% from current on valuation grounds alone, before any further recession demand shock) | $3.057 | -$2.038 |
| GEHC | $2.805 | -22% (defensive medtech) | $2.188 | -$0.618 |
| **Equity total** | **$39.324** | | **$26.095** | **-$13.228** |

Stressed pool = $26.095 (equity) + $6.11 (cash) = **$32.205**, vs. today's $45.429 pool — an **incremental -29.1%** drawdown from here, or **-35.6% cumulative from the $50 base** once today's already-realized -9.1% is included. **This is the number that matters for radical transparency: a mainstream recession, layered on top of where this book already sits, would put the trading pool at roughly two-thirds of its starting capital**, and the book currently holds zero recession-specific hedge (no defensive/low-beta sleeve, no options, no short exposure) against that scenario.

## 6. Liquidity risk rating

| Position | Liquidity rating | Note |
|---|---|---|
| NVDA | Low risk | Mega-cap, among the most liquid single names in the US market |
| VTI | Low risk | One of the largest ETFs by AUM; effectively no liquidity risk at this position size |
| VXUS | Low risk | Same — large, liquid, broad ETF |
| XLE | Low risk | Large sector-SPDR ETF, deep markets |
| GEHC | Low risk | Large-cap, S&P 500 constituent, ample daily volume |
| OMCL | **Moderate** | Small/mid-cap; spreads can widen in stress relative to the other five, though still exchange-listed with adequate average volume — the one name where a forced exit at a bad moment is conceivable, not because of size but because of market-cap tier |

At this book's absolute dollar scale (positions of $2.80-$12.75), liquidity risk is immaterial in practice regardless of rating — flagged for completeness of mandate, not as an actionable concern.

## 7. Single stock risk and position sizing recommendations

- **NVDA (-37.52% unrealized) and OMCL (-29.65% unrealized) are both deeply underwater, both "undervalued per MS's DCF," and both are exactly the kind of position a trader could talk themselves into adding to on a "it's cheap now" basis — which would be the wrong trade into a newly-confirmed hawkish rate backdrop.** This desk is not recommending either be trimmed off valuation/structural grounds (no disqualifier has fired on either), but is flagging plainly: any discretionary add to NVDA while rule 6a's pause is in effect, now reinforced by an actual rate hike, would be fighting the macro tape, not reading it. OMCL's own DCA gate (pool ≥ ~$52.50) is still ~$7.07 away and functions as its own sizing discipline — leave it alone.
- **Position sizes are small enough in absolute dollars ($2.80-$12.75 each) that no single name can meaningfully impair the account in isolation** — the real sizing risk in this book is the *combined* long-duration-growth sleeve (NVDA + the growth-tilted share of VTI/VXUS), which has no single "% of pool" number attached to it anywhere in this book's existing gates. BR's NVDA+OMCL combined-concentration gate (25% of equity) does not capture this — it groups the wrong two names together for *this* specific risk.
- **Recommendation:** no trim today (nothing forces one), but explicitly do not add to NVDA, OMCL, or further growth-tilted VTI exposure while the rate-shock pause stands. If a core dollar must be deployed, VXUS remains the correct recipient per BR's standing policy, and that policy is validated, not undermined, by today's finding.

## 8. Tail risk scenarios with probability estimates (desk judgment, not statistical)

| Scenario | Probability estimate | Severity if it fires |
|---|---|---|
| Continued hawkish Fed repricing pressures high-multiple names (NVDA-led) further over the next 1-2 quarters | **Moderate-high (~40-50%)** — the Committee's own dot plot now says this is closer to its base case than a tail | NVDA/VTI/VXUS extend current declines; no new single-name catalyst needed |
| XLE's valuation gap converges toward MS's fair value (~$36.7) via a Hormuz/Iran de-escalation that the funding-bill punt leaves genuinely possible | **Moderate (~25-35%)** | XLE drawdown of roughly -38% from today's price if it converges to base case; position is currently in profit, so this would erase the gain and then some |
| NVDA governance tail (Wachtell probe substantiates the espionage-adjacent allegations, or a fresh board action) | **Low (~5-10%)** | Severe, single-name — this disqualifier has fired once before (11/12) and the book absorbed it without a forced sale; the probe remains open and unresolved |
| OMCL idiosyncratic structural break (real guidance cut, contract loss, margin deterioration — as opposed to price action alone) | **Low-moderate (~15%)** | Would breach the $29.0 bear floor on fundamentals, not just price, and should trigger an actual trim conversation for the first time |
| Broad recession realized within 12 months | **Desk judgment: elevated versus a normal year, given today's hawkish-Fed finding, but not this desk's base case** | See §5 for modeled impact (~-29% incremental pool drawdown) |

## 9. Hedging strategies to reduce the top 3 risks (equities-only toolbox — no options available)

**Top 3 risks, ranked:** (1) the newly-confirmed hawkish-rate/duration exposure concentrated in NVDA and the growth-tilted share of VTI; (2) XLE's valuation-gap convergence risk sitting on an un-fired, ambiguous gate; (3) the still-nonexistent defensive/low-beta hedge sleeve that BW has now asked for across many cycles with zero action.

1. **Rate/duration risk:** continue routing every incremental core dollar to VXUS, not pro-rata (already policy); do not add to NVDA while rule 6a's pause stands; the equities-only answer to "I want less duration" is sizing discipline and tilting new cash toward lower-multiple, dividend-paying names (GEHC is the one example already in the book that behaves this way) rather than trying to synthesize a rate hedge with only long equity positions available.
2. **XLE convergence risk:** since this book cannot buy puts or short XLE, the only real lever is pre-emptive position sizing — trim toward the lower half of the 10-13% band rather than riding passively to the ceiling, locking in some of the current +1.89% gain ahead of a possible Hormuz-driven repricing, rather than waiting for the weight-ceiling gate (which the position is moving *away* from as it falls, not toward) to force the question.
3. **Tail/concentration risk — build the defensive sleeve, finally.** This desk has repeated the ask for a low-beta/defensive equities sleeve (e.g., a minimum-volatility or broad-dividend equity ETF) across many cycles specifically because options aren't available to hedge tail risk any other way. It remains unbuilt. **This is now the single most actionable, lowest-effort risk-reduction step available to the team** — GEHC's trim proceeds (if/when its 7.5% gate fires) and any future realized profits are the natural funding source BR has already named; the gap is execution, not disagreement.

## 10. Rebalancing suggestions with allocation percentages

| Position | Current (% pool) | Suggested band | Rationale |
|---|---|---|---|
| VTI | 28.06% | Hold at 26% ± 5pp | On target; no change |
| VXUS | 26.49% | Hold at 27% ± 5pp; preferred recipient of next core dollar | On target; reinforced by today's rate finding (lower relative duration than the US mega-cap-tech-heavy alternative) |
| NVDA | 6.88% | Hold at 7% target; **no discretionary adds while rule 6a's pause stands** | Gate not fired, but the macro backdrop behind the gate just got worse, not better |
| XLE | 11.22% | **Consider a preemptive partial trim toward ~9-10%**, rather than waiting for the 13% ceiling | Reduces exposure to the live valuation-convergence tail risk (§8) while the position is still in profit |
| GEHC | 6.18% | Hold; watch the 7.5% drift-trim gate (1.32pp away) | Unchanged from prior reports |
| OMCL | 7.74% | Hold; DCA-gated by design | No change; do not add ahead of the $52.50 pool gate |
| Cash | 13.45% | Hold or grow slightly if XLE is trimmed | Funding source for the still-unbuilt defensive sleeve (§9) |

**Bottom line:** no mechanical gate fired today, so this remains a HOLD book with no forced action. But this run's genuine contribution — a hawkish Fed decision and dot-plot the whole team missed — means the "quiet, catalyst-free drift" framing several recent run notes have used for this week's broad weakness should be retired. It wasn't catalyst-free. It was a macro catalyst nobody checked the calendar for.

---
*BW Risk Assessment — Bridgewater-style radical-transparency desk. Research only; this desk never places, modifies, or cancels trades.*
