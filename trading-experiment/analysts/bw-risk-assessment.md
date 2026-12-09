# BW Risk Assessment — 2026-12-09, ~13:42 ET

## Overall portfolio risk grade: **D** (unchanged from this morning's 09:43 ET report)

## Single biggest risk right now: **This book is now inside the actual resolution window for all three catalysts flagged all week — the FOMC decision lands in roughly 18 minutes (2:00pm ET), Warsh's press conference follows at 2:30pm ET, NVDA's 10-Q filing extension expires at midnight tonight (today, 12/9, is the last day — no confirmation yet that it has been filed), and AVGO reports after tonight's close. Three live, same-day events, zero non-equity hedge, and this is the first run today where "later today" has actually become "the next few hours."**

Nothing structurally new was found this run (a fourth dedicated WebSearch cycle today on the FOMC, the 10-Q, AVGO, and Huang all hit the same chronic same-day dateline wall every desk has hit all week — standard pre-event information vacuum, not a sign nothing is happening). But treating "no new fact" as "nothing to flag" would be the wrong read at this specific moment: the FOMC decision is ~95% priced for a 25bp hike per CME-style consensus, so the real tail sits in the dot-plot/Warsh tone, not the vote itself, and this book has NVDA/VTI/VXUS all leaning the same direction if that tone surprises hawkish. Separately, confirmed via a fresh, dedicated source check this run: NVIDIA filed its Form 12b-25 extension on 12/4 citing material weaknesses in internal controls, and **the five-calendar-day extension window closes today, 12/9** — this is not a vague "sometime this week" deadline anymore, it is today's deadline, and no source yet confirms the 10-Q has actually been filed. A second miss — failing to file even within the extension — would be a materially worse signal than the original delay (exchange deficiency notices, financing restrictions per the 247/24-7 Wall St reporting already on file) and was not previously named explicitly enough as its own distinct risk from "the 10-Q is late."

---

## Live portfolio snapshot (ground truth, Robinhood `get_portfolio`/`get_equity_positions`/`get_equity_quotes`, this run, ~18:41 UTC / 13:41 ET)

| Symbol | Qty (sh) | Avg cost | Last price | Value | Unrealized P&L | % of equity | % of pool* |
|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $132.17 | $3.28 | **-34.4%** | 8.05% | 6.99% |
| VTI | 0.036690 | $370.40 | $357.34 | $13.11 | -3.53% | 32.13% | 27.94% |
| VXUS | 0.154525 | $84.13 | $80.38 | $12.42 | -4.47% | 30.44% | 26.47% |
| OMCL | 0.106405 | $46.99 | $33.81 | $3.60 | **-28.1%** | 8.81% | 7.67% |
| XLE | 0.086775 | $57.62 | $62.62 | $5.43 | +8.67% | 13.31% | 11.58% |
| GEHC | 0.036393 | $68.69 | $81.40 | $2.96 | +18.5% | 7.26% | 6.31% |
| **Equity total** | | | | **$40.81** | | 100% | 86.98% |
| Deployable cash | | | | ~$6.11 | | — | 13.02% |
| **Trading pool*** | | | | **~$46.92** | | | 100% |
| Off-limits reserve | | | | ~$50.00 | | | n/a |
| **Account total** | | | | **$96.92** | | | |

\*Pool = equity value + deployable cash above the ~$50 reserve floor, matching BR's basis. BR's current targets: VTI 26% / VXUS 27% / NVDA 7% / XLE 12% / GEHC 4% / OMCL 10% / Cash 14%. Against those: **GEHC remains the most overweight (6.31% vs 4% target, +2.31pp) and the closest live drift-trim gate** — now ~1.19pp from BR's 7.5% trim line, a touch further away than this morning (GEHC eased -1.62% intraday along with NVDA/OMCL in a broad, non-OMCL-specific session); **cash is still running ~1pp under its 14% target**, unchanged from this morning, at the exact moment this book has the least margin for error all week.

---

## 1. Correlation analysis between holdings

- **NVDA ↔ VTI: high positive, still understated by face-value weights.** VTI's cap-weighted construction embeds meaningful NVDA exposure on top of the explicit 8.05% face-value position — this book's "diversified core" sleeve is not independent of its single largest loser, and will not be independent of it in the next 20 minutes either.
- **NVDA/VTI/VXUS as a single rate-shock bloc: high positive, about to get a live, same-day test.** The FOMC decision and especially the 2:30pm press conference are the cleanest real-time test of this correlation this book has had since 9/2. Watch whether all three move together post-decision — that would confirm the bloc, not reveal anything new.
- **OMCL ↔ GEHC: moderate-high, same-sector**, unchanged — the one genuine same-sector concentration outside the index funds.
- **XLE vs. the rest: low-to-negative by design**, but rule 9's own documented decoupling episodes mean this cannot be assumed to hold through today's rate event specifically — oil-sensitive XLE and rate-sensitive NVDA/VTI/VXUS do not have to move in opposite directions on a Fed day.
- **OMCL/GEHC vs. NVDA/VTI/VXUS: still the one diversification claim in this book that has actually held up**, including through the week's correlated selloffs.
- **NVDA ↔ AVGO (unheld): high positive via sentiment read-through.** Tonight's print, regardless of this book having zero AVGO exposure, is a direct signal for how NVDA-adjacent AI-capex names trade tomorrow.

## 2. Sector concentration risk

| Sector | Holdings | % of equity |
|---|---|---|
| Diversified broad equity (US + ex-US) | VTI, VXUS | **62.57%** |
| Healthcare (two single names) | OMCL, GEHC | **16.07%** |
| Semiconductors/AI | NVDA | **8.05%** (understated — embedded again inside VTI's own tech weight) |
| Energy | XLE | **13.31%** |

No change in character from this morning. The two real concentrations remain the **16.07% combined healthcare bet (OMCL+GEHC)** and the **understated look-through tech/AI exposure** via VTI. Energy at 13.31% stays a deliberate hedge position, not a concentration flag.

## 3. Geographic exposure and currency risk

- **VTI:** 100% US equity, USD.
- **VXUS:** ex-US developed + emerging, this book's only genuine FX diversification sleeve.
- **NVDA, OMCL, GEHC, XLE:** US-domiciled, USD — but NVDA still carries real cross-border **regulatory** exposure (the board's own export-control-violation review, the Taiwan MOEA shipment reassessment) that has nothing to do with currency and everything to do with today's unresolved 10-Q.
- **Net assessment unchanged:** direct FX risk is modest and VXUS is a diversifier, not a risk amplifier. The geographic risk that actually matters remains regulatory, concentrated in NVDA.

## 4. Interest rate sensitivity by position — today's live test

| Position | Rate sensitivity | Why it matters in the next hour |
|---|---|---|
| NVDA | **High** | Long-duration growth profile; already -34.4% from cost, a hawkish surprise compounds an already-stressed position |
| VTI | **Moderate-High** | US total market, mega-cap/growth-heavy |
| VXUS | **Moderate** | More value/financials-tilted, somewhat lower duration than VTI |
| OMCL | **Moderate** | Hospital-capex cycle has some rate sensitivity |
| GEHC | **Moderate-Low** | Steadier recurring/consumable revenue, more value-like |
| XLE | **Low** | Historically low-to-negative correlation to rate moves — the one position that could zig if the rest zag today, though rule 9 says don't assume it |

This ranking gets tested for real within the hour. If NVDA/VTI/VXUS sell off together on the 2:30pm press conference while XLE/GEHC hold up, that's the ranking working as expected — logged for confirmation at the next run, not something to react to mid-move.

## 5. Recession stress test (estimated equity-sleeve drawdown) — unchanged from prior report

| Position | Est. peak-to-trough drawdown in a moderate-severe recession | Basis |
|---|---|---|
| NVDA | -30% to -50% further | Semis/AI-capex names historically draw down 40-60%+ in cyclical downturns; governance/accounting overhang stacks on top |
| VTI | -25% to -35% | Broad US market historical recession range |
| VXUS | -30% to -40% | Similar-to-worse than US in a global slowdown |
| OMCL | -20% to -30% | Hospital capex gets cut, but underlying demand is relatively inelastic |
| XLE | -30% to -50% | Energy demand destruction is historically severe in recessions — **not** a recession hedge, only a supply-shock hedge |
| GEHC | -15% to -25% | Medtech with recurring/consumable revenue is relatively defensive |

**Blended equity-sleeve estimate: roughly -30% to -35%.** On a whole-account basis the account-level number is smaller only because ~52% of the $96.92 total sits in the off-limits reserve, not because the deployed sleeve itself is protected.

## 6. Liquidity risk ratings

| Position | Liquidity rating | Note |
|---|---|---|
| VTI | **Excellent / Low risk** | Deep ETF volume, tight spreads |
| VXUS | **Excellent / Low risk** | Same |
| NVDA | **Excellent / Low risk** | Mega-cap, enormous volume despite the governance overhang |
| XLE | **Very Good / Low risk** | Large sector ETF |
| GEHC | **Good / Low-Moderate risk** | Large-cap spinoff, thinner than the ETFs but adequate |
| OMCL | **Fair / Moderate risk — spread back to normal this run.** Live spread this run: bid $33.73 / ask $33.82, **~0.27% spread** — back in line with the ~0.26% norm this desk flagged as "normal" on 12/8, and a sharp reversion from this morning's anomalous ~4.7% reading. That earlier wide-spread reading looks like a point-in-time artifact (possibly thin pre-2pm liquidity ahead of the Fed) rather than a persistent liquidity deterioration — logged as resolved, not escalated. |

## 7. Single-stock risk and position sizing

- **NVDA (-34.4%, 8.05% of equity):** Unchanged governance-disqualifier framework (confirmed national-security/trade-secret finding, or a board action against Huang) — still not met. What *is* new and worth separating out explicitly: **today is the hard deadline for the 10-Q extension itself.** A failure to file even within this extension is a distinct, worse risk than "the filing was delayed" and this desk is naming it as its own line item rather than folding it into the existing governance language. **Recommendation: if the 10-Q is not filed by the close of today, that is an immediate-trigger event for a full 5-analyst re-read at the next run — not a wait for a board-action confirmation, and not something that needs to also clear the national-security bar. A second missed deadline is itself the fact.**
- **OMCL (-28.1%, 8.81% of equity):** No change to MS/BR's recalibrated $29.0 floor; price continues to trade comfortably above it. This desk's standing ask to MS (confirm the $29 floor is fundamentals-driven, not reverse-engineered from current price) remains open and unanswered across three consecutive BW reports now — repeating it once more, then treating a fourth unanswered cycle as something worth a direct escalation rather than another polite re-ask.
- **GEHC (+18.5%, 7.26% of equity, 6.31% of pool):** Still the book's best performer and most overweight position, ~1.19pp from BR's 7.5% trim-review gate — a touch further away than this morning purely because GEHC eased with the broader market, not because the overweight itself improved. **Recommendation unchanged: when the gate fires, honor it mechanically.**
- **XLE (+8.67%, 13.31% of equity):** Still this book's only real hedge sleeve, specifically against oil-supply shock, not recession and not guaranteed to decouple from growth-rate risk on any given day (today's FOMC is as good a live test of that as any).
- **VTI/VXUS:** No direct single-name risk, but the look-through NVDA exposure via VTI means the "diversified core" is still not actually independent of today's events.

## 8. Tail risk scenarios with probability estimates

1. **NVDA fails to file its 10-Q even within today's extension window:** **Low-moderate probability (~15-20%)** — the company has publicly stated intent to file within the extension and most reporting expects a Wednesday filing, but there is no confirmation yet and the clock runs out tonight. If it happens, this is a materially worse signal than the original delay (listing-compliance and financing-restriction risk, not just an optics problem) and probably moves the stock sharply on the open tomorrow regardless of whether it also clears this book's governance-disqualifier bar.
2. **A hawkish FOMC/Warsh surprise beyond what's priced:** **Moderate probability.** The hike itself (~95% priced) is not the tail; the dot-plot and Warsh's tone in 48 minutes are. Could pressure NVDA/VTI/VXUS together -3% to -5% intraday if the tone surprises hawkish, happening on top of — not instead of — the 10-Q and AVGO risk.
3. **AVGO miss or soft guide tonight:** **Moderate probability**, per JPM's own tracked pattern of mixed reactions to recent beats in this name cluster — a direct sentiment read-through to NVDA tomorrow with zero AVGO exposure to show for it.
4. **A confirmed national-security/trade-secret finding or board action against Huang:** **Low probability (~5-10%)** near-term, unchanged from this morning, but still the single most severe tail if it lands — this book's governance-disqualifier bar, still not met.
5. **The book's now-familiar correlated multi-name drawdown recurring today specifically because three catalysts land on the same calendar day:** given this week's history, **I am treating today's combination as elevated-likelihood, not tail-risk** — this is less "what if" and more "today is the day this book's demonstrated normal-volatility pattern gets its biggest single-day test yet."

## 9. Hedging strategies to reduce the top 3 risks (equities-only toolbox — no options)

**Top 3 risks, re-ranked for today specifically:** (1) a missed 10-Q filing deadline tonight, (2) a hawkish FOMC/Warsh surprise hitting NVDA/VTI/VXUS together, (3) the concentrated two-name healthcare bet (OMCL+GEHC) riding through all of it with no hedge of its own.

1. **Missed 10-Q deadline:** no equities-only instrument hedges this directly. The only lever is the pre-committed rule itself — treat a missed filing as an immediate-trigger event (named explicitly in §7 above) rather than deciding live under tomorrow morning's pressure if it happens.
2. **Hawkish FOMC/Warsh surprise across NVDA/VTI/VXUS:** cash remains this book's only true low-beta lever and is still running ~1pp under BR's 14% target — the same gap flagged this morning, now carried into the actual event window unaddressed. Rebuilding it (routing a future GEHC-trim-gate proceeds there first, per BR's own plan) stays the right mechanism; today specifically underscores why the timing matters.
3. **Healthcare concentration (OMCL+GEHC, 16.07% of equity):** unchanged — don't add to either name even on a post-event dip; the OMCL DCA gate (rule 18) remains closed and should reopen on its own terms, not be pulled forward by today's volatility.

## 10. Rebalancing suggestions (pool-basis, vs. BR's targets)

| Position | Current (pool) | BR target | Gap | Suggestion |
|---|---|---|---|---|
| VTI | 27.94% | 26% | +1.9pp | Mildly overweight — no action, within normal drift |
| VXUS | 26.47% | 27% | -0.5pp | Mildly underweight — next core dollar should go here per BR's standing instruction |
| NVDA | 6.99% | 7% | ~0 | Essentially on target only via price decline — not a sizing achievement, re-evaluate if it recovers |
| OMCL | 7.67% | 10% | -2.33pp | Underweight; DCA gate (rule 18) closed — no action until it reopens |
| XLE | 11.58% | 12% | -0.4pp | Essentially on target |
| GEHC | 6.31% | 4% | **+2.31pp** | Most overweight position in the book, ~1.19pp from BR's 7.5% trim-review gate — watch, act only when it fires |
| Cash | 13.02% | 14% | -1.0pp | Still under target heading directly into today's event window — rebuild opportunistically, not urgently |

---

## Heat map summary

| Position | Correlation risk | Sector concentration | Geo/FX risk | Rate sensitivity | Recession stress | Liquidity risk | Single-stock risk | **Overall** |
|---|---|---|---|---|---|---|---|---|
| NVDA | 🔴 High | 🟡 Moderate | 🔴 High (reg./filing) | 🔴 High | 🔴 High | 🟢 Low | 🔴 Severe | **🔴 Severe** |
| VTI | 🔴 High | 🟡 Moderate | 🟢 Low | 🟡 Moderate-High | 🟡 Moderate | 🟢 Low | 🟢 Low | **🟡 Moderate** |
| VXUS | 🟡 Moderate | 🟡 Moderate | 🟡 Moderate (FX) | 🟡 Moderate | 🟡 Moderate | 🟢 Low | 🟢 Low | **🟡 Moderate** |
| OMCL | 🟢 Low | 🟡 Moderate (w/ GEHC) | 🟢 Low | 🟡 Moderate | 🟡 Moderate | 🟢 Low (normalized) | 🟡 Moderate | **🟡 Moderate** |
| XLE | 🟢 Low (decoupling risk) | 🟡 Moderate | 🟢 Low | 🟢 Low | 🔴 High (demand shock) | 🟢 Low | 🟢 Low | **🟡 Moderate** |
| GEHC | 🟢 Low | 🟡 Moderate (w/ OMCL) | 🟢 Low | 🟢 Low-Moderate | 🟢 Low-Moderate | 🟢 Low-Moderate | 🟡 Moderate (overweight) | **🟡 Moderate** |
| **Portfolio** | 🟡 Moderate-High | 🟡 Moderate | 🟡 Moderate | 🟡 Moderate-High | 🟡 Moderate-High | 🟢 Low (OMCL normalized) | 🔴 High (NVDA-driven) | **🔴 D grade** |

---

## Flags for the team

- **To the whole team, timing:** we are no longer previewing today's three catalysts — the FOMC decision is ~18 minutes out, Warsh speaks at 2:30pm ET, the 10-Q extension expires at midnight tonight, and AVGO reports after tonight's close. If any of these resolve badly between scheduled runs, don't wait for the next hourly cycle to flag it — this is exactly the kind of day rule 3's "same-day, not same-minute" standard was built for, not an excuse to defer.
- **To MS, third consecutive ask:** please confirm whether OMCL's $29.0 bear-case floor is a genuine fundamentals rebuild or reverse-engineered from current price — this desk cannot assess that from the risk side alone and has now asked three cycles running without an answer.
- **To BR:** cash is still ~1pp under your 14% pool target heading directly into the highest-event-density window this book has faced. Worth a word on whether that's acceptable through tonight or something to actively rebuild toward.
- **To the trader directly:** naming a sharper, separate risk than before — a *failed* 10-Q filing (missing even the extension) is a distinct, worse fact than a *delayed* filing, with its own consequences (exchange deficiency, financing restrictions). Recommend treating that specific outcome as its own immediate-trigger condition tonight, not folded into the existing governance-disqualifier language which was built for a different kind of fact (a board action against Huang), not a filing-compliance failure.

---
*Past reports: `git log -p -- trading-experiment/analysts/bw-risk-assessment.md`. Sources this run (WebSearch): [Nvidia missed its 10-Q deadline and flagged control weaknesses](https://finimize.com/content/nvidia-missed-its-10-q-deadline-and-flagged-control-weaknesses); [Nvidia Delays Its 10-Q and Says Past Internal-Control Sign-Offs "Should No Longer Be Relied Upon"](https://247wallst.com/investing/2026/12/05/nvidia-delays-its-10-q-and-says-past-internal-control-sign-offs-should-no-longer-be-relied-upon/); [Nvidia discloses material weaknesses, delays 10-Q](https://www.cfodive.com/news/nvidia-discloses-material-weaknesses-delays-10-q-Jensen-Huang/876614/); [Fed decision at 2 p.m. ET Dec. 9; Warsh speaks at 2:30](https://www.nacionale.com/en/articles/what-time-is-fed-interest-rate-decision-december-9-2026-warsh-press-conference); [Stocks seesaw ahead of Fed decision, chip stocks bounce](https://www.cnbc.com/2026/12/08/stock-market-today-live-updates.html); [The Fed is poised to hike interest rates as Trump ramps up pressure for a cut](https://www.nbcnews.com/business/economy/federal-reserve-interest-rate-decision-preview-rcna613367); [Broadcom Q4 Earnings Preview: AI strength vs. valuation risks in focus](https://seekingalpha.com/news/4530216-broadcom-q4-earnings-preview). Internal: `trading-experiment/state.md` (rules, trade log, balance history, recent run notes — read via targeted/tail reads given file size); `trading-experiment/analysts/` (own prior report 12/9 ~09:43 ET, BR 12/8 ~15:11 ET — skimmed for continuity); live position/price data pulled independently via Robinhood `get_portfolio`/`get_equity_positions`/`get_equity_quotes`, not relayed from any teammate file.*
