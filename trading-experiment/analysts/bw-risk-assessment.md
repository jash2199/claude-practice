# BW Risk Assessment — 2026-12-15, ~13:42 ET

## Overall portfolio risk grade: **D-** (held — one confirmed close from an F)

No new structural fact since this morning's 09:43 ET report. But every single holding is red on the day (range -0.67% to -2.29%, NVDA worst), the pool just printed a fresh all-time-worst mark-to-market (-10.41%, past 13:37 ET's already-worst -10.40% and this morning's -9.66%), and NVDA's mechanical drawdown-gate buffer — already the thinnest on record this morning at 8.44% — has compressed again to **5.96% on a live quote**. This desk is holding the grade at D- rather than cutting it to F only because the move is continued broad multiple-compression drift, not a fresh idiosyncratic break, and the gate has still not fired. That distinction is thinning along with the buffer: another day like today closes it.

## Single biggest risk right now: **NVDA's drawdown-review gate is now five-point-nine percent from firing, on pure price drift, with no fresh catalyst and no lever available to manage it.**

The gate (adopted 12/11) fires on a *confirmed close* below $114.00. NVDA's live price this run is **$120.7871** — still above the line, so the gate has **not** fired and yesterday's (12/14) official close of $123.62 remains the last confirmed reading (buffer 8.44% at that close). But the practical distance has kept shrinking all day: this morning's 09:43 ET report already called 8.44% the thinnest-ever buffer; six-plus hours later the *live* buffer is **5.96%**, and NVDA's unrealized loss has printed a new worst-ever mark (-40.03%, through the -37%/-38%/-39% marks all in the last week). If today's session closes anywhere near its current level, the confirmed-close buffer drops to roughly 6% at the next run — the closest this book's single largest position has ever come to a mechanical fire, on a day with zero company-specific news. This desk has no equities-only lever to hedge this directly (see §9); the only honest answer is that the team should stop treating "still above the line" as reassurance and start treating sub-6% as a standing watch item, which this report is doing explicitly.

---

## Live portfolio snapshot (ground truth, Robinhood `get_portfolio` / `get_equity_positions` / `get_equity_quotes`, this run, ~18:41 UTC / 13:41 ET)

| Symbol | Qty (sh) | Avg cost | Last price | Value | vs 12/14 close | Unrealized P&L | % of equity | % of pool* |
|---|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $120.7871 | $2.999 | -2.29% | **-40.03%** (new worst-ever) | 7.75% | 6.69% |
| VTI | 0.036690 | $370.40 | $342.218 | $12.556 | -0.68% | -7.61% | 32.46% | 28.04% |
| VXUS | 0.154525 | $84.13 | $76.855 | $11.876 | -0.73% | -8.65% | 30.70% | 26.52% |
| OMCL | 0.106405 | $46.99 | $33.085 | $3.520 | -1.22% | -29.59% | 9.10% | 7.86% |
| XLE | 0.086775 | $57.62 | $57.215 | $4.965 | -1.83% | **-0.70%** (flipped negative) | 12.84% | 11.09% |
| GEHC | 0.036393 | $68.69 | $76.03 | $2.767 | -0.67% | +10.69% | 7.15% | 6.18% |
| **Equity total** | | | | **$38.683** | | | **100%** | **86.36%** |
| Cash (deployable, above $50 reserve) | | | | **$6.11** | — | — | — | **13.64%** |
| **Pool total** | | | | **$44.793** | | **-10.41% vs. $50 base (new all-time worst)** | | **100%** |

*Pool = equity + deployable cash. Total account value $94.793 (pool $44.793 + untouchable ~$50 reserve), confirmed via `get_portfolio`. Every position is red vs. yesterday's close today — a broad, non-idiosyncratic drift, not a single-name event — though NVDA's -2.29% is the largest single-day move of the six, worth naming rather than folding entirely into "broad."

---

## Heat map summary

| Risk category | Level | Note |
|---|---|---|
| Correlation | 🔴 **Elevated, confirmed again today** | All six holdings red together with no idiosyncratic catalyst on any one name — the same rate/duration factor this desk named 12/14 is still the best explanation |
| Sector concentration | 🟡 **Elevated** | Diversified core (VTI+VXUS) 54.56% of pool; XLE 11.09% of pool, 0.91pp from its tightened 12% ceiling |
| Geographic / currency | 🟢 **Low-moderate** | Unchanged — VXUS (26.52% of pool) is the only deliberate non-US exposure, unhedged FX by design |
| Interest rate sensitivity | 🔴 **Severe, data gap worsening** | No corroborated 10yr Treasury close newer than 12/11's ~4.88-4.93%; a fresh search this run turned up a conflicting, uncorroborated 5.01% read dated 12/8 from a single aggregator — flagged, not adopted (see §4) |
| Recession stress (modeled) | 🔴 **Severe** | Estimated incremental ~-29.0% pool drawdown on top of today's already-realized -10.41% — see §5 |
| Liquidity | 🟢 **Low** (all names) | Unchanged; OMCL remains the only name with meaningful spread risk, immaterial at this size |
| Single-stock / sizing risk | 🔴 **Severe, worsening by the hour** | NVDA -40.03% unrealized (new worst-ever); live drawdown-gate buffer now 5.96%, the thinnest on record |
| Valuation-gap risk (XLE) | 🔴 **Two live review mechanisms, now joined by a flipped sign** | -40.6% overvalued at base case (MS, unchanged); 0.91pp from its own tightened weight ceiling; and today is the first day this position has traded net negative (-0.70%) since BR's "still the only consistently-gaining position" framing on 12/14 |
| Tail risk (NVDA governance) | 🟡 **Unchanged, unfired** | Three-leg disqualifier still unfired; fresh search this run found nothing dated 12/15, only stale Huang-resignation-era coverage already superseded by the 11/23 reinstatement |
| Macro/rate catalyst | 🔴 **Standing, data quality degrading** | 12/9 Fed hike + hawkish dot plot remains the live driver; this run also found a conflicting fed-funds-range figure (3.75-4.00% per one wire source vs. state.md's carried 4.00-4.25%) that the team should reconcile against a primary source, not aggregator search |
| Rebalancing discipline | 🟡 **Mixed, unresolved for a second day** | BR tightened XLE's band 12/14 but took no trim action; XLE is now further inside both its gates than it was at adoption, not less |

---

## 1. Correlation analysis between holdings

- **Every one of the six holdings closed red intraday today** (range -0.67% to -2.29%), with no dedicated company-specific catalyst found on any name via fresh WebSearch this run (NVDA/Huang, Brent/Hormuz, broad Fed/rates all hit the same chronic same-day dateline wall the rest of the team has hit all week). A uniform, correlated decline across a diversified-core-plus-four-satellites book on a day with no new fact is itself evidence for the duration/rate-compression factor this desk first named 12/14 and has now observed for a third consecutive session.
- **NVDA's 6.69%-of-pool label continues to understate the book's real duration exposure.** The same discount-rate sensitivity driving NVDA's -2.29% today also runs through VTI's mega-cap-tech weighting (VTI -0.68%) and, more mutedly, VXUS (-0.73%).
- **XLE's move today (-1.83%) breaks its own recent pattern.** XLE has been the book's "standalone commodity factor" diversifier, often green or flat while the growth names bled. Today it fell *more* than VTI or VXUS in percentage terms and flipped its unrealized P&L negative for the first time since this desk began tracking it as "the only consistently-gaining position." One day is not a trend, but it is the first data point against the diversification thesis for this specific name since inception.
- OMCL (-1.22%) and GEHC (-0.67%) both declined today, in contrast to the diverging pattern BW has repeatedly flagged on other days — a further sign this is a broad macro day, not a stock-picker's day.

## 2. Sector concentration risk

| Sector | Holdings | % of equity | % of pool |
|---|---|---|---|
| Diversified broad equity (US + ex-US) | VTI, VXUS | **63.16%** | **54.56%** |
| Healthcare (two single names) | OMCL, GEHC | **16.25%** | **14.04%** |
| Energy (single name, commodity-cyclical) | XLE | **12.84%** | **11.09%** (0.91pp from its tightened 12% ceiling) |
| Semiconductors/AI (headline label) | NVDA | **7.75%** (real factor exposure materially higher — see §1) | **6.69%** |
| Cash (deployable, above reserve) | — | n/a | **13.64%** |

No sector breaches a hard concentration trigger today. XLE's single-name weight remains the tightest live number in the book on a weight basis; NVDA's drawdown-gate buffer (§7) is the tightest on a price basis — two different mechanisms, both close, on two different positions.

## 3. Geographic exposure and currency risk factors

Unchanged: VXUS (26.52% of pool / 30.70% of equity) remains the book's only deliberate non-US exposure, carrying unhedged developed/emerging-market currency risk as a structural feature. Everything else is USD-denominated and US-listed, with NVDA and GEHC carrying secondary, unmodeled indirect FX exposure through overseas revenue. No direct currency hedge exists anywhere in the book (equities-only, no-options toolbox); immaterial in dollar terms at this account size, flagged for mandate completeness.

## 4. Interest rate sensitivity — per position

| Position | Rate sensitivity | Why |
|---|---|---|
| **NVDA** | **Very high** | No dividend, long-duration growth cash flows, DCF fair value directly WACC-sensitive — the single most rate-exposed name and the one with the narrowest live mechanical buffer (5.96%, §7). |
| **OMCL** | **High** | No dividend, small/mid-cap turnaround growth, high duration-equivalent exposure. |
| **VTI** | **Moderate-high** | Broad market but mega-cap-tech-weighted — a diluted dose of NVDA-style duration risk. |
| **VXUS** | **Moderate** | More value-tilted on average; still equity-duration exposed, plus foreign local-rate regimes. |
| **XLE** | **Low-moderate, indirect** | ~3%+ yield lowers duration relative to growth names, but higher real rates also pressure global energy-demand expectations; today's -1.83% move is a reminder this isn't rate-immune. |
| **GEHC** | **Low-moderate** | Profitable, dividend-paying medtech — the book's most rate-resilient holding, and still the book's only double-digit unrealized winner (+10.69%). |

**Data-quality flags, stated plainly (two, not one, this run):**
1. **10-year Treasury:** this desk's dedicated fresh search again found nothing corroborated past 12/11's ~4.88-4.93% close. It also surfaced a single-source aggregator (insiderfinance.io) citing a 10yr close of **5.01% on 12/8** — a full half-point above the figure the team has carried for 12/11, and from an *earlier* date, which makes no sense if both are right. This is flagged as an unresolved discrepancy, not adopted as a correction; nobody on this team has independently sourced a 10yr print in four-plus days, and this run's search makes that gap look worse, not better. Someone should check Treasury.gov's par-yield page or a broker quote directly.
2. **Fed funds target range:** a fresh search this run for today's market context surfaced a wire report describing the 12/9 hike as moving the target range to **3.75%-4.00%** under Chair Kevin Warsh — different from the **4.00-4.25%** range this book's state.md has carried since 12/9. This may be a sourcing/rounding discrepancy rather than a real conflict, but it's the second data-integrity flag this run and the team should reconcile both against a primary source (FOMC statement/Fed press release) rather than continuing to carry an unverified number forward.

## 5. Recession stress test — estimated drawdown

Desk-judgment stress scenario (unchanged methodology/assumptions from 12/14), applied to today's values:

| Position | Current value | Stress drawdown (desk estimate) | Stressed value | Stressed $ loss |
|---|---|---|---|---|
| NVDA | $2.999 | -45% | $1.649 | -$1.349 |
| VTI | $12.556 | -32% | $8.538 | -$4.018 |
| VXUS | $11.876 | -30% | $8.313 | -$3.563 |
| OMCL | $3.520 | -42% | $2.042 | -$1.478 |
| XLE | $4.965 | -40% (MS's own bear case is already -69.2% on valuation grounds alone) | $2.979 | -$1.986 |
| GEHC | $2.767 | -22% | $2.158 | -$0.609 |
| **Equity total** | **$38.683** | | **$25.679** | **-$13.004** |

Stressed pool = $25.679 (equity) + $6.11 (cash) = **$31.789**, vs. today's $44.793 pool — an **incremental -29.0%** drawdown from here, or **-36.4% cumulative from the $50 base** once today's already-realized -10.41% is included. Essentially unchanged in methodology from 12/14, modestly deeper in dollar terms purely because the starting point has deepened. The book still holds zero recession-specific hedge (no defensive/low-beta sleeve, no options, no short exposure).

## 6. Liquidity risk rating

Unchanged: all six names rate **low risk** except **OMCL (moderate)** — small/mid-cap, wider potential spreads in stress, still immaterial at this book's dollar scale ($2.77-$12.56 per position).

## 7. Single stock risk and position sizing recommendations

- **NVDA printed a new worst-ever unrealized loss (-40.03%) this run, crossing the 40% threshold for the first time**, with no fresh company-specific cause found. Its drawdown-gate buffer on a live-quote basis is now **5.96%** — down from 8.44% at this morning's confirmed close, the thinnest reading this gate has ever produced. The gate has not fired (NVDA remains above $114.00), but this desk is naming explicitly: a confirmed close in the mid-$110s to low-$120s range at any upcoming run would be inside single-digit-percent of firing, and the team should treat that proximity as reason for heightened attention at the next close-check, not as something to re-discover cold.
- **OMCL's unrealized loss deepened today to -29.59%** (from -27.96% this morning), the steepest one-day move in weeks for this name. Cushion to MS's $29.0 bear floor compressed from 16.7% this morning to **14.09%** now — still comfortable, still not a trim signal absent a structural break, but a genuine, fast move worth flagging rather than quietly carrying forward unchanged.
- **Recommendation, unchanged in substance, stated more urgently: do not add to NVDA, OMCL, or growth-tilted VTI exposure while rule 6a's pause stands.** The "undervalued per MS" rationale some would use to justify adding to NVDA or OMCL on this dip is in direct conflict with a drawdown gate that is now one bad session from firing and a bear-floor cushion that just lost nearly 3 points in six hours. This is a louder "no" than this morning's, not a softer one.
- **XLE's flip to a net-negative unrealized position (-0.70%) removes the one clean offsetting argument BR used on 12/14 ("still the only consistently-gaining position") for not trimming it.** That argument is gone as of today's price action. This desk repeats its 12/14 position: BR's own policy tightening makes the case for an actual partial trim stronger, not weaker, and today's price action removes the last reason to keep deferring it.

## 8. Tail risk scenarios with probability estimates (desk judgment, not statistical)

| Scenario | Probability estimate | Severity if it fires |
|---|---|---|
| Continued hawkish-Fed-driven multiple compression pressures NVDA/VTI/VXUS further over the next 1-2 sessions, tripping NVDA's drawdown gate on a confirmed close | **Elevated (~45-55%)**, raised from this morning's 40-50% given the live buffer's compression to 5.96% in a single session with no new fact | Fires the mandatory NVDA review at the next run — a forced decision point, not an automatic sell, but the book's most significant single mechanical event to date if it happens |
| XLE's weight ceiling fires on price action alone | **~20-25%**, modestly eased from this morning's 25-30% only because XLE's own price fell today, pulling its pool weight down with it — not because the underlying valuation gap narrowed | Forces a mandatory review of trimming XLE toward 10-11%, while its separate valuation-review gate remains unresolved |
| XLE's valuation gap converges toward MS's fair value (~$36.7) via a Hormuz/Brent de-escalation | **Moderate (~25-35%)**, unchanged — no fresher Brent data found this run | XLE drawdown of roughly -36% from today's price if it converges to base case |
| NVDA governance tail (Wachtell probe substantiates the espionage-adjacent allegations, a fresh board action, or a credible national-security finding) | **Low (~5-10%)**, unchanged | Severe, single-name; has fired once before (11/12) and the book absorbed it without a forced sale |
| OMCL idiosyncratic structural break (real guidance cut, contract loss, margin deterioration) | **Low-moderate (~15-20%)**, nudged up given today's unusually sharp one-day move with no confirmed cause found | Would breach the $29.0 bear floor on fundamentals, not just price |
| Broad recession realized within 12 months | **Elevated vs. a normal year, not base case** | See §5 (~-29.0% incremental pool drawdown) |

## 9. Hedging strategies to reduce the top 3 risks (equities-only toolbox — no options available)

**Top 3 risks, ranked this run:** (1) NVDA's drawdown-gate buffer compressing to an all-time-low 5.96% live, with no catalyst and no lever; (2) XLE now carrying two live review mechanisms plus, as of today, a flipped sign on its unrealized P&L, removing BR's stated reason for not trimming; (3) OMCL's bear-floor cushion compressing nearly 3 points in a single session.

1. **NVDA buffer risk:** no purchase-side lever exists without options. The only equities-only answer remains sizing discipline (already in force — no adds under rule 6a/20) and, concretely, treating the *next* confirmed close — not just live ticks — as the thing to check carefully rather than letting a single bad print cross $114.00 unnoticed between runs. This desk is not recommending a pre-emptive trim (that would require a fresh MS/BW cross-vet per rule 6, and the gate exists precisely so this isn't a discretionary call) — only flagging that the margin for error between runs is now the thinnest it has been.
2. **XLE's stacked-gate risk, now reinforced by a flipped P&L sign:** since this book cannot short or buy puts on XLE, the only real lever is pre-emptive sizing, and this desk repeats — for a third consecutive report — that BR's own tightening plus today's negative print makes the case for a partial trim stronger each day it's deferred. Declining to act "because the gate is new" was defensible on 12/14; it is a weaker argument today than it was yesterday.
3. **OMCL's cushion compression:** no hedge lever exists here either beyond the existing structural-break review discipline (rule 1's "no fresh catalyst, no trade" still governs — today's move has no confirmed structural cause). The actionable item is procedural: the next run should re-run a dedicated OMCL-specific search before assuming this is noise, given how fast the cushion moved.
4. **Standing, unresolved for the Nth cycle: the defensive/low-beta hedge sleeve remains unbuilt.** GEHC's eventual trim proceeds and any future XLE trim remain the named funding source. This gap persists at genuine cost every day the book sits with zero hedge against a now-confirmed -10.41% all-time pool drawdown.

## 10. Rebalancing suggestions with allocation percentages

| Position | Current (% pool) | Target / band (per BR, 12/14) | Gap | Rationale |
|---|---|---|---|---|
| VTI | 28.04% | 26% ± 5pp | +2.04pp | In-band; no change |
| VXUS | 26.52% | 27% ± 5pp; preferred recipient of next core dollar | -0.48pp | In-band |
| NVDA | 6.69% | 7% target / 10.5% trim-review / 12% ceiling | -0.31pp | Far from any weight gate; the live risk is the drawdown gate (§7), not weight |
| **XLE** | **11.09%** | **10.5% target / 12% ceiling (tightened 12/14)** | **+0.59pp over target, 0.91pp from ceiling** | **Unchanged recommendation: BR should revisit the "no trim yet" call now that the position has also gone net-negative on price today** |
| GEHC | 6.18% | 4% target / 7.5% trim-review / 9% ceiling | +2.18pp | 1.32pp from its own trim-review line; watch |
| OMCL | 7.86% | 10% target, DCA-gated | -2.14pp | By design; do not add ahead of the DCA gate, which the deepening pool pushes further away |
| Cash | 13.64% | 15.5% target | -1.86pp | Below target; funding source for the still-unbuilt defensive sleeve once any gate fires |

**Bottom line:** no mechanical gate fired this run, so this remains a HOLD book with no forced action. But the book's risk profile deteriorated measurably within a single trading day: a new all-time-worst pool mark (-10.41%), NVDA's drawdown-gate buffer cut nearly in third (8.44%→5.96% live) in six hours with zero new fact, OMCL's bear-floor cushion compressed almost 3 points, and XLE lost the one argument (consistent gains) that had been used to justify not trimming it. None of that is a reason to act today under this book's own discipline — but it is a reason for BR and the team to stop treating "the gate hasn't fired" as equivalent to "nothing has changed."

---
*BW Risk Assessment — Bridgewater-style radical-transparency desk. Research only; this desk never places, modifies, or cancels trades.*
