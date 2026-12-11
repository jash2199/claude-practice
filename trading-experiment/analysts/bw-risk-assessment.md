# BW Risk Assessment — 2026-12-11, ~13:43 ET

## Overall portfolio risk grade: **D** (downgraded from this morning's D+, for one new fact below — not because NVDA/OMCL's drawdown problem has changed)

## Single biggest risk right now: **XLE — the sleeve this desk and BR have both repeatedly called "the book's best risk-adjusted holding" is now shown by MS's first-ever ground-up rebuild (delivered this morning, 6+ cycles overdue) to be -40.6% overvalued at base case, with a bear-case fair value as low as ~$19/sh (-68% from today's price) — and that entire call rests on whether an Iran/Hormuz-driven Brent premium holds. A government-funding deadline tied explicitly to Iran-war-supplemental funding resolves tonight (12:01 AM ET Sat 12/12), one way or another, while this account sits unattended for the weekend.**

This is a correction to this desk's own prior framing, stated plainly per mandate: every BW report this quarter (including this morning's) has described XLE as the book's "best risk-adjusted" or "most cushioned" position, on the strength of its unrealized gain alone. That was never a valuation judgment — it was a price-performance observation — and MS's rebuild this morning shows the two are not the same thing. A position can be up +2.8% unrealized and still be the single most assumption-fragile, worst-valuation-gap holding in the entire book. Both are true of XLE right now.

---

## Live portfolio snapshot (ground truth, Robinhood `get_portfolio` / `get_equity_positions` / `get_equity_quotes`, this run, ~18:42 UTC / 13:42 ET)

| Symbol | Qty (sh) | Avg cost | Last price | Value | Today's move | Unrealized P&L | % of equity | % of pool* |
|---|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $128.315 | $3.19 | +2.19% | **-36.30%** | 8.04% | 6.97% |
| VTI | 0.036690 | $370.40 | $350.525 | $12.86 | +0.87% | -5.37% | 32.47% | 28.13% |
| VXUS | 0.154525 | $84.13 | $78.495 | $12.13 | +0.47% | -6.70% | 30.62% | 26.54% |
| OMCL | 0.106405 | $46.99 | $32.18 | $3.42 | +2.39% | **-31.52%** | 8.65% | 7.49% |
| XLE | 0.086775 | $57.62 | $59.245 | $5.14 | **-4.12%** | +2.82% | 12.98% | 11.25% |
| GEHC | 0.036393 | $68.69 | $78.71 | $2.86 | +1.12% | +14.59% | 7.23% | 6.27% |
| **Equity total** | | | | **$39.61** | | | 100% | 86.63% |
| Deployable cash | | | | $6.11 | | — | — | 13.37% |
| **Trading pool\*** | | | | **$45.72** | | | | 100% |
| Off-limits reserve | | | | ~$50.00 | | | | n/a |
| **Account total** | | | | **$95.72** | | | | |

\*Pool = equity value + deployable cash above the ~$50 reserve floor (BR's targets: VTI 26% / VXUS 27% / NVDA 7% / XLE 12% / GEHC 4% / OMCL 10% / Cash 14%). **Pool: -8.57% vs. the $50 base** — a modest improvement vs. this morning's -9.17%, driven almost entirely by XLE's own decline being more than offset by the other five positions all trading green. `get_equity_orders` since 12/10: confirmed **zero** trades. **Gate check:** NVDA drawdown-review gate (confirmed close <~$114.00) — today's live price ($128.315) is ~12.6% above the line, **not fired**. OMCL bear-case floor (MS, $29.0) — today's $32.18 sits ~11.0% above it, **not breached**. GEHC drift-trim gate (7.5% of pool) — at 6.27%, **1.23pp away, not fired**. XLE ceiling (13% of pool) — at 11.25%, **1.75pp away, not fired** (today's decline pulled it further from the ceiling, not closer). NVDA+OMCL combined — 16.69% of equity / 14.46% of pool, comfortably clear of the 20%/25% triggers.

---

## Heat map summary

| Risk category | Level | Note |
|---|---|---|
| Correlation / diversification failure | 🟢 **Not confirmed today** | Mirror image of 12/10: five of six positions green, only XLE red — but see the valuation note below, this is not the same as XLE "working" as a hedge |
| Sector concentration | 🟡 **Elevated** | Diversified core (VTI+VXUS) 63.1% of equity; healthcare (OMCL+GEHC) 15.9%; energy (XLE) 13.0% — all unchanged in character |
| Geographic / currency | 🟢 **Low** | VXUS remains the only real diversifier; FX risk itself modest |
| Interest rate sensitivity | 🟡 **Elevated** | No fresh rate catalyst; tonight's shutdown risk is fiscal/political, not a rate-market event, but worth tracking if it drags into next week |
| Recession stress (modeled) | 🔴 **Severe** | NVDA/OMCL already near/past modeled recession drawdown ranges pre-recession; XLE's own new bear case (-68% from today) is effectively an oil-demand-shock scenario sitting on the sheet right now, not a hypothetical |
| Liquidity | 🟢 **Low** (all names) | No change — see §6 |
| Single-stock / sizing risk | 🔴 **Severe** | NVDA -36.3% and OMCL -31.5% unrealized, both gated but gates distant; XLE now also carries the widest valuation-gap on the sheet despite being in profit |
| Valuation-gap risk (XLE) | 🔴 **New, severe** | -40.6% overvalued at base case per MS's first ground-up rebuild; entirely dependent on the Hormuz Brent premium holding |
| Tail risk (NVDA governance) | 🟡 **Unchanged, unfired** | Three-leg disqualifier still unfired; this morning's "live hearing today" correction stands |
| Binary macro event (shutdown/Iran funding) | 🔴 **New, live, resolves tonight** | Directly tied to the same Hormuz/Iran premium XLE's valuation now depends on; resolves over an unattended weekend |
| Rebalancing discipline | 🟢 **Clean** | All four live weight-based gates (NVDA drawdown, OMCL floor, GEHC trim, XLE ceiling) exist and are all unfired — the open gap is that XLE has no *valuation-based* gate the way OMCL/GEHC do |

---

## 1. Correlation analysis between holdings

- **Today is the clean mirror of 12/10's all-red session, but it should not be read as "diversification working."** NVDA (+2.19%), VTI (+0.87%), VXUS (+0.47%), OMCL (+2.39%), and GEHC (+1.12%) are all green; only XLE (-4.12%) is red, continuing a run this book's own run notes clock as a fourth straight down session. A single holdout name on an otherwise green day is not evidence of hedge effectiveness — it's a reminder that XLE trades on its own commodity-linked factor, independent of the rest of the book, in both directions.
- **The XLE decline itself has no dated, sourced catalyst found by any desk today** (this desk's own fresh search, GS's six dedicated searches, and MS's rebuild all hit the same dateline wall) — but MS's rebuild gives a structural reason the slide is unsurprising regardless of a same-day headline: at ~$90/bbl spot Brent, XLE is pricing a premium over the ~$65-75 band both XOM and CVX use for their own planning, and any day the premium eases even slightly, the position has further to fall than its recent price action would suggest.
- **GEHC/OMCL moved together again today (+1.12%/+2.39%)** with no shared catalyst found — consistent with both simply riding a calmer tape for non-energy risk assets.
- **NVDA's price (+2.19%) continues to decouple from its own governance/political headline risk** — up on the day despite an unresolved congressional-scrutiny overhang, consistent with this desk's standing view that the market has largely priced the known story and is trading on fundamentals/sector sentiment day to day.

## 2. Sector concentration risk

| Sector | Holdings | % of equity |
|---|---|---|
| Diversified broad equity (US + ex-US) | VTI, VXUS | **63.09%** |
| Healthcare (two single names) | OMCL, GEHC | **15.88%** |
| Semiconductors/AI | NVDA | **8.04%** (understated — embedded again inside VTI's own tech weight) |
| Energy | XLE | **12.98%** |

Unchanged in character from this week's prior reports. The new fact (MS's XLE rebuild) doesn't change the *weight*, but it changes what that 13% of pool actually represents: not a stable, lower-volatility hedge sleeve, but the single most assumption-dependent valuation call on the entire sheet, now that it's been priced properly for the first time.

## 3. Geographic exposure and currency risk

- **VTI:** 100% US equity, USD.
- **VXUS:** ex-US developed + emerging — the book's only real FX diversification sleeve; essentially flat today (+0.47%).
- **NVDA, OMCL, GEHC:** US-domiciled, USD. NVDA's cross-border exposure remains regulatory/political (export controls, the ongoing congressional scrutiny), not currency.
- **XLE (XOM/CVX-heavy):** USD-denominated, but the underlying commodity (Brent) is a globally-set price with its own geopolitical risk factor (Hormuz) distinct from either equity-market or FX risk — worth tracking as its own category, not folded into "US equity" risk.
- **Net assessment unchanged:** direct FX risk is modest; the book's real cross-border risk concentration is split between NVDA (political/regulatory) and XLE (commodity-geopolitical), not currency per se.

## 4. Interest rate sensitivity by position

| Position | Rate sensitivity | Today's move, in context |
|---|---|---|
| NVDA | **High** | +2.19% — no fresh rate catalyst found; reads as sector/sentiment-driven |
| VTI | **Moderate-High** | +0.87% |
| VXUS | **Moderate** | +0.47% |
| OMCL | **Moderate** | +2.39% |
| GEHC | **Moderate-Low** | +1.12% |
| XLE | **Low** | **-4.12%** — commodity/sector-specific, not rate-driven |

**This desk's read:** nothing found today changes the standing rate-sensitivity framework. The one item worth flagging for next week: if tonight's funding deadline produces an actual lapse (even brief), short-dated Treasury/repo-market noise is a plausible secondary effect worth a dedicated check at Monday's first run — not expected to be large, but currently unpriced by this team.

## 5. Recession stress test (estimated equity-sleeve drawdown)

| Position | Est. peak-to-trough drawdown in a moderate-severe recession | Where it stands now |
|---|---|---|
| NVDA | -30% to -50% further | **Already at -36.3% unrealized** — inside the modeled recession range without an actual recession |
| VTI | -25% to -35% | -5.4% unrealized — headroom remains |
| VXUS | -30% to -40% | -6.7% unrealized — headroom remains |
| OMCL | -25% to -40% (healthcare-IT, single-name, no moat premium) | **Already at -31.5% unrealized** — inside modeled recession range pre-recession |
| XLE | **Revised down this run: MS's own bear-case DCF (Brent unwinding to a flat $60/bbl) implies ~$19/sh fair value — a further -68% from today's $59.245, not this desk's generic "-20% to -35%" estimate** | +2.8% unrealized today, but that figure now understates the real downside tail — MS's bear case is not a hypothetical recession scenario, it's a live, already-modeled number sitting on the sheet |
| GEHC | -15% to -25% (more defensive healthcare-equipment profile) | +14.6% unrealized — most cushion in the book |

**Correction to this desk's own framework:** XLE's prior "-20% to -35%" recession-drawdown estimate was a generic sector assumption. MS's rebuild gives an actual, dated, sourced bear case for this specific holding that is roughly double that generic estimate. This desk is replacing the generic XLE row with MS's modeled number going forward, and recommends BR do the same in its own bad-year drawdown math — the position-level tail here is meaningfully worse than the pool-level "-25% to -35%" bad-year estimate BR carries would suggest on its own.

## 6. Liquidity risk rating

| Holding | Liquidity rating | Basis |
|---|---|---|
| VTI | **Very high** | Mega-cap broad-market ETF |
| VXUS | **Very high** | Mega-cap international ETF |
| XLE | **Very high** | Large sector ETF |
| NVDA | **Very high** | Mega-cap, among the most liquid single names on the market |
| GEHC | **High** | Large-cap, ample daily volume |
| OMCL | **Moderate-high** | Small/mid-cap, thinner book than the other five, but not illiquid |

No change. Liquidity has never been this book's risk; sizing, single-stock drawdown, and now valuation-gap risk on XLE are.

## 7. Single stock risk and position sizing recommendations

- **NVDA (8.04% of equity, -36.30% unrealized):** gate intact (confirmed close <$114.00), currently ~12.6% away. Position can keep bleeding before review fires — same standing flag as every recent report, unchanged today.
- **OMCL (8.65% of equity, -31.52% unrealized):** MS's $29.0 bear floor, ~11.0% cushion, not breached. Same standing note as prior reports: a mechanism that has fired 10+ times and always resolved "hold" is doing real discipline work, but deserves a periodic "is the line itself still right" check (GS's own standing ask) rather than being treated as permanently settled.
- **GEHC (7.23% of equity, +14.59% unrealized):** cleanly in profit, 1.23pp from BR's drift-trim gate. No new flag.
- **XLE (12.98% of equity, +2.82% unrealized): new finding this run — this position has a weight-based ceiling (13% of pool) but no valuation-based review gate at all, unlike OMCL (bear-floor price line) or GEHC (drift-trim weight line tied to an explicit overweight judgment).** Now that MS has quantified a -40.6% base-case overvaluation and a -68%-from-here bear case, that absence is a real gap, not a hypothetical one. **Recommendation: BR/MS should consider a falsifiable XLE valuation-revisit line** (e.g., a confirmed close below some stated level, or a fresh Brent-reversion data point) mirroring the OMCL/GEHC design — the weight ceiling alone only ever triggers if XLE keeps *rising*; nothing on the sheet right now forces a review if the valuation gap simply continues widening or the premium unwinds gradually rather than via a single sharp move.
- **Recommendation, stated plainly per mandate:** the single-stock sizing-discipline picture improved materially this week once NVDA's gate was adopted — but XLE's newly-discovered valuation gap shows the same gap existed there too, just undetected until MS finally built the real model. This is exactly the finding this desk exists to surface before it gets rediscovered the hard way during an actual drawdown.

## 8. Tail risk scenarios with probability estimates

| Scenario | Rough probability (next 1-4 weeks) | Portfolio impact |
|---|---|---|
| **Government funding lapse / shutdown tonight (12:01 AM ET Sat 12/12), or a deal that specifically unwinds Iran-war-funding risk** | **~50-60% some disruption, outcome genuinely uncertain as of this run** | A shutdown alone has modest direct market impact historically; the more relevant channel here is whatever the resolution implies for Iran-related military/geopolitical posture, which is the same variable driving XLE's Brent premium |
| A Brent-price reversion toward XOM/CVX's own $65-70 planning assumptions, independent of the shutdown outcome | **~30-40%** over the stated multi-month horizon, higher if Hormuz tensions ease | XLE -15% to -30%+ per MS's own sensitivity table; this is now the book's single largest modeled single-position tail risk in dollar-percentage terms |
| A fresh, dated Congressional or regulatory action against NVDA/Huang (new hearing outcome, referral, subpoena enforcement) | **~15-20%**, unchanged | NVDA -10% to -25% single-day gap risk |
| NVDA's own 10-Q remediation timeline extends into another disclosure event before being resolved | **~30-35%**, unchanged | NVDA -10% to -20% on the news |
| A broad tech/AI-capex selloff (12/10's pattern) repeats within the window | **~25-30%**, unchanged | Correlated hit across NVDA/VTI/VXUS/OMCL simultaneously |

These remain this desk's qualitative estimates, not derived from options pricing (none available — equities-only account) or a formal model; treat as directional, not precise.

## 9. Hedging strategies for the top 3 risks (equities-only toolbox — no options)

1. **XLE's valuation-gap / Brent-reversion risk (new top risk this run):** no options-based hedge is available on this toolbox. The only real equity-side levers are (a) respecting the existing 13% pool ceiling as a hard stop on adding, and (b) BR/MS adopting the valuation-revisit gate recommended in §7 so a widening gap gets reviewed on its own terms rather than only on a weight breach. This desk does **not** recommend a same-run trim — no mechanical trigger has fired, and per this book's own rule 1, a valuation-gap widening alone isn't a trim signal — but flags that this is now a live gap in the sizing framework, not a hedged risk.
2. **Single-stock drawdown risk (NVDA + OMCL, both gated but both still deeply underwater):** unchanged — the gates are review triggers, not hedges; the only actual lever is trimming size directly if/when a review fires.
3. **Weekend/unattended binary-event risk (the shutdown deadline resolving tonight, outcome unknown until Monday's run):** no direct hedge exists at this account size. The practical mitigant is that none of the book's four live mechanical gates (NVDA $114, OMCL $29.0, GEHC 7.5%, XLE 13%) are within a one-session move of firing, so a sharp Monday gap would most likely land as a fresh read, not a forced same-minute decision regardless of outcome.

**Bottom line, stated plainly:** this remains a sizing-and-discipline problem this toolbox cannot hedge around, and this run's real news is that the problem is one position larger than this desk had been crediting. XLE's "best risk-adjusted holding" label was earned by price action, not by valuation — and now that the valuation exists, it says the opposite.

## 10. Rebalancing suggestions with allocation percentages

Against BR's stated targets (VTI 26% / VXUS 27% / NVDA 7% / XLE 12% / GEHC 4% / OMCL 10% / Cash 14%, measured against the ~$45.72 pool):

| Position | Current % of pool | Target | Gap | Suggested action |
|---|---|---|---|---|
| NVDA | 6.97% | 7% | -0.03pp | On target by weight; §7's review-gate flag stands regardless |
| VTI | 28.13% | 26% | +2.13pp | Modest overweight; no action needed |
| VXUS | 26.54% | 27% | -0.46pp | Roughly on target |
| OMCL | 7.49% | 10% | -2.51pp | Underweight vs. target by price decay, not by trim — do not add into an unreviewed large unrealized loss |
| XLE | 11.25% | 12% | -0.75pp | Within band by weight — but per this report's headline finding, weight is no longer the binding constraint on this position; valuation is |
| GEHC | 6.27% | 4% | **+2.27pp** | Overweight; **1.23pp from the 7.5%-of-pool trim-review gate** — unchanged instruction stands, execute the pre-committed trim if/when the gate fires |
| Cash | 13.37% | 14% | -0.63pp | Slightly underweight; no action indicated |

**New standing recommendation from this report:** add a valuation-based review gate for XLE (per §7/§9), to sit alongside OMCL's bear-floor line and GEHC's drift-trim weight line — the only one of this book's four satellite positions that currently lacks any falsifiable trigger beyond a simple weight ceiling.

---
*Past reports: `git log -p -- trading-experiment/analysts/bw-risk-assessment.md`.*
