# BW Risk Assessment — 2026-12-17, ~09:41 ET

## Overall portfolio risk grade: **D-** (held — sixth-plus consecutive report at this level)

Live Robinhood pull this run (`get_portfolio`/`get_equity_positions`/`get_equity_quotes`, ~09:41 ET / 14:41 UTC, regular session, 11 minutes into the open) shows pool at **-8.96% vs. the $50 base**, the best reading in over a week, on a genuinely broad rally — all six names green vs. yesterday's official close, led by **NVDA +7.62%** intraday. Three fresh WebSearches this run (NVDA-specific news, 10-year Treasury, and "why is the market up today") all found **nothing dated 2026-12-17** that explains the move — no NVDA-specific catalyst, no confirmed Fed/CPI item, nothing. **A violent, unexplained 7.6% single-session move in this book's most volatile, governance-overhung position, with zero hedge sleeve to cushion a reversal and no sourced reason anyone can point to, is not a reason to relax — per rule 4, an unexplained rally deserves exactly the same skepticism this desk applies to an unexplained selloff.** The grade stays at D- for that reason, plus the two standing structural gaps named below.

## Single biggest risk right now: **This book just rode a 7.6% single-day NVDA swing with no confirmed catalyst, zero hedge of any kind, and an unresolved governance/legal overhang still open underneath it — and the team's answer to this desk's own complacency flag from yesterday (BR's GEHC response) was to extend the grace period, not to re-examine the line.**

Two things compound today. **First:** NVDA is still carrying the live three-leg governance disqualifier from the 11/11 addendum (Wachtell Lipton probe unresolved, congressional investigation ongoing, Huang reinstated but under an open board inquiry) — a name with that kind of tail risk open underneath it moving +7.6% on no identifiable news is precisely the setup where a reversal would also come on no identifiable news, and this book has no options, no shorts, and no defensive sleeve to do anything but watch it happen. **Second:** BR did respond to this desk's 12/16 ask (whether GEHC's 7.5% drift-trim line is still correctly calibrated after six-plus weeks camped within ~1-1.3pp of it) — but the answer was a "proximity-persistence sub-rule" that forces a re-grade only **after another 10 runs** without a crossing, not an actual re-examination of the line today. That is a deferral dressed as a decision. This desk asked a direct question and got a calendar extension in return. Logging this plainly: **the grace period just granted itself ten more free passes before anyone has to answer the actual question** — and GEHC's buffer widened again today (now ~1.37pp from the line, not narrowing), which makes it that much easier for the sub-rule's ten-run clock to run out quietly without ever firing. This desk will keep counting those ten runs explicitly rather than letting the sub-rule itself go stale the way the original line did.

---

## Live portfolio snapshot (ground truth, Robinhood `get_portfolio`/`get_equity_positions`/`get_equity_quotes`, this run, ~09:41 ET / 14:41 UTC, regular session)

| Symbol | Qty (sh) | Avg cost | Last price | Value | vs 12/16 close | Unrealized P&L | % of equity | % of pool* |
|---|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $132.67 | $3.294 | **+7.62%** | -34.12% | 8.36% | 7.24% |
| VTI | 0.036690 | $370.40 | $349.42 | $12.820 | +1.63% | -5.66% | 32.53% | 28.16% |
| VXUS | 0.154525 | $84.13 | $77.586 | $11.989 | +0.88% | -7.78% | 30.42% | 26.33% |
| OMCL | 0.106405 | $46.99 | $32.735 | $3.483 | +0.85% | -30.34% | 8.84% | 7.65% |
| XLE | 0.086775 | $57.62 | $58.03 | $5.036 | +1.47% | +0.71% | 12.78% | 11.06% |
| GEHC | 0.036393 | $68.69 | $76.67 | $2.790 | -0.66% | **+11.62%** | 7.08% | 6.13% |
| **Equity total** | | | | **$39.412** | | | **100%** | **86.58%** |
| Cash (deployable, above $50 reserve) | | | | **$6.110** | — | — | — | **13.42%** |
| **Pool total** | | | | **$45.522** | | **-8.96% vs. $50 base** | | **100%** |

*Pool = equity + deployable cash. Total account $95.522 (`get_portfolio` confirmed: total_value $95.52214197, cash $56.11, equity $39.41214197), equity + deployable cash − $50 reserve = $45.522 pool. **GEHC is today's only red name** — every other position is up, several sharply (NVDA most of all), so the pool's improvement is almost entirely NVDA-driven.

---

## Heat map summary

| Risk category | Level | Note |
|---|---|---|
| Correlation | 🟡 **Broadly positive but unexplained today** | All six up except GEHC; NVDA's +7.62% has no sourced catalyst found this run — treat a catalyst-less rally with the same skepticism as a catalyst-less selloff |
| Sector concentration | 🟡 **Elevated, unchanged in substance** | Diversified core (VTI+VXUS) 54.49% of pool; XLE 11.06% of pool, 0.94pp from its tightened 12% ceiling |
| Geographic / currency | 🟢 **Low-moderate** | Unchanged — VXUS (26.33% of pool) is the only deliberate non-US exposure, unhedged FX by design |
| Interest rate sensitivity | 🟡 **Data gap now 7+ cycles unresolved, though stale figures haven't moved much** | Fed funds confirmed 4.00-4.25% (no meeting since 12/9); fresh search this run found only secondary-source 10yr figures clustered 4.85-4.87% for 12/14-12/15 — still above the 4.75% rate-shock threshold, still no primary-source (Treasury.gov) pull achieved by anyone on this team in over a week |
| Recession stress (modeled) | 🔴 **Severe** | Estimated incremental ~-29.1% pool drawdown on top of today's already-realized -8.96% — see §5 |
| Liquidity | 🟢 **Low** (all names) | Unchanged; OMCL remains the only name with meaningful spread risk, immaterial at this size |
| Single-stock / sizing risk | 🟡 **NVDA volatile, drawdown-gate buffer wide; OMCL still sub-floor** | NVDA's confirmed-close drawdown-gate buffer was 8.14% as of last night's $123.28 close, and today's live $132.67 would widen it further if it holds into tonight's close — still unconfirmed; OMCL's live tick ($32.735) sits above yesterday's $32.46 close but both remain below MS's $33.00 floor, now a sustained multi-session sub-floor stretch with every re-read resolving to "no structural break" |
| GEHC drift-trim gate | 🔴 **BR's response is a deferral, not a re-examination — see top of report** | 1.37pp from the 7.5%-of-pool line (widened from yesterday's 1.19-1.21pp); BR's new "10-run proximity-persistence" sub-rule buys ten more cycles before anyone has to answer whether 7.5% is still right |
| Valuation-gap risk (XLE) | 🟡 **Two live review mechanisms, still unresolved** | XLE's own price is up today (+1.47%), pulling it marginally further from both the 12% weight ceiling and MS's valuation-review gate condition (b); neither gate has actually fired, both remain the closest-running live mechanisms besides GEHC's |
| Tail risk (NVDA governance) | 🟡 **Unfired, but today's unexplained rally sits directly on top of it** | Three-leg disqualifier still unfired (Wachtell probe, congressional probe, both unresolved); this desk found no fresh governance news this run — the silence itself is notable given how newsy this name has been all year |
| Macro/rate catalyst | 🟡 **MU reports tonight after close** | Unheld, not this book's mandate directly, but the nearest binary semis-sector catalyst and a plausible source of tomorrow's tape — worth a same-run check regardless of today's rally's cause |
| Rebalancing discipline | 🔴 **Two gates (GEHC, XLE) both running long with no forced resolution** | See top of report on GEHC; XLE's gate is procedurally fine (actively tracked, not stale) but has now sat "closest to firing" for three-plus consecutive reports without resolving either way |

---

## 1. Correlation analysis between holdings

- **Today is a broad, NVDA-led rally with no sourced catalyst.** NVDA (+7.62%), VTI (+1.63%), VXUS (+0.88%), OMCL (+0.85%), and XLE (+1.47%) are all up; GEHC (-0.66%) is the lone red name. This looks like the same duration/rate-sensitive factor this book has tracked all month moving sharply in its favor — NVDA, the highest-duration name on the sheet, is also by far today's biggest mover, with VTI's gain tracking the same factor at a diluted dose through its mega-cap-tech weighting.
- **The magnitude is the flag, not the direction.** A +7.62% single-session move in a name still carrying an open governance/legal overhang, with no NVDA-specific headline this desk's WebSearch could find (checked both a direct NVDA-news query and a market-wide "why is the rally happening" query), is either (a) a broad macro move this team hasn't identified the trigger for yet, or (b) NVDA-specific news that hasn't surfaced in this desk's search window. Either way, sizing or complacency decisions made today should not assume the move is "explained" just because it's green.
- **GEHC's divergence today is itself informative.** It's the one position with no exposure to the AI/semis/duration factor driving everything else — exactly the diversification case BR and GS have made for it since entry — and it's the one name moving the other direction today. That's the diversification thesis working as designed, not a GEHC-specific problem.

## 2. Sector concentration risk

| Sector | Holdings | % of equity | % of pool |
|---|---|---|---|
| Diversified broad equity (US + ex-US) | VTI, VXUS | **62.95%** | **54.49%** |
| Healthcare (two single names) | OMCL, GEHC | **15.92%** | **13.78%** |
| Energy (single name, commodity-cyclical) | XLE | **12.78%** | **11.06%** (0.94pp from its tightened 12% ceiling) |
| Semiconductors/AI (headline label) | NVDA | **8.36%** (real factor exposure materially higher — see §1) | **7.24%** |
| Cash (deployable, above reserve) | — | n/a | **13.42%** |

No sector breaches a hard concentration trigger today. The headline NVDA weight (7.24% of pool) continues to meaningfully understate the book's true AI/semis/duration factor exposure once VTI's and VXUS's look-through tech weighting is counted — a standing point this desk keeps making because the single-name weight is the number everyone defaults to quoting.

## 3. Geographic exposure and currency risk factors

Unchanged: VXUS (26.33% of pool / 30.42% of equity) remains the book's only deliberate non-US exposure, carrying unhedged developed/emerging-market currency risk as a structural feature. Everything else is USD-denominated and US-listed, with NVDA and GEHC carrying secondary, unmodeled indirect FX exposure through overseas revenue. No direct currency hedge exists anywhere in the book (equities-only, no-options toolbox); immaterial in dollar terms at this account size, flagged for mandate completeness.

## 4. Interest rate sensitivity — per position

| Position | Rate sensitivity | Why |
|---|---|---|
| **NVDA** | **Very high** | No dividend, long-duration growth cash flows, DCF fair value directly WACC-sensitive — today's outsized bounce is consistent with this exact sensitivity easing sharply, on top of whatever else may be driving it. |
| **OMCL** | **High** | No dividend, small/mid-cap turnaround growth, high duration-equivalent exposure; still trading sub-$33 floor despite today's modest bounce. |
| **VTI** | **Moderate-high** | Broad market but mega-cap-tech-weighted — a diluted dose of NVDA-style duration risk; today's +1.63% gain tracked the same factor. |
| **VXUS** | **Moderate** | More value-tilted on average; still equity-duration exposed, plus foreign local-rate regimes. |
| **XLE** | **Low-moderate, indirect** | ~3%+ yield lowers duration relative to growth names, but higher real rates also pressure global energy-demand expectations. |
| **GEHC** | **Low-moderate** | Profitable, dividend-paying medtech — the book's most rate-resilient holding in theory, and today it's the only name trading against the broader duration-driven tape (down while everything else is up). |

**Data-quality flag, now 7+ consecutive cycles unresolved.** This run's own fresh WebSearch again failed to land a primary-source (Treasury.gov par-yield) figure for the 10-year — the best available were secondary-source reports putting it at ~4.85% (12/14, AP) and ~4.867% (12/15), both consistent with the team's carried ~4.85-4.93% range and both still comfortably above the 4.75% rate-shock-pause threshold, so the practical conclusion (pause stays in effect) hasn't changed. But the process gap itself has now gone unresolved for over a week across every desk, this one included — naming it again plainly does nothing if nobody actually opens Treasury.gov. This desk is not exempting itself from that criticism: it had the same opportunity this run and didn't resolve it either.

## 5. Recession stress test — estimated drawdown

Desk-judgment stress scenario (unchanged methodology/assumptions, applied to today's values):

| Position | Current value | Stress drawdown (desk estimate) | Stressed value | Stressed $ loss |
|---|---|---|---|---|
| NVDA | $3.294 | -45% | $1.812 | -$1.482 |
| VTI | $12.820 | -32% | $8.718 | -$4.102 |
| VXUS | $11.989 | -30% | $8.392 | -$3.597 |
| OMCL | $3.483 | -42% | $2.020 | -$1.463 |
| XLE | $5.036 | -40% (MS's own bear case is already ~-69% on valuation grounds alone) | $3.021 | -$2.014 |
| GEHC | $2.790 | -22% | $2.176 | -$0.614 |
| **Equity total** | **$39.412** | | **$26.140** | **-$13.272** |

Stressed pool = $26.140 (equity) + $6.110 (cash) = **$32.250**, vs. today's $45.522 pool — an **incremental -29.1% drawdown** from here, or **-35.5% cumulative from the $50 base** once today's already-realized -8.96% is included. Methodology unchanged from prior reports; the dollar amounts shift session to session purely because the starting point moves — today's starting point is better than any session this week, but the modeled severity if a recession actually hit is essentially identical to every prior reading. The book still holds **zero** recession-specific hedge (no defensive/low-beta sleeve, no options, no short exposure) — this has now been true for the entire 100+-day no-trade stretch and remains the single largest structural gap in the book's risk toolkit, a point this desk will keep restating every single run until it changes.

## 6. Liquidity risk rating

Unchanged: all six names rate **low risk** except **OMCL (moderate)** — small/mid-cap, wider potential spreads in stress, still immaterial at this book's dollar scale ($2.79-$12.82 per position).

## 7. Single stock risk and position sizing recommendations

- **NVDA's drawdown-gate buffer widened sharply today, but a live tick is not a confirmed close.** Last night's confirmed close ($123.28) already sat 8.14% above the $114.00 trigger; today's live price ($132.67, +7.62%) would imply a ~16.4% buffer if it held into tonight's close. Per this book's own standing discipline, only the confirmed close matters — a strong morning is not itself the all-clear, and this is exactly the kind of session where over-reading a good tick would be as undisciplined as over-reading a bad one.
- **OMCL remains stuck below MS's $33.00 bear-case floor for a sustained multi-session stretch**, with every mandatory re-read to date resolving to "no structural break." This desk is not second-guessing that process — it has been applied consistently and correctly — but is flagging, as MS itself did on 12/4 and nobody has acted on since, that an anchor tested this many times without ever breaking is a candidate for re-examination in its own right, the same question this desk is simultaneously pressing on GEHC's 7.5% line. Two separate mechanical anchors sitting in exactly this state at the same time is not a coincidence worth ignoring.
- **GEHC is still the book's best performer by far (+11.62% unrealized) and also the book's most-flagged unresolved process risk** (see top of report) — not because the position itself is dangerous, but because the mechanism meant to govern its size just got a ten-run extension instead of an answer.
- **Recommendation, unchanged in substance: do not add to NVDA, OMCL, or growth-tilted VTI exposure while rule 6a's rate-shock pause stands**, and do not read today's rally as license to relax any of the three standing structural gaps (zero hedge, GEHC's deferred line, OMCL's untested anchor) — none of them are addressed by one green session, however welcome.

## 8. Tail risk scenarios with probability estimates (desk judgment, not statistical)

| Scenario | Probability estimate | Severity if it fires |
|---|---|---|
| Today's unexplained NVDA rally reverses sharply on the same lack of a sourced catalyst | **Moderate (~20-25%)**, elevated specifically because this desk could not source today's move — an unexplained 7.6% up day is exactly the kind of move that can unwind just as fast | No structural fact would have changed either way; purely a price-risk event this book has zero tools to hedge against |
| NVDA's drawdown gate fires on tonight's confirmed close | **Low (~5-8%)**, down from recent readings given today's live price sits well above $114 with a wide buffer — but this book has seen this exact number swing several points in a single session before, so treat it as improved, not settled | Fires the mandatory NVDA review at the next run — a forced decision point, not an automatic sell |
| GEHC's drift-trim gate fires despite BR's new 10-run grace period | **Moderate (~20-25%)**, little changed — the buffer widened slightly today (to ~1.37pp) but GEHC has oscillated inside ~1-1.4pp of this line for six-plus weeks and the grace period doesn't change the position's actual volatility | Mechanical, pre-committed: trim to the 6% band-midpoint, proceeds split toward the still-unbuilt defensive sleeve and OMCL's DCA gate |
| OMCL's sub-$33 anchor is finally re-examined and reset (by MS/BR, mirroring GEHC's own line-review ask) | **Low-moderate (~15-20%)**, a process probability not a price one — depends entirely on whether anyone actually acts on the repeated flag | Would not itself change the position's risk, but would make future re-reads more informative than the current "touch it again, find nothing, hold" loop |
| XLE's weight ceiling or valuation-review gate fires | **~15-20%**, little changed — XLE's improving price this run pulls it slightly further from both the ceiling (rises with price, works against firing) and the valuation gap (narrows with price) | Forces a mandatory review of trimming XLE toward 10-11% pool weight / fair-value convergence |
| NVDA governance tail (a credible national-security finding, or a fresh board action limiting Huang's authority) | **Low (~5-10%)**, unchanged | Severe, single-name; has fired once before (11/12) and the book absorbed it without a forced sale |
| Broad recession realized within 12 months | **Elevated vs. a normal year, not base case** | See §5 (~-29.1% incremental pool drawdown) |

## 9. Hedging strategies to reduce the top 3 risks (equities-only toolbox — no options available)

**Top 3 risks, ranked this run:** (1) zero-hedge exposure to a book that just absorbed an unexplained 7.6% single-session NVDA move with an open governance overhang still underneath it; (2) GEHC's drift-trim gate complacency, now extended by BR's own design rather than resolved; (3) OMCL's untested sub-$33 anchor, stuck for a sustained multi-session stretch with no one proposing a re-examination the way GEHC's line finally got one.

1. **Zero-hedge exposure to unexplained volatility:** no price-side lever exists in an equities-only, no-options toolbox for a move this size in a single name. The only real levers are (a) not adding to NVDA while its catalyst is unconfirmed either direction, which the standing rate-shock pause already enforces by coincidence, and (b) continuing to press for the defensive/low-beta sleeve this book has lacked for its entire history — today's good outcome does not reduce the case for building it, it just makes the gap easier to forget.
2. **GEHC's gate complacency:** no price-side hedge lever applies — this is a governance problem, not a market one. BR's ten-run sub-rule is logged as a partial answer, not a resolution; this desk will track the countdown explicitly (run 1 of 10 as of BR's 12/16 adoption) so the clock itself doesn't quietly reset or get forgotten the way the original six-week proximity did.
3. **OMCL's untested anchor:** since this book cannot short or buy puts on OMCL, the only real lever is the same one applied to GEHC — ask MS/BR directly whether $33.00 is still the right bear-case floor after this many touches with zero breaks, rather than letting the next ten touches resolve the same way by default.
4. **Standing, unresolved for the Nth cycle: the defensive/low-beta hedge sleeve remains unbuilt.** GEHC's eventual trim proceeds and any future XLE trim remain the named funding source. This gap persists at genuine cost every day the book sits with zero hedge against a still-confirmed recession-stress scenario of this magnitude — and a day like today, where the book got lucky on an unexplained move, is not evidence the gap is tolerable, it's evidence the book hasn't yet been tested on the downside version of the same thing.

## 10. Rebalancing suggestions with allocation percentages

| Position | Current (% pool) | Target / band (per BR) | Gap | Rationale |
|---|---|---|---|---|
| VTI | 28.16% | 26% ± 5pp | +2.16pp | In-band; no change |
| VXUS | 26.33% | 27% ± 5pp | -0.67pp | In-band |
| NVDA | 7.24% | 7% target / 10.5% trim-review / 12% ceiling | +0.24pp | Essentially on target by weight; the live risk is the drawdown gate (§7) and today's unexplained move, not weight |
| **XLE** | **11.06%** | **10.5% target / 12% ceiling (tightened 12/14)** | **+0.56pp over target, 0.94pp from ceiling** | Unchanged recommendation: a partial trim toward the 10-11% band remains reasonable once either gate's ambiguity resolves |
| **GEHC** | **6.13%** | **4% target / 7.5% trim-review / 9% ceiling** | **+2.13pp** | **1.37pp from its own trim-review line — buffer widened slightly today, but per the top-of-report finding, the line itself is still overdue for a real decision, not a ten-run extension** |
| OMCL | 7.65% | 10% target, DCA-gated | -2.35pp | By design; do not add ahead of the DCA gate (pool needs ≥$52.50, currently $45.52, ~$6.98 away) |
| Cash | 13.42% | 15.5% target | -2.08pp | Below target; funding source for the still-unbuilt defensive sleeve once any gate fires |

**Bottom line:** no mechanical gate fired this run — a broad, NVDA-led rally improved the pool to -8.96%, the best reading in over a week. This desk declines to read that as good news without qualification: the rally itself is unexplained, which is its own risk, not just an absence of one. The book is still running zero hedge against a confirmed ~-29% incremental recession-stress scenario, still has a GEHC gate that just traded a real answer for a ten-run grace period, and now has a second mechanical anchor (OMCL's $33.00 floor) sitting in the same untested state GEHC's line was in before this desk forced the question. **Grade held at D- — a good morning, especially an unexplained one, doesn't fix any of the three findings above, and shouldn't be allowed to make them feel resolved.**

---
