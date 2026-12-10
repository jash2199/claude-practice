# BR Portfolio Builder — Investment Policy Report

**Date: 2026-12-10 (Thursday, regular session), ~15:13 ET** (verified via `TZ=America/New_York date`). Persona file re-read fresh this run — no edits by Jash since the last cycle; mandate, format, and stance unchanged. Prior report: 2026-12-09 ~15:15 ET (24 hours stale — a full day was skipped). Figures below use the trader's own 2026-12-10 ~14:37 ET `get_portfolio`-derived state.md entry (the freshest on file, seventh run of the day), cross-checked against BW's 13:45 ET report (risk grade **D-**, downgraded from D), GS's 14:50 ET report, MS's ~09:1x ET report, and JPM's 08:14 ET report. *Per house rule, this desk does not have direct Robinhood access — figures below are relayed, not independently pulled.*

---

## TOP OF REPORT — single biggest gap vs. policy

**GEHC remains the single biggest *actionable* gap between this desk's recommended allocation and the trader's actual book — now 6.20% of pool vs. a 4% target (+2.20pp), with the drift-trim trigger ~1.30pp under the 7.5%-of-pool line** — essentially flat vs. yesterday's ~1.24pp band; GEHC eased further today (-3.29%) in a broad, whole-book selloff, so the gap is easing from price action, not closing on the trigger. **Instruction stands, unchanged: the next run where GEHC's pool weight crosses 7.5% executes the pre-committed trim back to the 6% band-midpoint, proceeds split toward (1) a new defensive hedge sleeve and (2) OMCL's DCA gate — not to NVDA or further GEHC — without waiting for a further report from this desk.**

**Second — BW's drawdown-review-gate ask, this run's one actionable policy decision, resolved here.** BW's 13:45 ET report (risk grade downgraded to D-) asks this desk to extend a GEHC-style falsifiable review gate to NVDA and OMCL, both now running larger unrealized losses (-37.07% / -33.28%) than GEHC's drift-trim design was ever built to absorb, arguing "no analogous discipline exists for OMCL or NVDA." This desk's read, split by name, because the two aren't actually in the same position: **(1) OMCL already has a materially equivalent mechanism** — MS's rebuilt $29.0/share bear-case floor, re-tested on ten-plus occasions across this book's history, each time forcing a mandatory full 5-analyst structural-break review rather than defaulting to silence. That already satisfies the actual design goal BW is asking for (a falsifiable trigger that forces review, not an automatic sell) — it's priced on an absolute level rather than a weight band, but it functions identically. No new OMCL mechanism needed; BW's framing is slightly stale on this name. **(2) NVDA genuinely lacks the equivalent, and this is a real, newly-identified gap.** NVDA's two existing triggers (18-20% single-name weight, 25% combined NVDA+OMCL weight) govern concentration, not drawdown — a position can sit at a stable ~7% weight indefinitely while bleeding value with no stated review point at all. **This desk adopts BW's ask for NVDA: a new drawdown-review gate — if NVDA prints a confirmed close ≥10% below today's ~$126.70 level (i.e., below ~$114.00, which would put unrealized loss at roughly -43% vs. the $201.40 avg cost), that fires a mandatory review at the next scheduled run**, mirroring the exact "forced decision point, not automatic sell" design already validated on every other trigger in this book (rule 7) — weighing MS's live DCF gap, the governance-disqualifier status (still unfired as of this run, per BW/GS), and whether the move reflects a new fact versus continued multiple compression. This is a sizing/discipline addition, not a change to this desk's view on NVDA's investment case, which is unchanged. **Recommend formalizing this gate into state.md's standing-rules section at the next trading run.**

**Third — the live, unresolved headline risk (Huang's classified House Intelligence Committee hearing today) is logged, not traded.** A dedicated WebSearch this run confirms the hearing was scheduled for today per reporting through 12/4 (Chairman Crawford's panel, closed-door, no public transcript), consistent with BW's and the trader's own same-day sourcing — but no outcome has been reported yet as of this run. This is exactly the "no same-minute decision" case rules 1-3 already cover, and the two-part governance disqualifier (confirmed national-security finding, or board action against Huang) remains unfired. No allocation change from this item alone.

**Fourth — XLE's ceiling discipline remains clean and un-fired.** XLE sits at 11.73% of pool, ~1.27pp under this desk's 13% ceiling, essentially flat vs. yesterday's 11.63%, still the book's best performer on a risk-adjusted basis even as it gave back some ground today with the broad tape. No action; standing instruction unchanged.

---

## Asset allocation table (target vs. live actual, pool basis)

Pool value: **≈$45.729** (base $50, ≈-$4.271 accumulated loss, **-8.54%** — per the trader's 2026-12-10 ~14:37 ET `get_portfolio` read, this run's freshest, seventh run of the day). Total account ≈$95.729 (pool + untouchable ~$50 reserve). Deployable cash $6.11 (**13.36% of pool**).

| Category | Ticker | Role | Target % (pool) | Actual % (pool) | Gap (pp) | Actual $ (approx.) |
|---|---|---|---|---|---|---|
| **Core** | VTI | US broad-market beta | 26% | 28.05% | +2.05 | ~$12.83 |
| **Core** | VXUS | Ex-US diversification | 27% | 26.53% | −0.47 | ~$12.13 |
| **Satellite** | NVDA | AI/semis conviction (7% target, 12% ceiling / 10.5% trim trigger; **new: drawdown-review gate at a confirmed close below ~$114.00**) | 7% | 6.88% | −0.12 (essentially on target) | ~$3.15 |
| **Satellite** | XLE | Energy / geopolitical supply-shock hedge (13% ceiling, ~1.27pp away) | 12% | 11.73% | −0.27 | ~$5.36 |
| **Satellite** | GEHC | Healthcare-tech value (±5pp band; 7.5%/+3.5pp trim trigger, **~1.30pp away — closest live gate on the book**) | 4% | 6.20% | **+2.20 (the actionable gap)** | ~$2.84 |
| **Satellite** | OMCL | Deepest-discount healthcare tech (bear floor $29.0, ~8.12% cushion — this desk's answer to BW's ask) | 10% | 7.30% (DCA-gated by design, rule 18) | −2.70 | ~$3.34 |
| **Reserve** | Cash | GEHC trim buffer, XLE trim buffer, OMCL DCA gate, NVDA reserve | 14% | 13.36% | −0.64 | ~$6.11 |

No position breaches a hard mechanical trigger today, despite every single held name trading red simultaneously (per BW's correlated-selloff finding) — exactly the stress case this allocation is designed to survive without forced action. GEHC's +2.20pp remains the largest target-gap and closest live gate (~1.30pp of headroom left). NVDA+OMCL combined ~14.18% of pool / ~16.37% of equity — clean against both the 25% hard concentration trigger (~10.82pp buffer) and the 20% soft early-warning line (~5.82pp buffer). **Standing instruction unchanged: the next incremental core dollar still routes to VXUS, not pro-rata, per the 10/19 AI/semis core-tilt policy.**

---

## Core holdings

- **VTI (core, 26% target)** — At 28.05% (+2.05pp), modestly overweight, inside the 5pp band. No change to target. Rule 6a's rate-shock pause (10yr still well above the 4.75% threshold per yesterday's post-FOMC read) continues to govern new core adds.
- **VXUS (core, 27% target)** — At 26.53% (−0.47pp), modestly underweight, inside band. Remains the designated recipient of the next incremental core dollar.

## Satellite holdings

- **NVDA (satellite, 7% target, ±5pp band, 12% ceiling, 10.5%/+3.5pp trim trigger, new drawdown-review gate below ~$114.00)** — Actual 6.88% of pool / 7.94% of equity, **-37.07% unrealized** vs. $201.40 avg cost — this book's deepest paper loss by a wide margin, now compounded by a live, unresolved classified-hearing catalyst. The two-part governance disqualifier remains unfired. No trim, no add recommended today; the new drawdown gate above is this desk's structural answer to the sizing gap BW correctly identified, not a pre-judgment of the hearing's outcome.
- **XLE (satellite, 12% target, 13% ceiling)** — Actual 11.73% (in-band). Unrealized unchanged in direction (still the book's best risk-adjusted holding per the latest analyst reads). No action.
- **GEHC (satellite, 4% target, ±5pp band, 9% ceiling)** — Actual 6.20% (+2.20pp), still this book's best winner by unrealized return (+13.37%). **Pre-committed trim action stands: if/when the 7.5%/+3.5pp line fires (currently ~1.30pp away), trim back to the 6% band-midpoint**, proceeds split toward (1) a new defensive/low-beta hedge sleeve and (2) OMCL's DCA gate.
- **OMCL (satellite, 10% target)** — Actual 7.30% (DCA-gate-designed underweight), trading at $31.355, **-33.28% unrealized**, cushion to MS's rebuilt $29.0 bear floor ~8.12% — narrowing but not breached. The DCA gate (rule 18) continues to correctly block any new capital: pool net-negative -8.54%, further from the +$2.50 accumulated-profit threshold than yesterday. No trim, no add — governed by the trader's own structural-break framework, which this desk views (per the TOP-OF-REPORT discussion) as already functionally equivalent to the drawdown gate BW is asking for.

---

## Expected annual return range

At current target weights (53% core / 33% satellite / 14% cash by target basis, unchanged), blended expected return **~8-12% annualized**, unchanged from every report this quarter. A one-day, whole-book correlated selloff (today's -8.54% pool reading, the deepest single-day move since the 12/8-9 FOMC collision) is a near-term volatility event, not a change to the underlying long-run return assumptions for any held asset class.

## Expected maximum drawdown (bad-year scenario)

Unchanged methodology: with ~33% of the book in four single-sector/single-name satellites at target (NVDA 7%, GEHC 4%, XLE 12% energy, OMCL 10% healthcare-device) against a 53% diversified-ETF core, this desk's standing bad-year drawdown estimate is **-25% to -35% peak-to-trough** at the *pool* level. The pool's actual worst-ever reading to date (-9.58%, 11/20) remains well inside this band, and today's -8.54% is close behind it but still inside. **Worth flagging explicitly this run, prompted by BW's report: at the *single-name* level, NVDA (-37.07%) and OMCL (-33.28%) have each individually breached this desk's -25%/-35% pool-level bad-year band on their own, something the pool-level framing can understate** — this is precisely why BW's ask (and this desk's new NVDA gate) matters: single-name drawdown and pool-level drawdown are different risks, and this book's existing stress estimate speaks mainly to the latter.

## Rebalancing schedule and trigger rules

Unchanged framework, one addition this run: every position carries a falsifiable, pre-committed trigger rather than a calendar-based rebalance — this book rebalances on breach, not on schedule (rule 7). Triggers now on file: NVDA 10.5%/12% weight + **new: drawdown-review gate (confirmed close below ~$114.00)**; XLE 13% ceiling; GEHC 7.5%/9%; OMCL's rule-18 DCA gate plus MS's $29.0 bear-floor structural-break review; NVDA+OMCL combined 20%/25%. GEHC (~1.30pp away) remains by far the closest live gate; XLE (~1.27pp away) a close second — both within striking distance of firing on the next sizeable move, in either direction.

## Tax efficiency strategy (taxable account)

Unchanged: this is a cash (non-margin) taxable account holding fractional shares under $100 total — no tax-loss harvesting is worth the complexity at this size. Standing policy remains **buy-and-hold with rule-based trims only**, minimizing turnover and keeping eventual gains long-term-eligible as the book ages past one-year holding periods (VTI/VXUS/GEHC/XLE are at or near the one-year mark; NVDA and OMCL are not).

## Dollar-cost-averaging plan for redeploying profits

Unchanged priority order: (1) VXUS gets the next incremental **core** dollar per the 10/19 tilt policy; (2) OMCL's rule-18 DCA gate reopens new OMCL capital only once the pool is accumulated-profit-positive by +$2.50 — the pool needs to move roughly **$6.77** in OMCL's favor net of everything else before this gate even becomes reachable, wider than yesterday's ~$5.99 purely because today's broad selloff deepened the pool's net loss; (3) GEHC's eventual trim proceeds are earmarked for a new defensive/low-beta hedge sleeve first, OMCL second. No change to this ordering.

## Areas to consider per recent WEF / macro-policy discussions

**No newer WEF publication exists as of this run** — a fresh search this cycle reconfirms Davos 2027 (Jan 18-22, "Deliberate Conversations on the Future," five priorities: people, technology, growth, planet, geoeconomics) with no Chief Economists' Outlook or Global Risks Report tied to that meeting published yet; both typically land in the weeks just before the January opening. The September 2026 Chief Economists' Outlook (42% flag AI/data-center overinvestment; 97% name geopolitical conflict, 58% asset-price corrections, as top-12-month uncertainty sources) remains this desk's most current primary source and continues to support the standing policy: NVDA capped at a 7% target on structural/thematic grounds, a satellite sleeve split across sectors that don't share the AI-capex factor, and the GEHC-trim-funds-a-hedge-sleeve plan as the mechanism to build the one asset class this book still entirely lacks.

**This cycle's macro-policy-adjacent development is political/governance, not monetary:** a classified House Intelligence Committee hearing today on NVDA/Huang (per reporting through 12/4, confirmed scheduled, outcome not yet public) layered on an already-live Senate Banking/export-control thread involving Commerce Secretary Lutnick that GS's own 14:50 ET report flags as having conflicting, inconsistent dating in the news cycle. This desk's read: a single AI-chip name now carrying simultaneous classified-hearing, export-control, and disclosure-control (10-Q material-weakness) tail risks is itself the strongest real-world case yet for the sector-diversified satellite design (XLE/GEHC/OMCL outside the AI-capex factor) and for today's new NVDA-specific drawdown-review gate — not a reason to change any target weight pre-emptively.

Sources: [Jensen Huang to Testify at Closed House Intelligence Hearing](https://letsdatascience.com/news/jensen-huang-to-testify-at-closed-house-intelligence-hearing-a48d05b4) · [Lawmakers describe 'willful blindness' by Nvidia's Huang about national security](https://www.opb.org/article/2026/12/02/nvidia-ceo-tells-congress-he-didn-t-compromise-national-security/) · [World Economic Forum Annual Meeting 2027 (Davos.ch)](https://www.davos.ch/en/experience/events/world-economic-forum-annual-meeting-2027)

---

## One-page investment policy statement (for the trader to follow)

1. **Targets (pool basis):** VTI 26% / VXUS 27% / NVDA 7% / XLE 12% / GEHC 4% / OMCL 10% / Cash 14%. Next incremental core dollar → VXUS.
2. **Hard gates, none fired today despite every single position trading red at once:** NVDA 10.5% trim-review / 12% ceiling; XLE 13% ceiling (trim to 10-11% on fire); GEHC 7.5% trim-review / 9% ceiling (trim to 6% on fire, proceeds to hedge sleeve + OMCL DCA gate); NVDA+OMCL combined 20% soft / 25% hard; OMCL rule-18 DCA gate (+$2.50 pool profit to reopen, currently ~$6.77 away) plus MS's $29.0 bear-floor structural-break review.
3. **New this run: NVDA drawdown-review gate — a confirmed close below ~$114.00 (≈10% further decline from today's level) fires a mandatory review at the next run, same "forced decision, not automatic sell" design as every other trigger.** Recommend formalizing into state.md's rules.
4. **GEHC is the live watch item (~1.30pp from its gate) — act on the trigger, not the news, when it fires.**
5. **Huang's classified House Intelligence Committee hearing (today) and the Lutnick/Senate Banking export-control thread (dating unresolved per GS) are both live, unresolved headline risks — react only to a confirmed outcome at the next run, per rules 1/3. No pre-positioning.**
6. **Governance disqualifier for NVDA (unchanged two-part bar): a confirmed national-security/trade-secret-compromise finding, OR a board action limiting Huang's authority.** Neither has fired.
7. **OMCL's bear floor remains $29.0 (MS); the live price trades ~8.12% above it. No trim, no add, until a fresh structural cause is found.**
8. **No stop-loss mandated. Equities/ETFs only. Capital discipline: never exceed $50 base + accumulated profits.**
9. **This desk judges the book against this policy, not the news cycle — the news cycle is the other four desks' job.**
