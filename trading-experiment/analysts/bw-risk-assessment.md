# BW Risk Assessment — 2026-12-16, ~13:43 ET

## Overall portfolio risk grade: **D-** (held — fifth-plus consecutive report at this level, grade NOT upgraded despite a genuinely improving session)

Live Robinhood pull this run (`get_portfolio`/`get_equity_positions`/`get_equity_quotes`, ~13:41 ET / 18:41 UTC) shows pool at **-10.44%**, the best reading since this morning's pre-market check and the continuation of a recovery off today's 11:37 ET all-time-worst (-11.07%). All six positions are green vs. 12/15's close for the first time today — a genuinely broad, non-whipsawed improvement, not noise in one name. Three fresh WebSearches this run (NVDA/Huang, OMCL, 10yr Treasury/broad market) all hit the same chronic same-day dateline wall the team has hit all week — nothing dated 12/16 found for any of them. **No structural fact changed. The grade stays at D- anyway, for a reason distinct from today's price action: this book is still running zero hedge, has a six-plus-week-old mechanical gate (GEHC) that has never actually fired despite camping within ~1-1.3pp of its line the entire time, and has now gone six-plus consecutive cycles without resolving a basic data-quality gap (the 10-year Treasury).** A green afternoon doesn't fix any of those — it just makes them easier to ignore, which is exactly the complacency risk this persona exists to name.

## Single biggest risk right now: **GEHC's drift-trim gate has sat within ~1-1.3 percentage points of firing for six-plus consecutive weeks without ever actually crossing — and nobody on this team has asked whether 7.5% is still the right line, the same question MS/GS/BW collectively forced on OMCL's $33.00 floor the moment it got touched repeatedly.**

This is a different kind of risk than a falling price or a widening valuation gap — it's complacency about a mechanism that has stopped discriminating. OMCL's bear-case floor got touched repeatedly in late November/early December, and within days the team forced a ground-up rebuild (MS, 12/4, off a dated Piper Sandler fact) rather than letting the same line get re-tested a twelfth time. GEHC's drift-trim gate has been "~1.0-1.3pp away" for over a month (first flagged this close in early November, still this close today) and nobody has asked the equivalent question: is 7.5%/+3.5pp still the right trim-review line for a position that apparently oscillates in a band just below it indefinitely, or does the band itself need tightening the way XLE's ceiling was tightened 13%→12% on 12/14? Every report, including this desk's own, keeps calling it "the closest live mechanical gate" as though proximity alone were the finding — it isn't. A gate that never fires despite sitting at the door for six weeks is either correctly calibrated (fine) or is quietly letting a real overweight run because the position's volatility happens to keep bouncing it back under the line (not fine, and nobody has checked which). BR owns this mechanism and has reaffirmed it unchanged in 15-plus consecutive reports without ever revisiting the line itself. **This desk is now naming it explicitly, not just tracking the number: either BR argues affirmatively that 7.5% remains correct, or the line should move — six-plus weeks of "almost there" is long enough that silence is itself a decision, and it's the wrong one to make by default.**

---

## Live portfolio snapshot (ground truth, Robinhood `get_portfolio`/`get_equity_positions`/`get_equity_quotes`, this run, ~13:41 ET / 18:41 UTC, regular session)

| Symbol | Qty (sh) | Avg cost | Last price | Value | vs 12/15 close | Unrealized P&L | % of equity | % of pool* |
|---|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $120.965 | $3.003 | **+1.46%** | -39.94% | 7.77% | 6.71% |
| VTI | 0.036690 | $370.40 | $343.08 | $12.588 | +0.83% | -7.38% | 32.55% | 28.11% |
| VXUS | 0.154525 | $84.13 | $76.615 | $11.839 | +0.03% | -8.93% | 30.62% | 26.44% |
| OMCL | 0.106405 | $46.99 | $32.51 | $3.459 | +0.25% | -30.82% | 8.95% | 7.73% |
| XLE | 0.086775 | $57.62 | $57.135 | $4.958 | +0.31% | **-0.84%** (improving for a third straight tick today) | 12.82% | 11.07% |
| GEHC | 0.036393 | $68.69 | $77.63 | $2.825 | **+2.25%** | +13.02% | 7.31% | 6.31% |
| **Equity total** | | | | **$38.670** | | | **100%** | **86.36%** |
| Cash (deployable, above $50 reserve) | | | | **$6.110** | — | — | — | **13.64%** |
| **Pool total** | | | | **$44.780** | | **-10.44% vs. $50 base** | | **100%** |

*Pool = equity + deployable cash. Total account $94.780 (`get_portfolio` confirmed: total_value $94.7800134504, cash $56.11, equity $38.6700134504), equity + deployable cash − $50 reserve = $44.78 pool. **All six positions are green vs. yesterday's close for the first time today** — this is a genuinely broad relief session (third straight improving pool read since 11:37 ET's -11.07% trough), not one name masking weakness elsewhere, but the improvement is purely price action with zero structural fact behind it (see below).

---

## Heat map summary

| Risk category | Level | Note |
|---|---|---|
| Correlation | 🟢 **Broadly positive today, low near-term concern** | All six positions green vs. 12/15 close for the first time this week — genuine broad relief, not a single-name story, but still the same duration/rate-sensitive factor driving it (NVDA/GEHC biggest gainers) |
| Sector concentration | 🟡 **Elevated** | Diversified core (VTI+VXUS) 54.55% of pool; XLE 11.07% of pool, 0.93pp from its tightened 12% ceiling |
| Geographic / currency | 🟢 **Low-moderate** | Unchanged — VXUS (26.44% of pool) is the only deliberate non-US exposure, unhedged FX by design |
| Interest rate sensitivity | 🟡 **One data gap now 6+ cycles unresolved** | Fed funds range still confirmed 4.00-4.25% (no FOMC meeting since 12/9, nothing to revise); 10-year Treasury **still unresolved** — this run's fresh search again surfaced only the same single-source 5.01%/12-8 outlier vs. the team's carried ~4.88-4.93% (now 5+ days stale), with no primary-source resolution attempted in over a week despite being named the fix every cycle |
| Recession stress (modeled) | 🔴 **Severe** | Estimated incremental ~-29.0% pool drawdown on top of today's already-realized -10.44% — see §5 |
| Liquidity | 🟢 **Low** (all names) | Unchanged; OMCL remains the only name with meaningful spread risk, immaterial at this size |
| Single-stock / sizing risk | 🟡 **NVDA volatile but easing; OMCL improving** | NVDA's confirmed-close drawdown-gate buffer stands at 4.58% off last night's close, with today's live tick running further above that ($120.965, would imply ~6.1% if it held into tonight's close) — still unconfirmed either way; OMCL's bear-floor cushion improved to ~12.10%, second straight improving tick, breaking a four-session compression streak |
| GEHC drift-trim gate | 🔴 **Severe complacency flag — six-plus weeks camped at ~1-1.3pp from firing, line never revisited** | See top-of-report finding; this is the standout risk this run, not a price or valuation risk |
| Valuation-gap risk (XLE) | 🟡 **Two live review mechanisms, improving for a third straight tick** | Unrealized -0.84% (was -1.38% at this morning's worst), narrowing; still 0.93pp from its own tightened weight ceiling and the 12/14 valuation-review gate remains the closest it's been to firing without being called fired |
| Tail risk (NVDA governance) | 🟢 **Unchanged, unfired** | Three-leg disqualifier still unfired; fresh search this run found nothing dated 12/16, only the stale, already-resolved/reinstated 11/12 CEO-transition release recirculating |
| Macro/rate catalyst | 🟡 **MU print tomorrow (T-1), unheld — not this book's mandate but worth naming** | Fed funds unchanged; MU reports Thu 12/17 after close, the nearest binary catalyst in the team's coverage universe |
| Rebalancing discipline | 🔴 **The six-week GEHC gate-complacency problem is now the book's standing discipline gap** | See top-of-report; XLE's two gates remain open but at least are being actively tracked each cycle — GEHC's line itself has never been questioned |

---

## 1. Correlation analysis between holdings

- **Today is the first fully broad-green session of the week** — NVDA (+1.46%), VTI (+0.83%), VXUS (+0.03%), OMCL (+0.25%), XLE (+0.31%), and GEHC (+2.25%) are all up vs. 12/15's close, a genuine break from the uniform-red and then dispersed sessions of the prior three days. This reads as the same duration/rate-sensitive factor this desk has named all week easing broadly, not six independent stories — NVDA and GEHC (the book's two highest-duration-equivalent names by DCF structure, in different ways) are also the day's two biggest gainers, consistent with that read.
- **NVDA's 6.71%-of-pool label continues to understate the book's real duration exposure** — VTI's gain today tracks the same factor at a diluted dose through its mega-cap-tech weighting. This book-wide duration sensitivity, not any single position's weight, is still the more honest risk number, and it has not changed just because today happens to be a "good" duration day.
- **A single green session does not resolve the correlation risk this desk has flagged all week** — it demonstrates the same factor exposure moving in the book's favor for once, which is the mirror image of the risk, not an argument it has gone away.

## 2. Sector concentration risk

| Sector | Holdings | % of equity | % of pool |
|---|---|---|---|
| Diversified broad equity (US + ex-US) | VTI, VXUS | **63.17%** | **54.55%** |
| Healthcare (two single names) | OMCL, GEHC | **16.26%** | **14.04%** |
| Energy (single name, commodity-cyclical) | XLE | **12.82%** | **11.07%** (0.93pp from its tightened 12% ceiling) |
| Semiconductors/AI (headline label) | NVDA | **7.77%** (real factor exposure materially higher — see §1) | **6.71%** |
| Cash (deployable, above reserve) | — | n/a | **13.64%** |

No sector breaches a hard concentration trigger today. XLE's single-name weight remains the tightest live number on a weight basis; GEHC's drift-trim gate (top of report) is the tightest number on a *policy* basis — and the one this desk is flagging loudest this run precisely because its proximity has stopped being informative.

## 3. Geographic exposure and currency risk factors

Unchanged: VXUS (26.44% of pool / 30.62% of equity) remains the book's only deliberate non-US exposure, carrying unhedged developed/emerging-market currency risk as a structural feature. Everything else is USD-denominated and US-listed, with NVDA and GEHC carrying secondary, unmodeled indirect FX exposure through overseas revenue. No direct currency hedge exists anywhere in the book (equities-only, no-options toolbox); immaterial in dollar terms at this account size, flagged for mandate completeness.

## 4. Interest rate sensitivity — per position

| Position | Rate sensitivity | Why |
|---|---|---|
| **NVDA** | **Very high** | No dividend, long-duration growth cash flows, DCF fair value directly WACC-sensitive — today's bounce is consistent with this exact sensitivity easing, not a name-specific catalyst. |
| **OMCL** | **High** | No dividend, small/mid-cap turnaround growth, high duration-equivalent exposure. |
| **VTI** | **Moderate-high** | Broad market but mega-cap-tech-weighted — a diluted dose of NVDA-style duration risk; today's +0.83% gain tracked the same factor. |
| **VXUS** | **Moderate** | More value-tilted on average; still equity-duration exposed, plus foreign local-rate regimes. |
| **XLE** | **Low-moderate, indirect** | ~3%+ yield lowers duration relative to growth names, but higher real rates also pressure global energy-demand expectations. |
| **GEHC** | **Low-moderate** | Profitable, dividend-paying medtech — in theory the book's most rate-resilient holding, yet today's biggest percentage gainer (+2.25%), a reminder that even the "defensive" name trades with the same macro tape on a good day. |

**Data-quality flag, now 6+ consecutive cycles unresolved:** the 10-year Treasury figure this team models rate sensitivity against has not been independently pulled from a primary source (Treasury.gov par-yield page or a broker quote) in over a week. This run's fresh search again surfaced only the same single-source aggregator figure (5.01% on 12/8) sitting half a point above the carried ~4.88-4.93% (as of 12/11, now 5+ days stale), with no way to reconcile from WebSearch alone. Fed funds (4.00-4.25%, confirmed via primary source 12/15) is fine — no meeting since 12/9, nothing to re-verify. **This desk has now repeated this exact ask for multiple consecutive reports with zero resolution.** Naming it again, plainly: the team is modeling NVDA's and OMCL's rate sensitivity against a number nobody has independently confirmed in over a week, and repeating the flag without anyone actually pulling the primary source is itself a process failure, not a research gap.

## 5. Recession stress test — estimated drawdown

Desk-judgment stress scenario (unchanged methodology/assumptions, applied to today's values):

| Position | Current value | Stress drawdown (desk estimate) | Stressed value | Stressed $ loss |
|---|---|---|---|---|
| NVDA | $3.003 | -45% | $1.652 | -$1.351 |
| VTI | $12.588 | -32% | $8.560 | -$4.028 |
| VXUS | $11.839 | -30% | $8.287 | -$3.552 |
| OMCL | $3.459 | -42% | $2.006 | -$1.453 |
| XLE | $4.958 | -40% (MS's own bear case is already -69.2% on valuation grounds alone) | $2.975 | -$1.983 |
| GEHC | $2.825 | -22% | $2.204 | -$0.621 |
| **Equity total** | **$38.672** | | **$25.684** | **-$12.988** |

Stressed pool = $25.684 (equity) + $6.110 (cash) = **$31.794**, vs. today's $44.780 pool — an **incremental -29.0%** drawdown from here, or **-36.4% cumulative from the $50 base** once today's already-realized -10.44% is included. Methodology unchanged from prior reports; the dollar amounts shift slightly session to session purely because the starting point moves. The book still holds zero recession-specific hedge (no defensive/low-beta sleeve, no options, no short exposure) — this has now been true for the entire 100+-day no-trade stretch and remains the single largest structural gap in the book's risk toolkit.

## 6. Liquidity risk rating

Unchanged: all six names rate **low risk** except **OMCL (moderate)** — small/mid-cap, wider potential spreads in stress, still immaterial at this book's dollar scale ($2.83-$12.59 per position).

## 7. Single stock risk and position sizing recommendations

- **NVDA's drawdown-gate buffer is easing on today's live tick but remains unconfirmed until tonight's close prints.** Last night's confirmed close ($119.22) sits 4.58% above the $114.00 trigger; today's live price ($120.965, +1.46%) would imply a wider ~6.1% buffer if it held into the close — an improvement, not a resolution. Per this book's own standing discipline, only the confirmed close matters; a green afternoon is not itself the all-clear this desk's own 09:41 ET report warned against over-reading.
- **OMCL's cushion to MS's $29.0 bear floor improved to ~12.10% this run (from this morning's ~11.79%), the second straight improving tick and the first genuine break in the four-session compression streak flagged repeatedly this week.** No structural cause was found for either the compression or today's relief — both remain pure, unexplained price drift. An improving number with no more explanation than the deteriorating number it replaced is not a reason to relax; it is a reason to keep asking why, which nobody has been able to answer via WebSearch for five-plus consecutive cycles now.
- **GEHC is the book's best performer (+13.02% unrealized, +2.25% today alone) and also the book's single biggest named risk this run** (see top of report) — not because the position itself is dangerous, but because the mechanism meant to govern its size has gone quiet from proximity rather than resolution.
- **Recommendation, unchanged in substance: do not add to NVDA, OMCL, or growth-tilted VTI exposure while rule 6a's pause stands.** Today's broad green session is exactly the kind of day that tempts "it's working again" thinking — nothing about today's price action clears the valuation or governance gates that are still open.

## 8. Tail risk scenarios with probability estimates (desk judgment, not statistical)

| Scenario | Probability estimate | Severity if it fires |
|---|---|---|
| NVDA's drawdown gate fires on tonight's confirmed close | **Low-moderate (~10-15%)**, down from this morning's range given today's live price sits well above $114 — but this book has already seen this exact number swing 3.5pp in a single session once this week, so treat it as unstable, not settled | Fires the mandatory NVDA review at the next run — a forced decision point, not an automatic sell |
| GEHC's drift-trim gate finally fires on continued price strength | **Moderate (~25-30%)**, raised this run given GEHC is today's biggest gainer and sits only ~1.19pp from the line — the closest it has been in several cycles | Mechanical, pre-committed: trim to the 6% band-midpoint, proceeds split toward the still-unbuilt defensive sleeve and OMCL's DCA gate — the team has already agreed what happens, this is the scenario most likely to actually force that agreement into action |
| OMCL's $29.00 bear floor is breached on a resumption of the unexplained drift | **Low-moderate (~15-20%)**, eased from yesterday's "~20-25%" given today's genuine two-tick improvement, though with zero structural explanation either way | Would be a pure price-action breach with no confirmed fundamental trigger — the same awkward case for "no fresh catalyst, no trade" discipline flagged previously |
| XLE's weight ceiling or valuation-review gate fires | **~15-20%**, little changed — XLE's improving price this run pulls it slightly further from both the ceiling (falls with price) and the valuation gap (narrows with price), a mixed signal rather than a clean move in either direction | Forces a mandatory review of trimming XLE toward 10-11% / 36-37% fair value convergence |
| NVDA governance tail (a credible national-security finding, or a fresh board action limiting Huang's authority) | **Low (~5-10%)**, unchanged | Severe, single-name; has fired once before (11/12) and the book absorbed it without a forced sale |
| Broad recession realized within 12 months | **Elevated vs. a normal year, not base case** | See §5 (~-29.0% incremental pool drawdown) |

## 9. Hedging strategies to reduce the top 3 risks (equities-only toolbox — no options available)

**Top 3 risks, ranked this run:** (1) GEHC's drift-trim gate's six-plus-week complacency (a policy/process risk, not a price risk); (2) the 10-year Treasury data gap, now unresolved for 6+ consecutive cycles; (3) XLE's stacked gates, still open despite an improving session.

1. **GEHC's gate complacency:** no price-side hedge lever applies — this is a governance problem, not a market one. The only real lever is forcing BR to either reaffirm 7.5% with an actual argument or revise it, mirroring exactly what the team already did for OMCL's $33.00 line once it got touched repeatedly. This desk is asking for that explicitly this run, not just logging the proximity again.
2. **10-year Treasury data gap:** no price-side hedge lever applies here either — the fix is procedural: someone needs to pull Treasury.gov's par-yield page or a broker quote directly instead of relying on WebSearch aggregators that keep disagreeing by half a point. This has now been asked for across multiple consecutive reports with no action.
3. **XLE's stacked-gate risk:** since this book cannot short or buy puts on XLE, the only real lever is pre-emptive sizing. Today's improving price doesn't remove the case for a partial trim toward the 10-11% band once either gate's ambiguity resolves — it just makes the trim marginally smaller in dollar terms than it would have been this morning.
4. **Standing, unresolved for the Nth cycle: the defensive/low-beta hedge sleeve remains unbuilt.** GEHC's eventual trim proceeds (now a more live possibility than in recent reports, per §8) and any future XLE trim remain the named funding source. This gap persists at genuine cost every day the book sits with zero hedge against a still-confirmed ~-10.4% all-time pool drawdown level.

## 10. Rebalancing suggestions with allocation percentages

| Position | Current (% pool) | Target / band (per BR) | Gap | Rationale |
|---|---|---|---|---|
| VTI | 28.11% | 26% ± 5pp | +2.11pp | In-band; no change |
| VXUS | 26.44% | 27% ± 5pp; preferred recipient of next core dollar | -0.56pp | In-band |
| NVDA | 6.71% | 7% target / 10.5% trim-review / 12% ceiling | -0.29pp | Essentially on target by weight; the live risk is the drawdown gate (§7), not weight |
| **XLE** | **11.07%** | **10.5% target / 12% ceiling (tightened 12/14)** | **+0.57pp over target, 0.93pp from ceiling** | Unchanged recommendation: a partial trim is still reasonable, though today's price improvement slightly eases the urgency |
| **GEHC** | **6.31%** | **4% target / 7.5% trim-review / 9% ceiling** | **+2.31pp** | **1.19pp from its own trim-review line — closest in several cycles, and per the top-of-report finding, the line itself is overdue for a yes/no decision regardless of whether it fires today** |
| OMCL | 7.73% | 10% target, DCA-gated | -2.27pp | By design; do not add ahead of the DCA gate (pool needs ≥$52.50, currently $44.78, ~$7.72 away) |
| Cash | 13.64% | 15.5% target | -1.86pp | Below target; funding source for the still-unbuilt defensive sleeve once any gate fires |

**Bottom line:** no mechanical gate fired this run — a genuinely broad, all-six-green session improved the pool to -10.44%, the best reading of the day. But this desk declines to read "nothing fired, everything's green" as "nothing to worry about." The book is still running a six-plus-week-old mechanical gate (GEHC) that has never been forced to a decision despite camping at the door the whole time, a 10-year Treasury data gap that has now gone unresolved across multiple consecutive reports, and zero hedge against a still-live ~-29% incremental recession-stress scenario. **Grade held at D- — a good afternoon doesn't fix any of the three findings above, and shouldn't be allowed to make them feel resolved.**

---
