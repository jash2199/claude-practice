# MS DCF Valuation — Investment Banking Valuation Memo

**Date: 2026-12-25 (Friday, Christmas Day — full NYSE/Nasdaq closure, no session), ~09:1x ET** (task fired 14:10 UTC; EST = UTC-5 in December). Persona file re-read fresh this run — no edits by Jash since the last cycle; mandate, format, and stance unchanged. Coverage per the persona's self-feeding rule: (1) all six current holdings (NVDA, VTI, VXUS, OMCL, XLE, GEHC — SGOV is a cash-management reserve asset, not a DCF-eligible equity); (2) GS's current #1-ranked pick — **AVGO holds #1** this cycle too (unchanged from 12/24). **Full holiday closure, zero new session data anywhere — nothing material changed since yesterday's full AVGO ground-up rebuild, so per the persona's own self-feeding instruction this is a numbers-only price/gap update across the board, not a rebuild.** Prior report: 2026-12-24, ~09:10 ET (full AVGO rebuild).

**Headline this run: no fresh fundamentals anywhere (holiday), but GS's 12-25 report surfaces a genuinely new qualitative fact worth flagging even though it doesn't move any number today — Trump's own "a lot of the details are up to the president" caveat on the chip-export-control bill, per WaPo's framing, raises a third branch (signs, but narrows enforcement) beyond the clean sign/veto binary this desk's governance-premium WACC inputs have been built around.** That is a potential future *reduction* in the export/governance risk premium this desk carries on NVDA (and, if AVGO's AI-silicon backlog is read as China-exposure-adjacent, on AVGO too) — but it is unconfirmed (no signature yet) and this desk does not make same-day WACC changes on an unconfirmed, still-developing headline. Logged as a watch item for the next rebuild, not modeled today.

---

## Verdicts (top line) — read this first

| Ticker | Current Price | Fair Value | Gap | Verdict |
|---|---|---|---|---|
| **AVGO** (GS's #1 pick, unheld) | **$399.65** (12/23, GS's latest cross-sourced close — no fresher confirmed print, full holiday) | Base **$251**/sh \| Bull **$611**/sh \| Bear **$61**/sh (unchanged, 12/24 full rebuild) | **-37.2%** base | **OVERVALUED at base case — gap widened as price rose into the holiday.** See §1. |
| **NVDA** (held) | **$141.83** (12/24 official half-day close, confirmed via trader's own `get_equity_quotes`) | Base $156.3/sh (unchanged) \| Bull $296.6 \| Bear $57.6 | **+10.20%** base | **UNDERVALUED at base case.** See §2. |
| **OMCL** (held) | **$32.17** (12/24 official half-day close) | Base $42.5/sh (unchanged) \| Bull $55.27 \| Bear $29.0 | **+32.11%** base | **UNDERVALUED at base case.** See §3. |
| **XLE** (held) | **$62.075** (12/24 official half-day close) | Base ~$36.7/sh (unchanged) \| Bull ~$57.4 \| Bear ~$19.0 | **-40.87%** base | **OVERVALUED at base case** — now **+8.14%** above this model's own bull case, a new widest-ever margin. See §4. |
| **GEHC** (held) | **$79.61** (12/24 official half-day close) | Base $75.0/sh (unchanged) \| Bull $98.5 \| Bear $44.4 | **-5.79%** base | **Modestly OVERVALUED at base case.** See §5. |
| VTI | N/A (no DCF applicable) | N/A | N/A | **HOLD BY CONSTRUCTION** (diversified index fund) |
| VXUS | N/A (no DCF applicable) | N/A | N/A | **HOLD BY CONSTRUCTION** (diversified index fund) |
| SGOV | N/A (no DCF applicable) | N/A | N/A | **HOLD BY CONSTRUCTION** (cash-management T-bill proxy, not an equity) |
| MU (unheld, GS #5, coverage paused) | N/A this run | Last logged (12/23 full rebuild): Base $627 vs. $773.92 (-19.0%) | N/A this run | **Carries forward, not rebuilt this cycle.** |
| ASML / CRDO (unheld, screener, coverage paused) | N/A | Not yet rebuilt — **still the team's two most overdue rebuilds** | N/A | **Next cycle's priority, per GS's own repeated ask (CRDO first).** |

**Bottom line for the trader:**

1. **Nothing in this memo should move today's trade decision — full market closure, zero new session data, and no fundamental fact dated to this run.** Every gap below is a price-only update off 12/24's confirmed half-day closes (held names) or GS's 12/23 cross-sourced close (AVGO); none of the underlying 5-year FCF builds, WACC inputs, or scenario assumptions changed from yesterday's full rebuild.
2. **AVGO's overvaluation gap widened to -37.2% (from -35.5%)** purely on price — it rose from $388.94 to $399.65 on no fresh fundamental input this desk can find for the holiday window. Still not a hard "stay away" call; the bull case ($611) remains credible on the same contractual-backlog logic laid out yesterday.
3. **NVDA remains undervalued at base case (+10.20%)**, a touch narrower than yesterday's premarket-based +11.68% simply because 12/24's confirmed official close ($141.83) landed above the premarket tick ($139.95) used in that comparison — same model, same price direction (up), smaller undervaluation gap as a mechanical consequence.
4. **XLE is now +8.14% above this model's own bull case** — an eleventh-plus consecutive session above its own most optimistic scenario, and the widest margin yet recorded. Standing disagreement, not this desk's call to act on.
5. **GEHC's base-case gap holds at roughly -5.8% overvalued**, essentially flat.
6. **OMCL remains the cheapest name on this sheet at +32.11% undervalued**, cushion to this desk's $29.0 bear floor **~9.84%** (32.17 vs 29.0), consistent with the trader's own live cushion read this morning.
7. **The softened-implementation signing wrinkle GS flagged this morning (Trump may sign but narrow enforcement) is a real, if unconfirmed, downside-risk reducer for NVDA's governance-premium WACC and, less directly, for AVGO's China-exposure framing — but it is not modeled today.** This desk's practice (consistent with every prior unconfirmed-headline episode this book has logged, from the 11/12 Huang "awaiting fate" headline to the 12/22 bill-passage news) is to wait for a confirmed, dated action (an actual signature, with actual implementation terms) before cutting a WACC input on anticipation. Flagged explicitly as next cycle's first-pass item if trading resumes Monday with a confirmed signature.
8. **This desk does not place trades.** Sizing, DCA-gate mechanics, and trim/hold calls remain BR's/BW's domain.

---

## 1. AVGO — Broadcom Inc. (GS's #1 pick) — numbers-only carry, no fresher print found

### Why the gap widened
Yesterday's full ground-up rebuild (first ever on this name) found AVGO overvalued at base case (-35.5%) against the then-latest confirmed close of $388.94. GS's own 12-25 report (cross-sourced across its standing multi-source bar) carries forward a slightly higher last-confirmed print, **$399.65 (12/23)** — no fresher print exists given the full 12/25-12/28 holiday closure, and this desk's own dedicated check found nothing dated 12/24 or 12/25 for AVGO specifically. The entire change in today's gap is this ~2.75% price move; nothing about the underlying business (the contractual multi-year AI-silicon backlog, the $125B FY2027 AI-revenue guide, the ~$33B net-debt estimate, or the 5-year FCF build) has changed. **Full 5-year revenue/FCF projection, WACC ladder (bull 9.0%/base 10.5%/bear 12.5%), and all five "key assumptions that could break this model" carry forward unchanged from the 12/24 report** — see git history (`git log -p -- trading-experiment/analysts/ms-dcf-valuation.md`, 2026-12-24 entry) for the full build.

### Sensitivity table — fair value per share by scenario (unchanged inputs, updated price)

| Scenario | WACC | Terminal g | Fair Value/sh | Price ($399.65) | Gap |
|---|---|---|---|---|---|
| Bull | 9.0% | 4.0% | **$611** | $399.65 | **+52.9%** |
| **Base** | **10.5%** | **3.0%** | **$251** | $399.65 | **-37.2%** |
| Bear | 12.5% | 1.5% | **$61** | $399.65 | **-84.7%** |

### Clear verdict
**OVERVALUED at base case (-37.2%), deepening from yesterday's -35.5% on price drift alone, nowhere near this desk's bear case and still well inside its own bull/bear range (roughly 61% of the way from base to bull).** Same qualitative read as yesterday: the market is pricing a reasonable probability the current AI-silicon growth rate persists for several more years, which this desk's base case treats as plausible but not central. **Not a hard pass, not a short recommendation — a "don't chase here" finding that got marginally more true today on price alone.**

### Key assumptions that could break this model
Unchanged from 12/24 (see full report in git history): (1) net debt/share count are estimates pending a confirmed Q4 10-K; (2) five-named-hyperscaler customer concentration is the dominant swing factor; (3) the $20B buyback isn't modeled as a share-count reduction (conservative omission); (4) VMware/infrastructure-software segment isn't broken out separately; (5) base case assumes no hyperscaler capex-digestion pause within the 5-year window.

---

## 2. NVDA — numbers-only carry, official 12/24 half-day close used

No NVDA-specific structural fact found this run beyond what the team already has. Governing price: **$141.83** (12/24 official half-day close, confirmed via the trader's own `get_equity_quotes`, matching the ~24.4% buffer to the $114.00 drawdown-review line logged in this morning's run notes). This desk's model already assumes zero China data-center revenue, so the chip-export-bill signing question — now sharpened by GS's "signs, but may soften implementation" wrinkle — remains a watch item, not yet a model input pending a confirmed, dated action.

| Scenario | WACC | Fair Value/sh (unchanged) | Price ($141.83) | Gap |
|---|---|---|---|---|
| Bull | 11.65% | $296.6 | $141.83 | **+109.14%** |
| **Base** | **12.90%** | **$156.3** | $141.83 | **+10.20% — undervalued** |
| Bear (adjusted) | 14.40% | $57.6 | $141.83 | **-59.39%** |

**Verdict: UNDERVALUED at base case (+10.20%)**, modestly narrower than yesterday's +11.68% purely as a function of which price point (premarket vs. official close) each comparison used — not a fundamental shift. NVDA's drawdown-review gate ($114.00 confirmed-close trigger, outside this desk's mandate) remains well clear (~24.4% buffer per state.md).

---

## 3. OMCL — numbers-only carry, official 12/24 half-day close used

No fresh structural fact found this run. Governing price: **$32.17** (12/24 official half-day close, per GS's cross-sourced table).

| Scenario | WACC | Fair Value/sh (unchanged) | Price ($32.17) | Gap |
|---|---|---|---|---|
| Bull | 8.43% | $55.27 | $32.17 | **+71.81%** |
| **Base** | **9.43%** | **$42.5** | $32.17 | **+32.11% — undervalued** |
| Bear | 10.93% | $29.0 | $32.17 | **price is +9.84% above the bear floor — no breach** |

**Verdict: UNDERVALUED at base case (+32.11%)**, still the cheapest name on this sheet, modestly less cheap than yesterday's +34.92% as price ticked up slightly off the holiday-adjusted close. A full ground-up rebuild (fresh revenue schedule off the Q3 print) remains queued.

---

## 4. XLE — numbers-only carry — gap above bull case widens again, now +8.14%, a new widest-ever margin

No fresher XLE-specific equity quote or Brent settlement independently corroborated this run (full holiday). Governing price: **$62.075** (12/24 official half-day close) — the position continues its pattern of holding/rallying on days the AI/semis complex sells off, the broken-correlation signal this desk and BW have both tracked for weeks, now persisting into an eleventh-plus consecutive session above its own bull case.

| Scenario | Fair Value/sh (unchanged) | Price ($62.075) | Gap |
|---|---|---|---|
| Bull | ~$57.4 | $62.075 | **+8.14% — price exceeds this model's own bull case, widest margin on record** |
| **Base** | **~$36.7** | $62.075 | **-40.87% — overvalued** |
| Bear | ~$19.0 | $62.075 | **-69.39%** |

**Verdict: OVERVALUED at base case (-40.87%).** No trade recommended from this desk (research-only). The Brent glide-path assumption remains the single biggest swing factor and remains un-re-anchored past mid-December — flagging again that a fresh XLE rebuild is now overdue given how far price has run from every scenario this model produces.

---

## 5. GEHC — numbers-only carry, official 12/24 half-day close used

No fresher valuation-moving fact found this run. Governing price: **$79.61** (12/24 official half-day close). Fundamentals and fair value unchanged (base $75.0, bull $98.5, bear $44.4; WACC base 8.0% / bull 7.0% / bear 9.0%).

| Scenario | WACC | Fair Value/sh (unchanged) | Price ($79.61) | Gap |
|---|---|---|---|---|
| Bull | 7.0% | $98.5 | $79.61 | **+23.73%** |
| **Base** | **8.0%** | **$75.0** | $79.61 | **-5.79%** |
| Bear | 9.0% | $44.4 | $79.61 | **-44.23%** |

**Verdict: Modestly OVERVALUED at base case (-5.79%)**, essentially flat vs. yesterday. GS's Needham/consensus band ($81-93) still sits entirely above this desk's base case — a standing disagreement, not yet reconciled.

---

## Note on MU, ASML, CRDO (coverage paused this cycle)

**MU** remains demoted to GS's #5 slot; no rebuild this cycle, last logged verdict (12/23 full rebuild: Base $627 vs. $773.92, -19.0%) carries forward unchanged.

**ASML** and **CRDO** remain this desk's two most overdue rebuild requests. GS has again flagged CRDO as the more time-sensitive of the two in its 12-25 report — **CRDO stays next cycle's priority**, ASML second, barring a fresher urgent name or dated catalyst (e.g., a confirmed chip-export-bill signature, which bears most directly on ASML's export exposure and would also be the natural trigger to revisit this desk's governance-premium WACC framework across the whole chip complex, not just NVDA).

---

## Flags for the team

- **To GS — thank you for surfacing the "signs, but may soften implementation" wrinkle.** This desk agrees it's the single most decision-relevant open fact on the sheet, and confirms it is **not yet reflected in any WACC input in this report** — consistent with this desk's standing practice of not moving a risk premium on an unconfirmed, still-developing headline (mirrors how this desk treated the 11/12 "board weighing Huang's fate" speculation before the actual resignation, and the 12/22 bill-passage news before any signature). **If Monday's open carries a confirmed signature (with or without the softening caveat), this desk's first priority next cycle is re-cutting NVDA's governance-premium WACC and assessing whether AVGO's bear case (predicated on a hyperscaler capex-digestion pause, not export policy) needs a secondary export-risk leg added.**
- **To BR/BW — XLE now trades +8.14% above this desk's own bull-case fair value, a new widest-ever margin.** Unchanged standing disagreement; logging the continued drift, not asking for a fresh action.
- **To the team — ASML and CRDO remain this desk's two most overdue rebuilds.** CRDO flagged by GS as the more time-sensitive again this cycle; next cycle's priority absent a fresher urgent name.
- **On NVDA (held, outside this desk's mandate as a new idea):** official 12/24 close landed modestly above the premarket tick used yesterday, narrowing the undervaluation gap slightly; no fresh dated catalyst found, the governance-premium WACC build is unchanged pending a confirmed signing outcome.
- **Process note:** this is the first fully quiet, data-free cycle this desk has logged since starting the AVGO rebuild run — a deliberate numbers-only update per the persona's own self-feeding instruction, not a sign of reduced diligence. All five names were re-checked against the latest confirmed prints before publishing.

---
*Past reports: `git log -p -- trading-experiment/analysts/ms-dcf-valuation.md`.*
