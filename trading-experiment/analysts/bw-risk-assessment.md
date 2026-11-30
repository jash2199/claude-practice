# BW Risk Assessment

**Report date: 2026-11-30 (Monday, regular session), ~13:43 ET** (verified via `TZ=America/New_York date`; persona file re-read fresh this run — no edits by Jash since last cycle, mandate/format/stance unchanged). Live Robinhood `get_portfolio`/`get_equity_positions`/`get_equity_quotes` on account 424593861, pulled this run. Second BW read of the day — prior read this morning ~09:43 ET (grade D).

## Overall Portfolio Risk Grade: **D** (held, not upgraded)

## Single biggest risk right now

**The three-day NVDA governance-testimony cluster is now inside 24 hours (Huang closed-door 12/1 tomorrow, Teter closed-door 12/2, Huang public Senate Banking 12/3), and this book still holds its exposure with zero hedge — but this run corrects a factual error that both this desk's own morning report and BR's most recent report were carrying.** A fresh, dated WebSearch this run resolves what this morning's report called an unresolved ambiguity ("stepped down vs. reinstated"): **Jensen Huang resigned as Nvidia president/CEO/board member on 2026-11-12, effective immediately; CFO Colette Kress has been interim CEO since; and board chair Harvey Jones told analysts on the 11/18 earnings call that the board unanimously accepted the resignation and has *no plans to reinstate Huang*** ([SCMP](https://www.scmp.com/tech/article/3374812/nvidia-board-says-it-has-no-plans-reinstate-jensen-huang-ceo)). This is not a minor footnote — BR's most recent report (11/27, carried forward into this book's live policy) states flatly "CEO vacancy resolved (reinstatement)," which is now confirmed **wrong**: there was no reinstatement, and the board has gone out of its way to rule one out. Radical transparency means saying this plainly: the team has been managing this book's single largest idiosyncratic risk on a stale or incorrect premise about its most basic fact (who runs the company) for at least two reporting cycles. The corrected picture is not better news — a former CEO, resigned amid an alleged-foreign-intelligence-tie scandal serious enough to draw a subpoena threat from three House committees, giving closed-door transcribed testimony tomorrow while the company he used to run is led by an interim CEO, is a *more* concrete and settled risk than "maybe he's back," not a lesser one. **Grade held at D.** No mechanical gate has fired (NVDA is actually green on the day, +0.47% vs. Friday's close, consistent with drift not panic), but a corrected, confirmed, T-1 governance fact that the team had wrong is exactly what this report exists to surface before Tuesday, not after.

---

## Portfolio snapshot (ground truth, this run)

`get_portfolio`: total_value **$97.7157233** = cash $56.10 + equity $41.6157233. Trading pool (= total − $50 off-limits reserve) = **$47.7157233**, a **-$2.2842767 / -4.5686%** accumulated loss against the $50 base — a modest improvement vs. this morning's -4.795% read, driven by a broadly green midday tape in four of six holdings. Deployable cash $6.10 (**12.78% of pool**).

| Symbol | Qty | Avg Cost | Last Px (~13:40 ET) | Mkt Value | Cost Basis | Unrealized P&L | % of Equity | % of Pool | Day-over-day |
|---|---|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $151.19 | $3.75 | $5.00 | -$1.25 / -24.9% | 9.02% | 7.87% | +0.47% |
| VTI | 0.036690 | $370.40 | $361.68 | $13.27 | $13.59 | -$0.32 / -2.4% | 31.89% | 27.81% | +0.63% |
| VXUS | 0.154525 | $84.13 | $80.145 | $12.38 | $13.00 | -$0.62 / -4.7% | 29.76% | 25.96% | +0.79% |
| OMCL | 0.106405 | $46.99 | $35.30 | $3.76 | $5.00 | -$1.24 / -24.9% | 9.03% | 7.87% | -0.76% |
| XLE | 0.086775 | $57.62 | $62.355 | $5.41 | $5.00 | +$0.41 / +8.2% | 13.00% | 11.34% | +1.11% |
| GEHC | 0.036393 | $68.69 | $83.55 | $3.04 | $2.50 | +$0.54 / +21.6% | 7.31% | 6.37% | -1.26% |

Day-over-day moves are vs. Friday 11/27's official close. A clean split: the growth/rate-sensitive cluster (NVDA, VTI, VXUS) and XLE are all green; the two healthcare satellites (OMCL, GEHC) are both red — no obvious single catalyst found for either this run, read as idiosyncratic drift, not a sector call.

Mechanical gates checked live this run, all clean:
- **GEHC drift-trim trigger (BR's 7.5%-of-pool line): 6.37% of pool, ~1.13pp away, not fired** — moved *further* from firing again this run (GEHC -1.26% today), the same direction as this morning's read. Still the single closest live gate on the book.
- NVDA drift-trim trigger (BR's 10.5%-of-pool line): 7.87% of pool, ~2.63pp away, not fired.
- NVDA+OMCL combined concentration: **18.05% of equity** (25% hard trigger, ~6.95pp buffer; 20% soft line, ~1.95pp buffer) — clean on both.
- OMCL DCA gate (rule 18, needs +$2.50 accumulated pool profit): pool is **-$2.284**, ~$4.78 away — deeply unfired.
- OMCL's MS-recalibrated $33.00 bear floor: last $35.30 is **+6.97%** above it — holding, cushion essentially flat vs. this morning.
- GEHC's $62 revisit line: last $83.55 is **+34.76%** above it — no issue.
- Rule 6a rate-shock pause: last confirmed 10-year Treasury print still **5.051% (11/19)**, now **11 days stale** — this run's own search again found nothing fresher than late-October/11/19 reads (consistent with BR's 11/27 finding of Dec-hike odds at 77-91%, a cut priced near zero). vs. the 4.75% reopening threshold, **~30bp buffer, pause still in effect.**

---

## Risk Heat Map Summary

| Risk factor | Level | Trend vs. last read (11/30 ~09:43 ET) |
|---|:---:|---|
| Single-name event/governance risk (NVDA) | 🔴 **Severe** | **Sharpened on timing, corrected on fact** — testimony cluster now inside 24 hours; this run corrects the team's own prior "CEO status unresolved/reinstatement" error — Huang resigned 11/12, board explicitly ruled out reinstatement 11/18, Kress remains interim CEO |
| Look-through AI/semis/tech concentration (~23-24% of equity) | 🔴 **Severe** | Unchanged — no hedge built, no trim executed |
| Sector concentration (ex-tech look-through) | 🟡 **Moderate** | Unchanged |
| Geographic / currency (VXUS unhedged FX) | 🟡 **Moderate** | Unchanged |
| Interest rate sensitivity (book-wide) | 🟡 **Moderate-High** | Unchanged — rule 6a pause still in force, data now 11 days stale |
| Recession/drawdown tail risk | 🟠 **High** | Unchanged — modeled ~-28% to -32% pool-basis in a genuine recession |
| Liquidity risk (OMCL specifically) | 🟡 **Moderate** | Unchanged — thin-spread small-cap |
| Single-stock concentration (NVDA+OMCL combined) | 🟢 **Low-Moderate** | Clean vs. both triggers, ~2.0pp/~6.9pp buffers |
| Hedging coverage | 🔴 **Severe gap** | Unchanged — standing defensive-sleeve ask still unbuilt, now multiple weeks overdue, governance cluster starts tomorrow with it still unbuilt |
| Cash buffer adequacy | 🟢 **Low** | 12.78% of pool, just under BR's ~14% target — minor, not urgent |

---

## 1. Correlation analysis between holdings

- **NVDA ↔ VTI: high positive correlation, unchanged.** VTI (31.89% of equity) is cap-weighted and Mag-7/semis-heavy; it will not decouple from whatever NVDA does around this week's testimony cluster.
- **NVDA ↔ VXUS: moderate positive correlation.** Weaker than VTI but real; both were green together today, consistent with a broad risk-on tape rather than NVDA-specific news.
- **NVDA ↔ OMCL/GEHC/XLE: this book's one genuine diversification win, but not evidenced today in the direction that matters.** Today XLE moved *with* NVDA (both up) while OMCL/GEHC moved against it — a reminder the "XLE decouples from NVDA" pattern is about risk-off days specifically, not every day, and shouldn't be over-read as permanent.
- **OMCL ↔ GEHC: low-to-moderate correlation.** Both red today but by different magnitudes (-0.76% vs. -1.26%), consistent with idiosyncratic drift rather than a shared healthcare-sector move.
- **XLE ↔ everything else: low correlation, occasionally negative.** Still the book's cleanest hedge-like asset structurally, even though today it didn't act as one.
- **Practical read, unchanged: a 2-cluster book** — a large, correlated "growth/rate-sensitive" cluster (NVDA, VTI, VXUS) at roughly 68-70% of equity, vs. a smaller idiosyncratic cluster (XLE, OMCL, GEHC) at the rest. **The testimony cluster starting tomorrow is the live test of this structure**: if NVDA sells off hard on headline risk, VTI/VXUS will likely be dragged with it even though neither is NVDA-specific risk.

## 2. Sector concentration risk, with percentage breakdown (% of equity)

| Sector / look-through bucket | % of Equity | Notes |
|---|---|---|
| Technology / Semiconductors (NVDA direct) | 9.02% | Single idiosyncratic name, tied with OMCL for largest unrealized % loss, and the name with a confirmed catalyst inside 24 hours |
| Technology look-through (embedded in VTI + VXUS) | ~14-15% (est.) | Cap-weighted index tech/semis weighting, not visible on the position list; estimate unchanged, no new index-composition data pulled this run |
| **Total AI/semis/tech look-through exposure** | **~23-24%** | **The book's real concentration number — nearly 1-in-4 dollars of equity is wired to this one factor, heading into testimony week** |
| Broad US equity (VTI, ex-tech look-through) | ~17% | Diversified within the US market |
| Broad ex-US equity (VXUS, ex-tech look-through) | ~15% | Diversified internationally, adds currency risk (see §3) |
| Healthcare (OMCL + GEHC combined) | 16.33% | Two different healthcare sub-sectors, moderate-correlation, both idiosyncratic single names |
| Energy (XLE) | 13.00% | Diversified 24-holding basket, exempt from single-name veto per standing rule |

**Flag, unchanged: the position-list view undercounts tech/AI concentration by roughly 2.5x.** No mechanical trigger on this book watches the look-through number — only direct NVDA weight and NVDA+OMCL combined weight are gated, and both are clean while the real exposure that would actually get hurt by a bad testimony week sits unmonitored at ~23-24%.

## 3. Geographic exposure and currency risk factors

- **US-domiciled/listed: NVDA, OMCL, XLE, GEHC, VTI — ~90.98% of equity on a listing basis.** NVDA, OMCL, and GEHC all carry real non-US revenue exposure regardless; NVDA specifically continues to carry the open China-ties/export-policy thread that is a direct input to tomorrow's testimony, not a diversifier.
- **VXUS: 29.76% of equity, 100% foreign-market exposure (developed + EM), fully unhedged currency risk.** The book's only deliberate currency diversifier — and it tends to move with, not against, the US-cluster risk-on/risk-off days this book has already lived through (today: both up together).
- **No direct emerging-market, commodity-currency, or hedged-FX instrument held.** Unchanged.

## 4. Interest rate sensitivity for each position

| Symbol | Rate sensitivity | Why |
|---|---|---|
| NVDA | **High** | Long-duration growth DCF; MS's model has repeatedly swung NVDA between undervalued/overvalued purely on WACC/risk-free-rate inputs with zero fundamentals change |
| OMCL | **High** | Small-cap growth-ish healthcare IT; same WACC-sensitivity profile as NVDA |
| GEHC | **Moderate-High** | Mid/large-cap medtech with a real growth premium; MS's 11/2 equity-bridge fair value (base $75.0) still implies -11.4% overvaluation at today's price per this morning's MS report |
| VTI | **Moderate** | Broad index, but cap-weighted toward the same rate-sensitive mega-cap growth names that drive NVDA's own sensitivity |
| VXUS | **Moderate** | Lower US-growth weighting reduces sensitivity somewhat, but global rate co-movement limits the offset |
| XLE | **Low** | Cash-generative energy; historically the least rate-sensitive name in the book |

**Aggregate read, unchanged: roughly 85%+ of equity sits in names with moderate-to-high rate sensitivity.** The rule 6a pause remains correctly in force; its underlying data point (5.051%, 11/19) is now **11 days stale** heading into the 12/9 FOMC meeting — a process gap this desk has now flagged for multiple consecutive cycles, and BR's 11/27 finding that Dec-hike odds (77-91%) are trending the *wrong* direction for a near-term reopening of rule 6a.

## 5. Recession stress test — estimated drawdown

| Symbol | % of Pool | Assumed recession drawdown | Contribution to pool drawdown |
|---|---|---|---|
| NVDA | 7.87% | -50% to -60% | -4.3pp |
| VTI | 27.81% | -25% to -35% | -8.3pp |
| VXUS | 25.96% | -25% to -35% (+ currency drag) | -7.8pp |
| OMCL | 7.87% | -30% to -45% | -3.0pp |
| XLE | 11.34% | -35% to -45% (demand destruction) | -4.5pp |
| GEHC | 6.37% | -20% to -30% (more defensive) | -1.6pp |
| Cash | 12.78% | 0% | 0pp |

**Estimated pool-basis drawdown in a genuine recession scenario: roughly -28% to -32%, on top of the -4.57% already accumulated.** That would bring the pool to roughly the **~$32-34 range** from today's $47.72, a cumulative ~34-36% loss from the original $50 base — unchanged from every prior cycle's read. This is a model estimate (Claude's own analysis built on historical analogues, not a sourced third-party stress model) and should be read as directional, not precise. Note this is a *macro* recession scenario — it does not model the narrower, faster, NVDA-specific governance-shock scenario covered separately in §8, which could hit harder and faster on this book's single most exposed name without needing a broad recession at all.

## 6. Liquidity risk rating, per holding

| Symbol | Liquidity rating | Why |
|---|---|---|
| NVDA | **Low risk** | Mega-cap, among the most liquid single names on the market in normal sessions — though testimony-week volume/volatility could temporarily widen spreads intraday |
| VTI | **Low risk** | Massive, highly liquid broad-market ETF |
| VXUS | **Low risk** | Large, liquid international ETF |
| XLE | **Low risk** | Large, liquid 24-holding sector ETF |
| GEHC | **Low-Moderate risk** | Large-cap medtech, generally liquid, but a step down from the mega-caps/ETFs above |
| OMCL | **Moderate-High risk** | Small-cap (~$1-2B); this book has repeatedly logged wide bid/ask spreads on OMCL in thin sessions — the one name where a forced exit in a stress scenario could realistically suffer real slippage |

Live spreads this run (~13:40 ET): NVDA $151.18/$151.20 (~0.01%, tight), VTI/VXUS/XLE/GEHC all tight regular-session spreads, OMCL $35.22/$35.30 (~0.23% — actually tighter than this morning's ~1.4%, consistent with a liquid midday session). No liquidity-rating changes.

## 7. Single stock risk and position sizing recommendations

- **NVDA (9.02% equity / 7.87% pool):** below both its own 10.5% drift trigger and the 25%/20% combined-concentration lines — a weight conclusion, not a safety conclusion. **The corrected facts in this run's lead section change the character of the risk, not its size**: this is now confirmed a former CEO testifying about a scandal with national-security overtones, under subpoena threat, while the company runs on an interim CEO — a cleaner, more settled, and arguably more serious story than "ambiguous status," even though NVDA itself is green today. **Recommendation: hold current sizing, do not add** (rule 20/6a already block this regardless); do not treat today's calm tape or the newly-clarified facts as reasons the event risk has receded — clarity about the facts is not the same as the testimony outcome being known.
- **OMCL (9.03% equity / 7.87% pool):** still the book's co-worst performer (-24.9% unrealized, essentially tied with NVDA), cushion to MS's $33.00 floor holding at +6.97%, gave back another -0.76% today with no identified catalyst. Small-cap, real liquidity risk (§6). **Recommendation: no add** (DCA gate deeply unfired); size remains appropriately contained.
- **GEHC (7.31% equity / 6.37% pool):** the book's best-performing satellite (+21.6%), and still the single closest live mechanical gate on the entire book — moved *further* from BR's 7.5%-of-pool trim trigger today on GEHC's own -1.26% pullback (its second straight session moving away from the trigger, not toward it). **Recommendation: no action needed yet, honor the trim mechanically the moment it fires** — but note the "most overdue trigger" framing from recent cycles is starting to look less like "about to fire" and more like a line GEHC keeps drifting away from on its own idiosyncratic moves.
- **XLE (13.00% equity / 11.34% pool):** diversified basket, +1.11% today while NVDA was also up — today specifically did *not* show the decoupling behavior this desk has credited XLE for in past cycles (see §1). No sizing concern, but don't over-extrapolate the hedge-like framing from a day like today.

## 8. Tail risk scenarios, with probability estimates (Claude's own analysis, not a sourced probability model)

| Scenario | Rough probability (next 1-2 weeks, given the confirmed, now-corrected facts) | Impact if it hits |
|---|---|---|
| **NVDA governance testimony cluster (12/1-12/3) produces an adverse surprise** — a damaging detail surfaces from tomorrow's closed-door House sessions, Teter's 12/2 session reveals something new, or Huang's public Senate Banking appearance 12/3 goes badly for Nvidia/Huang personally | ~10-15% (unchanged from this morning's read; the fact-correction in this run's lead section resolves an informational ambiguity, it does not itself move the probability of an adverse testimony outcome) | Severe — this book has already seen NVDA move -13% intraday and swing 40+ points peak-to-trough on governance headlines alone; three consecutive days of testimony (now starting tomorrow) is three consecutive chances for a damaging headline, not one |
| AI-capex/semis sector-wide repricing ("AI bubble" correction) | ~20-25% | High — NVDA/VTI (tech-heavy) down 30-50%, dragging the look-through ~23-24% tech exposure hard |
| Oil/Hormuz-Red Sea geopolitical escalation or sudden de-escalation | ~15-20% | Moderate, two-sided — XLE could move sharply either direction |
| Renewed inflation/rate-hike cycle (10yr sustained above 5.5%, relevant into the 12/9 FOMC) | ~10-15% | High for the rate-sensitive cluster (§4) — would compress NVDA/OMCL/GEHC valuations further on top of already-stretched multiples |
| OMCL or GEHC idiosyncratic earnings/guidance miss | ~15-20% any given quarter (typical small/mid-cap base rate) | Moderate — contained by position size |

## 9. Hedging strategies to reduce the top 3 risks (equities-only — no options available)

Top 3 risks, unchanged in kind, sharper in timing, and now built on corrected facts: (1) ~23-24% look-through AI/semis/tech concentration walking into a 3-day NVDA governance-event cluster starting tomorrow, (2) zero defensive/low-beta sleeve, (3) unhedged FX exposure via VXUS compounding risk-off days.

1. **Build the standing-requested defensive sleeve — the single most direct answer to risk #2, and now genuinely overdue.** A small allocation to a low-volatility or defensive-sector equity ETF (consumer staples, utilities, or a low-volatility factor fund) has been asked for across multiple cycles and remains unbuilt, with the testimony cluster now starting tomorrow.
2. **Lean further into the diversification that has worked on risk-off days — while not over-trusting it on risk-on days.** XLE and the healthcare pair (OMCL/GEHC) have proven out as genuine decouplers on prior stress days; today was not one of those days for XLE (it moved with NVDA), a useful reminder that this diversification is conditional, not structural.
3. **Treat cash as the real hedge in an equities-only, no-options book.** At 12.78% of pool, cash is the only asset here with zero correlation to any of the above scenarios. If GEHC's drift-trim trigger ever fires, the proceeds should go toward cash/the defensive sleeve, not back into the correlated growth cluster, specifically because the testimony cluster lands this same week.
4. **No further unhedged FX exposure.** VXUS is already the book's full currency bet; a second unhedged international or EM-equity position would compound risk #3, not diversify it.

## 10. Rebalancing suggestions, with allocation percentages

Current (% of pool): NVDA 7.87% / VTI 27.81% / VXUS 25.96% / OMCL 7.87% / XLE 11.34% / GEHC 6.37% / Cash 12.78% (≈100.0%).

- **No rebalancing is mechanically triggered today** (all gates checked above are clean). This section is a risk-informed suggestion, not an instruction — any actual trade needs BR's allocation sign-off and fresh MS/BW cross-vetting per standing rule 6.
- **If a discretionary rebalance is ever entertained, the risk-informed direction is unchanged: trim the growth/rate-sensitive cluster (NVDA/VTI) modestly in favor of the defensive sleeve in §9 and/or the cash buffer**, specifically to cut the ~23-24% look-through tech number, not just the 7.87% NVDA line item the existing mechanical triggers watch.
- **GEHC's drift-trim trigger remains the one gate closest to firing on its own** — but has now drifted *further* away for two consecutive reads (this morning and this one). When/if it does fire, the standing instruction (trim to the 6%-of-pool band-midpoint) should be honored mechanically, with proceeds split toward the defensive sleeve and cash per §9.3, not reinvested into the already-concentrated growth cluster.
- **Cash buffer (12.78% of pool) sits just under BR's ~14% target** — modest room to build it further exists without breaching any stated floor.

---

*Radical transparency note: this run's job was not to predict tomorrow's testimony — nobody on this desk can do that. It was to check whether the facts this book has been operating on were actually right, and one of them wasn't. Both this desk's own morning report and BR's most recent policy report were carrying "Huang's status is ambiguous" or "reinstated" into a live risk book, when the dated, sourced, on-the-record answer (board chair Harvey Jones, 11/18 earnings call) has been settled for nearly two weeks: resigned, not reinstated, interim CEO in place, board explicitly ruling a return out. That correction doesn't change today's grade — no mechanical gate fired and the corrected fact, if anything, confirms rather than resolves the severity of what this book is exposed to — but a desk built on radical transparency doesn't get to let a factual error about its single largest idiosyncratic holding's own leadership sit uncorrected for two cycles because no price moved. The grade holds at D for the standing reasons (unhedged concentration, overdue defensive sleeve, imminent testimony cluster), not because today changed any of them.*

---
*Sources this run: WebSearch — "Jensen Huang testimony House committee December 1 2026" (confirms Huang closed-door before three House committees 12/1, Teter 12/2, Senate Banking public session 12/3; subpoena threat from House Foreign Affairs); "Nvidia Huang CEO status reinstated stepped down news" and "Huang reinstated Nvidia CEO board decision November 2026" (corrects the team's prior ambiguity framing — Huang resigned 11/12, Kress interim CEO, board chair Harvey Jones confirmed on the 11/18 earnings call there are no plans to reinstate Huang — [SCMP](https://www.scmp.com/tech/article/3374812/nvidia-board-says-it-has-no-plans-reinstate-jensen-huang-ceo), [Axios](https://axios.com/2026/11/17/nvidia-jensen-huang-congress-testify-dates)); "10 year treasury yield November 30 2026 Fed December rate decision odds" (no fresher print than late-Oct/11/19 reads, consistent with BR's 11/27 finding). Internal, all read fresh this run: trading-experiment/state.md, analysts/br-portfolio-builder.md (11/27 ~15:2x ET), analysts/ms-dcf-valuation.md (11/30 ~09:15 ET), analysts/gs-stock-screener.md, analysts/jpm-earnings-analyzer.md. Robinhood `get_portfolio`/`get_equity_positions`/`get_equity_quotes` on account 424593861, pulled live this run (~13:40 ET).*
