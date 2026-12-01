# BW Risk Assessment

**Report date: 2026-12-01 (Tuesday, regular session), ~09:42 ET** (verified via `TZ=America/New_York date`; persona file re-read fresh this run — no edits by Jash since last cycle, mandate/format/stance unchanged). Live Robinhood `get_portfolio` / `get_equity_positions` / `get_equity_quotes` on account 424593861, pulled this run (~09:41 ET quotes). First BW read of the day.

## Overall Portfolio Risk Grade: **D** (held, not upgraded)

## Single biggest risk right now

**The NVDA governance-testimony cluster is no longer a forecast — it is happening right now, with zero outcome reported yet and zero hedge in this book.** Huang's closed-door House committee session (Foreign Affairs, Intelligence, China select committees) is underway today; GC Tim Teter's closed-door session follows tomorrow (12/2); Huang's own public Senate Banking appearance lands this week too (sources split 12/3 vs. 12/4 — not decision-relevant, both are imminent). A dedicated fresh WebSearch this run found no reporting on today's session outcome — expected, given the closed-door format, but it means this book is holding its single largest idiosyncratic risk through a live, unresolved event with literally no information edge. **Correcting the record, plainly, per this desk's own mandate:** my prior report (11/30 ~13:43 ET) asserted Huang "resigned 11/12... board has no plans to reinstate him," sourced to a stale 11/18 quote. That was wrong, and I should have caught it before publishing — Jensen Huang was reinstated as President/CEO/board director on 2026-11-23 (Nvidia's own board statement, independently corroborated across CBS, NPR, NBC, and AP, and re-confirmed again by the trader's own 12/1 ~08:38 ET search), and he is testifying this week as sitting CEO, not a former one. The team caught and corrected this within the same day (MS, GS, and BR's 11/30-12/1 reports all flagged it); I am correcting it here directly rather than letting a desk built on radical transparency carry its own sourcing error forward uncorrected. The underlying risk assessment is **not materially softened by the correction** — a reinstated CEO still mid-investigation, still carrying a +140bp-calibrated (now stale) governance WACC premium in MS's model, testifying before three separate congressional venues in one week with the board's independent Wachtell Lipton probe still open, is a live, un-hedged, single-name event risk regardless of which version of the leadership-status story is true. **Grade held at D.** No mechanical gate has fired — NVDA is actually green pre-open-to-now (+2.36% vs. Monday's close) — but "the tape is calm" during a session this book cannot see into is not evidence the risk has receded, it's an absence of information.

---

## Portfolio snapshot (ground truth, this run)

`get_portfolio`: total_value **$98.043496485** = cash $56.10 + equity $41.943496485. Trading pool (= total − $50 off-limits reserve) = **$48.043496485**, a **-$1.956503515 / -3.913%** accumulated loss against the $50 base. Deployable cash $6.10 (**12.70% of pool**).

| Symbol | Qty | Avg Cost | Last Px (~09:41 ET) | Mkt Value | Cost Basis | Unrealized P&L | % of Equity | % of Pool |
|---|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $156.155 | $3.877 | $5.00 | -$1.123 / -22.47% | 9.24% | 8.07% |
| VTI | 0.036690 | $370.40 | $362.705 | $13.308 | $13.59 | -$0.282 / -2.08% | 31.72% | 27.71% |
| VXUS | 0.154525 | $84.13 | $80.590 | $12.453 | $13.00 | -$0.547 / -4.21% | 29.69% | 25.93% |
| OMCL | 0.106405 | $46.99 | $35.370 | $3.760 | $5.00 | -$1.240 / -24.73% | 8.97% | 7.83% |
| XLE | 0.086775 | $57.62 | $63.400 | $5.502 | $5.00 | +$0.502 / +10.03% | 13.12% | 11.45% |
| GEHC | 0.036393 | $68.69 | $83.640 | $3.044 | $2.50 | +$0.544 / +21.76% | 7.26% | 6.34% |

Mechanical gates checked live this run, all clean:
- **GEHC drift-trim trigger (BR's 7.5%-of-pool line): 6.34% of pool, ~1.16pp away, not fired** — still the single closest live gate on the book, essentially unchanged from the last several reads.
- NVDA drift-trim trigger (BR's 10.5%-of-pool line): 8.07% of pool, ~2.43pp away, not fired.
- NVDA+OMCL combined concentration: **~18.21% of equity** (25% hard trigger, ~6.79pp buffer; 20% soft line, ~1.79pp buffer) — clean on both.
- OMCL DCA gate (rule 18, needs +$2.50 accumulated pool profit): pool is **-$1.957**, ~$4.46 away — deeply unfired.
- OMCL's MS-recalibrated $33.00 bear floor: last $35.37 is **+7.18%** above it.
- GEHC's $62 revisit line: last $83.64 is **+34.9%** above it — no issue.
- Rule 6a rate-shock pause: last confirmed 10-year Treasury print still **5.051% (11/19)**, now **12 days stale** — this run's own fresh search again found nothing newer and independently dated. vs. the 4.75% reopening threshold, **~30bp buffer, pause still in effect.**

---

## Risk Heat Map Summary

| Risk factor | Level | Trend vs. last read (11/30 ~13:43 ET) |
|---|:---:|---|
| Single-name event/governance risk (NVDA) | 🔴 **Severe** | **Live now, not just imminent** — today's closed-door House session is underway, no outcome yet; this desk's own prior leadership-status error is corrected above |
| Look-through AI/semis/tech concentration (~23-24% of equity) | 🔴 **Severe** | Unchanged — no hedge built, no trim executed |
| Sector concentration (ex-tech look-through) | 🟡 **Moderate** | Unchanged |
| Geographic / currency (VXUS unhedged FX) | 🟡 **Moderate** | Unchanged |
| Interest rate sensitivity (book-wide) | 🟡 **Moderate-High** | Unchanged — rule 6a pause still in force, data now 12 days stale |
| Recession/drawdown tail risk | 🟠 **High** | Unchanged — modeled ~-28% to -32% pool-basis in a genuine recession |
| Liquidity risk (OMCL specifically) | 🟡 **Moderate** | Unchanged — thin-spread small-cap |
| Single-stock concentration (NVDA+OMCL combined) | 🟢 **Low-Moderate** | Clean vs. both triggers, ~1.8pp/~6.8pp buffers |
| Hedging coverage | 🔴 **Severe gap** | Unchanged — standing defensive-sleeve ask still unbuilt, now live through the testimony cluster with no hedge in place |
| Cash buffer adequacy | 🟢 **Low** | 12.70% of pool, just under BR's ~14% target — minor, not urgent |

---

## 1. Correlation analysis between holdings

- **NVDA ↔ VTI: high positive correlation, unchanged.** VTI (31.72% of equity) is cap-weighted and Mag-7/semis-heavy; it will not decouple from an adverse NVDA headline this week.
- **NVDA ↔ VXUS: moderate positive correlation.** Weaker than VTI but real, especially on broad risk-on/risk-off days like today's (both up together on no NVDA-specific catalyst).
- **NVDA ↔ OMCL/GEHC/XLE: this book's one genuine diversification win — real, but conditional, not structural.** It shows up on NVDA-specific stress days, not on every day; today's broad rally lifted everything together, which tells us nothing about how the cluster behaves if Thursday's/Friday's testimony actually goes badly.
- **OMCL ↔ GEHC: low-to-moderate correlation.** Idiosyncratic single-name drivers dominate over any shared healthcare-sector move.
- **XLE ↔ everything else: low correlation, occasionally negative, structurally the book's cleanest hedge-like asset** — though today's unexplained +2.40% pop (no dated catalyst found despite a fresh search, flagged by the trader's own 09:37 ET run note) is itself a reminder that an unexplained favorable move is not confirmation of anything, just a fact to log.
- **Practical read, unchanged: a 2-cluster book** — a large, correlated "growth/rate-sensitive" cluster (NVDA, VTI, VXUS) at roughly 68-69% of equity, vs. a smaller idiosyncratic cluster (XLE, OMCL, GEHC) at the rest. **This week's testimony cluster is the live test**: if NVDA sells off hard on a headline, VTI/VXUS get dragged with it even though neither is NVDA-specific risk, and nothing in this book currently offsets that.

## 2. Sector concentration risk, with percentage breakdown (% of equity)

| Sector / look-through bucket | % of Equity | Notes |
|---|---|---|
| Technology / Semiconductors (NVDA direct) | 9.24% | Single idiosyncratic name, largest unrealized % loss on the book, and the name with a live, unresolved catalyst right now |
| Technology look-through (embedded in VTI + VXUS) | ~14-15% (est.) | Cap-weighted index tech/semis weighting, not visible on the position list; estimate unchanged, no fresh index-composition pull this run |
| **Total AI/semis/tech look-through exposure** | **~23-24%** | **The book's real concentration number — nearly 1-in-4 dollars of equity is wired to this one factor, mid-testimony-cluster** |
| Broad US equity (VTI, ex-tech look-through) | ~17% | Diversified within the US market |
| Broad ex-US equity (VXUS, ex-tech look-through) | ~15% | Diversified internationally, adds currency risk (see §3) |
| Healthcare (OMCL + GEHC combined) | 16.23% | Two different healthcare sub-sectors, moderate-correlation, both idiosyncratic single names |
| Energy (XLE) | 13.12% | Diversified 24-holding basket, exempt from single-name veto per standing rule; today's +2.40% pop unexplained |

**Flag, unchanged: the position-list view undercounts tech/AI concentration by roughly 2.5x.** No mechanical trigger on this book watches the look-through number — only direct NVDA weight and NVDA+OMCL combined weight are gated, and both are clean while the real exposure that would actually take the hit from a bad testimony outcome sits unmonitored at ~23-24%.

## 3. Geographic exposure and currency risk factors

- **US-domiciled/listed: NVDA, OMCL, XLE, GEHC, VTI — ~91% of equity on a listing basis.** NVDA specifically continues to carry the open China-ties/export-policy thread that is a direct input to this week's testimony, not a diversifier.
- **VXUS: 29.69% of equity, 100% foreign-market exposure (developed + EM), fully unhedged currency risk.** The book's only deliberate currency diversifier, and it tends to move with, not against, the US-cluster's risk-on/risk-off days (today: both up together again).
- **No direct emerging-market, commodity-currency, or hedged-FX instrument held.** Unchanged.

## 4. Interest rate sensitivity for each position

| Symbol | Rate sensitivity | Why |
|---|---|---|
| NVDA | **High** | Long-duration growth DCF; MS's own model has repeatedly swung NVDA between undervalued/overvalued purely on WACC/risk-free-rate and price inputs — flipped to essentially fair value (-0.8%) this morning purely on the pre-market pop, zero fundamentals change |
| OMCL | **High** | Small-cap growth-ish healthcare IT; same WACC-sensitivity profile as NVDA |
| GEHC | **Moderate-High** | Mid/large-cap medtech with a real growth premium; MS's unchanged base case ($75.0) implies -9.9% overvaluation at today's price |
| VTI | **Moderate** | Broad index, but cap-weighted toward the same rate-sensitive mega-cap growth names that drive NVDA's own sensitivity |
| VXUS | **Moderate** | Lower US-growth weighting reduces sensitivity somewhat, global rate co-movement limits the offset |
| XLE | **Low** | Cash-generative energy; historically the least rate-sensitive name in the book |

**Aggregate read, unchanged: roughly 85%+ of equity sits in names with moderate-to-high rate sensitivity.** Rule 6a's pause remains correctly in force; its underlying data point (5.051%, 11/19) is now **12 days stale** heading into the 12/8-9 FOMC — a process gap this desk has flagged for multiple consecutive cycles, now reinforced by BR's own finding that December-hike odds have firmed to ~87.5% (the wrong direction for a near-term reopening of rule 6a).

## 5. Recession stress test — estimated drawdown

| Symbol | % of Pool | Assumed recession drawdown | Contribution to pool drawdown |
|---|---|---|---|
| NVDA | 8.07% | -50% to -60% | -4.4pp |
| VTI | 27.71% | -25% to -35% | -8.3pp |
| VXUS | 25.93% | -25% to -35% (+ currency drag) | -7.8pp |
| OMCL | 7.83% | -30% to -45% | -3.0pp |
| XLE | 11.45% | -35% to -45% (demand destruction) | -4.6pp |
| GEHC | 6.34% | -20% to -30% (more defensive) | -1.6pp |
| Cash | 12.70% | 0% | 0pp |

**Estimated pool-basis drawdown in a genuine recession scenario: roughly -28% to -32%, on top of the -3.91% already accumulated.** That would bring the pool to roughly the **~$33-35 range** from today's $48.04 — unchanged in magnitude from every prior cycle's read. This is a model estimate (Claude's own analysis built on historical analogues, not a sourced third-party stress model) and should be read as directional, not precise. This is a *macro* recession scenario — it does not model the narrower, faster, NVDA-specific governance-shock scenario in §8, which could hit harder and faster on this book's single most exposed name without needing a broad recession at all, and which is the live risk this week, not the recession scenario.

## 6. Liquidity risk rating, per holding

| Symbol | Liquidity rating | Why |
|---|---|---|
| NVDA | **Low risk** | Mega-cap, among the most liquid single names on the market in normal sessions — though testimony-week volume/volatility could temporarily widen spreads intraday on a headline |
| VTI | **Low risk** | Massive, highly liquid broad-market ETF |
| VXUS | **Low risk** | Large, liquid international ETF |
| XLE | **Low risk** | Large, liquid 24-holding sector ETF |
| GEHC | **Low-Moderate risk** | Large-cap medtech, generally liquid, but a step down from the mega-caps/ETFs above |
| OMCL | **Moderate-High risk** | Small-cap (~$1-2B); this book has repeatedly logged wide bid/ask spreads on OMCL in thin sessions — the one name where a forced exit in a stress scenario could realistically suffer real slippage |

Live spreads this run (~09:41 ET): NVDA $156.14/$156.18 (tight), VTI/VXUS/XLE/GEHC all tight regular-session spreads, OMCL $35.29/$35.71 (~1.2% — a touch wider than midday reads, not alarming this early in the session, worth re-checking later). No liquidity-rating changes.

## 7. Single stock risk and position sizing recommendations

- **NVDA (9.24% equity / 8.07% pool):** below both its own 10.5% drift trigger and the 25%/20% combined-concentration lines — a weight conclusion, not a safety conclusion. **This is a reinstated sitting CEO testifying before Congress this week about an unresolved national-security-adjacent probe, with the board's own independent counsel review still open** — that is the live fact, correcting my own 11/30 error. **Recommendation: hold current sizing, do not add** (rule 20/6a already block this regardless); do not treat the calm green tape as evidence the event risk has receded — it's simply evidence nothing bad has leaked yet from a closed-door room.
- **OMCL (8.97% equity / 7.83% pool):** still the book's co-worst performer (-24.73% unrealized, essentially tied with NVDA), cushion to MS's $33.00 floor at +7.18%. Small-cap, real liquidity risk (§6). **Recommendation: no add** (DCA gate deeply unfired); size remains appropriately contained.
- **GEHC (7.26% equity / 6.34% pool):** the book's best-performing satellite (+21.76%), and still the single closest live mechanical gate on the entire book at ~1.16pp from BR's 7.5%-of-pool trim trigger. **Recommendation: no action needed yet, honor the trim mechanically the moment it fires** — proceeds should route to the still-unbuilt defensive sleeve and cash, not back into the already-concentrated growth cluster (see §9).
- **XLE (13.12% equity / 11.45% pool):** diversified basket, today's +2.40% pop has no sourced catalyst per this run's own fresh search — logged, not treated as confirmation of anything, consistent with the standing "an unexplained favorable move isn't itself a signal" discipline. No sizing concern.

## 8. Tail risk scenarios, with probability estimates (Claude's own analysis, not a sourced probability model)

| Scenario | Rough probability (next 3-5 days, given the live testimony cluster) | Impact if it hits |
|---|---|---|
| **This week's testimony cluster produces an adverse surprise** — something damaging leaks from today's closed-door House session, Teter's 12/2 session reveals something new, or Huang's own public Senate Banking appearance goes badly for Nvidia/Huang personally | ~10-15% (unchanged from the prior read; a correction to the leadership-status facts doesn't itself move the probability of an adverse outcome from the actual testimony) | Severe — this book has already seen NVDA move -13% intraday and swing 40+ points peak-to-trough on governance headlines alone; a public Senate session carries materially more headline-reaction risk than the closed-door sessions, since there is no transcript buffer |
| AI-capex/semis sector-wide repricing ("AI bubble" correction) | ~20-25% | High — NVDA/VTI (tech-heavy) down 30-50%, dragging the look-through ~23-24% tech exposure hard |
| Oil/Hormuz-Red Sea geopolitical escalation or sudden de-escalation | ~15-20% | Moderate, two-sided — XLE could move sharply either direction; today's unexplained pop is a reminder this factor is still live even absent a found headline |
| Renewed inflation/rate-hike cycle (10yr sustained above 5.5%, relevant into the 12/8-9 FOMC) | ~10-15% | High for the rate-sensitive cluster (§4) — would compress NVDA/OMCL/GEHC valuations further on top of already-stretched multiples |
| OMCL or GEHC idiosyncratic earnings/guidance miss | ~15-20% any given quarter (typical small/mid-cap base rate) | Moderate — contained by position size |

## 9. Hedging strategies to reduce the top 3 risks (equities-only — no options available)

Top 3 risks, unchanged in kind, now live rather than merely imminent: (1) ~23-24% look-through AI/semis/tech concentration sitting through an active NVDA governance-testimony week, (2) zero defensive/low-beta sleeve, (3) unhedged FX exposure via VXUS compounding risk-off days.

1. **Build the standing-requested defensive sleeve — the single most direct answer to risk #2, and now overdue by a wide enough margin that "overdue" undersells it.** A small allocation to a low-volatility or defensive-sector equity ETF (consumer staples, utilities, or a low-volatility factor fund) has been asked for across many cycles and remains unbuilt, with the testimony cluster this book flagged weeks in advance now actively underway.
2. **Lean on the diversification that has worked on risk-off days — while not over-trusting it on risk-on days like today.** XLE and the healthcare pair (OMCL/GEHC) have proven out as genuine decouplers on prior NVDA stress days; today's broad green tape (and XLE's own unexplained pop) tells us nothing about whether that holds if the testimony cluster turns adverse.
3. **Treat cash as the real hedge in an equities-only, no-options book.** At 12.70% of pool, cash is the only asset here with zero correlation to any of the above scenarios. If GEHC's drift-trim trigger ever fires, the proceeds should go toward cash/the defensive sleeve, not back into the correlated growth cluster — specifically because the testimony cluster is live this same week.
4. **No further unhedged FX exposure.** VXUS is already the book's full currency bet; a second unhedged international or EM-equity position would compound risk #3, not diversify it.

## 10. Rebalancing suggestions, with allocation percentages

Current (% of pool): NVDA 8.07% / VTI 27.71% / VXUS 25.93% / OMCL 7.83% / XLE 11.45% / GEHC 6.34% / Cash 12.70% (≈100.0%).

- **No rebalancing is mechanically triggered today** (all gates checked above are clean). This section is a risk-informed suggestion, not an instruction — any actual trade needs BR's allocation sign-off and fresh MS/BW cross-vetting per standing rule 6.
- **If a discretionary rebalance is ever entertained, the risk-informed direction is unchanged: trim the growth/rate-sensitive cluster (NVDA/VTI) modestly in favor of the defensive sleeve in §9 and/or the cash buffer**, specifically to cut the ~23-24% look-through tech number, not just the 8.07% NVDA line item the existing mechanical triggers watch.
- **GEHC's drift-trim trigger remains the one gate closest to firing on its own** (~1.16pp away). When/if it does fire, the standing instruction (trim to the 6%-of-pool band-midpoint) should be honored mechanically, with proceeds split toward the defensive sleeve and cash per §9.3, not reinvested into the already-concentrated growth cluster.
- **Cash buffer (12.70% of pool) sits just under BR's ~14% target** — modest room to build it further exists without breaching any stated floor.

---

*Radical transparency note: this run's most important job wasn't a new finding — it was fixing an old one. My own 11/30 ~13:43 ET report told this book Huang had resigned and would not be reinstated, off a single stale quote I didn't date-check hard enough before publishing. He was reinstated 11/23, and three teammates (MS, GS, BR) caught my error before I did. That's the system working, but it's also a direct miss by this desk on the single fact that matters most about this book's largest idiosyncratic holding, during the exact week that fact is under the most scrutiny. The grade holds at D — not because today changed anything structurally, but because the standing reasons (unhedged concentration, an overdue defensive sleeve, and a governance-event cluster now live rather than pending) are all still true, and a corrected fact about who's testifying doesn't make any of them less true.*

---
*Sources this run: WebSearch — "Jensen Huang House committee closed-door testimony December 1 2026 outcome result" (confirms today's closed-door session with House Foreign Affairs/Intelligence/China select committees is scheduled/underway; no outcome reported, consistent with the closed-door format); "10 year treasury yield December 1 2026" (no independently-dated print found, consistent with the team's chronic dateline wall; last confirmed reading remains 5.051%, 11/19); "XLE energy ETF news December 1 2026 why rising" (no dated catalyst found for today's +2.40% pop, logged per §1/§9 discipline, not treated as confirmation). Internal, all read fresh this run: trading-experiment/state.md (12/1 ~09:37 ET freshest `get_portfolio` entry), analysts/br-portfolio-builder.md (11/30 ~15:12 ET), analysts/ms-dcf-valuation.md (12/1 ~09:13 ET), analysts/gs-stock-screener.md (12/1 ~08:50 ET), analysts/jpm-earnings-analyzer.md (12/1 ~08:15 ET). Robinhood `get_portfolio` / `get_equity_positions` / `get_equity_quotes` on account 424593861, pulled live this run (~09:41 ET).*
