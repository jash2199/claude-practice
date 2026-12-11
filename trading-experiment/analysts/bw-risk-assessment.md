# BW Risk Assessment — 2026-12-11, ~09:45 ET

## Overall portfolio risk grade: **D+** (upgraded from yesterday's D-, for two specific, falsifiable reasons below — not because the underlying single-stock drawdown problem has improved)

## Single biggest risk right now: **NVDA (-38.0% unrealized) and OMCL (-32.5% unrealized) are still sitting on the book, un-trimmed, with both of their respective review gates (NVDA's new $114 close-trigger, OMCL's $29.0 bear-floor) still some distance from firing — which means the book's two worst-performing single names continue to run on "no action required yet" rather than on a decision anyone actually made.**

Two corrections to log before anything else, per this desk's mandate to never soften a finding, including one aimed at this desk's own prior work:

**Correction #1 — the "Huang classified hearing today" claim this desk and BR's report carried on 12/10 does not hold up under a fresh check, and should be struck from the live tail-risk list.** Yesterday's 13:45 ET report (and BR's same-day report) described a "classified House Intelligence Committee hearing today, Thu 12/10" as a live, un-hedgeable catalyst. A fresh dedicated search this run finds no evidence that happened. The actual confirmed timeline: Huang gave closed-door testimony to the **House Foreign Affairs and House Select Committee on China on Tuesday 12/1** — and the House Intelligence Committee was explicitly **excluded** from that session by its own chairman (Rick Crawford), over the objection of ranking member Jim Himes, who said the exclusion "may delay" the committee's own national-security review. The contentious **public hearing was the Senate Banking Committee, on Thursday 12/3** (not 12/10) — senators pressed Huang on chip diversion and the Alice Huang matter, and the committee voted to subpoena Commerce Secretary Lutnick. Both are "Thursday" events eight days apart, and this desk's best read is that date drifted from 12/3 to "this Thursday" (12/10) across report cycles and was never re-verified. **No House Intelligence Committee hearing — classified or otherwise — has a confirmed date, and nothing suggests one is happening today (Fri 12/11).** This matters because it was being treated as a live, un-priceable, same-day catalyst; it should instead be treated as a resolved, already-priced-in event from over a week ago.
**Correction #2 — today's tape is not a repeat of yesterday's correlated selloff, and the team's "correlation is the base case" framing from 12/10 should not be mechanically carried into today without checking first.** As of ~09:45 ET: XLE **-3.68%** (the standout mover, and this book's one real decliner today), NVDA -0.58%, VXUS -0.07%, VTI +0.03%, OMCL **+0.89%**, GEHC +0.55%. Four of six positions are flat-to-green. This is the opposite pattern from yesterday (all six red) and a reminder that neither "always correlated" nor "diversifiers always work" is the right model — the book behaves differently session to session, and each day needs its own read, not an inherited conclusion.

Neither correction changes the underlying single-stock risk, which is unchanged and still the book's real problem.

---

## Live portfolio snapshot (ground truth, Robinhood `get_portfolio` / `get_equity_positions` / `get_equity_quotes`, this run, ~14:41 UTC / 09:41 ET)

| Symbol | Qty (sh) | Avg cost | Last price | Value | Today's move | Unrealized P&L | % of equity | % of pool* |
|---|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $124.84 | $3.10 | -0.58% | **-38.02%** | 7.88% | 6.82% |
| VTI | 0.036690 | $370.40 | $347.605 | $12.75 | +0.03% | -6.15% | 32.45% | 28.07% |
| VXUS | 0.154525 | $84.13 | $78.078 | $12.07 | -0.07% | -7.19% | 30.70% | 26.58% |
| OMCL | 0.106405 | $46.99 | $31.71 | $3.37 | +0.89% | **-32.51%** | 8.59% | 7.43% |
| XLE | 0.086775 | $57.62 | $59.52 | $5.17 | **-3.68%** | +3.30% | 13.15% | 11.38% |
| GEHC | 0.036393 | $68.69 | $78.2667 | $2.85 | +0.55% | +13.94% | 7.25% | 6.27% |
| **Equity total** | | | | **$39.30** | | | 100% | 86.55% |
| Deployable cash | | | | $6.11 | | — | — | 13.45% |
| **Trading pool\*** | | | | **$45.41** | | | | 100% |
| Off-limits reserve | | | | ~$50.00 | | | | n/a |
| **Account total** | | | | **$95.41** | | | | |

\*Pool = equity value + deployable cash above the ~$50 reserve floor (targets per BR: VTI 26% / VXUS 27% / NVDA 7% / XLE 12% / GEHC 4% / OMCL 10% / Cash 14%). **Pool: -9.17% vs. the $50 base** — modestly worse than yesterday's -8.67% close-of-day read, consistent with the book drifting slightly further underwater overnight even though today's session itself is mixed, not uniformly red. `get_equity_orders` since 12/10: confirmed **zero** trades. NVDA's new drawdown-review gate (BR, adopted 12/10 per this desk's 12/10 ask): fires on a confirmed close below ~$114.00 — today's live price ($124.84) and yesterday's official close ($125.57) are both comfortably above that line, **not fired**. OMCL's bear-case floor (MS, rebuilt): $29.0/share — today's $31.71 is **not** a breach; OMCL is in fact the second-best performer in the book today.

---

## Heat map summary

| Risk category | Level | Note |
|---|---|---|
| Correlation / diversification failure | 🟡 **Elevated, not confirmed today** | Yesterday: all 6 red. Today: 4 of 6 flat-to-green, XLE the lone standout decliner — the failure mode is real on bad macro days, but is not today's story |
| Sector concentration | 🟡 **Elevated** | Healthcare (OMCL+GEHC) 15.84% of equity; look-through tech/AI via VTI still understates true AI exposure |
| Geographic / currency | 🟢 **Low** | VXUS remains the only real diversifier; FX risk itself modest |
| Interest rate sensitivity | 🟡 **Elevated** | NVDA/VTI/VXUS remain the high-duration bloc; no fresh rate catalyst found this run |
| Recession stress (modeled) | 🔴 **Severe** | NVDA/OMCL both already near/past the low end of modeled recession drawdowns, outside of an actual recession |
| Liquidity | 🟢 **Low** (all names) | No change — see §6 |
| Single-stock / sizing risk | 🔴 **Severe** | NVDA -38.0% and OMCL -32.5% unrealized — both now have a falsifiable review gate, but neither gate has fired, so neither has actually been reviewed in practice |
| Tail risk (political/governance, NVDA) | 🟡 **Downgraded from yesterday — see Correction #1** | The "live hearing today" claim does not hold up; most recent confirmed hearing (Senate Banking) was 12/3, already priced in for a week |
| Hedge effectiveness (XLE/GEHC) | 🟢 **Held up today** | Both green/flattish-to-positive; XLE itself was today's one real decliner but GEHC decoupled cleanly |
| Rebalancing discipline | 🟢 **Clean** | GEHC gate (7.5% pool) at 6.27%, comfortably under; NVDA/OMCL gates both exist now and are both comfortably unfired |

---

## 1. Correlation analysis between holdings

- **Today is the clean counter-example to yesterday's finding, and it should be logged as such rather than ignored.** Yesterday every position fell together; today NVDA (-0.58%), VXUS (-0.07%) are barely moved, VTI (+0.03%), OMCL (+0.89%), and GEHC (+0.55%) are outright green, and only XLE (-3.68%) is a real decliner. If yesterday was this desk's "clean falsification of the decoupling thesis," today is the mirror case: the correlated-bloc pattern is conditional on the macro catalyst of the day, not a standing property of this book. Treat both data points as real; neither should be extrapolated into a permanent rule.
- **XLE decoupled from the rest of the book today, but on the downside, not the upside.** A dedicated search this run found no dated, XLE-specific catalyst for 12/11 (oil-price move, inventory data, or company news) — the chronic same-day dateline wall every desk on this team has hit all week held again. Absent a sourced cause, this reads as ordinary energy-sector/commodity-linked volatility, not a structural flag, but it is worth noting that the position this book leans on as a "diversifier" against tech/rate risk is itself not low-volatility.
- **GEHC/OMCL correlation, which fired twice this week, did not fire today** — GEHC +0.55%, OMCL +0.89%, moving together on the upside with no shared catalyst found, consistent with both simply riding today's generally calmer tape for risk assets outside energy.
- **NVDA political/headline risk: downgrade this from "live, same-day" to "resolved, priced-in."** See Correction #1 above. The governance disqualifier framework (confirmed national-security finding, or board action against Huang) remains unfired, and nothing found this run changes that.

## 2. Sector concentration risk

| Sector | Holdings | % of equity |
|---|---|---|
| Diversified broad equity (US + ex-US) | VTI, VXUS | **63.15%** |
| Healthcare (two single names) | OMCL, GEHC | **15.84%** |
| Semiconductors/AI | NVDA | **7.88%** (understated — embedded again inside VTI's own tech weight) |
| Energy | XLE | **13.15%** |

Unchanged in character from this week's prior reports. No new concentration fact found this run; today's XLE-specific move is a reminder that "energy" and "tech" don't always move together, which is the intended diversification benefit working as designed — it just worked at a small cost today (XLE red) rather than a benefit (XLE green while something else fell).

## 3. Geographic exposure and currency risk

- **VTI:** 100% US equity, USD.
- **VXUS:** ex-US developed + emerging — the book's only real FX diversification sleeve; essentially flat today (-0.07%), decoupled cleanly from both VTI and the broader tech story.
- **NVDA, OMCL, GEHC, XLE:** US-domiciled, USD — NVDA's cross-border exposure remains regulatory/political, not currency, and per Correction #1 is better understood as a resolved-for-now story (last confirmed hearing 12/3) than a live same-day one.
- **Net assessment unchanged:** direct FX risk is modest; geographic/regulatory risk remains concentrated in NVDA.

## 4. Interest rate sensitivity by position

| Position | Rate sensitivity | Today's move, in context |
|---|---|---|
| NVDA | **High** | -0.58% — small move; no fresh rate-specific catalyst found this run |
| VTI | **Moderate-High** | +0.03% — essentially flat |
| VXUS | **Moderate** | -0.07% — essentially flat |
| OMCL | **Moderate** | +0.89% — green, no structural catalyst found |
| GEHC | **Moderate-Low** | +0.55% — green |
| XLE | **Low** | **-3.68%** — largest move in the book today, but reads as commodity/sector-specific rather than rate-driven; no dated rate catalyst found that would explain a 3.7% single-day move in energy specifically |

**This desk's read:** today does not add or subtract evidence on the rate-sensitivity framework one way or the other — no FOMC-adjacent news found this run, and the moves look idiosyncratic (XLE) or muted (everything else) rather than rate-driven.

## 5. Recession stress test (estimated equity-sleeve drawdown) — unchanged basis

| Position | Est. peak-to-trough drawdown in a moderate-severe recession | Where it stands now |
|---|---|---|
| NVDA | -30% to -50% further | **Already at -38.0% unrealized** — inside the modeled recession range without an actual recession |
| VTI | -25% to -35% | -6.2% unrealized — headroom remains |
| VXUS | -30% to -40% | -7.2% unrealized — headroom remains |
| OMCL | -25% to -40% (healthcare-IT, single-name, no moat premium) | **Already at -32.5% unrealized** — inside modeled recession range pre-recession |
| XLE | -20% to -35% (energy-demand-sensitive in a downturn) | +3.3% unrealized — still has cushion despite today's move |
| GEHC | -15% to -25% (more defensive healthcare-equipment profile) | +13.9% unrealized — most cushion in the book |

No change to this desk's framing from yesterday: NVDA and OMCL have both already drawn down to within or near this desk's full modeled recession range in a non-recession economy. That remains two single-name bets that went wrong, not a diversification or macro problem.

## 6. Liquidity risk rating

| Holding | Liquidity rating | Basis |
|---|---|---|
| VTI | **Very high** | Mega-cap broad-market ETF |
| VXUS | **Very high** | Mega-cap international ETF |
| XLE | **Very high** | Large sector ETF |
| NVDA | **Very high** | Mega-cap, among the most liquid single names on the market |
| GEHC | **High** | Large-cap, ample daily volume |
| OMCL | **Moderate-high** | Small/mid-cap, thinner book than the other five, but not illiquid |

No change. Liquidity is not this book's risk; sizing and single-stock drawdown are.

## 7. Single stock risk and position sizing recommendations

- **NVDA (7.88% of equity, -38.02% unrealized): the sizing-discipline gap this desk flagged for weeks was closed on 12/10** — BR formally adopted a drawdown-review gate (confirmed close below ~$114.00 fires a mandatory review). That is the right fix and this desk credits it plainly. But the position is still -38% underwater and the gate is ~9% of price away from firing, meaning the position can keep bleeding for a while yet with no review point in between. This desk's view: the gate closes the "no mechanism at all" gap, not the "is -38% already enough evidence to look at this" question — those are different questions, and this report flags that distinction rather than letting the existence of a gate read as "handled."
- **OMCL (8.59% of equity, -32.51% unrealized): has run its MS bear-floor mechanism (currently $29.0) more than ten times this quarter, always resolving to hold.** BR's view (12/10) is that this already functions as a materially equivalent falsifiable gate to what NVDA just got, priced on an absolute level rather than a weight band. This desk's partial pushback, stated plainly: a mechanism that has fired ten-plus times and resolved "hold" every single time is doing real work as a discipline device, but it is also exactly the kind of repeated-trigger-no-action pattern that deserves an explicit "has the floor itself gone stale" check (which GS already flagged after the fourth consecutive sub-floor close in November) — not just another pass-through.
- **GEHC (7.25% of equity, +13.94% unrealized): the one single name in clean profit, decoupled well today, no new risk flag.**
- **Recommendation, stated plainly per mandate:** no new mechanism needed this run — both of this book's loss-making single names now have a falsifiable review gate. The open task is making sure those gates are periodically re-examined for whether the line itself is still the right line (per GS's standing OMCL recalibration ask), not just whether price has crossed it yet.

## 8. Tail risk scenarios with probability estimates

| Scenario | Rough probability (next 1-4 weeks) | Portfolio impact |
|---|---|---|
| A fresh, dated Congressional or regulatory action against NVDA/Huang (new hearing, referral, subpoena enforcement) | **~15-20%** (downgraded from yesterday's framing, now that the "today" hearing claim is corrected — see above; the underlying process, including the Senate Banking subpoena vote for Commerce Secretary Lutnick, is still open) | NVDA -10% to -25% single-day gap risk, likely via leak or committee statement with little advance warning |
| NVDA's own remediation timeline (10-Q "uncertain timing" language) extends into another disclosure event before being resolved | **~30-35%** | NVDA -10% to -20% on the news; still the most likely path given management's own wording |
| Board action against Huang personally (resignation, removal, or formal rebuke) | **~5%** | NVDA -25%+ single-day; would trip this desk's governance disqualifier threshold outright |
| A broad tech/AI-capex selloff (12/10's pattern) repeats within the window | **~25-30%** | Correlated hit across NVDA/VTI/VXUS/OMCL simultaneously, as seen 12/10 — today's mixed tape shows this is not guaranteed to repeat every session |
| An idiosyncratic energy-sector move (today's XLE pattern) repeats without a sourced catalyst | **~20%** | XLE-specific drag, likely small in dollar terms given its 11.4% pool weight, but a reminder the "hedge" sleeve has its own standalone volatility |

These remain this desk's qualitative estimates, not derived from options pricing (none available — equities-only account) or a formal model; treat as directional, not precise.

## 9. Hedging strategies for the top 3 risks (equities-only toolbox — no options)

1. **Single-stock drawdown risk (NVDA + OMCL, both now gated but both still deeply underwater):** The gates are review triggers, not hedges — the only actual equity-toolbox lever remains **trimming size directly** if/when a review fires. No change to this desk's standing view that this is a sizing-and-discipline problem, not a hedging problem.
2. **Correlated-bloc / broad-tech-selloff risk (realized 12/10, not realized today):** Still no clean hedge inside an equities-only, ~$45 pool — short selling isn't implied as available on a cash account, and there's no capital for a meaningful uncorrelated add. The only real lever remains **reducing the size of the correlated sleeve itself**, not adding to it.
3. **Single-session idiosyncratic sector risk (today's XLE move):** No hedge exists for an unexplained single-day sector move at this account size; the practical mitigant is simply that XLE is sized at 11.4% of pool, under BR's 13% ceiling, so today's move is a modest dollar drag rather than a book-level event.

**Bottom line, stated plainly:** this remains a sizing-and-discipline problem that this toolbox cannot hedge around — the one new wrinkle this run is that yesterday's most dramatic claimed risk (a same-day classified hearing) turns out not to have been real, which is itself worth internalizing: not every headline risk this team flags will hold up on a second look, and today's exercise in correcting one is as much a part of radical transparency as flagging a new risk would be.

## 10. Rebalancing suggestions with allocation percentages

Against BR's stated targets (VTI 26% / VXUS 27% / NVDA 7% / XLE 12% / GEHC 4% / OMCL 10% / Cash 14%, measured against the ~$45.41 pool):

| Position | Current % of pool | Target | Gap | Suggested action |
|---|---|---|---|---|
| NVDA | 6.82% | 7% | -0.18pp | On target by weight; §7's review-gate flag stands regardless |
| VTI | 28.07% | 26% | +2.07pp | Modest overweight; no action needed |
| VXUS | 26.58% | 27% | -0.42pp | Roughly on target |
| OMCL | 7.43% | 10% | -2.57pp | Underweight vs. target by price decay, not by trim — do not add into an unreviewed large unrealized loss |
| XLE | 11.38% | 12% | -0.62pp | Roughly on target; today's move pulled it slightly further from target, not closer to the 13% ceiling |
| GEHC | 6.27% | 4% | **+2.27pp** | Overweight; **1.23pp from the 7.5%-of-pool trim-review gate** — unchanged instruction stands, execute the pre-committed trim if/when the gate fires |
| Cash | 13.45% | 14% | -0.55pp | Slightly underweight; no action indicated |

**No change to the standing GEHC trim order.** New this run: this desk's two corrections (stale hearing date; today's non-correlated tape) should be read into state.md so neither claim is carried forward unverified into tomorrow's reports.
