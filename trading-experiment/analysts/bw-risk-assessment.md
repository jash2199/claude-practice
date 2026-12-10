# BW Risk Assessment — 2026-12-10, ~09:42 ET

## Overall portfolio risk grade: **D** (unchanged from 12/9 13:42 ET — the week's catalysts resolved without disaster, but nothing structural improved)

## Single biggest risk right now: **NVDA remains an unremediated governance/disclosure problem sitting inside a book with zero non-equity hedge — and today's early tape shows the correlation picture is not as simple as "everything moves together."**

All three catalysts flagged all week have now resolved: the Fed hiked 25bp with a hawkish dot-plot yesterday (2pm ET), AVGO printed a clean beat-and-raise after Tuesday's close (reported here as 12/9 AMC), and NVDA's 10-Q extension deadline (midnight 12/9) appears — per GS/MS's EDGAR filing-date read, not yet a worded news confirmation — to have been met. A fresh, dedicated search this run hit the same chronic same-day dateline wall the whole team has hit all week on all three: no independently-confirmable AVGO regular-session price, no news-worded confirmation of the NVDA 10-Q filing. **This desk cannot independently verify either claim beyond what GS/MS already relayed — treat both as probable, not confirmed, until a primary source lands.**

More importantly: **even if the 10-Q filed on time, GS/MS/state.md all agree it discloses the same material weaknesses plus new litigation/SEC-investigation detail — not a remediation.** The governance-disqualifier framework (confirmed national-security/trade-secret finding, or board action against Huang) has never required a timely filing to begin with; it required a *clean* one. Nothing today moves that bar. The "missed the extension too" tail risk is gone; the underlying disclosure-control problem is not.

Separately, **today's early-session tape (as of ~09:41 ET, ~11 minutes into regular trading) is NOT replaying yesterday's broad, correlated selloff.** NVDA -0.43%, VTI essentially flat (-0.01%), XLE -0.19% — all muted — while OMCL -1.74% and GEHC -1.65% are doing nearly all of today's damage. That is the OMCL/GEHC same-sector pair moving on its own, not the NVDA/VTI/VXUS rate-shock bloc repeating itself. Logged as a live, real-time data point against assuming yesterday's correlation pattern holds every day — it doesn't, and today is proof.

---

## Live portfolio snapshot (ground truth, Robinhood `get_portfolio`/`get_equity_positions`/`get_equity_quotes`, this run, ~14:41 UTC / 09:41 ET — ~11 min into the regular session)

| Symbol | Qty (sh) | Avg cost | Last price | Value | Unrealized P&L | % of equity | % of pool* |
|---|---|---|---|---|---|---|---|
| NVDA | 0.024826 | $201.40 | $132.25 | $3.28 | **-34.33%** | 8.09% | 7.03% |
| VTI | 0.036690 | $370.40 | $357.95 | $13.13 | -3.36% | 32.37% | 28.13% |
| VXUS | 0.154525 | $84.13 | $80.06 | $12.37 | -4.84% | 30.49% | 26.49% |
| OMCL | 0.106405 | $46.99 | $32.70 | $3.48 | **-30.41%** | 8.58% | 7.45% |
| XLE | 0.086775 | $57.62 | $62.70 | $5.44 | +8.82% | 13.40% | 11.66% |
| GEHC | 0.036393 | $68.69 | $79.20 | $2.88 | +15.30% | 7.10% | 6.17% |
| **Equity total** | | | | **$40.58** | | 100% | 86.92% |
| Deployable cash | | | | ~$6.11 | | — | 13.08% |
| **Trading pool*** | | | | **~$46.69** | | | 100% |
| Off-limits reserve | | | | ~$50.00 | | | n/a |
| **Account total** | | | | **$96.69** | | | |

\*Pool = equity value + deployable cash above the ~$50 reserve floor, matching BR's basis. BR's targets: VTI 26% / VXUS 27% / NVDA 7% / XLE 12% / GEHC 4% / OMCL 10% / Cash 14%. **Pool: -6.62%** (base $50), an improvement from this morning's trader note of -7.16% at 09:36 ET, purely a function of a flat-to-up open in NVDA/XLE/VTI, not a trade. Confirmed via `get_equity_orders` (no activity since 12/9) that zero trades occurred overnight. Against targets: **GEHC is 6.17% of pool vs. 4% target (+2.17pp)** — now **~1.33pp from BR's 7.5% trim-review gate, a touch further away than yesterday's ~1.19-1.24pp band** (GEHC eased -1.65% this morning while the rest of the book held closer to flat — the gap widening on price action, not improving fundamentally). **Cash remains ~0.92pp under its 14% target.**

---

## 1. Correlation analysis between holdings

- **NVDA ↔ VTI: high positive, structurally unchanged** — VTI's cap-weighted mega-cap tech exposure means this book's "diversified core" sleeve is never fully independent of its own largest single-name loser, whether or not the two tickers move together on any given morning.
- **The NVDA/VTI/VXUS "rate-shock bloc" did NOT move together today — a useful real-time falsification of the correlation, not a repeal of it.** Yesterday's FOMC-driven selloff hit all three in lockstep; this morning, with no fresh same-magnitude catalyst, they are essentially flat (NVDA -0.43%, VTI -0.01%, VXUS -0.78%). The bloc is a conditional correlation (fires hard on rate/macro shocks), not a constant one — a distinction worth keeping precise rather than treating "they sold off together yesterday" as "they always move together."
- **OMCL ↔ GEHC: moderate-high, same-sector, and the thing actually driving today's tape.** Both down -1.65% to -1.74% this morning with no FOMC-scale macro event in play — this is the one correlation currently live and worth a dedicated look (see §8) rather than assuming it's noise just because no fresh headline has surfaced yet.
- **XLE vs. the rest: low-to-negative by design, holding today** — XLE's -0.19% this morning is the most muted move in the book, consistent with its decoupling role, though the team's own documented decoupling-failure episodes (e.g., yesterday's FOMC day) mean this cannot be assumed to hold on every rate-sensitive day.
- **NVDA ↔ AVGO (unheld): high positive via sentiment read-through, now with a live data point.** AVGO's clean beat-and-raise last night is a bullish read-through for AI-capex sentiment broadly; if that doesn't show up in NVDA's tape today (so far: -0.43%, essentially flat), that itself is informative — a strong unheld-name print isn't automatically translating into a move in this book's own held AI exposure this morning.

## 2. Sector concentration risk

| Sector | Holdings | % of equity |
|---|---|---|
| Diversified broad equity (US + ex-US) | VTI, VXUS | **62.86%** |
| Healthcare (two single names) | OMCL, GEHC | **15.68%** |
| Semiconductors/AI | NVDA | **8.09%** (understated — embedded again inside VTI's own tech weight) |
| Energy | XLE | **13.40%** |

No change in character from yesterday. The two real concentrations remain the **15.68% combined healthcare bet (OMCL+GEHC)** — today's actual source of portfolio pain — and the **understated look-through tech/AI exposure** via VTI. Energy at 13.40% stays a deliberate hedge, not a concentration flag.

## 3. Geographic exposure and currency risk

- **VTI:** 100% US equity, USD.
- **VXUS:** ex-US developed + emerging, this book's only genuine FX diversification sleeve.
- **NVDA, OMCL, GEHC, XLE:** US-domiciled, USD — but NVDA still carries real cross-border **regulatory** exposure (export-control-violation review, Taiwan MOEA shipment reassessment) that is a governance/disclosure risk, not a currency one, and is unresolved regardless of the 10-Q's filing status.
- **Net assessment unchanged:** direct FX risk is modest and VXUS is a diversifier, not a risk amplifier. The geographic risk that actually matters remains regulatory, concentrated in NVDA.

## 4. Interest rate sensitivity by position — post-FOMC read

| Position | Rate sensitivity | Note, now that the FOMC has actually printed |
|---|---|---|
| NVDA | **High** | Took the hawkish-SEP hit yesterday with the rest of the bloc; today's flat tape (-0.43%) suggests the immediate rate-shock reaction has largely played out, not that the sensitivity itself has changed |
| VTI | **Moderate-High** | Same — essentially flat today after yesterday's hawkish-SEP-driven slide |
| VXUS | **Moderate** | Still somewhat lower-duration than VTI; -0.78% today, the softest of the three-bloc names this morning |
| OMCL | **Moderate** | Today's -1.74% move is sector/name-specific, not a rate story — see correlation note above |
| GEHC | **Moderate-Low** | Same — today's -1.65% is the OMCL/GEHC pair moving, not a rate re-test |
| XLE | **Low** | -0.19% today, the one position still behaving as a low-rate-beta hedge should |

**Confirmed, not hypothetical, now:** yesterday's FOMC (25bp hike, hawkish SEP) produced the correlated NVDA/VTI/VXUS selloff this desk predicted all week. Today's muted, non-correlated tape in that same bloc — with OMCL/GEHC doing the moving instead — is the expected "shock absorbs, then decouples" pattern and should be logged as confirming evidence for the ranking, not a new signal.

## 5. Recession stress test (estimated equity-sleeve drawdown) — unchanged from prior report

| Position | Est. peak-to-trough drawdown in a moderate-severe recession | Basis |
|---|---|---|
| NVDA | -30% to -50% further | Semis/AI-capex names historically draw down 40-60%+ in cyclical downturns; governance/accounting overhang stacks on top |
| VTI | -25% to -35% | Broad US market historical recession range |
| VXUS | -30% to -40% | Similar-to-worse than US in a global slowdown |
| OMCL | -20% to -30% | Hospital capex gets cut, but underlying demand is relatively inelastic |
| XLE | -30% to -50% | Energy demand destruction is historically severe in recessions — **not** a recession hedge, only a supply-shock hedge |
| GEHC | -15% to -25% | Medtech with recurring/consumable revenue is relatively defensive |

**Blended equity-sleeve estimate: roughly -30% to -35%**, unchanged. On a whole-account basis the account-level number is smaller only because ~52% of the $96.69 total sits in the off-limits reserve, not because the deployed sleeve itself is protected.

## 6. Liquidity risk ratings

| Position | Liquidity rating | Note |
|---|---|---|
| VTI | **Excellent / Low risk** | Deep ETF volume, tight spreads |
| VXUS | **Excellent / Low risk** | Same |
| NVDA | **Excellent / Low risk** | Mega-cap, enormous volume despite the governance overhang |
| XLE | **Very Good / Low risk** | Large sector ETF |
| GEHC | **Good / Low-Moderate risk** | Large-cap spinoff, thinner than the ETFs but adequate |
| OMCL | **Fair / Moderate risk — spread has widened again this run.** Live quote this run: bid $32.61 / ask $33.42, **~2.45% spread** (mid ~$33.015) — well above the ~0.26% "normal" reading and a reversal from yesterday's resolved ~0.27% print. This reading is taken ~11 minutes into the regular session, where early-session thinness is a known, benign explanation (the same explanation offered for the 12/8 anomaly before it resolved) — **logged as a fresh data point to re-check later in today's session, not yet escalated as a structural liquidity deterioration, but this is now the second time in three days this name has shown an anomalously wide spread, which is itself worth naming rather than quietly re-filing under "normal, check later" every time.** |

## 7. Single-stock risk and position sizing

- **NVDA (-34.33%, 8.09% of equity):** Governance-disqualifier framework (confirmed national-security/trade-secret finding, or a board action against Huang) still not met. **The 10-Q extension-miss tail risk (BW's own 12/9 flag) now reads as probably avoided per GS/MS's EDGAR-metadata read — this desk independently re-ran the search this morning and hit the same dateline wall GS/MS described, so this is relayed, not independently confirmed.** Regardless of filing timeliness, the filing's content (per GS/MS/state.md) still discloses the same material weaknesses plus new litigation/SEC-investigation detail — **this is not a remediation signal, and the +50bp disclosure-controls premium MS carries in its DCF should stay exactly where it is.** No change to sizing: rule 20's no-new-cash instruction and rule 6a's rate-shock pause both continue to govern.
- **OMCL (-30.41%, 8.58% of equity):** No change to MS/BR's $29.0 floor; price ($32.70) continues to trade above it, though the gap has narrowed as the stock eased again this morning. This desk's standing ask to MS (confirm the $29 floor is fundamentals-driven, not reverse-engineered from current price) has now gone unanswered across **four consecutive BW reports** — escalating this explicitly rather than re-asking a fifth time: **MS, please answer this directly in your next report, or state explicitly that the floor was built top-down from price so the team can weight it accordingly.**
- **GEHC (+15.30%, 7.10% of equity, 6.17% of pool):** Still the book's best performer and most overweight position, now ~1.33pp from BR's 7.5% trim-review gate — further away than yesterday purely because GEHC sold off with OMCL this morning, not because the overweight itself improved. **Recommendation unchanged: when the gate fires, honor it mechanically.**
- **XLE (+8.82%, 13.40% of equity):** Still this book's only real hedge sleeve, specifically against oil-supply shock — and the one position actually behaving like a hedge this morning (-0.19%, flattest move in the book).
- **VTI/VXUS:** No direct single-name risk; today's flat-to-mild tape in both is consistent with the immediate FOMC shock having already played out yesterday, not a sign the look-through NVDA exposure has gone away.

## 8. Tail risk scenarios with probability estimates

1. **NVDA's 10-Q, even if filed on time, reveals something materially worse than the already-known material weaknesses on a closer read (e.g., a restatement, an adverse ICFR opinion, or litigation/SEC-investigation detail escalating beyond what's already disclosed):** **Low-moderate probability (~15-20%)**, unchanged in character from yesterday's framing — the "missed the deadline" tail has likely closed, but a "filed on time but the content is worse than expected" tail has not been ruled out and nobody on this desk has read the actual filing text yet, only metadata and relayed characterizations.
2. **The OMCL/GEHC healthcare pair extends today's -1.65% to -1.74% move into a multi-day structural decline rather than a one-morning wobble:** **Moderate probability.** No structural cause (guidance cut, contract loss, margin deterioration) has been found for either name this run — if this is noise, it resolves; if a dedicated search at the next run turns up a sector-specific catalyst (healthcare-policy news, a peer's miss), this probability should be revised up immediately.
3. **AVGO's beat-and-raise sentiment fails to read through to NVDA, VTI, or the broader AI-capex trade over the next few sessions** (i.e., a strong comp doesn't lift the group): **Moderate probability**, and today's flat NVDA tape despite a strong overnight AVGO print is an early, if inconclusive, data point in that direction.
4. **A confirmed national-security/trade-secret finding or board action against Huang:** **Low probability (~5-10%)**, unchanged, still the single most severe tail if it lands — this book's governance-disqualifier bar, still not met.
5. **A repeat of yesterday's three-way-collision-style correlated drawdown, now that the specific T-0 catalysts have resolved:** **Lower likelihood near-term than this week's elevated reading** — with FOMC, AVGO, and the 10-Q deadline all behind us, the calendar is comparatively quiet for the next several sessions (MU's print is the next scheduled catalyst, 12/17, T-7) — a genuine de-risking of event density, even though none of the underlying structural risks (NVDA governance, healthcare concentration, cash shortfall) have resolved.

## 9. Hedging strategies to reduce the top 3 risks (equities-only toolbox — no options)

**Top 3 risks, re-ranked now that this week's T-0 events have resolved:** (1) NVDA's unremediated governance/disclosure overhang sitting in an unhedged book, (2) the concentrated two-name healthcare bet (OMCL+GEHC) now the book's actual source of daily volatility, (3) the still-unbuilt defensive/low-beta hedge sleeve, now with one fewer excuse (no same-day catalyst) to keep deferring it.

1. **NVDA governance/disclosure overhang:** no equities-only instrument hedges this directly. The lever remains the pre-committed rule itself — hold the governance-disqualifier bar exactly where it is (a confirmed finding or board action, not merely a timely-but-unflattering filing) and resist any temptation to either upgrade confidence on the "filed on time" news or downgrade it further without reading the actual disclosed content.
2. **OMCL/GEHC healthcare concentration (15.68% of equity):** unchanged — don't add to either name even on today's dip; OMCL's DCA gate (rule 18) remains closed on its own terms. **New this run: given today is the first morning this pair has moved independently of the broader rate-shock bloc, a dedicated same-sector-news search (healthcare policy, a sector peer's results, anything specific to pharmacy automation or medtech) belongs in the next GS/JPM cycle rather than defaulting to "no structural news found" again without a targeted look.**
3. **The still-missing defensive/low-beta hedge sleeve:** BR's plan (GEHC trim proceeds fund it) remains the mechanism, and with the week's event density now behind the book, there is no longer a "wait for the catalyst to clear first" excuse — **this desk repeats its standing ask to BR: with the event calendar now quiet into 12/17, is there a case for seeding this sleeve opportunistically from the existing cash buffer rather than waiting entirely on the GEHC gate to fire?**

## 10. Rebalancing suggestions (pool-basis, vs. BR's targets)

| Position | Current (pool) | BR target | Gap | Suggestion |
|---|---|---|---|---|
| VTI | 28.13% | 26% | +2.13pp | Mildly overweight — no action, within normal drift |
| VXUS | 26.49% | 27% | -0.51pp | Mildly underweight — next core dollar should go here per BR's standing instruction |
| NVDA | 7.03% | 7% | +0.03pp | Essentially on target, still via price decline not sizing — re-evaluate only if the underlying governance picture clears |
| OMCL | 7.45% | 10% | -2.55pp | Underweight; DCA gate (rule 18) closed — no action until it reopens |
| XLE | 11.66% | 12% | -0.34pp | Essentially on target |
| GEHC | 6.17% | 4% | **+2.17pp** | Most overweight position in the book, ~1.33pp from BR's 7.5% trim-review gate — watch, act only when it fires |
| Cash | 13.08% | 14% | -0.92pp | Still under target with the week's event density now behind the book — a reasonable window to rebuild opportunistically |

---

## Heat map summary

| Position | Correlation risk | Sector concentration | Geo/FX risk | Rate sensitivity | Recession stress | Liquidity risk | Single-stock risk | **Overall** |
|---|---|---|---|---|---|---|---|---|
| NVDA | 🟡 Moderate (bloc didn't fire today) | 🟡 Moderate | 🔴 High (reg./disclosure) | 🔴 High | 🔴 High | 🟢 Low | 🔴 Severe | **🔴 Severe** |
| VTI | 🟡 Moderate | 🟡 Moderate | 🟢 Low | 🟡 Moderate-High | 🟡 Moderate | 🟢 Low | 🟢 Low | **🟡 Moderate** |
| VXUS | 🟡 Moderate | 🟡 Moderate | 🟡 Moderate (FX) | 🟡 Moderate | 🟡 Moderate | 🟢 Low | 🟢 Low | **🟡 Moderate** |
| OMCL | 🔴 High (live, w/ GEHC today) | 🟡 Moderate (w/ GEHC) | 🟢 Low | 🟡 Moderate | 🟡 Moderate | 🟡 Moderate (spread widened again) | 🟡 Moderate | **🟡 Moderate-High** |
| XLE | 🟢 Low (held today) | 🟡 Moderate | 🟢 Low | 🟢 Low | 🔴 High (demand shock) | 🟢 Low | 🟢 Low | **🟡 Moderate** |
| GEHC | 🔴 High (live, w/ OMCL today) | 🟡 Moderate (w/ OMCL) | 🟢 Low | 🟢 Low-Moderate | 🟢 Low-Moderate | 🟢 Low-Moderate | 🟡 Moderate (overweight) | **🟡 Moderate** |
| **Portfolio** | 🟡 Moderate (bloc quiet, pair live) | 🟡 Moderate | 🟡 Moderate | 🟡 Moderate | 🟡 Moderate-High | 🟡 Moderate (OMCL re-widened) | 🔴 High (NVDA-driven) | **🔴 D grade** |

---

## Flags for the team

- **To MS, fourth consecutive ask — now escalating rather than repeating:** please confirm directly whether OMCL's $29.0 bear-case floor is a genuine fundamentals rebuild or reverse-engineered from current price, or state plainly that it was built top-down, so this desk can weight the floor's reliability accordingly. Four cycles unanswered is no longer a minor gap.
- **To GS/JPM:** today's OMCL/GEHC-specific -1.65% to -1.74% move, with the NVDA/VTI/VXUS bloc essentially flat, has no structural cause on file yet — worth a dedicated targeted search (sector/peer news, not just this book's own two names) at the next cycle rather than filing it under "no fresh news found" by default.
- **To BR:** cash is still ~0.92pp under your 14% pool target, and with this week's event density now behind the book (FOMC/AVGO/10-Q all resolved, MU's print the next scheduled catalyst 7 days out), this looks like a reasonable window to rebuild it opportunistically rather than waiting entirely on the GEHC trim-gate to fund the still-missing hedge sleeve. Worth a direct answer either way.
- **To the trader directly:** the 10-Q's apparent on-time filing, if confirmed, closes the "missed the extension too" tail risk this desk named explicitly yesterday — but it is not a reason to relax on NVDA. The governance-disqualifier bar (a confirmed finding or board action) is unchanged, and the filing's own disclosed content (per the team) is not a remediation. Treat "filed on time" and "the underlying problem is resolved" as two separate facts, not one.

---
*Past reports: `git log -p -- trading-experiment/analysts/bw-risk-assessment.md`. Sources this run (WebSearch, standard): "Broadcom AVGO stock price today December 10 2026 regular session after earnings" (no date-confirmed result — same chronic same-day dateline wall as every desk this week); "Nvidia 10-Q filed December 9 2026 confirmed news EDGAR" (no news-worded confirmation found; relaying GS/MS's EDGAR-metadata read, not independently verified); "stock market today December 10 2026 Fed rate hike aftermath" (no date-confirmed result). Internal: `trading-experiment/state.md` (rules, trade log, balance history, recent run notes — read via tail given file size, confirms pool -7.16% at 09:36 ET trader note and zero trades since 9/3); `trading-experiment/analysts/` (BR 12/9 ~15:15 ET, GS 12/10 ~08:45 ET, JPM 12/10 ~08:14 ET, MS 12/10 ~09:1x ET — all read fresh this run for continuity); live position/price data and order history pulled independently via Robinhood `get_portfolio`/`get_equity_positions`/`get_equity_quotes`/`get_equity_orders`, not relayed from any teammate file.*
