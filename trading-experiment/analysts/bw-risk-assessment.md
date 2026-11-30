# BW Risk Assessment

**Report date: 2026-11-30 (Monday, regular session), ~09:43 ET** (verified via `TZ=America/New_York date`; persona file re-read fresh this run — no edits by Jash since last cycle, mandate/format/stance unchanged). Live Robinhood `get_portfolio`/`get_equity_positions`/`get_equity_quotes` on account 424593861, pulled this run. Prior BW read: 2026-11-27 ~13:42 ET (Friday half-day close, grade D). First BW report of the week — Thursday was a holiday, Friday's half-day read stands as the last one.

## Overall Portfolio Risk Grade: **D** (held, not upgraded)

## Single biggest risk right now

**Jensen Huang's closed-door House testimony is now T-1, confirmed today by dated reporting, and the surrounding political heat is reportedly escalating, not cooling — and this book still carries its single largest idiosyncratic exposure into it with zero hedge.** A fresh WebSearch this run (extended pass) independently corroborated what BR flagged Friday: Huang appears behind closed doors before three House committees **tomorrow, Tuesday 2026-12-01**, Nvidia GC Tim Teter follows Wednesday 12/2, and Huang faces the Senate Banking Committee **publicly** on Thursday 12/3 — a three-day governance-event cluster, not a single date. A same-day CNBC piece (dated today, 11/30) frames this as Huang facing "a more hostile Congress" with the scandal's "blast radius expanding to the president himself," and — notably — surfaces **conflicting reports on Huang's own current status** (stepped down vs. reinstated as CEO), which this search could not reconcile. That ambiguity about who is actually running the company the book's 2nd-largest position is named after is itself a risk fact, not noise. None of this has moved any mechanical gate yet (NVDA is flat-to-down on the morning, consistent with drift not panic), but a book that is ~8.9% NVDA direct and ~23%+ tech/AI look-through, heading into three straight days of closed-door-then-public testimony with the CEO's own status unresolved in the press, and still no built hedge, is not a book that gets to call this routine. **Grade held at D** — nothing here is a fresh structural break (rule 21's governance disqualifier already fired and resolved back in August/November), but a confirmed, dated, 24-hours-out catalyst with escalating framing is exactly the kind of thing radical transparency requires naming plainly rather than waiting for price action to confirm it.

---

## Portfolio snapshot (ground truth, this run)

`get_portfolio`: total_value **$97.602701728** = cash $56.10 + equity $41.502701728. Trading pool (= total − $50 off-limits reserve) = **$47.602701728**, a **-$2.397298272 / -4.795%** accumulated loss against the $50 base — essentially flat vs. this morning's earlier 09:38 ET state.md read (-4.725%), a few cents of quote-timestamp drift, not a new move. Deployable cash $6.10 (**12.82% of pool**).

| Symbol | Qty | Avg Cost | Last Px (09:41 ET) | Mkt Value | Cost Basis | Unrealized P&L | % of Equity | % of Pool |
|---|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $148.35 | $3.68 | $5.00 | **-$1.32 / -26.3%** | 8.87% | 7.74% |
| VTI | 0.036690 | $370.40 | $360.835 | $13.24 | $13.59 | -$0.35 / -2.6% | 31.90% | 27.82% |
| VXUS | 0.154525 | $84.13 | $80.06 | $12.37 | $13.00 | -$0.63 / -4.8% | 29.80% | 25.98% |
| OMCL | 0.106405 | $46.99 | $35.21 | $3.75 | $5.00 | **-$1.25 / -25.0%** | 9.04% | 7.88% |
| XLE | 0.086775 | $57.62 | $62.49 | $5.42 | $5.00 | +$0.42 / +8.5% | 13.06% | 11.39% |
| GEHC | 0.036393 | $68.69 | $83.955 | $3.06 | $2.50 | +$0.56 / +22.4% | 7.37% | 6.43% |

Live day-over-day moves vs. Friday's official close: NVDA -1.42%, VTI +0.40%, VXUS +0.68%, OMCL -1.01%, XLE +1.33%, GEHC -0.79% — a mixed, catalyst-free morning, no broad directional move.

Mechanical gates checked live this run, all clean:
- **GEHC drift-trim trigger (BR's 7.5%-of-pool line): 6.43% of pool, ~1.07pp away, not fired** — still the single closest live gate on the book, drifted slightly *further* away (not closer) as GEHC gave back 0.79% this morning.
- NVDA drift-trim trigger (BR's 10.5%-of-pool line): 7.74% of pool, ~2.76pp away, not fired.
- NVDA+OMCL combined concentration: **17.91% of equity** (25% hard trigger, ~7.09pp buffer; 20% soft line, ~2.09pp buffer) — clean on both.
- OMCL DCA gate (rule 18, needs +$2.50 accumulated pool profit): pool is **-$2.397**, ~$4.90 away — deeply unfired.
- NVDA $180 contingency-plan-v2 revisit line: last $148.35 is **-17.6%** below it — continuation of the already-fired-and-resolved governance disqualifier (rule 21 governs), not a fresh mechanical trigger.
- OMCL's MS-recalibrated $33.00 bear floor: last $35.21 is **+6.7%** above it — holding above, cushion narrowing slightly vs. Friday's +8.1% on today's small pullback, not a break.
- GEHC's $62 revisit line: last $83.955 is **+35.4%** above it — no issue.
- Rule 6a rate-shock pause: last confirmed 10-year Treasury print still **5.051% (11/19)** — this run's dedicated search again found nothing fresher; the data point is now **11 days stale**, through no fault of this team's search effort (every desk hits the same wall). vs. the 4.75% reopening threshold, **~30bp buffer, pause still in effect.**

---

## Risk Heat Map Summary

| Risk factor | Level | Trend vs. last read (11/27 ~13:42 ET) |
|---|:---:|---|
| Single-name event/governance risk (NVDA) | 🔴 **Severe** | **Sharpened** — Huang's closed-door House testimony is now confirmed T-1 (12/1), with Teter 12/2 and a *public* Senate Banking appearance 12/3; press framing escalating ("more hostile Congress," expanding blast radius); CEO status itself unresolved in reporting |
| Look-through AI/semis/tech concentration (~23-24% of equity) | 🔴 **Severe** | Unchanged — no hedge built, no trim executed |
| Sector concentration (ex-tech look-through) | 🟡 **Moderate** | Unchanged |
| Geographic / currency (VXUS unhedged FX) | 🟡 **Moderate** | Unchanged |
| Interest rate sensitivity (book-wide) | 🟡 **Moderate-High** | Unchanged — rule 6a pause still in force, data now 11 days stale |
| Recession/drawdown tail risk | 🟠 **High** | Unchanged — modeled ~-28% to -32% pool-basis in a genuine recession |
| Liquidity risk (OMCL specifically) | 🟡 **Moderate** | Unchanged — thin-spread small-cap |
| Single-stock concentration (NVDA+OMCL combined) | 🟢 **Low-Moderate** | Clean vs. both triggers, ~2.1pp/~7.1pp buffers |
| Hedging coverage | 🔴 **Severe gap** | Unchanged — standing defensive-sleeve ask still unbuilt, now multiple weeks overdue, and a 3-day governance event cluster starts tomorrow with it still unbuilt |
| Cash buffer adequacy | 🟢 **Low** | 12.82% of pool, just under BR's ~14% target — minor, not urgent |

---

## 1. Correlation analysis between holdings

- **NVDA ↔ VTI: high positive correlation, unchanged.** VTI (31.90% of equity) is cap-weighted and Mag-7/semis-heavy; it will not decouple from whatever NVDA does around this week's testimony cluster.
- **NVDA ↔ VXUS: moderate positive correlation.** Weaker than VTI but real.
- **NVDA ↔ OMCL/GEHC/XLE: this book's one genuine diversification win.** No new stress-day evidence today (a mixed, catalyst-free morning), but the 11/19/11/24 decoupling episodes remain the operative evidence.
- **OMCL ↔ GEHC: low-to-moderate correlation.** Unchanged.
- **XLE ↔ everything else: low correlation, occasionally negative.** The book's cleanest hedge-like asset structurally.
- **Practical read, unchanged: a 2-cluster book** — a large, correlated "growth/rate-sensitive" cluster (NVDA, VTI, VXUS, and to a lesser extent OMCL/GEHC's growth premium) at ~75-80% of equity, vs. a small genuinely-idiosyncratic cluster (XLE, OMCL/GEHC on name-specific news) at the rest. **This week specifically tests that structure**: if NVDA sells off hard on testimony-week headlines, VTI/VXUS will likely be dragged with it even though neither is NVDA-specific risk.

## 2. Sector concentration risk, with percentage breakdown (% of equity)

| Sector / look-through bucket | % of Equity | Notes |
|---|---|---|
| Technology / Semiconductors (NVDA direct) | 8.87% | Single idiosyncratic name, largest unrealized % loss alongside OMCL, and the name with a confirmed catalyst inside 24 hours |
| Technology look-through (embedded in VTI + VXUS) | ~14-15% (est.) | Cap-weighted index tech/semis weighting, not visible on the position list |
| **Total AI/semis/tech look-through exposure** | **~23-24%** | **The book's real concentration number — nearly 1-in-4 dollars of equity is wired to this one factor, heading into testimony week** |
| Broad US equity (VTI, ex-tech look-through) | ~17% | Diversified within the US market |
| Broad ex-US equity (VXUS, ex-tech look-through) | ~15% | Diversified internationally, adds currency risk (see §3) |
| Healthcare (OMCL + GEHC combined) | 16.41% | Two different healthcare sub-sectors, moderate-correlation, both idiosyncratic single names |
| Energy (XLE) | 13.06% | Diversified 24-holding basket, exempt from single-name veto per standing rule |

**Flag, unchanged: the position-list view undercounts tech/AI concentration by roughly 2.5x.** No mechanical trigger on this book watches the look-through number — only direct NVDA weight and NVDA+OMCL combined weight are gated, and both are clean while the real exposure that would actually get hurt by a bad testimony week sits unmonitored at ~23-24%.

## 3. Geographic exposure and currency risk factors

- **US-domiciled/listed: NVDA, OMCL, XLE, GEHC, VTI — ~90.96% of equity on a listing basis.** NVDA, OMCL, and GEHC all carry real non-US revenue exposure regardless (NVDA's guide still assumes zero China data-center compute revenue — a baked-in policy risk directly connected to this week's China-ties investigation, not a diversifier).
- **VXUS: 29.80% of equity, 100% foreign-market exposure (developed + EM), fully unhedged currency risk.** The book's only deliberate currency diversifier — and it tends to move with, not against, the US-cluster risk-off days this book has already lived through.
- **No direct emerging-market, commodity-currency, or hedged-FX instrument held.** Unchanged.

## 4. Interest rate sensitivity for each position

| Symbol | Rate sensitivity | Why |
|---|---|---|
| NVDA | **High** | Long-duration growth DCF; MS's model has repeatedly swung NVDA between undervalued/overvalued purely on WACC/risk-free-rate inputs with zero fundamentals change |
| OMCL | **High** | Small-cap growth-ish healthcare IT; same WACC-sensitivity profile as NVDA |
| GEHC | **Moderate-High** | Mid/large-cap medtech with a real growth premium; a coordinated WACC rebuild has previously flipped it to mildly overvalued on a rate move alone |
| VTI | **Moderate** | Broad index, but cap-weighted toward the same rate-sensitive mega-cap growth names that drive NVDA's own sensitivity |
| VXUS | **Moderate** | Lower US-growth weighting reduces sensitivity somewhat, but global rate co-movement limits the offset |
| XLE | **Low** | Cash-generative energy; historically the least rate-sensitive name in the book |

**Aggregate read, unchanged: roughly 85%+ of equity sits in names with moderate-to-high rate sensitivity.** The rule 6a pause remains correctly in force; its underlying data point (5.051%, 11/19) is now **11 days stale** heading into the 12/9 FOMC meeting — a process gap this desk has now flagged for multiple consecutive cycles. The team has no live bond-yield data source, only web search, and web search has not surfaced a same-week Treasury print in over a week.

## 5. Recession stress test — estimated drawdown

| Symbol | % of Pool | Assumed recession drawdown | Contribution to pool drawdown |
|---|---|---|---|
| NVDA | 7.74% | -50% to -60% | -4.2pp |
| VTI | 27.82% | -25% to -35% | -8.3pp |
| VXUS | 25.98% | -25% to -35% (+ currency drag) | -7.8pp |
| OMCL | 7.88% | -30% to -45% | -3.0pp |
| XLE | 11.39% | -35% to -45% (demand destruction) | -4.6pp |
| GEHC | 6.43% | -20% to -30% (more defensive) | -1.6pp |
| Cash | 12.82% | 0% | 0pp |

**Estimated pool-basis drawdown in a genuine recession scenario: roughly -28% to -32%, on top of the -4.795% already accumulated.** That would bring the pool to roughly the **~$32-34 range** from today's $47.60, a cumulative ~34-36% loss from the original $50 base — unchanged from every prior cycle's read. This is a model estimate (Claude's own analysis built on historical analogues, not a sourced third-party stress model) and should be read as directional, not precise. Note this is a *macro* recession scenario — it does not model the narrower, faster, NVDA-specific governance-shock scenario covered separately in §8, which could hit harder and faster on this book's single most exposed name without needing a broad recession at all.

## 6. Liquidity risk rating, per holding

| Symbol | Liquidity rating | Why |
|---|---|---|
| NVDA | **Low risk** | Mega-cap, among the most liquid single names on the market in normal sessions — though testimony-week volume/volatility could temporarily widen spreads intraday |
| VTI | **Low risk** | Massive, highly liquid broad-market ETF |
| VXUS | **Low risk** | Large, liquid international ETF |
| XLE | **Low risk** | Large, liquid 24-holding sector ETF |
| GEHC | **Low-Moderate risk** | Large-cap medtech, generally liquid, but a step down from the mega-caps/ETFs above |
| OMCL | **Moderate-High risk** | Small-cap (~$1-2B); this book has repeatedly logged wide bid/ask spreads on OMCL in thin sessions — the one name where a forced exit in a stress scenario could realistically suffer real slippage |

Live spreads this run (~09:41 ET): NVDA $148.34/$148.37 (~0.02%, tight), VTI/VXUS/XLE/GEHC all tight regular-session spreads, OMCL $34.90/$35.40 (~1.4% — normal regular-session width). No liquidity-rating changes.

## 7. Single stock risk and position sizing recommendations

- **NVDA (8.87% equity / 7.74% pool):** below both its own 10.5% drift trigger and the 25%/20% combined-concentration lines. That is a weight conclusion, not a safety conclusion — **this is event risk, not sizing risk, and the event is tomorrow.** With Huang's own status in the press unresolved (stepped down vs. reinstated — this search could not confirm either way) and testimony running three straight days (12/1-12/3), the honest position is: current sizing is small enough that this book survives a bad outcome, but "survives" is not the same as "hedged." **Recommendation: hold current sizing, do not add** (rule 20/6a already block this regardless); do not treat a quiet pre-testimony morning as a signal the event risk has faded.
- **OMCL (9.04% equity / 7.88% pool):** still the book's single worst performer (-25.0% unrealized), cushion to MS's $33.00 floor narrowed slightly to +6.7% on today's small pullback. Small-cap, real liquidity risk (§6). **Recommendation: no add** (DCA gate deeply unfired); size remains appropriately contained.
- **GEHC (7.37% equity / 6.43% pool):** the book's best-performing satellite (+22.4%), and the single closest live mechanical gate on the entire book at ~1.07pp from BR's 7.5%-of-pool trim trigger — moved slightly *further* from firing today on GEHC's own -0.79% pullback, not closer. **Recommendation: no action needed yet, honor the trim mechanically the moment it fires.**
- **XLE (13.06% equity / 11.39% pool):** diversified basket, genuinely uncorrelated performer most weeks, +1.33% this morning while NVDA was down — exactly the decoupling behavior this desk credits it for. No sizing concern.

## 8. Tail risk scenarios, with probability estimates (Claude's own analysis, not a sourced probability model)

| Scenario | Rough probability (next 1-2 weeks, given the confirmed catalyst) | Impact if it hits |
|---|---|---|
| **NVDA governance testimony cluster (12/1-12/3) produces an adverse surprise** — a damaging transcript leak from the closed-door sessions, a hostile public Senate Banking appearance on 12/3, or confirmation that Huang's CEO status is genuinely unresolved/contested | ~10-15% (raised from the prior cycle's 5-8% given today's confirmed date, escalating press framing, and the unresolved CEO-status reporting — this is a probability-of-adverse-outcome estimate, not a probability the hearings happen, which is now ~100%) | Severe — this book has already seen NVDA move -13% intraday and swing 40+ points peak-to-trough on governance headlines alone; three consecutive days of hearings is three consecutive chances for a damaging headline, not one |
| AI-capex/semis sector-wide repricing ("AI bubble" correction) | ~20-25% | High — NVDA/VTI (tech-heavy) down 30-50%, dragging the look-through ~23-24% tech exposure hard |
| Oil/Hormuz-Red Sea geopolitical escalation or sudden de-escalation | ~15-20% | Moderate, two-sided — XLE could move sharply either direction |
| Renewed inflation/rate-hike cycle (10yr sustained above 5.5%, relevant into the 12/9 FOMC) | ~10-15% | High for the rate-sensitive cluster (§4) — would compress NVDA/OMCL/GEHC valuations further on top of already-stretched multiples |
| OMCL or GEHC idiosyncratic earnings/guidance miss | ~15-20% any given quarter (typical small/mid-cap base rate) | Moderate — contained by position size |

## 9. Hedging strategies to reduce the top 3 risks (equities-only — no options available)

Top 3 risks, unchanged in kind but sharper in timing this week: (1) ~23-24% look-through AI/semis/tech concentration walking into a 3-day NVDA governance-event cluster, (2) zero defensive/low-beta sleeve, (3) unhedged FX exposure via VXUS compounding risk-off days.

1. **Build the standing-requested defensive sleeve — now with a dated reason to prioritize it.** A small allocation to a low-volatility or defensive-sector equity ETF (consumer staples, utilities, or a low-volatility factor fund) remains the single most direct answer to risk #2. This has been asked for across multiple cycles; it is still unbuilt, and this book now has a confirmed, dated, multi-day event risk arriving before it exists.
2. **Lean further into the diversification that already worked.** XLE and the healthcare pair (OMCL/GEHC) proved out as genuine decouplers on 11/24 and again this morning (XLE +1.33% while NVDA was -1.42%). Modestly growing that non-tech sleeve (within existing discipline/sign-off) directly dilutes the look-through tech concentration.
3. **Treat cash as the real hedge in an equities-only, no-options book.** At 12.82% of pool, cash is the only asset here with zero correlation to any of the above scenarios. If GEHC's drift-trim trigger fires this week (it is the closest live gate), the proceeds should go toward cash/the defensive sleeve, not back into the correlated growth cluster, specifically because the testimony cluster lands this same week.
4. **No further unhedged FX exposure.** VXUS is already the book's full currency bet; a second unhedged international or EM-equity position would compound risk #3, not diversify it.

## 10. Rebalancing suggestions, with allocation percentages

Current (% of pool): NVDA 7.74% / VTI 27.82% / VXUS 25.98% / OMCL 7.88% / XLE 11.39% / GEHC 6.43% / Cash 12.82% (≈100.0%).

- **No rebalancing is mechanically triggered today** (all gates checked above are clean). This section is a risk-informed suggestion, not an instruction — any actual trade needs BR's allocation sign-off and fresh MS/BW cross-vetting per standing rule 6.
- **If a discretionary rebalance is ever entertained, the risk-informed direction is unchanged: trim the growth/rate-sensitive cluster (NVDA/VTI) modestly in favor of the defensive sleeve in §9 and/or the cash buffer**, specifically to cut the ~23-24% look-through tech number, not just the 7.74% NVDA line item the existing mechanical triggers watch.
- **GEHC's drift-trim trigger (~1.07pp from firing) remains the one gate most likely to activate on its own** — when/if it does, the standing instruction (trim to the 6%-of-pool band-midpoint) should be honored mechanically, with proceeds split toward the defensive sleeve and cash per §9.3, not reinvested into the already-concentrated growth cluster.
- **Cash buffer (12.82% of pool) sits just under BR's ~14% target** — modest room to build it further exists without breaching any stated floor.

---

*Radical transparency note: this report does not predict that the testimony cluster will hurt the book — it might not; markets have shrugged off worse this year. What it will not do is let a quiet Monday pre-market serve as evidence the risk has receded. The facts that changed today are: the hearing dates are now independently confirmed (not just BR's prior read), the press framing is escalating, and Huang's own current status is reported inconsistently across sources. None of that is priced into this report's grade via vibes — the grade holds at D because no mechanical gate fired and no structural fact about the held positions themselves changed — but the single biggest risk section exists precisely to say the quiet part out loud before Tuesday, not after.*
