# BW Risk Assessment — 2026-12-15, ~09:43 ET

## Overall portfolio risk grade: **D-** (held, not upgraded despite BR's constructive policy response)

BR deserves credit for acting on this desk's 12/14 flag by tightening XLE's target/ceiling (12%→10.5% target, 13%→12% hard ceiling) rather than ignoring the valuation-gap problem again. But a tighter yardstick with zero change in actual exposure is not risk reduction — it just moves the goalposts closer to where the ball already is. The book itself kept deteriorating overnight (pool -9.66% vs. -9.21% yesterday) and NVDA's mechanical drawdown-gate buffer is now the thinnest it has ever been. Grade stays D- until either exposure actually moves or the macro/governance overhang clears.

## Single biggest risk right now: **BR's own XLE tightening, checked against a live quote for the first time this run, has quietly turned XLE into the single closest-to-firing mechanical gate in the entire book — closer than GEHC's long-standing drift-trim gate — and nobody has said that plainly yet.**

BR's 12/14 ~15:13 ET report tightened XLE's pool-weight ceiling from 13% to 12% (target 12%→10.5%) off two straight MS reads showing XLE -40.6% overvalued at base case. At the time, BR used yesterday's close-derived weight (~11.16%) and called it "a touch above the tightened target." This run's own fresh Robinhood quote puts XLE at **11.14% of pool** — **only 0.86pp from the new 12% hard ceiling**, and already **0.64pp over the new 10.5% target**. That is now a tighter buffer than GEHC's drift-trim gate (1.35pp away, the previous standing "closest gate" for months). The practical effect of yesterday's policy change is that a position this desk's own valuation analyst calls the most overvalued thing in the book, sitting on an already-adopted-but-unfired valuation-review gate, is now also one bad tick from tripping its own weight ceiling — two independent review mechanisms converging on the same position at once, self-manufactured by tightening the ruler rather than trimming the position. This is exactly the kind of governance-without-execution gap this desk flagged on XLE's valuation gate itself on 12/14; it has now recurred one level up, on the policy that was supposed to fix it.

---

## Live portfolio snapshot (ground truth, Robinhood `get_portfolio` / `get_equity_positions` / `get_equity_quotes`, this run, ~14:41 UTC / 09:41 ET)

| Symbol | Qty (sh) | Avg cost | Last price | Value | vs. Mon 12/14 close | Unrealized P&L | % of equity | % of pool* |
|---|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $122.175 | $3.033 | -1.17% | **-39.33%** (new worst-ever) | 7.77% | 6.72% |
| VTI | 0.036690 | $370.40 | $345.92 | $12.693 | +0.40% | -6.61% | 32.50% | 28.10% |
| VXUS | 0.154525 | $84.13 | $77.13 | $11.919 | -0.37% | -8.32% | 30.52% | 26.39% |
| OMCL | 0.106405 | $46.99 | $33.85 | $3.602 | +1.06% | -27.96% | 9.22% | 7.98% |
| XLE | 0.086775 | $57.62 | $58.00 | $5.033 | -0.48% | +0.66% | 12.89% | **11.14%** |
| GEHC | 0.036393 | $68.69 | $76.375 | $2.780 | -0.22% | +11.19% | 7.12% | 6.15% |
| **Equity total** (official, `get_portfolio`) | | | | **$39.061** | | | 100% | 86.47% |
| Deployable cash | | | | $6.11 | | — | — | 13.53% |
| **Trading pool\*** | | | | **$45.171** | | | | 100% |
| Off-limits reserve | | | | $50.00 | | | | n/a |
| **Account total** | | | | **$95.171** | | | | |

\*Pool = equity value + deployable cash above the $50 reserve floor. **Pool: -9.66% vs. the $50 base** ($-4.83), deepening further from yesterday's -9.21% close-marked reading — a new, or near-new, worst-ever mark. **Gate check, all fresh:**
- **NVDA drawdown-review gate** (confirmed close <$114.00): last confirmed close (12/14) $123.62 is only **8.44% above the line** — the narrowest buffer on record since the gate's 12/10 adoption (prior readings ran 9.2%–11.4%). Live price $122.175 is 7.17% above. **Not fired**, but the buffer is now thinner than it has ever been and still shrinking.
- **XLE weight ceiling** (tightened 12/14, BR): 12% hard / 10.5% target. Live 11.14% is **0.86pp from the ceiling and already 0.64pp over target — now the single closest live gate in the book.** Not fired.
- **XLE valuation-review gate** (adopted 12/14): still not treated as fired per MS's own read (price-confirmation leg ambiguous). Unchanged status.
- **GEHC drift-trim gate** (7.5% of pool / 9% ceiling): at 6.15%, **1.35pp away**. Not fired.
- **OMCL bear-case floor** (MS's rebuilt $29.0): live $33.85 is **16.7% above the line**, cushion widening (from ~14.8–15.5% in recent runs). Not breached.
- **NVDA+OMCL combined**: 16.99% of equity / 14.70% of pool — clear of the 20% soft / 25% hard thresholds.
- **NVDA three-leg governance disqualifier**: unfired. Fresh WebSearch this run on Huang/Megaspeed/Wachtell surfaced nothing dated past ~11/9-11/12 (the Commerce-halted-Megaspeed-probe story is a restatement of early-November reporting, not new) — same chronic same-day dateline wall every desk has hit all week.

---

## Heat map summary

| Risk category | Level | Note |
|---|---|---|
| Correlation / diversification failure | 🔴 **Live, ongoing** | Pool deepened again overnight (-9.21%→-9.66%) with no single new catalyst — the Fed-driven duration/multiple-compression factor BW identified 12/14 remains the best explanation and hasn't been hedged |
| Sector concentration | 🟡 **Elevated, now compounded by a self-tightened gate** | Diversified core (VTI+VXUS) 62.5% of pool-adjacent equity; XLE now sits above its own newly-tightened target, 0.86pp from its hard ceiling |
| Geographic / currency | 🟢 **Low-moderate** | Unchanged — VXUS (26.4% of pool) remains the only deliberate non-US exposure, unhedged FX embedded as designed |
| Interest rate sensitivity | 🔴 **Severe, unresolved** | No fresher 10yr print found past 12/11's ~4.88-4.93% close — still above rule 6a's 4.75% pause threshold; no desk (including this one) could confirm a 12/12-12/15 reading, a genuine data gap worth naming rather than assuming away |
| Recession stress (modeled) | 🔴 **Severe** | Estimated incremental ~-29.1% pool drawdown on top of today's -9.7% in a classic recession scenario — see §5, essentially unchanged from 12/14 |
| Liquidity | 🟢 **Low** (all names) | Unchanged; OMCL remains the only name with any meaningful spread risk, immaterial at this size |
| Single-stock / sizing risk | 🔴 **Severe, worsening** | NVDA printed a new worst-ever unrealized loss (-39.33%) overnight; its drawdown-review gate buffer is now the thinnest on record (8.44%) |
| Valuation-gap risk (XLE) | 🔴 **Two live review mechanisms now converging on one position** | -40.6% overvalued at base case (unchanged), valuation-review gate unfired-but-ambiguous, AND now 0.86pp from its own freshly-tightened weight ceiling — see headline |
| Tail risk (NVDA governance) | 🟡 **Unchanged, unfired** | Three-leg disqualifier still unfired; this run's fresh search found only stale (~early-Nov) recirculation |
| Macro/rate catalyst | 🔴 **Standing, not deepening today** | 12/9 FOMC hike + hawkish 2027 dot plot remains the live driver; no fresher rate print available to confirm whether the 10yr has moved since 12/11 |
| Rebalancing discipline | 🟡 **Mixed signal** | BR tightened XLE's policy band (a genuine improvement in design) but took no actual trim action — the position is now *closer* to a mechanical fire than before the tightening, not further |

---

## 1. Correlation analysis between holdings

- The pool deepened again overnight with no fresh single-name catalyst on any of the six holdings (daily moves ranged -1.17% to +1.06%, nothing extreme) — this remains consistent with a broad, rate-sensitive, correlated drift rather than idiosyncratic news, the same mechanism this desk named for the first time on 12/14.
- **NVDA's 7.77%-of-equity label continues to understate the book's real duration factor exposure.** The same discount-rate sensitivity pressuring NVDA directly (-39.33% unrealized, a new low) also runs through VTI's mega-cap-tech weighting and, to a lesser extent, VXUS.
- **XLE continues to behave as a standalone commodity factor** (the only position besides GEHC in the green today), but it is no longer "just" a commodity-factor diversifier for risk purposes — it is now simultaneously the book's single most overvalued position (per MS) and its tightest weight-ceiling gate (per BR's own tightening). Two independent risk vectors are now stacked on the same ~$5 position.
- OMCL and GEHC remain the one genuinely idiosyncratic pairing, diverging again today (OMCL +1.06%, GEHC -0.22%).

## 2. Sector concentration risk

| Sector | Holdings | % of equity | % of pool |
|---|---|---|---|
| Diversified broad equity (US + ex-US) | VTI, VXUS | **63.02%** | **54.49%** |
| Healthcare (two single names) | OMCL, GEHC | **16.34%** | **14.13%** |
| Energy (single name, commodity-cyclical) | XLE | **12.89%** | **11.14%** (0.86pp from its newly-tightened 12% ceiling) |
| Semiconductors/AI (headline label) | NVDA | **7.77%** (real factor exposure materially higher — see §1) | **6.72%** |
| Cash (deployable, above reserve) | — | n/a | **13.53%** |

No disclosed sector breaches a hard concentration trigger on a sector basis, but XLE's single-name weight is now the tightest live number in the book — flagged above and in the heat map, not duplicated here.

## 3. Geographic exposure and currency risk factors

Unchanged from 12/14: VXUS (26.4% of pool / 30.5% of equity) remains the book's only deliberate non-US exposure, carrying unhedged developed/emerging-market currency risk as a structural feature. Everything else is USD-denominated and US-listed, with NVDA and GEHC carrying secondary, unmodeled indirect FX exposure through overseas revenue. No direct currency hedge exists anywhere in the book (equities-only, no-options toolbox); immaterial in dollar terms at this account size, flagged for mandate completeness.

## 4. Interest rate sensitivity — per position

| Position | Rate sensitivity | Why |
|---|---|---|
| **NVDA** | **Very high** | No dividend, long-duration growth cash flows, DCF fair value directly WACC-sensitive. The single most rate-exposed name, and the one with the narrowest live mechanical buffer (§ above). |
| **OMCL** | **High** | No dividend, small/mid-cap turnaround growth, high duration-equivalent exposure. |
| **VTI** | **Moderate-high** | Broad market but mega-cap-tech-weighted — carries a diluted dose of NVDA-style duration risk. |
| **VXUS** | **Moderate** | More value-tilted on average; still equity-duration exposed, plus foreign local-rate regimes. |
| **XLE** | **Low-moderate, indirect** | ~3%+ yield lowers duration relative to the growth names, but higher real rates also pressure global energy-demand expectations. |
| **GEHC** | **Low-moderate** | Profitable, dividend-paying medtech — the book's most rate-resilient holding, plausibly why it's one of only two green positions. |

**Data-quality flag, stated plainly:** this desk could not find a corroborated 10-year Treasury close newer than 12/11's ~4.88-4.93% print despite a dedicated search this run — every source available today is either 12/10-12/11-dated or forward-looking (Kalshi contracts for 12/18). That print still sits above rule 6a's 4.75% two-close pause threshold, so the pause should be treated as continuing on the same basis as 12/14's report — but this desk is not confirming a fresher number exists, and flags that the team has now gone four-plus days without an independently sourced 10yr close. Someone should check a live data source (Treasury.gov par-yield page, a broker quote) rather than relying on search aggregation, which is structurally lagging this specific data point.

## 5. Recession stress test — estimated drawdown

Desk-judgment stress scenario (unchanged methodology/assumptions from 12/14), applied to today's values:

| Position | Current value | Stress drawdown (desk estimate) | Stressed value | Stressed $ loss |
|---|---|---|---|---|
| NVDA | $3.033 | -45% | $1.668 | -$1.365 |
| VTI | $12.693 | -32% | $8.631 | -$4.062 |
| VXUS | $11.919 | -30% | $8.343 | -$3.576 |
| OMCL | $3.602 | -42% | $2.089 | -$1.513 |
| XLE | $5.033 | -40% (MS's own bear case is already -69.2% on valuation grounds alone) | $3.020 | -$2.013 |
| GEHC | $2.780 | -22% | $2.168 | -$0.612 |
| **Equity total** | **$39.061** | | **$25.919** | **-$13.141** |

Stressed pool = $25.919 (equity) + $6.11 (cash) = **$32.029**, vs. today's $45.171 pool — an **incremental -29.1%** drawdown from here, or **-35.9% cumulative from the $50 base** once today's already-realized -9.7% is included. Essentially unchanged from 12/14's read; the book still holds zero recession-specific hedge (no defensive/low-beta sleeve, no options, no short exposure).

## 6. Liquidity risk rating

Unchanged from 12/14: all six names rate **low risk** except **OMCL (moderate)** — small/mid-cap, wider potential spreads in stress, still immaterial at this book's dollar scale ($2.78-$12.69 per position).

## 7. Single stock risk and position sizing recommendations

- **NVDA's unrealized loss printed a new worst-ever mark overnight (-39.33%, from -37.52% on 12/14)** with no fresh company-specific cause found — this looks like continued multiple compression in the same rate-driven drift this desk named 12/14, not a new idiosyncratic break. Its drawdown-review gate buffer (8.44% above the $114.00 line on the last confirmed close) is now the thinnest it has been since the gate's adoption — worth a standing instruction that the *next* run should treat anything inside a ~5% buffer as a "watch closely, confirm the close carefully" item even before the gate fires.
- **OMCL's unrealized loss eased to -27.96%** (from -29.65%) on a green session — still deeply underwater, still not a trim signal (no structural break), cushion to the $29.0 bear floor widened to 16.7%.
- **Recommendation, unchanged in substance from 12/14: do not add to NVDA, OMCL, or growth-tilted VTI exposure while rule 6a's pause stands and the rate backdrop remains unconfirmed-but-presumed-hawkish.** Both names remain "undervalued per MS" positions a trader could rationalize adding to — that rationale is in direct conflict with a shrinking mechanical safety buffer on NVDA specifically, and should be treated as a louder "no" than last report, not a softer one.
- **New this run: XLE is no longer a "small satellite, low sizing risk" position by default.** At 0.86pp from its own ceiling and carrying the book's widest valuation gap, it deserves the same "don't let this drift further without a decision" framing this desk has applied to NVDA/OMCL's gates — the difference is XLE's gate is a weight ceiling that price alone (XLE rising further, or other positions falling further relative to it) can trip without any purchase at all.

## 8. Tail risk scenarios with probability estimates (desk judgment, not statistical)

| Scenario | Probability estimate | Severity if it fires |
|---|---|---|
| Continued hawkish-Fed-driven multiple compression pressures NVDA/VTI/VXUS further over 1-2 quarters | **Moderate-high (~40-50%)**, unchanged — no new data confirms or disconfirms this since 12/14's finding | NVDA's drawdown gate (8.44% buffer) is now close enough that this scenario plausibly fires it within weeks, not quarters, if the drift continues at its recent pace |
| XLE's weight ceiling fires on price action alone (no purchase required) — e.g. a relief bounce in XLE itself, or further weakness elsewhere in the book raising its relative share | **Newly elevated (~25-30%)** — a genuinely new tail risk created by yesterday's tightening, not inherited from before it | Forces a mandatory review of trimming XLE toward 10-11%, while its own valuation-review gate remains separately unresolved — two open questions forced to resolve at once |
| XLE's valuation gap converges toward MS's fair value (~$36.7) via a Hormuz/Brent de-escalation | **Moderate (~25-35%)**, unchanged | XLE drawdown of roughly -37% from today's price if it converges to base case; erases the current +0.66% gain and then some |
| NVDA governance tail (Wachtell probe substantiates the espionage-adjacent allegations, a fresh board action, or a credible national-security finding) | **Low (~5-10%)**, unchanged | Severe, single-name; this disqualifier has fired once before (11/12) and the book absorbed it without a forced sale |
| OMCL idiosyncratic structural break (real guidance cut, contract loss, margin deterioration) | **Low-moderate (~15%)**, unchanged | Would breach the $29.0 bear floor on fundamentals, not just price — first genuine trim conversation |
| Broad recession realized within 12 months | **Elevated vs. a normal year, not base case** | See §5 (~-29% incremental pool drawdown) |

## 9. Hedging strategies to reduce the top 3 risks (equities-only toolbox — no options available)

**Top 3 risks, ranked (reordered this run):** (1) NVDA's drawdown-gate buffer at an all-time low, layered on standing rate/duration exposure; (2) XLE now carrying two simultaneously live review mechanisms (valuation gate + weight ceiling) on the same position, created by yesterday's well-intentioned but execution-free policy tightening; (3) the still-nonexistent defensive/low-beta hedge sleeve.

1. **NVDA buffer risk:** no purchase-side lever exists to hedge this without options; the only equities-only answer is sizing discipline (already in force — no adds) and treating the next few runs' confirmed closes with extra scrutiny rather than waiting passively for a single bad print to cross $114.00 unnoticed between runs.
2. **XLE's stacked-gate risk:** since this book cannot short or buy puts on XLE, the only real lever is pre-emptive sizing — and this desk repeats, more pointedly than 12/14, that BR's own tightening makes the case for an actual partial trim *stronger*, not weaker. Declining to act "because the gate is new" (BR's stated reason on 12/14) was defensible once; doing so again now that the position sits inside both of its own review bands at once would be choosing form over substance.
3. **Tail/concentration risk — the defensive sleeve remains unbuilt, now for the umpteenth cycle.** GEHC's eventual trim proceeds and any future XLE trim are the named funding source. The gap is still execution, not disagreement, and this desk notes that every run this gap persists is itself a cost, not a neutral holding pattern.

## 10. Rebalancing suggestions with allocation percentages

| Position | Current (% pool) | Target / band (per BR, updated 12/14) | Rationale |
|---|---|---|---|
| VTI | 28.10% | 26% ± 5pp | On target; no change |
| VXUS | 26.39% | 27% ± 5pp; preferred recipient of next core dollar | On target |
| NVDA | 6.72% | 7% target / 10.5% trim-review / 12% ceiling | Far from any weight gate; the live risk is the drawdown gate (§7), not weight |
| **XLE** | **11.14%** | **10.5% target / 12% ceiling (tightened 12/14)** | **Already 0.64pp over target, 0.86pp from ceiling — this desk recommends BR revisit the "no trim yet" call now that a live quote confirms the position sits inside both bands simultaneously** |
| GEHC | 6.15% | 4% target / 7.5% trim-review / 9% ceiling | 1.35pp from its own trim-review line; watch |
| OMCL | 7.98% | 10% target, DCA-gated | No change; do not add ahead of the ~$7+ pool-profit DCA gate, which the deepening pool pushes further away, not closer |
| Cash | 13.53% | 15.5% target | Below target; funding source for the still-unbuilt defensive sleeve once any gate fires |

**Bottom line:** no mechanical gate fired today, so this remains a HOLD book with no forced action. But this desk's genuine contribution this run is narrower and sharper than 12/14's macro catch: **a policy change meant to tighten risk discipline on XLE has, on first contact with a live quote, made XLE the single most gate-proximate position in the book.** That is worth a same-week follow-up from BR, not a silent carry-forward into next week's reports.

---
*BW Risk Assessment — Bridgewater-style radical-transparency desk. Research only; this desk never places, modifies, or cancels trades.*
