# BW Risk Assessment — 2026-12-16, ~09:41 ET

## Overall portfolio risk grade: **D-** (held — unchanged from 12/15, but for a different reason this run)

No fresh structural fact moved this run (five dedicated WebSearches — NVDA/Huang, Fed funds, 10yr Treasury, Brent, and a dedicated OMCL-specific investigation — all hit the team's chronic same-day dateline wall or confirmed "nothing new"). What changed is the shape of the risk: yesterday's grade was held down by a uniform, broad sell-off; today the book is **mixed** (NVDA rallying hard, three names softening), pool sits at a new multi-day-worst plateau (-10.67% to -10.70% across this morning's three reads), and NVDA's drawdown-gate buffer has gone from the tightest-ever *confirmed* reading (4.58%) to a partial intraday recovery (~8%) in less than 24 hours. That whipsaw — not the level itself — is why this grade is not improving despite NVDA's bounce.

## Single biggest risk right now: **OMCL's cushion to its $29.00 bear floor has compressed for a fourth straight analyst read (16.7% → 14.09% → 11.83% → ~10.98% today), and until this run, nobody on the team had actually run the dedicated investigation this desk recommended on 12/15.**

This desk did that investigation this run. Verdict: **still no structural cause.** Two fresh, targeted WebSearches (general OMCL news through December 2026; contract-loss/guidance-cut specific) found nothing beyond items already on file — the Q3 print (revenue $307.9M, -1% YoY, narrowed ARR guide), the 12/7 ASHP product showcase, and an already-known insider sale. No new guidance cut, no confirmed lost contract, no analyst downgrade dated this month. **This is pure, unexplained price drift, now in its fourth consecutive compressing read, and it deserves more attention than it has been getting precisely because nobody can point to why it's happening.** A trend with no explanation is a worse risk than a trend with a known, bounded cause — the team cannot judge whether this is noise or the early stage of the exact pattern that preceded the original $33.00 breach, because nobody has found the "why." The runner-up risk, NVDA's drawdown-gate buffer, is named loudly below (§7) but is lower on this list only because today's intraday bounce genuinely eased it — OMCL's trend has had zero such relief in four reads running.

---

## Live portfolio snapshot (ground truth, Robinhood `get_portfolio`/`get_equity_positions`/`get_equity_quotes`, this run, ~09:41 ET / 14:41 UTC, regular session ~11min post-open)

| Symbol | Qty (sh) | Avg cost | Last price | Value | vs 12/15 close | Unrealized P&L | % of equity | % of pool* |
|---|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $123.19 | $3.058 | **+3.33%** | -38.84% | 7.93% | 6.85% |
| VTI | 0.036690 | $370.40 | $341.70 | $12.537 | +0.42% | -7.75% | 32.52% | 28.07% |
| VXUS | 0.154525 | $84.13 | $76.565 | $11.831 | -0.03% | -8.99% | 30.69% | 26.49% |
| OMCL | 0.106405 | $46.99 | $32.183 | $3.425 | -0.76% | -31.51% | 8.88% | 7.67% |
| XLE | 0.086775 | $57.62 | $57.065 | $4.952 | +0.18% | **-0.96%** (2nd straight net-negative session) | 12.84% | 11.09% |
| GEHC | 0.036393 | $68.69 | $75.50 | $2.748 | -0.55% | +9.91% | 7.13% | 6.15% |
| **Equity total** | | | | **$38.554** | | | **100%** | **86.32%** |
| Cash (deployable, above $50 reserve) | | | | **$6.110** | — | — | — | **13.68%** |
| **Pool total** | | | | **$44.664** | | **-10.67% vs. $50 base** | | **100%** |

*Pool = equity + deployable cash. Total account $94.664 (pool + untouchable $50 reserve), confirmed via `get_portfolio`. **This is a mixed, dispersed session, not a uniform one** — a real change from the prior three sessions' broad, correlated red (see §1). The trader's own 09:37 ET run note logged pool at -10.70%; this read (four minutes later) shows -10.67%, essentially the same new-worst plateau, within normal intraday noise.

---

## Heat map summary

| Risk category | Level | Note |
|---|---|---|
| Correlation | 🟡 **Elevated but broken today** | First dispersed (non-uniform) session in four — NVDA/VTI/XLE up, VXUS/OMCL/GEHC down — a genuine, if possibly temporary, break from three straight days of uniform red |
| Sector concentration | 🟡 **Elevated** | Diversified core (VTI+VXUS) 54.56% of pool; XLE 11.09% of pool, 0.91pp from its tightened 12% ceiling |
| Geographic / currency | 🟢 **Low-moderate** | Unchanged — VXUS (26.49% of pool) is the only deliberate non-US exposure, unhedged FX by design |
| Interest rate sensitivity | 🟡 **One flag resolved, one still open** | Fed funds range **confirmed 4.00-4.25%** via primary source (federalreserve.gov) — resolves BW's own 12/15 flag; 10yr Treasury **still unresolved**, same single-source 5.01%/12-8 figure resurfacing with no newer corroborated read past 12/11's ~4.88-4.93% (now 5+ days stale) |
| Recession stress (modeled) | 🔴 **Severe** | Estimated incremental ~-29.0% pool drawdown on top of today's already-realized -10.67% — see §5 |
| Liquidity | 🟢 **Low** (all names) | Unchanged; OMCL remains the only name with meaningful spread risk, immaterial at this size |
| Single-stock / sizing risk | 🔴 **Severe, but a genuine two-way whipsaw today** | NVDA's confirmed-close buffer hit a record-tight 4.58% at yesterday's close, then recovered to ~8% on today's live bounce — the instability itself is the finding, not just the level (see §7) |
| OMCL bear-floor cushion | 🔴 **Severe — fourth straight compressing read, investigated this run, still no cause found** | 16.7%→14.09%→11.83%→~10.98%; two fresh dedicated searches this run found nothing structural |
| Valuation-gap risk (XLE) | 🔴 **Two live review mechanisms, second straight net-negative session** | -36.1% overvalued at base case (MS, 12/16), narrowing on price weakness; 0.91pp from its own tightened weight ceiling; now trading almost exactly at MS's own bull-case fair value |
| Tail risk (NVDA governance) | 🟡 **Unchanged, unfired** | Three-leg disqualifier still unfired; fresh search this run found only late-November compliance-measure coverage (pre-Congress-testimony), nothing dated 12/16 |
| Macro/rate catalyst | 🟢 **Improved — Fed funds confirmed** | 4.00-4.25% confirmed via primary source; MU's Thu 12/17 print (unheld, T-1) is tomorrow's real catalyst, not this book's mandate |
| Rebalancing discipline | 🟡 **Mixed, unresolved for a third day** | XLE still inside both gates, still not trimmed despite two consecutive net-negative sessions removing BR's stated "consistently gaining" rationale |

---

## 1. Correlation analysis between holdings

- **Today breaks the three-session pattern of uniform correlated red.** NVDA (+3.33%), VTI (+0.42%), and XLE (+0.18%) are up on the day; VXUS (-0.03%, essentially flat), OMCL (-0.76%), and GEHC (-0.55%) are down. This is a genuinely dispersed session — the first since the rate/duration-compression factor this desk and others named starting 12/14. One session of dispersion doesn't undo the underlying factor exposure (NVDA's rally itself is consistent with the same duration-sensitive mechanism easing, not a new, unrelated catalyst — no NVDA-specific news was found this run), but it is worth naming as a change, not silently folding into "still elevated" as if nothing changed.
- **NVDA's 6.85%-of-pool label continues to understate the book's real duration exposure** — the same factor that drove NVDA's rally today also shows up, more mutedly, in VTI's mega-cap-tech-weighted gain. This cuts both ways: it means the book's real factor concentration is higher than the position-weight numbers suggest, in both directions.
- **OMCL and GEHC moving together today (both down, both healthcare-tech) while VXUS also drifted down** is a weaker, more idiosyncratic pattern than the broad macro-day correlation of the last three sessions — consistent with ordinary dispersion, not a new common factor.

## 2. Sector concentration risk

| Sector | Holdings | % of equity | % of pool |
|---|---|---|---|
| Diversified broad equity (US + ex-US) | VTI, VXUS | **63.21%** | **54.56%** |
| Healthcare (two single names) | OMCL, GEHC | **16.01%** | **13.82%** |
| Energy (single name, commodity-cyclical) | XLE | **12.84%** | **11.09%** (0.91pp from its tightened 12% ceiling) |
| Semiconductors/AI (headline label) | NVDA | **7.93%** (real factor exposure materially higher — see §1) | **6.85%** |
| Cash (deployable, above reserve) | — | n/a | **13.68%** |

No sector breaches a hard concentration trigger today. XLE's single-name weight remains the tightest live number on a weight basis; NVDA's drawdown-gate buffer (§7) and OMCL's bear-floor cushion (top of report) are the two tightest numbers on a price basis — three different mechanisms, on three different positions, all close at once.

## 3. Geographic exposure and currency risk factors

Unchanged: VXUS (26.49% of pool / 30.69% of equity) remains the book's only deliberate non-US exposure, carrying unhedged developed/emerging-market currency risk as a structural feature. Everything else is USD-denominated and US-listed, with NVDA and GEHC carrying secondary, unmodeled indirect FX exposure through overseas revenue. No direct currency hedge exists anywhere in the book (equities-only, no-options toolbox); immaterial in dollar terms at this account size, flagged for mandate completeness.

## 4. Interest rate sensitivity — per position

| Position | Rate sensitivity | Why |
|---|---|---|
| **NVDA** | **Very high** | No dividend, long-duration growth cash flows, DCF fair value directly WACC-sensitive — the name with the narrowest live mechanical buffer (see §7). |
| **OMCL** | **High** | No dividend, small/mid-cap turnaround growth, high duration-equivalent exposure. |
| **VTI** | **Moderate-high** | Broad market but mega-cap-tech-weighted — a diluted dose of NVDA-style duration risk; today's +0.42% gain tracked NVDA's bounce. |
| **VXUS** | **Moderate** | More value-tilted on average; still equity-duration exposed, plus foreign local-rate regimes. |
| **XLE** | **Low-moderate, indirect** | ~3%+ yield lowers duration relative to growth names, but higher real rates also pressure global energy-demand expectations. |
| **GEHC** | **Low-moderate** | Profitable, dividend-paying medtech — the book's most rate-resilient holding, and still the book's only double-digit unrealized winner (+9.91%). |

**Data-quality flags — one resolved, one still open:**
1. **Fed funds target range: RESOLVED this run.** A direct primary-source pull (federalreserve.gov's 12/9 press release and implementation note) confirms the target range was raised 25bp to **4.00-4.25%**, with IORB set at 4.15% effective 12/10 — exactly the figure this book's state.md has carried since 12/9. This closes out the conflicting "3.75-4.00%" wire-report figure BW flagged on 12/15 as an aggregator/sourcing error, not a real policy discrepancy.
2. **10-year Treasury: still unresolved, now a fourth-plus consecutive cycle.** This run's dedicated search again surfaced only the same single-source aggregator (insiderfinance.io) figure of **5.01% on 12/8** — a half-point above the team's carried ~4.88-4.93% (as of 12/11, now 5+ days stale) — with no reconciliation possible from WebSearch alone. No desk has yet pulled Treasury.gov's own par-yield page or a broker quote directly, despite this being flagged as the needed fix for three straight reports. **This desk repeats the ask plainly: someone with a direct data pull (not WebSearch) should resolve this, because the team is currently modeling NVDA's and OMCL's rate sensitivity against a number nobody has independently confirmed in over a week.**

## 5. Recession stress test — estimated drawdown

Desk-judgment stress scenario (unchanged methodology/assumptions from 12/14), applied to today's values:

| Position | Current value | Stress drawdown (desk estimate) | Stressed value | Stressed $ loss |
|---|---|---|---|---|
| NVDA | $3.058 | -45% | $1.682 | -$1.376 |
| VTI | $12.537 | -32% | $8.525 | -$4.012 |
| VXUS | $11.831 | -30% | $8.282 | -$3.549 |
| OMCL | $3.425 | -42% | $1.987 | -$1.438 |
| XLE | $4.952 | -40% (MS's own bear case is already -66.9% on valuation grounds alone) | $2.971 | -$1.981 |
| GEHC | $2.748 | -22% | $2.144 | -$0.604 |
| **Equity total** | **$38.554** | | **$25.589** | **-$12.965** |

Stressed pool = $25.589 (equity) + $6.110 (cash) = **$31.699**, vs. today's $44.664 pool — an **incremental -29.0%** drawdown from here, or **-36.6% cumulative from the $50 base** once today's already-realized -10.67% is included. Essentially unchanged in methodology from 12/14; the dollar amounts shift slightly session to session purely because the starting point moves. The book still holds zero recession-specific hedge (no defensive/low-beta sleeve, no options, no short exposure).

## 6. Liquidity risk rating

Unchanged: all six names rate **low risk** except **OMCL (moderate)** — small/mid-cap, wider potential spreads in stress, still immaterial at this book's dollar scale ($2.75-$12.54 per position).

## 7. Single stock risk and position sizing recommendations

- **NVDA's drawdown-gate buffer just produced the sharpest whipsaw this book has seen on this mechanism: a record-tight 4.58% confirmed-close buffer (12/15's official close, $119.22) followed within 24 hours by a +3.33% intraday bounce to $123.19, pushing the live buffer back out to ~8.07%.** The gate fires on a *confirmed close* below $114.00, not a live tick — so the number that actually matters is whatever tonight's close prints, and today's relief does not retroactively un-happen yesterday's record-tight confirmed reading. **The real lesson here is volatility, not direction: this buffer moved by more than 3.5 percentage points in a single session, in a mechanism with a historically thin margin to begin with. A single bad afternoon can undo today's recovery just as fast as today undid yesterday's scare.** No trim, no add — sizing-wise NVDA is at target — but the team should stop treating any one day's reading, in either direction, as settled until the close actually prints.
- **OMCL's cushion to MS's $29.0 bear floor compressed to ~10.98% this run (from this morning's 10.55%, a marginal intraday improvement, but still deep inside a four-session compression trend from 16.7% on 12/14).** This desk ran the dedicated investigation it recommended last cycle (two fresh, targeted WebSearches) and found **no structural cause** — the move remains pure price drift. That is itself the finding worth repeating: a four-session, ~6-point compression with zero explanation is not obviously "fine," and continuing to wave it through as "not yet breached" without an explanation is exactly the kind of complacency this persona exists to flag.
- **Recommendation, unchanged in substance: do not add to NVDA, OMCL, or growth-tilted VTI exposure while rule 6a's pause stands.** The "undervalued per MS" rationale for either NVDA or OMCL is in direct tension with a drawdown gate that produced a record-tight confirmed reading within the last 24 hours and a bear-floor cushion that has compressed in four straight reads with no known cause.
- **XLE's second consecutive net-negative session (-0.96%, worse than yesterday's -0.70%) removes BR's stated rationale for deferring a trim even further.** This desk repeats, for a fourth consecutive report, that BR's own 12/14 band-tightening plus two straight days of negative price action makes the case for an actual partial trim stronger, not weaker, each day it is deferred.

## 8. Tail risk scenarios with probability estimates (desk judgment, not statistical)

| Scenario | Probability estimate | Severity if it fires |
|---|---|---|
| NVDA's drawdown gate fires on tonight's confirmed close | **Moderate (~15-25%)**, down from yesterday's "elevated 45-55%" because today's live price sits ~8% above $114 — but this number is unusually unstable given the 3.5pp single-session swing already observed; a reversal of today's bounce could push it back toward "elevated" before the close prints | Fires the mandatory NVDA review at the next run — a forced decision point, not an automatic sell, but the book's most significant single mechanical event to date if it happens |
| OMCL's $29.00 bear floor is breached on continued unexplained price drift | **Moderate (~20-25%)**, raised from BW's 12/15 "~15-20%" given a fourth consecutive compressing read with a dedicated investigation this run turning up nothing | Would be a pure price-action breach with no confirmed fundamental trigger — a genuinely awkward case for the team's "no fresh catalyst, no trade" discipline, since the catalyst may simply not be findable via WebSearch |
| XLE's weight ceiling fires on price action alone | **~15-20%**, eased slightly as the position's own net-negative drift this week has pulled its pool weight down, not because the underlying valuation gap narrowed on fundamentals | Forces a mandatory review of trimming XLE toward 10-11%, while its separate valuation-review gate remains unresolved |
| XLE's valuation gap converges toward MS's fair value (~$36.7) via a Hormuz/Brent de-escalation | **Moderate (~25-35%)**, unchanged — no fresher Brent data found this run (search hit the same wall, best reference an undated/loosely-dated ~$85.30 figure) | XLE drawdown of roughly -36% from today's price if it converges to base case |
| NVDA governance tail (a credible national-security finding, or a fresh board action limiting Huang's authority) | **Low (~5-10%)**, unchanged | Severe, single-name; has fired once before (11/12) and the book absorbed it without a forced sale |
| Broad recession realized within 12 months | **Elevated vs. a normal year, not base case** | See §5 (~-29.0% incremental pool drawdown) |

## 9. Hedging strategies to reduce the top 3 risks (equities-only toolbox — no options available)

**Top 3 risks, ranked this run:** (1) OMCL's four-session, unexplained bear-floor cushion compression; (2) NVDA's drawdown-gate whipsaw (record-tight confirmed reading, then a sharp intraday recovery) — a volatility problem as much as a level problem; (3) XLE's stacked gates plus a second consecutive net-negative session.

1. **OMCL's cushion compression:** no price-side hedge lever exists without options. The only real lever left is informational: this desk has now done the dedicated search twice (12/15 recommendation, executed 12/16) and found nothing both times. The team should treat a fifth consecutive compressing read with still-no-cause as a reason to question whether WebSearch alone is capable of surfacing a genuine structural break here at all — not just repeat the search mechanically.
2. **NVDA buffer risk:** no purchase-side lever exists without options. The actionable item is procedural, repeated with more urgency: treat the *confirmed close*, not the live tick, as the only number that resolves this gate, and don't let a green intraday session reset the team's attention after a record-tight confirmed reading the day before. Sizing discipline (no adds under rule 6a/20) remains the only structural lever, already in force.
3. **XLE's stacked-gate risk, now on its second straight negative session:** since this book cannot short or buy puts on XLE, the only real lever is pre-emptive sizing. This desk repeats — for a fourth consecutive report — that BR's own tightening plus two days of negative price action makes the case for a partial trim stronger each day it's deferred.
4. **Standing, unresolved for the Nth cycle: the defensive/low-beta hedge sleeve remains unbuilt.** GEHC's eventual trim proceeds and any future XLE trim remain the named funding source. This gap persists at genuine cost every day the book sits with zero hedge against a now-confirmed ~-10.7% all-time pool drawdown.

## 10. Rebalancing suggestions with allocation percentages

| Position | Current (% pool) | Target / band (per BR) | Gap | Rationale |
|---|---|---|---|---|
| VTI | 28.07% | 26% ± 5pp | +2.07pp | In-band; no change |
| VXUS | 26.49% | 27% ± 5pp; preferred recipient of next core dollar | -0.51pp | In-band |
| NVDA | 6.85% | 7% target / 10.5% trim-review / 12% ceiling | -0.15pp | Essentially on target by weight; the live risk is the drawdown gate (§7), not weight |
| **XLE** | **11.09%** | **10.5% target / 12% ceiling (tightened 12/14)** | **+0.59pp over target, 0.91pp from ceiling** | **Unchanged recommendation: a partial trim is overdue given two consecutive net-negative sessions** |
| GEHC | 6.15% | 4% target / 7.5% trim-review / 9% ceiling | +2.15pp | 1.35pp from its own trim-review line; watch |
| OMCL | 7.67% | 10% target, DCA-gated | -2.33pp | By design; do not add ahead of the DCA gate (pool needs ≥$52.50, currently $44.664, ~$7.84 away) |
| Cash | 13.68% | 15.5% target | -1.82pp | Below target; funding source for the still-unbuilt defensive sleeve once any gate fires |

**Bottom line:** no mechanical gate fired this run, so this remains a HOLD book with no forced action. But two things deserve equal billing in how the team reads "nothing fired": NVDA's drawdown gate produced its most volatile reading yet (record-tight, then a sharp bounce) within a single day, and OMCL's bear-floor cushion keeps compressing with a now-confirmed absence of any findable cause. Neither is a reason to act today under this book's own discipline — but "the gate hasn't fired" should not be read as "nothing has changed" for either name.

---
*BW Risk Assessment — Bridgewater-style radical-transparency desk. Research only; this desk never places, modifies, or cancels trades. Sources this run (WebSearch): "10 year treasury yield today December 16 2026"; "Federal Reserve funds rate target range December 2026 FOMC statement 4.00-4.25" (confirmed via federalreserve.gov primary source); "NVIDIA Jensen Huang national security export controls news December 16 2026"; "Brent crude oil price December 16 2026"; "Omnicell OMCL stock news December 2026"; "Omnicell contract loss guidance cut analyst December 2026" (extended). Internal: Robinhood `get_portfolio`/`get_equity_positions`/`get_equity_quotes` (account 424593861, ground truth, this run); trading-experiment/state.md (trader's own 09:37 ET and 08:4x ET run notes, cross-checked); analysts/br-portfolio-builder.md (12/15 ~15:13 ET), gs-stock-screener.md, jpm-earnings-analyzer.md, ms-dcf-valuation.md (all 12/16, freshest on disk). Past reports: `git log -p -- trading-experiment/analysts/bw-risk-assessment.md`.*
