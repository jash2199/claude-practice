# BR Portfolio Builder — Investment Policy Report

**Date: 2026-12-04 (Friday, regular session), ~15:12 ET** (verified via `TZ=America/New_York date`). Persona file re-read fresh this run — no edits by Jash since the last cycle; mandate, format, and stance unchanged. Prior report: 2026-12-03 ~15:12 ET. Figures below use the trader's own 2026-12-04 ~14:37 ET `get_portfolio`-derived state.md entry (the freshest on file, live regular session, seventh run of the day), cross-checked against BW's 13:42 ET report (risk grade **C**, up from yesterday's D-), GS's 14:50 ET report, MS's 09:14 ET report, and JPM's 08:15 ET report. *Per house rule, this desk does not have direct Robinhood access — figures below are relayed, not independently pulled.*

---

## TOP OF REPORT — single biggest gap vs. policy

**GEHC remains the single biggest *live* gap between this desk's recommended allocation and the trader's actual book, for the fourteenth consecutive report — now 6.44% of pool vs. a 4% target (+2.44pp) — with its drift-trim trigger sitting only ~1.06pp under the 7.5%-of-pool line**, tighter than yesterday's ~1.21pp band and the closest this gate has ever sat without actually firing. Still the single most overdue live mechanical gate on the book. **Instruction stands, unchanged for the fourteenth consecutive report: the next run where GEHC's pool weight crosses 7.5% executes the pre-committed trim back to the 6% band-midpoint, proceeds split toward (1) a new defensive hedge sleeve and (2) OMCL's DCA gate — not to NVDA or further GEHC — without waiting for a further report from this desk.**

**Second — today's AI-capex demand-scare (NVDA -7.48% vs. 12/3's close, -30.84% unrealized, this book's largest paper loss by a wide margin) is exactly the risk this desk's diversification design exists to absorb, and it is absorbing it cleanly.** OMCL (+2.97%) and GEHC (+1.20%) both held a green session through the same hours NVDA bled — the same healthcare-decoupling pattern validated 11/24 and repeatedly since. NVDA's own weight *fell* to 7.31% of pool (essentially at this desk's 7% target, ~3.19pp from the 10.5% trim-review line) purely because the position lost value, not because of any sizing action — a reminder that today's move is derisking the single-name concentration risk this desk has flagged all year, not adding to it. No allocation change follows from a price move alone.

**Third — the WEF's own newest dated material (its September 2026 Chief Economists' Outlook, released 2026-09-22, found via a fresh search this run — supersedes the January 2026 edition this desk had been carrying for lack of anything newer) independently corroborates today's exact news event.** 42% of surveyed chief economists already flagged AI/data-center **overinvestment** as a risk months before OpenAI's revenue-run-rate stall became today's headline, and 97% named geopolitical conflict and 58% named asset-price corrections as likely sources of uncertainty over the next year — a striking macro-level preview of precisely the kind of single-theme demand-scare now hitting NVDA, AVGO, ORCL, and AMD together. This reinforces, rather than changes, this desk's standing view: keep the NVDA target capped at 7% on structural/thematic grounds, not just governance ones, and keep the satellite sleeve diversified across sectors (energy, healthcare-device, healthcare-tech) that do not all move on the same AI-capex factor. See Macro section below for the full update.

**Fourth — XLE's ceiling discipline remains clean and un-fired.** XLE sits at 11.51% of pool, ~1.49pp under this desk's 13% ceiling (essentially flat vs. yesterday's 11.49%/~1.51pp) despite GS's independent note that Brent is now tracking closer to MS's ~$96 lower reference than GS's own $105 Q4 call for a second straight cycle — a valuation headwind, not a sizing trigger. No action today; reiterating the standing instruction: when the 13% line fires, trim to the 10-11% band, proceeds first to the deployable-cash shortfall, then to OMCL's DCA gate.

---

## Asset allocation table (target vs. live actual, pool basis)

Pool value: **≈$47.313** (base $50, ≈-$2.687 accumulated loss, **-5.374%** — per the trader's 2026-12-04 ~14:37 ET `get_portfolio` read, this run's freshest, seventh run of the day). Total account ≈$97.313 (pool + untouchable ~$50 reserve). Deployable cash $6.10 (**12.89% of pool**).

| Category | Ticker | Role | Target % (pool) | Actual % (pool) | Gap (pp) | Actual $ (approx.) |
|---|---|---|---|---|---|---|
| **Core** | VTI | US broad-market beta | 26% | 27.97% | +1.97 | ~$13.23 |
| **Core** | VXUS | Ex-US diversification | 27% | 26.33% | −0.67 | ~$12.46 |
| **Satellite** | NVDA | AI/semis conviction (7% target, 12% ceiling / 10.5% trim trigger) | 7% | 7.31% | +0.31 (in-band, trigger ~3.19pp away) | ~$3.46 |
| **Satellite** | XLE | Energy / geopolitical supply-shock hedge (13% ceiling, ~1.49pp away) | 12% | 11.51% | −0.49 | ~$5.45 |
| **Satellite** | GEHC | Healthcare-tech value (±5pp band; 7.5%/+3.5pp trim trigger, **~1.06pp away — the closest live gate on the book, tightest ever**) | 4% | 6.44% | **+2.44 (the actionable gap)** | ~$3.05 |
| **Satellite** | OMCL | Deepest-discount healthcare tech | 10% | 7.57% (DCA-gated by design, rule 18) | −2.43 | ~$3.58 |
| **Reserve** | Cash | GEHC trim buffer, XLE trim buffer, OMCL DCA gate, NVDA reserve | 14% | 12.89% | −1.11 | ~$6.10 |

No position breaches a hard mechanical trigger today. GEHC's +2.44pp remains the largest gap and the closest live gate by distance-to-trigger (~1.06pp of headroom left, its tightest reading on record). NVDA+OMCL combined ~14.88% of pool / ~17.07% of equity — clean against both the 25% hard concentration trigger (~10.12pp buffer) and the 20% soft early-warning line (~5.12pp buffer). **Standing instruction unchanged: the next incremental core dollar still routes to VXUS, not pro-rata, per the 10/19 AI/semis core-tilt policy.**

---

## Core holdings

- **VTI (core, 26% target)** — At 27.97% (+1.97pp), modestly overweight, inside the 5pp band, essentially unchanged vs. yesterday's 28.06% as today's broad market softness (-1.21% vs 12/3's close) kept pace with the pool's own contraction. No change to target. Rule 6a's rate-shock pause stays live on new core adds — carried forward unverified again this cycle, same chronic same-day dateline wall every desk hits on rate prints.
- **VXUS (core, 27% target)** — At 26.33% (−0.67pp), modestly underweight, inside band. Remains the designated recipient of the next incremental core dollar. No fresher FOMC-odds data located this cycle; the lean-toward-VXUS logic stands on the same unchanged read.

## Satellite holdings

- **NVDA (satellite, 7% target, ±5pp band, 12% ceiling, 10.5%/+3.5pp trim trigger)** — Actual 7.31% of pool / 8.39% of equity, **-30.84% unrealized** vs. $201.40 avg cost basis — still this book's deepest paper loss by a wide margin, deepened today on the OpenAI-revenue-stall-driven, sector-wide AI-capex demand scare (also hitting AVGO/ORCL/AMD/MRVL/ALAB per GS's dedicated search). Buffer to the 10.5% line widened to ~3.19pp purely because the position has fallen, not because risk has fallen — this desk does not read a price decline as a reason to loosen the target. The 7% target still moves only on the two-part governance bar (confirmed national-security/trade-secret finding **or** board action limiting Huang's authority) — today's demand-side selloff, like the DOJ-subpoena and Senate-testimony headlines before it, does not meet that bar.
- **XLE (satellite, 12% target, 13% ceiling)** — Actual 11.51% (in-band, modestly underweight to target and to the ceiling). MS's model and GS's fresh Brent read both continue to lean toward the lower, less-favorable oil reference. Not recommending a trim today — the position sits below both its target and its ceiling. +8.89% unrealized vs. $57.62 avg cost, the book's best risk-adjusted winner by a wide margin and, not incidentally, one of the two names decoupling cleanly from today's AI-specific shock.
- **GEHC (satellite, 4% target, ±5pp band, 9% ceiling)** — Actual 6.44% (+2.44pp), this book's best winner by unrealized return (+22-23% per BW's 13:40 ET pull). **Pre-committed trim action stands: if/when the 7.5%/+3.5pp line fires (currently ~1.06pp away, the tightest reading yet), trim back to the 6% band-midpoint**, proceeds split toward (1) a new defensive/low-beta hedge sleeve and (2) OMCL's DCA gate. Fourteenth straight report naming this as the single most overdue live mechanical gate on the book.
- **OMCL (satellite, 10% target)** — Actual 7.57% (DCA-gate-designed underweight), trading comfortably above MS's rebuilt $29.0 bear floor (MS's 09:14 ET rebuild, off a dated 12/1 Piper Sandler bookings-guidance trim — a re-anchoring, not a new structural break) and up +2.97% vs. 12/3's close, decoupling from NVDA's slide same as GEHC. The DCA gate (rule 18) continues to correctly block any new capital: pool net-negative -5.37%, ~$5.19 short of the +$2.50 accumulated-profit threshold. No trim, no add — governed by the trader's own structural-break framework, not this desk's allocation bands.

---

## Expected annual return range

At current target weights (53% core / 33% satellite / 14% cash by target basis, unchanged), blended expected return **~8-12% annualized**, unchanged from every report this quarter. The pending GEHC trim-and-hedge plan is a risk-management addition, not a target-weight change, and does not move this range.

## Expected maximum drawdown (bad-year scenario)

Unchanged methodology: with ~33% of the book in four single-sector/single-name satellites at target (NVDA 7%, GEHC 4%, XLE 12% energy, OMCL 10% healthcare-device) against a 53% diversified-ETF core, this desk's standing bad-year drawdown estimate is **-25% to -35% peak-to-trough**, driven mainly by the satellite sleeve's concentration rather than the core. The book's actual worst-ever reading to date (-9.58% pool, 11/20) remains well inside this band. Today's -5.37% — the deepest single-day read since 11/20, driven almost entirely by NVDA's AI-capex-scare slide — is itself a live, small-scale instance of exactly the diversification dynamic this estimate assumes: a single-factor shock hit one satellite hard while two others (OMCL, GEHC) traded green the same session, which is the structural reason the blended bad-year number sits meaningfully below NVDA's own standalone drawdown profile.

## Rebalancing schedule and trigger rules

Unchanged from the standing framework: every position carries a falsifiable, pre-committed trigger (NVDA 10.5%/12%, XLE 13%, GEHC 7.5%/9%, OMCL's rule-18 DCA gate, NVDA+OMCL combined 20%/25%) rather than a calendar-based rebalance — this book rebalances on breach, not on schedule, per rule 7's validated "falsifiable trigger + hard time-box" design. No new triggers proposed this cycle; GEHC (7.5%, ~1.06pp away) remains by far the closest live gate, with XLE (13%, ~1.49pp away) a distant second.

## Tax efficiency strategy (taxable account)

Unchanged: this is a cash (non-margin) taxable account holding fractional shares under $100 total — realistically no tax-loss harvesting is worth the complexity at this size (round-trip costs and FIFO-lot tracking overhead would exceed any harvestable benefit on sub-dollar unrealized losses). The standing policy remains **buy-and-hold with rule-based trims only**, which minimizes turnover and keeps any eventual gains long-term-eligible as the book ages past one-year holding periods (VTI/VXUS/GEHC/XLE are all now past or approaching the one-year mark from their original entries; NVDA and OMCL are not).

## Dollar-cost-averaging plan for redeploying profits

Unchanged priority order, reaffirmed this cycle: (1) VXUS gets the next incremental **core** dollar per the 10/19 tilt policy; (2) OMCL's rule-18 DCA gate reopens new OMCL capital only once the pool is accumulated-profit-positive by +$2.50 — not close today (pool is -$2.687, so the pool needs to move roughly $5.19 in OMCL's favor net of everything else before this gate even becomes reachable); (3) GEHC's eventual trim proceeds are earmarked for a new defensive/low-beta hedge sleeve first, OMCL second, per the standing split. No change to this ordering.

## Areas to consider per recent WEF / macro-policy discussion

**Update this cycle: this desk located the WEF's September 2026 Chief Economists' Outlook (released 2026-09-22, survey fielded Aug 4-20, 2026)** — a materially fresher primary source than the January 2026 Global Risks Report this desk had been carrying for lack of anything newer, and still the newest edition found (no December 2026 or Davos-2027-preview material exists yet; the next edition is not expected before mid-January 2027). Several of its findings bear directly on this book's live exposures, and one of them previews today's exact news event almost to the letter:

- **42% of surveyed chief economists already flagged AI/data-center overinvestment as a risk** in a survey fielded in August — four months before OpenAI's revenue-run-rate stall (flat near $50B annualized vs. internal forecasts, confirmed today via WSJ/CNBC/GuruFocus reporting) triggered today's sector-wide AI-capex demand scare across NVDA, AVGO, ORCL, AMD, MRVL, and ALAB. This is a structural, survey-validated risk factor for the AI/semis trade, not a one-day event — it directly supports this desk's standing policy of capping NVDA at a 7% target rather than letting conviction drift upward on strong individual prints, and of keeping the satellite sleeve split across sectors (energy, two distinct healthcare names) that do not share the AI-capex factor.
- **97% of chief economists name geopolitical conflict, and 58% name asset-price corrections, as likely sources of uncertainty over the next 12 months** — both bear on this book's concentrated AI/semis and energy satellites specifically, reinforcing (not changing) the case for the GEHC-trim-funds-a-hedge-sleeve plan already on the books as the mechanism to build the one asset class (a genuine non-equity or low-beta hedge) this book still entirely lacks, as BW has repeatedly flagged.
- **A majority (56%) of chief economists now expect the global outlook to stabilize or improve, a sharp reversal from May's 89% expecting deterioration** — directionally supportive of this book's broad-market core sleeves (VTI/VXUS), consistent with no change recommended there, though Bernama's own reporting notes confidence in that stabilization holding is limited.
- **Fiscal support is fading as a resilience source**: 69% of economists credited government spending for the 2020-era resilience, but only 28% expect it to play that role over the next 12 months — a slow-moving structural headwind for broad beta that this desk notes but does not act on; it is a multi-quarter theme, not a trigger.
- **Inflation expectations have eased sharply** (50% now expect global inflation to rise, down from 94% four months earlier) — a tailwind for the rate-sensitive side of this book (NVDA, OMCL) if it holds, though this desk flags it as directionally favorable rather than a reason to loosen any existing cap.

Sources: [Chief Economists' Outlook: September 2026 (WEF)](https://www.weforum.org/publications/chief-economists-outlook-september-2026/) · [Global economy stabilizes but less fiscal breathing room and rising costs threaten growth (WEF)](https://www.weforum.org/stories/geo-economics-and-politics/global-economy-stabilizes-but-less-fiscal-breathing-room-and-rising-costs-threaten-growth/) · [WEF's Chief Economists expect global economy to stabilise (WAM)](https://www.wam.ae/en/article/17ft73c-wefs-chief-economists-expect-global-economy) · [WEF Chief Economists see global economy stabilising but risks remain (People Matters)](https://sea.peoplemattersglobal.com/news/economy-policy/wef-chief-economists-see-global-economy-stabilising-but-risks-remain-52254) · [Global Risks Report 2026 (WEF, January 2026, carried forward for the geoeconomic-confrontation framing)](https://www.weforum.org/press/2026/01/global-risks-report-2026-geopolitical-and-economic-risks-rise-in-new-age-of-competition/)

---

## One-page investment policy statement (for the trader to follow)

1. **Targets (pool basis):** VTI 26% / VXUS 27% / NVDA 7% / XLE 12% / GEHC 4% / OMCL 10% / Cash 14%. Next incremental core dollar → VXUS.
2. **Hard gates, none fired today:** NVDA 10.5% trim-review / 12% ceiling; XLE 13% ceiling (trim to 10-11% on fire); GEHC 7.5% trim-review / 9% ceiling (trim to 6% on fire, proceeds to hedge sleeve + OMCL DCA gate); NVDA+OMCL combined 20% soft / 25% hard; OMCL rule-18 DCA gate (+$2.50 pool profit to reopen).
3. **GEHC is the live watch item (~1.06pp from its gate, the tightest reading yet) — act on the trigger, not the news, when it fires.**
4. **Governance disqualifier for NVDA (unchanged two-part bar): a confirmed national-security/trade-secret-compromise finding, OR a board action limiting Huang's authority.** Today's AI-capex demand scare is a sector-wide valuation/sentiment event, not a governance event, and does not meet this bar — it is, if anything, a live demonstration of why the 7% cap and multi-sector satellite design exist.
5. **OMCL's bear floor was rebuilt lower (now $29.0) off a dated structural fact (Piper Sandler's bookings-guidance trim), and the live price trades comfortably above it. No trim, no add, until a fresh structural cause is found.**
6. **No stop-loss mandated. Equities/ETFs only. Capital discipline: never exceed $50 base + accumulated profits.**
7. **This desk judges the book against this policy, not the news cycle — the news cycle is the other four desks' job.**
