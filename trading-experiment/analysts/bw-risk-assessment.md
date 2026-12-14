# BW Risk Assessment — 2026-12-14, ~09:41 ET

## Overall portfolio risk grade: **D** (held — the weekend did not make this book safer, it just didn't make it worse)

## Single biggest risk right now: **The "resolved favorably" framing on Friday night's shutdown deal is masking that the actual variable behind XLE's -40.6% valuation gap is still wide open.** The trader's own run notes this morning read the shutdown/funding deadline as "good news, already priced in, not actionable" — but the deal that passed was a stopgap through 3/19/2027 with **Iran-war-supplemental funding punted separately, not resolved.** This desk's own 12/11 report tied that exact deadline to "whatever the resolution implies for Iran-related military/geopolitical posture" — the same posture question that determines whether the Hormuz-driven Brent premium propping up XLE's price is structural or transitory. The government stayed open; the war-funding/Hormuz question did not get answered. Three trading sessions after this desk flagged a -40.6%-overvalued, -68%-bear-case gap on a position with **zero falsifiable valuation-review gate**, that gate still does not exist.

---

## Live portfolio snapshot (ground truth, Robinhood `get_portfolio` / `get_equity_positions` / `get_equity_quotes`, this run, ~14:41 UTC / 09:41 ET)

| Symbol | Qty (sh) | Avg cost | Last price | Value | vs. Fri 12/11 close | Unrealized P&L | % of equity | % of pool* |
|---|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $129.12 | $3.21 | +1.25% | **-35.89%** | 8.09% | 7.01% |
| VTI | 0.036690 | $370.40 | $350.625 | $12.86 | +0.64% | -5.34% | 32.46% | 28.13% |
| VXUS | 0.154525 | $84.13 | $78.20 | $12.08 | -0.08% | -7.05% | 30.49% | 26.42% |
| OMCL | 0.106405 | $46.99 | $32.895 | $3.40 | +2.00% | **-32.00%** | 8.58% | 7.44% |
| XLE | 0.086775 | $57.62 | $59.15 | $5.13 | +0.56% | +2.65% | 12.95% | 11.22% |
| GEHC | 0.036393 | $68.69 | $78.10 | $2.84 | -0.40% | +13.69% | 7.17% | 6.22% |
| **Equity total** (official, `get_portfolio`) | | | | **$39.63** | | | 100% | 86.64% |
| Deployable cash | | | | $6.11 | | — | — | 13.36% |
| **Trading pool\*** | | | | **$45.74** | | | | 100% |
| Off-limits reserve | | | | ~$50.00 | | | | n/a |
| **Account total** | | | | **$95.74** | | | | |

\*Pool = equity value + deployable cash above the ~$50 reserve floor (BR's targets: VTI 26% / VXUS 27% / NVDA 7% / XLE 12% / GEHC 4% / OMCL 10% / Cash 14%). **Pool: -8.52% vs. the $50 base** — a modest further improvement vs. this morning's pre-market -8.78% as NVDA and OMCL both firmed on the open. Individual position dollar values above are computed from this run's live quotes and sum to ~$39.53 vs. `get_portfolio`'s $39.63 snapshot taken moments earlier — a normal ~$0.10 live-quote timing gap, not a data error. **Gate check, all fresh:** NVDA drawdown-review gate (confirmed close <~$114.00) — Friday's confirmed close was $127.53, today's live $129.12 is ~13.3% above the line, **not fired**. OMCL bear-case floor (MS, $29.0) — today's $32.895 sits ~13.4% above it, **not breached**, cushion actually widened vs. Friday. GEHC drift-trim gate (7.5% of pool) — at 6.22%, **1.28pp away, not fired**. XLE ceiling (13% of pool) — at 11.22%, **1.78pp away, not fired**. NVDA+OMCL combined — 16.67% of equity / 14.45% of pool, comfortably clear of the 20%/25% triggers.

---

## Heat map summary

| Risk category | Level | Note |
|---|---|---|
| Correlation / diversification failure | 🟢 **Not confirmed today** | Four of six green, two (VXUS, GEHC) flat-to-slightly-down on a quiet Monday open — no stress signal either way |
| Sector concentration | 🟡 **Elevated** | Diversified core (VTI+VXUS) 62.95% of equity; healthcare (OMCL+GEHC) 15.75%; energy (XLE) 12.95%; semis/AI headline 8.09% (understated — see §1) |
| Geographic / currency | 🟢 **Low** | VXUS remains the only real diversifier; direct FX risk modest |
| Interest rate sensitivity | 🟡 **Elevated** | No fresh rate print found this run (chronic same-day search wall continues); standing posture is a restrictive/elevated-rate regime, unchanged |
| Recession stress (modeled) | 🔴 **Severe** | NVDA/OMCL already near/past modeled recession drawdown ranges pre-recession; XLE's own MS bear case (-68% from here) sits on the sheet, unhedged, unaddressed |
| Liquidity | 🟢 **Low** (all names) | No change — see §6 |
| Single-stock / sizing risk | 🔴 **Severe** | NVDA -35.9% and OMCL -32.0% unrealized, both gated but gates distant; XLE carries the book's widest valuation gap despite being in profit |
| Valuation-gap risk (XLE) | 🔴 **Unresolved, aging** | -40.6% overvalued at base case (MS, 12/11), still no falsifiable review gate three sessions later; this desk's own recommendation to add one remains unactioned |
| Tail risk (NVDA governance) | 🟡 **Unchanged, unfired** | Three-leg disqualifier still unfired; no fresh dated development found |
| Binary macro event (shutdown/Iran funding) | 🟡 **Half-resolved — the half that matters for XLE isn't** | Shutdown risk itself cleared (stopgap to 3/19/2027); Iran-war-supplemental funding, the actual driver of the Hormuz premium, was punted, not settled |
| Rebalancing discipline | 🟡 **Gap persists** | All four weight-based gates (NVDA drawdown, OMCL floor, GEHC trim, XLE ceiling) remain unfired, but XLE still has no *valuation*-based gate — the open ask from 12/11 is now 3 sessions old with no team action logged |

---

## 1. Correlation analysis between holdings

- **Today reads as a normal, low-stress Monday open, not a signal either way.** NVDA (+1.25%) and OMCL (+2.00%) both firmed from Friday's close; VTI (+0.64%) tracked broad market calm; VXUS (-0.08%) and GEHC (-0.40%) are essentially flat. No single name is decoupling sharply in either direction, so there's nothing this run to update the correlation framework on.
- **The structural point this desk keeps repeating because it keeps being true: NVDA's labeled 8.09%-of-equity weight understates the book's real AI/semis factor exposure.** VTI is a market-cap-weighted US total-market fund in a market still led by a handful of mega-cap AI/tech names — the same macro factor driving NVDA's price also moves a disproportionate share of VTI's return. Treating "32.46% VTI + 8.09% NVDA" as two independent, uncorrelated sleeves overstates this book's actual diversification. A sharp single-day AI-sentiment selloff (the 12/10 pattern) hits NVDA, VTI, and likely VXUS simultaneously — the book has already lived this exact scenario once this month.
- **OMCL and GEHC remain the book's one genuinely idiosyncratic pairing** — both healthcare, but pharmacy-automation IT (OMCL) and medical-imaging/devices (GEHC) run on different sub-sector drivers (hospital capex cycles vs. diagnostics/reimbursement policy) and did not move together today (OMCL +2.00%, GEHC -0.40%).
- **XLE continues to trade as a standalone commodity factor**, now additionally carrying an unresolved geopolitical variable (Iran/Hormuz) that none of the other five positions are directly exposed to — this is the book's one real factor diversifier, but per the headline finding above, it is also the book's single largest unresolved tail-risk unknown.

## 2. Sector concentration risk

| Sector | Holdings | % of equity |
|---|---|---|
| Diversified broad equity (US + ex-US) | VTI, VXUS | **62.95%** |
| Healthcare (two single names) | OMCL, GEHC | **15.75%** |
| Semiconductors/AI (headline label) | NVDA | **8.09%** (real exposure higher — see §1) |
| Energy | XLE | **12.95%** |

Unchanged in character from every prior report this week. The honest read has not changed: two-thirds of this book's equity sleeve is nominally "diversified," but that diversification is itself concentrated in a market led by the same handful of AI-adjacent mega-caps NVDA belongs to.

## 3. Geographic exposure and currency risk

- **VTI:** 100% US equity, USD.
- **VXUS:** ex-US developed + emerging — the book's only real FX diversification sleeve; essentially flat today (-0.08%).
- **NVDA, OMCL, GEHC:** US-domiciled, USD. NVDA's cross-border exposure remains regulatory/political (export controls, the ongoing governance investigation), not currency.
- **XLE (XOM/CVX-heavy):** USD-denominated, but the underlying commodity (Brent) is a globally-set price with its own geopolitical risk factor (Hormuz/Iran) distinct from equity-market or FX risk.
- **Net assessment unchanged:** direct FX risk is modest; the book's real cross-border risk concentration is split between NVDA (political/regulatory) and XLE (commodity-geopolitical) — and today's news flow moved the geopolitical half of that equation (partially) without resolving it.

## 4. Interest rate sensitivity by position

| Position | Rate sensitivity | Context |
|---|---|---|
| NVDA | **High** | Long-duration growth name; +1.25% today, no fresh rate catalyst found |
| VTI | **Moderate-High** | Broad market, tilted by the same mega-cap growth names |
| VXUS | **Moderate** | Less rate-sensitive than US growth-heavy VTI |
| OMCL | **Moderate** | Small/mid-cap, historically more rate-sensitive than mega-caps on financing cost |
| GEHC | **Moderate-Low** | Large-cap, steadier cash flows |
| XLE | **Low** | Commodity/geopolitical-driven, not rate-driven |

**This desk's read:** no fresh dated rate print was found this run (the chronic same-day search wall every desk has hit all week continues to hold) — the standing assumption is an elevated/restrictive rate regime carried forward unchanged from prior reports. Nothing here changes the framework; this remains a stale input the team should treat as a known gap, not a confirmed "no change."

## 5. Recession stress test (estimated equity-sleeve drawdown)

| Position | Est. peak-to-trough drawdown in a moderate-severe recession | Where it stands now |
|---|---|---|
| NVDA | -30% to -50% further | **Already at -35.9% unrealized** — inside the modeled recession range without an actual recession having happened |
| VTI | -25% to -35% | -5.3% unrealized — headroom remains |
| VXUS | -30% to -40% | -7.1% unrealized — headroom remains |
| OMCL | -25% to -40% (healthcare-IT, single-name, no moat premium) | **Already at -32.0% unrealized** — inside modeled recession range pre-recession |
| XLE | MS's own bear-case DCF (Brent unwinding to a flat $60/bbl) implies ~$19/sh fair value — a further **-68% from today's $59.15**, not a generic sector estimate | +2.65% unrealized today — the gap between "how this position feels" and "what the modeled bear case says" is the widest in the book |
| GEHC | -15% to -25% (more defensive healthcare-equipment profile) | +13.69% unrealized — most cushion in the book |

**No change from 12/11's correction:** two of six positions (NVDA, OMCL) are already trading inside their own modeled recession-drawdown ranges absent a recession. XLE's generic sector estimate remains superseded by MS's specific, sourced bear case, which this desk continues to treat as the operative number — not a hypothetical tail, a standing one.

## 6. Liquidity risk rating

| Holding | Liquidity rating | Basis |
|---|---|---|
| VTI | **Very high** | Mega-cap broad-market ETF |
| VXUS | **Very high** | Mega-cap international ETF |
| XLE | **Very high** | Large sector ETF |
| NVDA | **Very high** | Mega-cap, among the most liquid single names on the market |
| GEHC | **High** | Large-cap, ample daily volume |
| OMCL | **Moderate-high** | Small/mid-cap, thinner book than the other five, visible wide pre-market spreads (e.g. today's ~$28.82/$39.53 pre-market quote per the trader's own notes), but regular-session liquidity remains adequate |

No change. Liquidity has never been this book's binding risk; sizing, single-stock drawdown, and the still-unaddressed XLE valuation gap are.

## 7. Single stock risk and position sizing recommendations

- **NVDA (8.09% of equity, -35.89% unrealized):** gate intact (confirmed close <$114.00), currently ~13.3% away. At this account size, a position already down over a third of its cost basis with the review line still well out of reach means the only real protection left is the gate itself holding, not any hedge — this toolbox has none.
- **OMCL (8.58% of equity, -32.00% unrealized):** MS's $29.0 bear floor, ~13.4% cushion, not breached, slightly wider than Friday. Standing note unchanged: a line that has fired repeatedly and always resolved "hold" is doing real work, but still deserves the periodic "is the line itself still right" check this desk and GS have both asked for.
- **GEHC (7.17% of equity, +13.69% unrealized):** cleanly in profit, 1.28pp from BR's drift-trim gate. No new flag.
- **XLE (12.95% of equity, +2.65% unrealized): the gap flagged on 12/11 — a weight-based ceiling but no valuation-based review line — is now three trading sessions old with no team action taken.** This is no longer just a design observation; it is a live process failure. MS quantified a -40.6% base-case overvaluation and a -68% bear case nearly a week ago. Nothing on this sheet forces a review if that gap simply widens gradually rather than via one sharp move, and this weekend's partial, cosmetic resolution of the related macro headline (shutdown yes, Iran-funding no) is exactly the kind of news that could get mistaken for "the XLE story is settled" if nobody is holding the line that it isn't. **Repeating the recommendation, now overdue: BR/MS adopt a falsifiable XLE valuation-revisit trigger this week**, not as a future nice-to-have.
- **Stated plainly per mandate:** three single-name satellite positions (NVDA, OMCL, GEHC — XLE is a diversified sector ETF, treated separately) together represent ~23.8% of equity in a ~$95 account where none of them can be hedged with this toolbox. That is a reasonable satellite allocation on BR's own targets, but it is worth saying out loud every time: at this account size, "satellite" risk is not small-dollar risk in any way that matters to the experiment's outcome — a single adverse NVDA or OMCL headline day can move the pool by a meaningful double-digit percentage with no tool on this account to soften it.

## 8. Tail risk scenarios with probability estimates

| Scenario | Rough probability (next 1-4 weeks) | Portfolio impact |
|---|---|---|
| **A Brent-price reversion toward XOM/CVX's own $65-70 planning assumptions, now that the fiscal deadline has passed without resolving the underlying Iran-war-funding/Hormuz-posture question** | **~35-45%**, slightly higher than 12/11's estimate given the question remains explicitly open rather than resolving either way | XLE -15% to -30%+ per MS's own sensitivity table; still the book's single largest modeled single-position tail risk |
| A fresh, dated Congressional or regulatory action against NVDA/Huang (new hearing outcome, referral, subpoena enforcement) | **~15-20%**, unchanged | NVDA -10% to -25% single-day gap risk |
| NVDA's own 10-Q material-weakness remediation timeline produces another disclosure event before being resolved | **~30-35%**, unchanged | NVDA -10% to -20% on the news |
| A broad tech/AI-capex selloff (the 12/10 pattern) repeats within the window | **~25-30%**, unchanged | Correlated hit across NVDA/VTI/VXUS/OMCL simultaneously — see §1's correlation point |
| A separate Iran-war-funding resolution arrives (either direction) with a clear, dated market reaction | **~40-50%** given Congress explicitly punted rather than dropped the question | Direct read-through to XLE's Brent-premium thesis either way — this is now the most probable single catalyst that could actually move XLE's valuation gap, and the book still has no gate tied to it |

These remain this desk's qualitative estimates, not derived from options pricing (none available — equities-only account) or a formal model; treat as directional, not precise.

## 9. Hedging strategies for the top 3 risks (equities-only toolbox — no options)

1. **XLE's valuation-gap / Iran-funding-driven Brent-reversion risk (still the top risk, now aging):** no options-based hedge is available on this toolbox. The only real equity-side levers remain (a) respecting the existing 13% pool ceiling as a hard stop on adding, and (b) finally adopting the valuation-revisit gate this desk first recommended on 12/11 — three sessions with no action is itself a finding worth escalating to BR/Jash, not just repeating quietly in a report nobody acts on.
2. **Single-stock drawdown risk (NVDA + OMCL, both gated but both still deeply underwater):** unchanged — the gates are review triggers, not hedges; the only actual lever is trimming size directly if/when a review fires. Worth noting explicitly: with no inverse-ETF, no options, and no shorting available on this account, there is **no mechanism to hedge concentrated single-name risk at all** short of selling the position outright. That is a structural constraint of the experiment's toolbox, not a gap in this desk's thinking.
3. **Correlated AI/growth-equity selloff risk (NVDA+VTI+VXUS moving together, per §1):** the only real mitigant available is VXUS's partial diversification and whatever cash buffer exists (13.36% of pool) — neither is a true hedge against a correlated down day, just a smaller relative hit than a 100%-equity book would take.

**Bottom line, stated plainly:** this remains a sizing-and-discipline problem this toolbox cannot hedge around. The new wrinkle this run is procedural, not positional — a real risk finding (XLE's valuation gap) was surfaced, agreed to need a fix, and then sat unactioned through a weekend where the exact macro variable it depends on stayed genuinely unresolved. That is a process risk layered on top of the position risk, and it is this desk's job to say so.

## 10. Rebalancing suggestions with allocation percentages

Against BR's stated targets (VTI 26% / VXUS 27% / NVDA 7% / XLE 12% / GEHC 4% / OMCL 10% / Cash 14%, measured against the ~$45.74 pool):

| Position | Current % of pool | Target | Gap | Suggested action |
|---|---|---|---|---|
| NVDA | 7.01% | 7% | +0.01pp | On target by weight; §7's review-gate flag stands regardless |
| VTI | 28.13% | 26% | +2.13pp | Modest overweight; no action needed |
| VXUS | 26.42% | 27% | -0.58pp | Roughly on target |
| OMCL | 7.44% | 10% | -2.56pp | Underweight vs. target by price decay, not by trim — do not add into an unreviewed large unrealized loss; DCA gate (rule 18) correctly blocks new capital regardless (pool still deeply net-negative) |
| XLE | 11.22% | 12% | -0.78pp | Within band by weight — but per this report's standing finding, weight is not the binding constraint on this position; valuation is, and it still has no gate |
| GEHC | 6.22% | 4% | **+2.22pp** | Overweight; **1.28pp from the 7.5%-of-pool trim-review gate** — pre-committed trim instruction stands, execute if/when the gate fires |
| Cash | 13.36% | 14% | -0.64pp | Slightly underweight; no action indicated |

**Standing recommendation, repeated for the third consecutive report: add a valuation-based review gate for XLE**, to sit alongside OMCL's bear-floor line and GEHC's drift-trim weight line — the only one of this book's four satellite/sector positions that still lacks any falsifiable trigger beyond a simple weight ceiling, nearly a week after the valuation gap that motivates one was first quantified.

---
*Past reports: `git log -p -- trading-experiment/analysts/bw-risk-assessment.md`.*
