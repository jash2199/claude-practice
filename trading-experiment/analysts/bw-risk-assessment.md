# BW Risk Assessment — 2026-12-22, ~09:43 ET / 14:43 UTC

## Overall portfolio risk grade: **D-** (held — twelfth consecutive report at this level)

## Single biggest risk right now
**NVDA carries an unhedgeable, live, multi-front tail risk — and this desk has zero tools to hedge it.** The book's largest single-name holding (7.27% of pool) sits -32.85% underwater on an already-fired governance disqualifier (Huang resignation/reinstatement arc), a *still-unsigned* chip-export-control package (MATCH Act + AI OVERWATCH Act + Chip Security Act, passed House 331-0 and Senate by unanimous consent in the last 48 hours, awaiting a presidential signature whose outcome is genuinely uncertain), and a delinquent-10-Q/internal-controls overhang that has never fully resolved. With no options and no shorting in this book's toolbox, the only lever against any of this is position size — and this desk has said for weeks that size is already appropriately small. There is nothing left to do here but watch, which is itself the risk: a name with this much idiosyncratic, legislatively-live tail exposure should not be a "nothing left to do" position.

Live pull this run (`get_portfolio` / `get_equity_positions` / `get_equity_quotes`, ~09:43 ET, Tuesday regular session, second day after the XLE/SGOV trade): pool **$46.193** of $50 base (**-7.61%**), cash exactly $50.00 (zero deployable outside SGOV, confirmed per yesterday's full cash-to-SGOV sweep).

## Portfolio snapshot (live, this run)

| Position | Weight (pool) | Unrealized P&L | Sector / role |
|---|---|---|---|
| NVDA | 7.27% | **-32.85%** | Semis/AI, satellite — governance + export-policy tail risk |
| VTI | 28.49% | -3.15% | US broad-market core |
| VXUS | 25.83% | -8.21% | Ex-US broad-market core (unhedged currency) |
| OMCL | 7.47% | **-30.94%** | Healthcare tech satellite — bear-floor watch |
| XLE | 7.02% | +7.01% | Energy satellite — valuation extreme, broken hedge-correlation |
| GEHC | 6.21% | +14.79% | Healthcare equipment satellite — unaddressed drift |
| SGOV | 17.71% | ~flat | Reserve sleeve (new 12/22, T-bill fund) |

NVDA+OMCL combined: 14.74% (clear of the 20%/25% concentration triggers). Core (VTI+VXUS): 54.32%. Satellite (NVDA+OMCL+XLE+GEHC): 28.0%. Reserve (SGOV): 17.71%.

## 1. Correlation analysis between holdings

- **Growth/duration cluster (NVDA + VTI + VXUS, 61.59% of pool):** all three share sensitivity to the same macro factor — rate expectations and AI-capex sentiment. Today's selloff shows the limits of that correlation: NVDA -4.4% intraday on an idiosyncratic policy catalyst, while VTI (-0.9%) and VXUS (-0.7%) moved only modestly — the broad market is *not* fully re-rating on NVDA-specific news, which is good news for diversification but means VTI/VXUS offer little protection if the NVDA-specific risk is what actually fires.
- **Healthcare pair (OMCL + GEHC, 13.68%):** different sub-segments (pharmacy automation vs. imaging/diagnostics equipment) but both tied to hospital capex cycles and credit conditions — genuine diversification from tech/energy, but not fully independent of each other or of a credit-tightening recession scenario.
- **XLE's correlation has structurally broken, and this is not new information this desk is only now noticing — it's the reason BR cut XLE's target from 10.5% to 7.0% two days ago.** XLE was bought as a Hormuz/supply-shock hedge; it is now rallying hardest on quiet macro days (+1.6% today, the single best performer, on zero energy-specific news) and lagging on the actual geopolitical catalysts it was meant to hedge. **Treat XLE as a standalone valuation-extreme bet, not as insurance for anything else in this book.**
- **SGOV (17.71%) is the one genuinely uncorrelated holding** — a real shock absorber, not a hedge dressed up as one. This is the single most constructive structural change to the book's correlation profile since inception.

## 2. Sector concentration risk

| Sector / bucket | % of pool |
|---|---|
| Diversified core equity (VTI+VXUS, incl. embedded mega-cap tech look-through) | 54.32% |
| Semiconductors / AI (NVDA) | 7.27% |
| Healthcare (OMCL + GEHC) | 13.68% |
| Energy (XLE) | 7.02% |
| Cash-equivalent / reserve (SGOV) | 17.71% |

Per rule 8 (look-through, not face-value, concentration): VTI and VXUS both carry meaningful embedded Big Tech/AI-adjacent weight themselves, so the book's *true* AI/tech exposure exceeds the 7.27% NVDA face-value figure once look-through is applied — this desk has flagged this before and it remains unquantified for lack of fund-level holdings data in this environment. Flagging again rather than letting it go stale.

## 3. Geographic exposure and currency risk

- **Unhedged ex-US exposure: 25.83% via VXUS** — deliberate and previously acknowledged, unchanged this run. A dollar-strength episode (plausible if the Fed holds firm against a still-live rate-shock backdrop) would be a direct drag on this sleeve independent of local-market performance.
- Everything else (NVDA, VTI, OMCL, XLE, GEHC, SGOV) is USD-denominated, domestically-domiciled. No direct emerging-market or non-USD rate exposure.
- Geographic/currency grade: **Low-Moderate**, unchanged.

## 4. Interest rate sensitivity by position

| Position | Rate sensitivity | Why |
|---|---|---|
| NVDA | **High** | Long-duration growth cash flows; discount-rate-sensitive on top of its own idiosyncratic risk |
| OMCL | **High** | Small-cap growth profile, higher cost-of-capital sensitivity |
| VXUS | Moderate-High | Equity duration + USD/foreign-rate differential effects |
| VTI | Moderate | Broad-market duration, large-cap-weighted (lower than pure growth) |
| GEHC | Moderate | Large-cap, but still equity duration |
| XLE | **Low** (direct) | Driven by oil/commodity and now by its own broken correlation, not by rates |
| SGOV | **Inverse / minimal price risk** | Ultra-short T-bill duration — price barely moves with rates; main exposure is reinvestment-yield risk if the Fed cuts |

**Data-gap note, repeated from prior reports and still unresolved:** this environment's egress proxy continues to block direct pulls from treasury.gov/federalreserve.gov. Freshest externally-sourced 10-year figure found this run is **Dec 18, 2026, ~4.84-4.98%** (two WebSearch-sourced figures diverge, likely par-yield vs. secondary-market convention — flagged, not resolved) — **4 calendar days stale**, the gap has widened since the 12/14-12/15 reading cited in recent reports. Fed funds remains 4.00-4.25% (no meeting since). **Rule 6a's rate-shock pause (block on new core/satellite adds from cash) stands** on any reading in the mid-4.8%s-plus range; this desk cannot currently verify whether the pause's own ~4.75% unlock line has been crossed with the precision the policy deserves. Standing recommendation to Jash, now repeated enough cycles that rule 14 applies: **grant this environment egress to one primary rate source**, or formally accept WebSearch-snippet convergence as this book's permanent ceiling on precision for a policy-relevant trigger.

## 5. Recession stress test

Methodology: apply typical-bear-market drawdown assumptions per holding to current weights, incremental to the already-realized -7.61% pool loss.

| Position | Weight | Stress drawdown assumption | Contribution |
|---|---|---|---|
| NVDA | 7.27% | -50% (high-beta semis + live idiosyncratic overhang) | -3.64pp |
| VTI | 28.49% | -32% (typical broad-market bear) | -9.12pp |
| VXUS | 25.83% | -32% (ex-US bear + currency drag) | -8.27pp |
| OMCL | 7.47% | -22% (hospital-capex-sensitive) | -1.64pp |
| XLE | 7.02% | -40% (energy is demand-cyclical in a *demand-driven* recession — note below) | -2.81pp |
| GEHC | 6.21% | -17% (more defensive, patient-safety-critical capex) | -1.06pp |
| SGOV | 17.71% | ~0% (possibly +1-2% if the Fed cuts into a recession) | ~0.00pp |
| **Total modeled incremental drawdown** | | | **≈-26.5pp** |

**Combined with the already-realized -7.61%, this models to roughly -34% from the $50 base in a recession scenario** — an improvement from the prior report's -28.1% *incremental* figure once the SGOV sleeve's genuine ballast is credited (SGOV's 17.71% weight at ~0% stress is the single biggest reason this number isn't worse; a pre-SGOV version of this same table would have modeled closer to -32pp incremental).

**Important correction to this book's own framing, not a new finding but worth stating plainly:** XLE is **not** a recession hedge. Energy demand collapses in demand-driven recessions (2008: XLE -40%+ peak-to-trough; 2020: -50%+) — it only outperforms in *supply-shock/inflationary* recessions, which is a different and narrower scenario than "Goldman's 20% recession odds" generically implies. BR's own 12/21 correlation-breakdown finding already established XLE isn't behaving as a hedge day-to-day; this stress test shows the same conclusion holds in the tail scenario this book should care about most.

**Macro inputs (dated, degrading in freshness):** Goldman Sachs 12-month US recession probability **20%** (raised from 15%, dated **Dec 14, 2026 — 8 days stale**, freshest found). No fresher JPMorgan or comparable institutional 2027-specific estimate found this run; a cited prediction-market figure (~27.5%) is unsourced/undated and not used. VIX: freshest confirmed close **Dec 16, 2026 at 23.77** (6 days stale), 2026 closing high 35.89 (11/20) — trend into mid-December reads choppy/modestly elevated (low-20s), not confirmed through today. Recommend the next run push harder for a same-day VIX/recession-odds read given how stale both inputs have become.

## 6. Liquidity risk by holding

| Holding | Liquidity rating | Note |
|---|---|---|
| VTI, VXUS, SGOV | 🟢 Low | Deep, high-AUM funds; immaterial at this book's size |
| NVDA, GEHC | 🟢 Low | Large-cap, tight spreads at live quote |
| XLE | 🟢 Low | Sector ETF, tight spread ($61.50/$61.52 this run) |
| OMCL | 🟡 Low-Moderate | Smaller-cap, relatively wider spread ($32.45/$32.88 this run, ~1.3%) — immaterial in dollar terms at this size, but the widest on the book |

No liquidity concern changes any sizing or trade recommendation below — flagged for completeness per the mandate, not as an action item.

## 7. Single-stock risk and position-sizing recommendations

- **NVDA (7.27%):** Correctly sized relative to the 18-20% single-name trigger and the 25% combined trigger — this is not a sizing failure. It is, however, the book's largest source of *unhedgeable* risk, and that distinction matters: a position can be "properly sized" by this book's own mechanical rules and still be the single biggest thing that could hurt it, because mechanical caps govern drift, not tail exposure. **No sizing change recommended today** — the legislative package is still unsigned and acting on an unresolved outcome would be exactly the "no same-minute decisions" mistake this book has avoided for months — but this desk flags explicitly that if the bill is signed with teeth that reach NVDA's own chip sales (not just equipment-makers), that is a same-day re-read trigger this desk expects the team to honor without waiting for a price move to force the question.
- **OMCL (7.47%, -30.94% unrealized):** Cushion to MS's $29.00 bear floor has compressed to **~11.9%** (from ~12.76% as of yesterday's close-basis read) — continuing the narrowing pattern this desk has tracked for weeks. Not yet breached. No action recommended; the standing structural-break-only contingency plan remains the right framework.
- **GEHC (6.21%, +14.79% unrealized) — this desk repeats, for the third-plus consecutive report, the finding that this is now the book's top *process* risk, not a market risk.** GEHC is 2.21 percentage points over BR's own 4% target, sitting just 0.29pp below the 6.5% pool-weight threshold BR's own proximity-persistence rule names as the line that starts a shortened 3-run review clock. This desk is not asking for a new rule — BR already wrote one. This desk is asking why a position that has met every informal condition for a trim recommendation (large unrealized gain, meaningful drift over target, two other desks independently flagging it) gets to wait for a mechanical clock to start counting before anyone acts, when the clock's own trigger condition is one tick away. **Radical transparency: this is the book tolerating a known, named, quantified drift because no gate has formally fired yet — that is process complacency, not discipline.**

## 8. Tail risk scenarios with probability estimates

| Scenario | Rough probability | Portfolio impact |
|---|---|---|
| NVDA export-bill signed with teeth reaching chip sales directly | ~25-35% (bill has cleared both chambers; signature outcome genuinely uncertain given Trump's prior sympathy to Nvidia) | NVDA -15% to -30% single-session → **-1.1 to -2.2pp** pool |
| US recession materializes within 12 months | ~20% (Goldman, dated 12/14) | **≈-26.5pp** incremental, per stress test above |
| OMCL structural break (real guidance cut / contract loss, not just price) | ~10% | OMCL -20% further → **-1.5pp** pool |
| XLE valuation-extreme mean-reversion toward MS's fair value (~$36.7, -40% from live $61.51) | Elevated and arguably underappreciated — four consecutive desks (MS/BW/GS/BR) have now flagged the extreme itself, though none has priced a reversion probability | -40% on 7.02% weight → **-2.8pp** pool |
| Broad AI-capex sentiment de-rating (an OpenAI-revenue-stall-type scare, as already touched this book 12/4) | ~15-25% over 3 months (elevated VIX trend, live legislative overhang) | VTI+VXUS+NVDA jointly -10% → **-6.2pp** pool |

## 9. Hedging strategies for the top 3 risks (equities-only toolbox — no options)

1. **NVDA unhedgeable tail risk.** With no options/shorting available, the only real lever is size and dry powder. Size is already appropriately small; the lever this desk recommends leaning on harder is the **reserve sleeve (SGOV, now 17.71%)** — continue treating it as the shock absorber for exactly this kind of single-name event, and resist any temptation to redeploy it into NVDA on a post-signature dip before a fresh MS/BW cross-vetted read exists, however the price reacts.
2. **Recession/broad-market risk.** The SGOV sleeve is already the correct equities-only answer here (cash-equivalent ballast, zero equity beta) — this desk credits the trader for building it this week, genuinely, not as a backhanded compliment. If further de-risking is wanted, the marginal dollar should go to SGOV or a genuinely defensive/low-beta sector (utilities, staples) rather than to equity beta of any kind, including "safe-looking" large caps.
3. **XLE's broken-hedge/valuation-extreme risk.** The only honest equities-only hedge against a name whose own correlation has decoupled from its intended purpose is **not holding more of it, and not relying on it to hedge anything else.** BR's target cut to 7.0%/8.5% already does the right thing; this desk's only addition is to recommend the team stop describing XLE internally as "the hedge" in any context until a fresh MS/GS read shows the correlation has actually re-established — language shapes how a position gets treated under pressure.

## 10. Rebalancing suggestions

| Position | Current | Suggested band | Action |
|---|---|---|---|
| NVDA | 7.27% | ≤18-20% (existing trigger) | Hold — no change |
| VTI | 28.49% | ~26% (BR's 10/19 core tilt) | Minor drift (+2.49pp), not material; no action |
| VXUS | 25.83% | ~27% (BR's 10/19 core tilt) | Minor drift (-1.17pp), not material; no action |
| OMCL | 7.47% | No formal target; DCA gate at pool ≥$52.50 | Hold — gate not close ($6.31 away) |
| XLE | 7.02% | 7.0% target / 8.5% ceiling (revised 12/22) | **On target** — hold, resist re-drift |
| GEHC | 6.21% | 4.0% target (BR) | **Over target by 2.21pp — this desk recommends trimming toward 4.0-4.5% now**, not waiting for the 6.5%-close/3-run-clock mechanism to start counting. This is a repeated recommendation, now logged for the record as unaddressed across multiple cycles. |
| SGOV | 17.71% | No formal target set yet | Recommend BR set an explicit reserve-sleeve target/band now that it exists, rather than letting it float by default |

---

*BW Risk Assessment — radical transparency stance: nothing above is softened. The book genuinely improved its structural risk profile this week — the SGOV reserve sleeve is real ballast, and XLE's target cut correctly stopped treating a broken-correlation position as a hedge. Credit given where earned. But GEHC's drift is now a multi-cycle, fully-quantified, repeatedly-flagged gap that the book is tolerating purely because no mechanical gate has fired yet, and NVDA's governance/export-policy tail risk remains exactly as unhedgeable today as it was the first time this desk named it — a live legislative signature away from testing that gap for real. A risk desk's job is to say this before the gate fires, not after.*
