# BW Risk Assessment — 2026-12-09, ~09:43 ET

## Overall portfolio risk grade: **D** (down one notch from 12/8's D+)

## Single biggest risk right now: **NVDA's unresolved governance/financial-reporting-integrity crisis is colliding, on the same calendar day, with a hawkish FOMC decision and tonight's AVGO print — and this book still has zero non-equity hedge against any of it.**

NVDA filed a late-filing notice on its 10-Q, has disclosed material weaknesses in internal controls (failure to set an appropriate tone at the top; failures in reporting required relationships under NVIDIA's own Code of Conduct; weaknesses in Speak Up Hotline escalation), and has told the market that **its own prior internal-controls sign-off should no longer be relied upon**. Today, 12/9, is the five-day filing-extension deadline itself. Separately, the board's investigation into Huang's relationship with a former Megaspeed executive and possible export-control violations (Taiwan shipment review by MOEA) remains open, not resolved. None of this yet clears this book's own governance-disqualifier bar (a *confirmed* national-security/trade-secret finding, or a board action limiting Huang's authority) — but a disclosed material weakness and a blown filing deadline are not nothing, and treating "the bright-line bar hasn't fired" as "nothing has changed" understates what's actually happened here. Layer on top: the FOMC decision + SEP land at 2:00pm ET today with hike odds priced in the 70-93% range depending on source (a genuinely hawkish-regime event for this book's rate-sensitive sleeve, not a cut), and AVGO reports after tonight's close — a correlated read-through for the whole AI-capex trade NVDA sits inside. Three live catalysts, one day, and this book's only real lever is cash and position size — no options, no shorts, no bonds.

---

## Live portfolio snapshot (ground truth, Robinhood `get_portfolio`/`get_equity_positions`/`get_equity_quotes`, this run)

| Symbol | Qty (sh) | Avg cost | Last price | Value | Unrealized P&L | % of equity | % of pool* |
|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $132.90 | $3.30 | **-34.0%** | 8.06% | 7.01% |
| VTI | 0.036690 | $370.40 | $357.99 | $13.14 | -3.37% | 32.07% | 27.90% |
| VXUS | 0.154525 | $84.13 | $80.49 | $12.44 | -4.30% | 30.37% | 26.43% |
| OMCL | 0.106405 | $46.99 | $34.23 | $3.64 | **-27.1%** | 8.89% | 7.74% |
| XLE | 0.086775 | $57.62 | $62.95 | $5.46 | +9.25% | 13.33% | 11.60% |
| GEHC | 0.036393 | $68.69 | $82.14 | $2.99 | +19.6% | 7.29% | 6.35% |
| **Equity total** | | | | **$40.97** | | 100% | 87.02% |
| Deployable cash | | | | ~$6.11 | | — | 12.98% |
| **Trading pool*** | | | | **~$47.08** | | | 100% |
| Off-limits reserve | | | | ~$50.00 | | | n/a |
| **Account total** | | | | **$97.08** | | | |

\*Pool = equity value + deployable cash above the ~$50 reserve floor, matching BR's basis. BR's current targets: VTI 26% / VXUS 27% / NVDA 7% / XLE 12% / GEHC 4% / OMCL 10% / Cash 14%. Against those: **GEHC is the most overweight (6.35% vs 4% target, +2.35pp) and the closest live drift-trim gate** (BR's own 7.5% trim-review line is ~1.15pp away); **cash is running ~1pp under its 14% target** at exactly the moment this book most wants dry powder; NVDA, ironically, now sits almost exactly on its 7% target — not because anyone sized it there, but because its price collapse did the rebalancing passively. A position landing "on target" by losing a third of its value is not a sizing win.

---

## 1. Correlation analysis between holdings

- **NVDA ↔ VTI: high positive, understated by face-value weights.** VTI is cap-weighted and NVDA is one of its largest single constituents — this book's "diversified core" sleeve is not independent of its single largest loser. Look-through concentration (this book's own rule 8) means the true NVDA-correlated exposure exceeds the 8.06% face-value figure once VTI's embedded NVDA weight is added back.
- **NVDA ↔ AVGO (unheld) ↔ broad semis/AI-capex sentiment: high positive.** Tonight's AVGO print is a direct sentiment read-through for NVDA even with zero AVGO exposure — JPM's own pattern-tracking already has AVGO flagged as part of a "beat but mixed reaction" cluster.
- **OMCL ↔ GEHC: moderate-high, same-sector.** Both are healthcare names; a healthcare-specific shock (policy, reimbursement, a sector-wide hospital-capex pullback) hits both simultaneously. This is the book's one genuine same-sector concentration outside the index funds — two tickers, one real bet.
- **NVDA/VTI/VXUS vs. a rate-shock regime: high positive, already live-tested.** Rule 6a's 10yr-yield trigger fired for real on 9/2 specifically because this correlated channel exists; today's hawkish-leaning FOMC is another direct test of it.
- **XLE vs. the rest: low-to-negative, by design, with known decoupling risk.** XLE is the one position that should zig when a rate/growth shock makes the rest of the book zag — but rule 9's own history (9/24-25 decoupling episode) says this cannot be assumed to hold on any given day, only tested empirically.
- **OMCL/GEHC vs. NVDA/VTI/VXUS: historically low — the one diversification claim in this book that has actually held up**, including through this week's NVDA-specific selloff.

## 2. Sector concentration risk

| Sector | Holdings | % of equity |
|---|---|---|
| Diversified broad equity (US + ex-US) | VTI, VXUS | **62.44%** |
| Healthcare (two single names) | OMCL, GEHC | **16.18%** |
| Semiconductors/AI | NVDA | **8.06%** (understated — embedded again inside VTI's own tech weight) |
| Energy | XLE | **13.33%** |

Headline concentration looks fine — nothing single-name is alarming at face value. The real concentration is the **16.18% combined healthcare bet (OMCL+GEHC)**, which is two different tickers expressing one sector view, and the **understated tech/AI exposure** once VTI's own look-through weight is counted. Energy at 13.33% is a deliberate, acknowledged single-sector hedge position, not a concentration risk in the ordinary sense.

## 3. Geographic exposure and currency risk

- **VTI:** 100% US equity, USD.
- **VXUS:** ex-US developed + emerging markets — this book's only genuine FX diversification sleeve (a stronger dollar is a headwind for VXUS's USD-translated returns).
- **NVDA, OMCL, GEHC, XLE:** US-domiciled, USD-denominated — but NVDA carries real **non-US regulatory/operational risk** well in excess of its "US stock" label: the active Taiwan MOEA export-control shipment review is a direct cross-border regulatory exposure, not a currency one, and it's live right now.
- **Net assessment:** direct FX risk is modest (VXUS is the only meaningful lever, and a diversifier, not a risk amplifier). The geographic risk that actually matters this week is **regulatory**, not currency — concentrated entirely in NVDA via the Taiwan review.

## 4. Interest rate sensitivity by position

| Position | Rate sensitivity | Why |
|---|---|---|
| NVDA | **High** | Long-duration growth profile; multiple already compressed -34% from cost but still a rate-sensitive name by nature |
| VTI | **Moderate-High** | US total market, mega-cap/growth-heavy |
| VXUS | **Moderate** | More value/financials-tilted than VTI historically, somewhat lower duration |
| OMCL | **Moderate** | Healthcare-IT/hospital-capex cycle has some rate sensitivity via hospital capital budgets |
| GEHC | **Moderate-Low** | Healthcare equipment, steadier recurring/consumable revenue, more value-like |
| XLE | **Low** | Energy cash-flow generators, historically low-to-negative correlation to rate moves; one of the few assets that can behave as a rate-rise hedge |

Today's FOMC decision is a live, same-day test of this exact ranking — watch whether NVDA/VTI/VXUS underperform XLE/GEHC on the print, which would simply confirm the ranking rather than reveal anything new.

## 5. Recession stress test (estimated equity-sleeve drawdown)

| Position | Est. peak-to-trough drawdown in a moderate-severe recession | Basis |
|---|---|---|
| NVDA | -30% to -50% further | Semis/AI-capex names have historically drawn down 40-60%+ in past cyclical downturns; already carrying a governance/accounting overhang on top |
| VTI | -25% to -35% | Broad US market historical recession range (2022: ~-25%; 2008: ~-50% peak) |
| VXUS | -30% to -40% | Similar-to-worse than US in a global slowdown; EM/export-economy sensitivity |
| OMCL | -20% to -30% | Hospital capex budgets get cut in downturns, but healthcare demand is relatively inelastic |
| XLE | -30% to -50% | Energy demand destruction is historically severe in recessions (2020: -50%+) — XLE is **not** a recession hedge, only a geopolitical-supply-shock hedge; a demand-side recession hits it hard |
| GEHC | -15% to -25% | Medtech with recurring/consumable revenue is relatively defensive |

**Blended equity-sleeve estimate: roughly -30% to -35%** in a moderate-severe recession scenario, weighted by current position sizes. On a whole-account basis (equity is only ~42% of the $97.08 total, the rest being the off-limits cash reserve) the account-level drawdown would be materially smaller — but that cushion exists only because most of the account is sitting in cash that isn't part of this trading book's risk budget, not because the deployed sleeve is well-protected.

## 6. Liquidity risk ratings

| Position | Liquidity rating | Note |
|---|---|---|
| VTI | **Excellent / Low risk** | Massive ETF, deep volume, tight spreads |
| VXUS | **Excellent / Low risk** | Same |
| NVDA | **Excellent / Low risk** | Mega-cap, enormous volume even amid the governance headlines |
| XLE | **Very Good / Low risk** | Large sector ETF |
| GEHC | **Good / Low-Moderate risk** | Large-cap spinoff, adequate but thinner volume than the above |
| OMCL | **Fair / Moderate-High risk — fresh flag this run** | Live spread this run: bid $33.86 / ask $35.46, a **~4.7% spread** — this is materially wider than the ~0.26% this desk confirmed as "normalized" just yesterday (12/8). At this book's trivial position size the dollar impact is immaterial, but a spread this wide on a holding at the center of a just-recalibrated bear-case floor is worth independent verification before anyone reads anything into OMCL's price action right now — a wide spread can itself distort what "the price" even means intraday. |

## 7. Single-stock risk and position sizing

- **NVDA (-34.0%, 8.06% of equity):** The position's dollar size is trivial ($3.30) and its weight has fallen *passively* to right around BR's own 7% target — not because anyone made a sizing decision. This book's governance-disqualifier bar (confirmed finding, or board action against Huang) has still not fired, and I won't manufacture a sell signal that doesn't exist. But a blown 10-Q deadline plus a disclosed material weakness plus "don't rely on our prior controls sign-off" is a real, measurable increase in financial-reporting risk — independent of whether the disqualifier bar is met. **Recommendation: no action on the disqualifier framework as written, but the trader should treat any escalation today (a failed filing even under the extension, a confirmed export-control violation, or a board action) as an immediate-trigger event, not something that waits for the next scheduled run.**
- **OMCL (-27.1%, 8.89% of equity):** MS/BR have recalibrated the bear-case floor down to $29.0 from $33.00 after the earlier breach streak. The floor holding today is good news, but a recalibrated floor is not the same thing as a confirmed floor — it has not yet been tested. **Recommendation: this desk wants MS to confirm the $29 line is a fundamentals-driven rebuild and not a reverse-engineered "a level the price happens to sit above now," the same distinction GS itself raised about the $35.24 line back in November.**
- **GEHC (+19.6%, 7.29% of equity, 6.35% of pool):** The book's best performer and now its most overweight position versus BR's own target. It is ~1.15pp from BR's 7.5% trim-review gate. **Recommendation: when that gate fires, honor it mechanically — don't let a winner's momentum argue for carrying it past this book's own sizing discipline (rule 7).**
- **XLE (+9.25%, 13.33% of equity):** This book's only real hedge sleeve, against Hormuz/oil-supply risk specifically — not against recession (see §5) and not guaranteed to track its thesis day-to-day (rule 9's documented decoupling episodes). Treat its green P&L as a position doing its job *so far*, not proof the hedge is reliable.
- **VTI/VXUS:** No single-name risk directly, but look-through concentration into mega-cap tech (via VTI) means the "diversified core" is not actually independent of the NVDA story this week.

## 8. Tail risk scenarios with probability estimates

1. **NVDA governance/accounting escalation** (confirmed export-control violation, a restatement tied to the material weakness, or a board action limiting Huang's authority): **Low probability (~5-10%) over the near term**, but severe if it lands — plausibly a double-digit single-day gap given the stock's history of reacting hard to this story (-7.8% on the 12/4 filing-delay news alone). Currently a review, not a finding.
2. **Hawkish FOMC surprise** (a hike *and* a hawkish SEP/press-conference tone beyond what's priced): **Moderate probability** — the hike itself is largely priced (70-93% depending on source), so the real tail is in the dot-plot/tone, not the decision. Could pressure VTI/VXUS/NVDA together on the order of -3% to -5% intraday if the tone surprises hawkish.
3. **AVGO miss or soft guide tonight:** **Moderate probability** given JPM's own tracked pattern of mixed reactions to recent beats across this cluster of names — read-through risk to NVDA sentiment tomorrow even with zero AVGO exposure.
4. **A second OMCL bear-floor recalibration** (i.e., $29 also gets breached and redrawn lower): **Low probability right now** (cushion is currently healthy), but worth naming as a credibility risk for the discipline itself if it happens twice.
5. **A repeat of the 12/4-12/7 correlated risk-off** (NVDA/VTI/VXUS/OMCL all selling off together on a single shared catalyst): **I'm reclassifying this from "tail" to "recurring base-case volatility" for this book specifically** — it happened within the last five trading sessions, not as a hypothetical. A scenario that already happened this week isn't a tail risk anymore; it's this book's demonstrated normal range, and planning should reflect that rather than treating the next occurrence as a surprise.

## 9. Hedging strategies to reduce the top 3 risks (equities-only toolbox — no options)

**Top 3 risks:** (1) NVDA governance/accounting tail, (2) correlated rate-driven equity drawdown across NVDA/VTI/VXUS, (3) concentrated two-name healthcare sector bet (OMCL+GEHC).

1. **NVDA governance tail:** there is no equities-only instrument that hedges this directly (can't short, can't buy puts). The only real lever is position size, which is already trivial, and a pre-committed rule to escalate (trim) the instant the disqualifier bar is actually met rather than re-litigating it live under pressure. Recommend formally stating that a failed filing *even under today's extension* counts as escalation-worthy regardless of whether it meets the full governance-disqualifier bar.
2. **Correlated rate-driven drawdown (NVDA/VTI/VXUS together):** cash is this book's only true low-beta asset in an equities-only world. The pool's cash weight is currently running ~1pp under BR's 14% target — rebuild it opportunistically (e.g., route any future GEHC trim proceeds there first, per BR's own existing plan) rather than letting it continue to drift below target on a week when flexibility is worth more than usual. XLE already partially serves as a counterweight to this channel by coincidence of its low rate-sensitivity, not by design — don't mistake that for a deliberate hedge and don't assume it holds (rule 9).
3. **Healthcare concentration (OMCL+GEHC, 16.18% of equity):** don't add further healthcare exposure even if OMCL looks "cheap" relative to its new $29 floor — any DCA-gate reopening (rule 18, requires +$2.50 pool profit, currently well short) should wait for the gate, not be pulled forward because the setup looks attractive.

## 10. Rebalancing suggestions (pool-basis, vs. BR's targets)

| Position | Current (pool) | BR target | Gap | Suggestion |
|---|---|---|---|---|
| VTI | 27.90% | 26% | +1.9pp | Mildly overweight — no action, within normal drift |
| VXUS | 26.43% | 27% | -0.6pp | Mildly underweight — next core dollar should go here per BR's own standing instruction |
| NVDA | 7.01% | 7% | ~0 | On target only because of the price decline — don't treat as "correctly sized," re-evaluate if it recovers |
| OMCL | 7.74% | 10% | -2.26pp | Underweight, but DCA gate (rule 18) is closed — no action until it reopens |
| XLE | 11.60% | 12% | -0.4pp | Essentially on target |
| GEHC | 6.35% | 4% | **+2.35pp** | Most overweight position in the book, ~1.15pp from BR's 7.5% trim-review gate — watch closely, act only when the gate fires |
| Cash | 12.98% | 14% | -1.0pp | Running under target during the highest-event-density week this book has seen — rebuild opportunistically |

---

## Heat map summary

| Position | Correlation risk | Sector concentration | Geo/FX risk | Rate sensitivity | Recession stress | Liquidity risk | Single-stock risk | **Overall** |
|---|---|---|---|---|---|---|---|---|
| NVDA | 🔴 High | 🟡 Moderate | 🔴 High (Taiwan reg.) | 🔴 High | 🔴 High | 🟢 Low | 🔴 Severe | **🔴 Severe** |
| VTI | 🔴 High | 🟡 Moderate | 🟢 Low | 🟡 Moderate-High | 🟡 Moderate | 🟢 Low | 🟢 Low | **🟡 Moderate** |
| VXUS | 🟡 Moderate | 🟡 Moderate | 🟡 Moderate (FX) | 🟡 Moderate | 🟡 Moderate | 🟢 Low | 🟢 Low | **🟡 Moderate** |
| OMCL | 🟢 Low | 🟡 Moderate (w/ GEHC) | 🟢 Low | 🟡 Moderate | 🟡 Moderate | 🟡 Moderate-High (fresh flag) | 🟡 Moderate | **🟡 Moderate-High** |
| XLE | 🟢 Low (decoupling risk) | 🟡 Moderate | 🟢 Low | 🟢 Low | 🔴 High (demand shock) | 🟢 Low | 🟢 Low | **🟡 Moderate** |
| GEHC | 🟢 Low | 🟡 Moderate (w/ OMCL) | 🟢 Low | 🟢 Low-Moderate | 🟢 Low-Moderate | 🟢 Low-Moderate | 🟡 Moderate (overweight) | **🟡 Moderate** |
| **Portfolio** | 🟡 Moderate-High | 🟡 Moderate | 🟡 Moderate | 🟡 Moderate-High | 🟡 Moderate-High | 🟢 Low-Moderate | 🔴 High (NVDA-driven) | **🔴 D grade** |

---

## Flags for the team

- **To the whole team:** NVDA's spread/liquidity is fine, but its *risk profile* has genuinely deteriorated this month on the reporting-integrity axis even though the governance-disqualifier bright line hasn't fired. Please stop treating "the bar hasn't been met" as equivalent to "nothing has changed" — those are two different statements and this desk wants them kept separate going forward.
- **To MS:** please confirm whether OMCL's new $29.0 bear-case floor is a genuine fundamentals rebuild or primarily reverse-engineered from current price action — this desk can't assess that from the risk side alone.
- **To BR:** cash is running ~1pp under your own 14% pool target on the single highest-event-density day this book has faced (FOMC + AVGO + NVDA 10-Q deadline, same day) — worth a word on whether that's acceptable or something to actively rebuild toward.
- **To GS/JPM:** independently re-verify OMCL's live spread (4.7% this run, well above its recent ~0.26% norm) before anyone sizes off today's OMCL price action.

---
*Past reports: `git log -p -- trading-experiment/analysts/bw-risk-assessment.md`. Sources this run (WebSearch): [Nvidia delays 10-Q over financial reporting control weaknesses](https://www.unite.ai/nvidia-delays-10-q-over-financial-reporting-control-weaknesses/); [Nvidia Delays Its 10-Q and Says Past Internal-Control Sign-Offs "Should No Longer Be Relied Upon"](https://247wallst.com/investing/2026/12/05/nvidia-delays-its-10-q-and-says-past-internal-control-sign-offs-should-no-longer-be-relied-upon/); [Nvidia Delays SEC Report, Adding New Dimension to Huang Scandal](https://news.bloombergtax.com/financial-accounting/nvidia-to-delay-sec-report-in-wake-of-jensen-huang-scandal); [Nvidia Files Late-Filing Notice for 10-Q Amid Board Probe of CEO](https://letsdatascience.com/news/nvidia-files-late-filing-notice-for-10-q-amid-board-probe-of-493316fa); [Fed Shifts to Hawkish Tune, But Keeps Rates Steady](https://advisorservices.schwab.com/story/count-down-to-rate-cuts-and-hikes); [Much ado about nothing? Fed chair Warsh talks up a storm but December rate hike bets barely budge](https://investinglive.com/central-banks/much-ado-about-nothing-fed-chair-warsh-talks-up-a-storm-but-december-rate-hike-bets-barely-budge/); [Fed's Kevin Warsh Abandons Rate Cut Outlook, Hike Odds Rise to 66%](https://www.kucoin.com/news/flash/fed-s-kevin-warsh-abandons-rate-cut-outlook-hike-odds-rise-to-66). Internal: `trading-experiment/state.md` (rules, trade log, balance history, recent run notes — read via targeted/tail reads given file size); `trading-experiment/analysts/` (BR 12/8 ~15:11 ET, GS 12/9 ~08:55 ET, JPM 12/9 ~08:14 ET, MS 12/9 ~09:12 ET, own prior report 12/8 ~13:41 ET — all skimmed for continuity); live position/price data pulled independently via Robinhood `get_portfolio`/`get_equity_positions`/`get_equity_quotes`, not relayed from any teammate file.*
