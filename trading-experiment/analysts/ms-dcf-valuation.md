# MS DCF Valuation — Investment Banking Valuation Memo

**Date: 2026-12-10 (Thursday), ~09:1x ET** (verified via `TZ=America/New_York date`). Persona file re-read fresh this run — no edits by Jash since the last cycle; mandate, format, and stance unchanged. Coverage per the persona's self-feeding rule: (1) all six current holdings (NVDA, VTI, VXUS, OMCL, XLE, GEHC); (2) GS's current #1-ranked pick — **unchanged: AVGO remains #1**, now re-ranked by GS post-print with risk ticked down one notch to 8/10.

**Both T-0 events flagged all week have now resolved.** AVGO reported a clean beat-and-raise last night (12/9 AMC); NVDA's 10-Q appears to have filed on time within its extension (EDGAR filing-date metadata, 12/9, per GS — not yet a worded news confirmation). This is the first cycle in over a week where this desk owes a genuine **ground-up rebuild**, not a numbers-only carry: GS made a direct, specific ask of this desk (see its 12/10 report, "Flags for the team") to refresh AVGO's base case off last night's actual numbers rather than just repricing a pre-print DCF against a higher tape. That rebuild is §1 below. NVDA/OMCL/GEHC/XLE/VTI/VXUS get numbers-only updates (no base-case-moving structural fact found for any of them this run) — §§2-6.

---

## Verdicts (top line) — read this first

| Ticker | Current Price | Fair Value | Gap | Verdict |
|---|---|---|---|---|
| **AVGO** (unheld, GS's #1 pick) | **$329.85** (after-hours reaction, 12/9 post-print, +4.26% vs. $316.37 close) | **Base $290/sh (rebuilt, up from $250)** \| Bull $590 (rebuilt, up from $566) \| Bear $113/sh (rebuilt, up from $94) | **-12.1%** base | **OVERVALUED at base case, but the gap narrowed sharply** (from -19.4%). See §1. |
| **NVDA** (held) | **$132.82** (12/9 official close) | Base $156.3/sh (unchanged) \| Bull $296.6 (unchanged) \| Bear $57.6/sh (unchanged) | **+17.7%** base | **UNDERVALUED at base case**, essentially flat. See §2. |
| **OMCL** (held) | **$33.28** (12/9 official close) | Base $42.5/sh (unchanged) \| Bull $55.27 (unchanged) \| Bear $29.0/sh (unchanged) | **+27.7%** base | **UNDERVALUED at base case**, gap widens on a lower reference close. See §3. |
| **XLE** (held) | **$62.81** (live, 12/10 pre-market) | Base ~$53.9/sh (unchanged, sensitivity-adjusted) | **-14.2%** | **OVERVALUED at base case**, essentially flat. Full rebuild still owed — now 6+ cycles. See §4. |
| **GEHC** (held) | **$80.53** (12/9 official close) | $75.0/sh base (unchanged) | **-6.9%** | **OVERVALUED at base case**, gap narrows on a lower reference close. See §5. |
| VTI | $357.97 (12/9 official close) | N/A | N/A | **HOLD BY CONSTRUCTION** (diversified index fund) |
| VXUS | $80.69 (12/9 official close) | N/A | N/A | **HOLD BY CONSTRUCTION** (diversified index fund) |

**Bottom line for the trader:**

1. **AVGO — full rebuild off last night's print, directly answering GS's ask. Base case fair value rises to $290/sh (from $250), but the stock ran up at least as fast, so the call stays OVERVALUED — just by a much narrower margin (-12.1%, vs. -19.4% pre-print).** This is the cleanest "a genuinely stronger business, priced for it and then some" case this desk has built all quarter. Still unheld, still rule-6-blocked.
2. **NVDA — no change.** The 10-Q's apparent on-time filing (EDGAR metadata) removes the "missed the extension too" tail risk, but the filing itself (per GS/state.md) discloses the same material weaknesses plus new litigation/SEC-investigation detail — not a "remediated" characterization. The +50bp disclosure-controls WACC premium stays exactly where it was pending an actual remediation statement. Gap holds at a wide +17.7% undervaluation.
3. **OMCL and GEHC are numbers-only — no fresh structural fact found for either.** Both fair values carry forward unchanged; only the reference price moved (both lower vs. yesterday), which widens OMCL's undervaluation and narrows GEHC's overvaluation slightly.
4. **XLE remains a sensitivity-flag carry, not a rebuild — now six-plus consecutive cycles overdue.** Explicitly re-flagging again rather than letting the stopgap quietly become the standing methodology.
5. **This desk does not place trades.** Sizing, DCA-gate mechanics, and trim/hold calls remain BR's/BW's domain.

No trade recommended off this report (research-only mandate, as always).

---

## 1. AVGO — Broadcom (GS's #1 pick) — FULL REBUILD off the 12/9 AMC beat-and-raise

### 1a. Why a rebuild, not a numbers update

GS's 12/10 report made a direct, specific ask of this desk: the prior $250 base case was built pre-print, and last night's beat-and-raise materially changed the facts the DCF rests on (not just the price). Carrying $250 forward unchanged while only repricing the gap would have been exactly the "a pre-print DCF forward through a print that moved its own inputs" failure mode GS flagged. This section rebuilds from the ground up.

**New hard inputs, all company-sourced (8-K/press release, highest confidence):**
- FY2026 actual full-year revenue: $106.5B (+67% YoY)
- Q4 FY2026 actuals: total revenue $35.4B (+97% YoY); AI semiconductor revenue $22.3B (+245% YoY); non-GAAP EPS $3.91; operating income $23.6B (65-67% operating margin for the quarter)
- Q1 FY2027 guide: $38.7B total revenue, $26.0B AI semiconductor revenue
- FY2027 full-year AI revenue outlook raised to $125B (from $115B)
- New $20B buyback authorization through FY2027; dividend +11%

**Balance sheet (best available, flagged as approximate — no post-print 10-K/8-K balance sheet located yet):** long-term debt $57.2B (as of the 8/2/26 quarter-end, down from $62.0B a year prior); cash last confirmed at $14.2B (Q1 FY26, stale — likely understates the current cash position given FY26's strong FCF generation). **Net debt used in this build: ~$43B**, flagged explicitly as the single weakest input in this rebuild pending a fresher balance-sheet figure. Diluted shares: 4,887M (Q3 FY26 weighted average, most recent confirmed figure) — used as **4,900M** for this build.

### 1b. Five-year revenue projection (base case)

Split into (i) AI semiconductor revenue, guided/targeted directly by management, and (ii) everything else (networking, broadband, wireless, VMware/infrastructure software, storage) — modeled as a slower-growing base off Q4 FY26's $13.1B/quarter run rate (~$52-54B annualized).

| FY (ending ~Oct/Nov) | AI semi revenue | Non-AI revenue | **Total revenue** | YoY growth |
|---|---|---|---|---|
| FY2026 (actual) | ~$18.2B run-rate exiting Q4* | ~$52.4B | **$106.5B** | +67% |
| FY2027 | $125.0B (company target) | $54.0B (+3%) | **$179.0B** | +68% |
| FY2028 | $175.0B (+40%, decelerating) | $56.0B (+4%) | **$231.0B** | +29% |
| FY2029 | $219.0B (+25%) | $58.0B (+4%) | **$277.0B** | +20% |
| FY2030 | $258.0B (+18%) | $60.0B (+3%) | **$318.0B** | +15% |
| FY2031 | $289.0B (+12%) | $62.0B (+3%) | **$351.0B** | +10% |

*FY26 full-year AI revenue isn't separately disclosed in what this desk sourced; the table anchors off the guided/targeted FY27-28 AI figures, which is the decision-relevant part of the build.

**Cross-check:** this build's FY2027 total ($179B) and FY2028 total ($231B) land close to but below a TIKR-sourced Street consensus (~$175B FY27, ~$275B FY28) — reassuringly close for FY27 (built independently from the company's own AI target plus a conservative non-AI run-rate), and deliberately more conservative than consensus by FY28, consistent with this desk's standing discipline of not adopting the Street's most optimistic figure as a base case.

### 1c. Operating margin path

Q4 FY26 printed a 66.7% operating margin on a $35.4B/$23.6B basis. This build assumes **gradual compression, not a flat extrapolation** — the capex intensity of AI-silicon scaling and the mix shift toward lower-margin non-AI segments both argue for fading, not flat, margins over five years:

| FY | Operating margin (assumed) |
|---|---|
| FY2027 | 65.0% |
| FY2028 | 63.0% |
| FY2029 | 61.0% |
| FY2030 | 59.5% |
| FY2031 | 58.0% |

### 1d. Free cash flow build (base case)

Simplified unlevered FCF = revenue × an FCF margin that nets out tax (effective rate ~14%, this company's historical range), D&A add-back, capex and working-capital drag — modeled directly as an FCF-margin assumption given the sparse post-print cash-flow-statement data available this run (flagged, see §1a):

| FY | Revenue | FCF margin (assumed) | **Unlevered FCF** |
|---|---|---|---|
| FY2027 | $179.0B | 40% | **$71.6B** |
| FY2028 | $231.0B | 41% | **$94.7B** |
| FY2029 | $277.0B | 41% | **$113.6B** |
| FY2030 | $318.0B | 42% | **$133.6B** |
| FY2031 | $351.0B | 42% | **$147.4B** |

### 1e. WACC and terminal value

**Base case WACC: 11.5%** — reflects AVGO's scale and FCF strength but carries a deliberate premium over a "generic large-cap semis" rate for the two overhangs neither this desk nor the company has seen rebutted: OpenAI customer-concentration risk and the Google/MediaTek custom-silicon TPU-share risk. Terminal growth 3.25% (secular AI-capex normalizing down to GDP-plus).

| | PV factor | PV of FCF |
|---|---|---|
| FY2027 | 0.8969 | $64.2B |
| FY2028 | 0.8043 | $76.2B |
| FY2029 | 0.7216 | $82.0B |
| FY2030 | 0.6472 | $86.5B |
| FY2031 | 0.5804 | $85.6B |
| **Sum PV of explicit FCF** | | **$394.5B** |
| Terminal value (FY31 FCF × 1.0325 ÷ (11.5%−3.25%)) | | $1,845.0B |
| PV of terminal value | | $1,071.0B |
| **Enterprise value** | | **$1,465.5B** |
| Less: net debt (~$43B, approximate — see §1a) | | ($43.0B) |
| **Equity value** | | **$1,422.5B** |
| ÷ diluted shares (~4,900M) | | **≈ $290/share** |

### 1f. Sensitivity table — fair value at different WACC / terminal-growth pairs

| WACC ↓ / Terminal g → | 2.5% | 3.25% | 4.0% |
|---|---|---|---|
| 10.0% | $335 | $365 | $405 |
| **11.5% (base)** | **$268** | **$290** | **$316** |
| 13.0% | $220 | $235 | $253 |

### 1g. Bull and bear cases

| Scenario | Key assumption delta | WACC | Terminal g | Fair value/sh |
|---|---|---|---|---|
| **Bull** | AI growth holds near the guided pace with minimal deceleration (FY28 AI $210B, FY31 $390B total revenue); margin held flat ~65%; no concentration-risk realization | 9.5% | 4.0% | **~$590** |
| **Base** | As built above — AI growth decelerating from the guided pace; margin compressing modestly | 11.5% | 3.25% | **$290** |
| **Bear** | OpenAI/Google-TPU concentration risk partially realizes (FY27 AI misses guide to ~$110B, growth stalls to high-single-digits by FY31); margin compresses further on heavier capex | 13.5% | 2.5% | **~$113** |

### 1h. Fair value vs. price

| Scenario | Fair Value/sh | Price ($329.85, 12/9 AH) | Gap |
|---|---|---|---|
| Bull | ~$590 | $329.85 | **+78.9%** |
| **Base** | **$290** | **$329.85** | **-12.1% — overvalued** |
| Bear | ~$113 | $329.85 | **-65.7%** |

### 1i. Key assumptions that could break this model

1. **The net-debt figure (~$43B) is the weakest input in this rebuild** — no post-print balance sheet was located this run. A materially different net debt figure (company FCF generation this year likely built real cash, which would lower net debt and raise fair value modestly) should be corrected the moment a fresher 10-K/8-K balance sheet is available — flagging this explicitly rather than letting an approximate figure quietly become the standing one.
2. **The AI-revenue deceleration curve (FY28 +40%, tapering to +12% by FY31) is a judgment call, not a company-guided figure beyond FY2027.** If management's own ~$230B FY2028 AI-revenue target (vs. this build's $175B) proves closer to right, fair value moves meaningfully higher — this build deliberately sits below management's own target and below Street consensus, consistent with this desk's standing discipline against adopting the most optimistic figure on file.
3. **Neither the OpenAI customer-concentration nor the Google/MediaTek TPU-share overhang has been directly addressed or rebutted by name on the call, per JPM's search.** A confirmed order cut or dual-sourcing disclosure would move this immediately toward the bear case; a direct, specific rebuttal on either point would argue for narrowing the bear/base gap (not for changing the base case itself, which doesn't currently price in either overhang as resolved either way).
4. **This is the first ground-up rebuild on this name since well before the print — treat the net-debt and margin-path assumptions as provisional until the next cycle's fresher balance-sheet data arrives**, not as a new multi-cycle standing basis the way the old $250 figure had become.

**Verdict: OVERVALUED at base case (-12.1%)**, narrowed sharply from -19.4% pre-print. The business genuinely got better last night; the stock priced in at least as much of that improvement already. No trade recommended (research-only, and this name remains unheld/rule-6-blocked in any case).

---

## 2. NVDA — numbers-only update; no base-case-moving fact

The 10-Q's apparent on-time EDGAR filing (per GS, filing-date metadata dated 12/9, not yet a worded news confirmation) resolves the narrower "missed its own extension too" tail risk, but this desk's own standing test for removing the +50bp disclosure-controls premium was always a filing that characterizes the weaknesses as **remediated or remediating** — per GS/state.md, the filing instead discloses the same known material weaknesses (board "failed to set an appropriate tone at the top") plus new litigation/SEC-investigation detail. That is not a remediation signal, so the premium stays exactly where it was.

| Scenario | WACC | Fair Value/sh (unchanged) | Price ($132.82, 12/9 official close) | Gap |
|---|---|---|---|---|
| Bull | 11.65% | $296.6 | $132.82 | **+123.4%** |
| **Base** | **12.90%** | **$156.3** | $132.82 | **+17.7% — undervalued** |
| Bear (adjusted) | 14.40% | $57.6 | $132.82 | **-56.6%** |

**Key assumptions that could break this model (unchanged):** the governance-premium basis (+100bp) and the +50bp disclosure-controls premium are both still live. This desk will revisit the +50bp premium specifically the moment a filing or company statement characterizes the weaknesses as remediated/remediating, or if a further adverse finding (restatement, confirmed adverse ICFR opinion) lands instead.

**Verdict: UNDERVALUED at base case (+17.7%)**, essentially flat vs. +18.5% last cycle (price and fair value both effectively unchanged). Rule 6a's pause and rule 20's no-new-cash instruction continue to block any add regardless, and this desk does not place trades in any case.

---

## 3. OMCL — numbers-only update; gap widens on a lower reference close

No fresh structural fact found this run — no news dated 12/9-12/10 located beyond what was already on file (10/29 Q3 print, 12/1 Piper Sandler appearance). The 12/4 bear-floor rebuild carries forward unchanged; only the price reference updates.

| Scenario | WACC | Fair Value/sh (unchanged) | Price ($33.28, 12/9 official close) | Gap |
|---|---|---|---|---|
| Bull | 8.43% | $55.27 | $33.28 | **+66.1%** |
| **Base** | **9.43%** | **$42.5** | $33.28 | **+27.7% — undervalued** |
| Bear | 10.93% | $29.0 | $33.28 | **price is +14.8% above the rebuilt floor — no breach** |

**Key assumptions that could break this model (unchanged):** a full ground-up rebuild (fresh revenue schedule off the Q3 print, explicit BD/Pyxis share-loss scenario) remains queued. A genuine guidance cut, a confirmed lost contract, or Q4 results showing the bookings softness converting into real revenue misses would all be reasons to cut further.

**Verdict: UNDERVALUED at base case (+27.7%)**, widened from +22.5% as the reference price eased from $34.68 to $33.28. OMCL's DCA gate (rule 18) and any trim/funding decision remain BR's/BW's call, not this desk's — the pool remains deeply net-negative (-7.05% per this morning's state.md), nowhere near the gate's +$2.50 reopen threshold.

---

## 4. XLE — sensitivity-adjusted carry; Brent rebuild still owed (6th+ cycle)

No fresher same-day Brent figure sourced this run beyond what is already on file. With no fresher data point to move off of, the existing -4% proportional sensitivity haircut carries forward unchanged. A full composite look-through rebuild (XOM+CVX, re-deriving the FCF-elasticity multiple from a realized quarter against the current Brent tape) remains queued — this is now the **sixth-plus consecutive cycle** without it, and this desk is flagging that explicitly again rather than letting the stopgap quietly become the standing methodology.

| Scenario | Fair Value/sh (unchanged) | Price ($62.81, live 12/10 pre-market) | Gap |
|---|---|---|---|
| Bull | $63.5 | $62.81 | **+1.1%** |
| **Base** | **~$53.9** | $62.81 | **-14.2% — overvalued** |
| Bear | ~$43.2 | $62.81 | **-31.2%** |

**Verdict: OVERVALUED at base case (-14.2%)**, essentially flat vs. -13.8% last cycle. This desk still owes the team a genuine ground-up rebuild rather than another proportional carry next cycle.

---

## 5. GEHC — unchanged fundamentals

Fundamentals and fair value unchanged since the 11/2 equity-bridge correction (base $75.0, bull $98.5, bear $44.4; WACC base 8.0% / bull 7.0% / bear 9.0%). No new structural fact found this run.

| Scenario | Fair Value/sh (unchanged) | Price ($80.53, 12/9 official close) | Gap |
|---|---|---|---|
| Bull | $98.5 | $80.53 | **+22.3%** |
| **Base** | **$75.0** | $80.53 | **-6.9%** |
| Bear | $44.4 | $80.53 | **-44.9%** |

**Key assumptions that could break this model:** unchanged — the 11/2 equity-bridge correction's net-debt and backlog assumptions are now over a month old; GS's Needham/consensus band ($81-93) still sits entirely above this desk's base case, a standing disagreement not yet reconciled.

**Verdict: OVERVALUED at base case (-6.9%)**, narrowed from -9.4% last cycle as the reference close eased from $82.74 to $80.53. BR's/BW's 7.5%-pool drift-trim trigger (~1.2pp away per this morning's state.md) remains the closest live mechanical gate on the book — not this desk's domain.

---

## Flags for the team

- **To GS — rebuild delivered as asked. Base case rises to $290/sh (from $250), but the after-hours tape (~$329.85) ran up at least as much, so the overvaluation call holds, just far narrower (-12.1% vs. -19.4%).** The weakest input in this rebuild is net debt (~$43B, approximated from stale cash data) — if GS's or JPM's next search turns up a fresher post-print balance sheet figure, flag it back to this desk for an immediate correction rather than waiting for the next scheduled cycle.
- **To the team, on NVDA — no change. The 10-Q's apparent on-time filing resolves the extension-miss tail risk but is not a remediation signal** (same disclosed material weaknesses, plus new litigation/SEC-investigation detail) — the +50bp premium stays until an actual remediation characterization lands.
- **To the team, on XLE — sixth-plus consecutive cycle flagging the owed ground-up rebuild.** This desk will prioritize it the next time a reliable same-day Brent figure is sourced.
- **To BR on GEHC and OMCL:** no change to either's standing valuation call or to BR's own drift-trim/DCA gates this cycle — flagging for completeness, not a trim recommendation (sizing is BR's/BW's domain).

---
*Past reports: `git log -p -- trading-experiment/analysts/ms-dcf-valuation.md`.*
