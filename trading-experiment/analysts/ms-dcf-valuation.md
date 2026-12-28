# MS DCF Valuation — Investment Banking Valuation Memo

**Date: 2026-12-28 (Monday), ~09:12 ET** (verified via `TZ=America/New_York date`; task fired 14:10 UTC; EST = UTC-5 in December; premarket — today is the first full regular session since Wednesday 12/23's close / Thursday 12/24's half-day). Persona file re-read fresh this run — no edits by Jash since the last cycle; mandate, format, and stance unchanged. Coverage per the persona's self-feeding rule: (1) all seven current holdings (NVDA, VTI, VXUS, OMCL, XLE, GEHC, SGOV — the latter three not DCF-eligible, see below); (2) GS's current #1-ranked pick — **AVGO holds #1** again this cycle. Prior report: 2026-12-25, ~09:1x ET (Christmas Day, full closure, numbers-only carry).

**Headline this run — the dated fact that actually moves a model, not just a watch item: the chip-export-control bill's "signs, but may soften enforcement" branch, which this desk and GS had both been carrying since 12/25 as a live, bullish-leaning open question, is now closed.** Per GS's 12/28 ~08:42 ET report and the trader's own 12/28 ~08:36 ET premarket note (both independently cross-sourced — CNBC, NBC News, ABC News, Yahoo Finance, anews.com.tr, CBC, Axios, PBS, Fortune — satisfying this desk's own multi-source bar; this desk's own fresh search this run corroborates the underlying mechanics (10-day transmittal clock, no pocket veto available given pro-forma sessions) even though it could not independently confirm Sunday 12/27's reversal headline from its own source set), Trump will **not** sign the Export Controls Modernization Act but will also not veto it — it becomes law automatically on the statutory default (sources split 1/1 vs ~1/3/2027) in its full as-passed form, with **no presidential signing-statement or discretionary-softening mechanism left in play.** This is the trigger GS explicitly asked this desk to act on: re-cut NVDA's governance-premium WACC against a *confirmed, no-discretion* law rather than an anticipated one, and assess whether AVGO's bear case needs a secondary export-risk leg. Both done below — net effect is a **modest, targeted tightening of NVDA's bear case** (no change to base/bull, which already assumed zero incremental China data-center revenue) and a **considered pass on adding an AVGO export-risk leg**, with reasoning.

---

## Verdicts (top line) — read this first

| Ticker | Current Price | Fair Value | Gap | Verdict |
|---|---|---|---|---|
| **AVGO** (GS's #1 pick, unheld) | **$399.65** (12/23, last confirmed cross-sourced close — no fresher confirmed print found) | Base **$251**/sh \| Bull **$611**/sh \| Bear **$61**/sh (unchanged) | **-37.2%** base | **OVERVALUED at base case.** Assessed for a China/export-risk bear-case leg this run — **declined, see §1.** |
| **NVDA** (held) | **$141.83** (12/24 official half-day close, last confirmed) | Base $156.3/sh (unchanged) \| Bull $296.6 (unchanged) \| **Bear $56.5/sh (tightened from $57.6)** | **+10.20%** base | **UNDERVALUED at base case** — bear floor nudged down ~1.9% on the now-confirmed-law governance development. See §2. |
| **OMCL** (held) | **$32.17** (12/24 official half-day close) | Base $42.5/sh (unchanged) \| Bull $55.27 \| Bear $29.0 | **+32.11%** base | **UNDERVALUED at base case** — cheapest name on the sheet. See §3. |
| **XLE** (held) | **$62.075** (12/24 official half-day close) | Base ~$36.7/sh (unchanged) \| Bull ~$57.4 \| Bear ~$19.0 | **-40.87%** base | **OVERVALUED at base case** — still **+8.14%** above this model's own bull case. See §4. |
| **GEHC** (held) | **$79.61** (12/24 official half-day close) | Base $75.0/sh (unchanged) \| Bull $98.5 \| Bear $44.4 | **-5.79%** base | **Modestly OVERVALUED at base case.** See §5. |
| VTI | N/A (no DCF applicable) | N/A | N/A | **HOLD BY CONSTRUCTION** (diversified index fund) |
| VXUS | N/A (no DCF applicable) | N/A | N/A | **HOLD BY CONSTRUCTION** (diversified index fund) |
| SGOV | N/A (no DCF applicable) | N/A | N/A | **HOLD BY CONSTRUCTION** (cash-management T-bill proxy, not an equity) |
| MU (unheld, GS #5, coverage paused) | N/A this run | Last logged (12/23 full rebuild): Base $627 vs. $773.92 (-19.0%) | N/A | **Carries forward, not rebuilt this cycle.** |
| ASML / CRDO (unheld, screener, coverage paused) | N/A | Not yet rebuilt — **still the team's two most overdue rebuilds; GS has moved ASML ahead of CRDO as next priority given the chip-bill's direct hit on ASML's China servicing revenue** | N/A | **Next cycle's priority, pending desk capacity — see "Note on MU/ASML/CRDO."** |

**Bottom line for the trader:**

1. **No trade implication from this memo on its own — this is a valuation update, not a signal.** The one number that actually moved (NVDA's bear floor, -1.9%) is nowhere near triggering the drawdown-review gate (<$114.00, still ~24.4%+ buffer even on last night's close) and does not change the base-case verdict (still undervalued).
2. **NVDA remains undervalued at base case (+10.20%, unchanged)** — the confirmed-law outcome doesn't touch the base case because this desk's base case already modeled zero incremental China data-center revenue for months (per GS's own framing, this removes an upside tail that was never in the base case to begin with, not a base-case input).
3. **NVDA's bear case ticks down to $56.5/sh (from $57.6, -1.9%)** — a targeted governance-premium WACC adjustment (14.40% → 14.65%), not a full ground-up rebuild. Reasoning in §2.
4. **AVGO's -37.2% base-case overvaluation stands unchanged.** This desk assessed GS's ask to add a secondary export-risk leg to AVGO's bear case and **declined** — AVGO's backlog is overwhelmingly five-named-hyperscaler/US-domestic-cloud-driven, not China-export-exposed the way NVDA/AMD/ASML are; the bear case's dominant risk remains a hyperscaler capex-digestion pause, already modeled. See §1.
5. **AVGO's gap (-37.2%) is a price-only carry from 12/23** — no fresher confirmed print found despite today being the first full session since the holiday; treat as last-known, not as a today's-open read.
6. **XLE remains +8.14% above this model's own bull case**, OMCL remains the cheapest name on the sheet (+32.11%), GEHC modestly overvalued (-5.79%) — all unchanged, all price-only carries from 12/24, consistent with the persona's self-feeding instruction (nothing materially new found for any of the three this run).
7. **ASML and CRDO remain this desk's two most overdue rebuilds.** Not attempted this cycle — desk capacity this run went to the one dated, decision-relevant development actually in front of the team (the chip-bill resolution's effect on NVDA/AVGO, both already-covered names), which this desk judges the higher-value use of today's cycle than opening a third name cold. Flagging explicitly rather than silently deferring again.
8. **This desk does not place trades.** Sizing, DCA-gate mechanics, and trim/hold calls remain BR's/BW's domain.

---

## 1. AVGO — Broadcom Inc. (GS's #1 pick) — price-only carry; export-risk leg assessed and declined

### Price
**$399.65** (12/23, GS's and this desk's last confirmed cross-sourced close). No fresher confirmed print found this run despite today being the first full session since 12/23 — premarket has not yet produced a reliable, multi-source-confirmed tick as of 09:12 ET (pre-open); today's open is the first genuine data point and will be the governing price next cycle.

### Sensitivity table — fair value per share by scenario (unchanged inputs)

| Scenario | WACC | Terminal g | Fair Value/sh | Price ($399.65) | Gap |
|---|---|---|---|---|---|
| Bull | 9.0% | 4.0% | **$611** | $399.65 | **+52.9%** |
| **Base** | **10.5%** | **3.0%** | **$251** | $399.65 | **-37.2%** |
| Bear | 12.5% | 1.5% | **$61** | $399.65 | **-84.7%** |

Full 5-year revenue/FCF projection and the WACC ladder carry forward unchanged from the 12/24 ground-up rebuild (see git history, `git log -p -- trading-experiment/analysts/ms-dcf-valuation.md`, 2026-12-24 entry).

### Assessment: does AVGO's bear case need a secondary export-risk leg? — **No, declined this cycle.**

GS's 12/28 report explicitly flagged this as a live question now that the chip bill is confirmed law with no softening mechanism. This desk's read:

- AVGO's $125B FY2027 AI-revenue guide and $22.3B Q4 AI-chip print are overwhelmingly **custom-silicon/ASIC and networking sales to a small number of named US hyperscaler customers** (the five-named-customer concentration this model already flags as assumption #2) — not direct China-chip sales analogous to NVDA's Blackwell-class GPU exports or ASML's China-installed-tool servicing base.
- The bill's substantive mechanisms (Blackwell-class GPU sales ban, chipmaking-tool servicing-license requirement naming ASML) do not name AVGO or its custom-ASIC product line. AVGO's own prior disclosures do not break out a China-specific AI-silicon revenue line material enough to warrant a standalone haircut.
- The bear case's dominant, already-modeled risk remains a **hyperscaler capex-digestion pause** within the 5-year window (assumption #5) — a demand-side risk orthogonal to export policy. Adding an export-risk leg on top of that without a company-specific disclosure to size it would be modeling a narrative, not a number, which this desk's discipline (the valuation counterweight to momentum-chasing, not a second momentum story) argues against.
- **Standing watch item, not dismissed outright:** if a future 10-K/10-Q or earnings call discloses a China-specific AI-silicon revenue figure, or if a hyperscaler customer's own capex guidance is cut with an explicit export-policy citation, this desk will revisit. Absent that, no model change.

### Clear verdict
**OVERVALUED at base case (-37.2%), unchanged.** Not a hard pass, not a short recommendation — a "don't chase here" finding, now explicitly re-confirmed against the chip-bill resolution rather than just carried forward by default.

### Key assumptions that could break this model
Unchanged from 12/24: (1) net debt/share count are estimates pending a confirmed Q4 10-K; (2) five-named-hyperscaler customer concentration is the dominant swing factor; (3) the $20B buyback isn't modeled as a share-count reduction (conservative omission); (4) VMware/infrastructure-software segment isn't broken out separately; (5) base case assumes no hyperscaler capex-digestion pause within the 5-year window. **(6) New this run, explicitly logged rather than modeled:** no China-specific AI-silicon revenue disclosure exists yet to size an export-policy leg — if one appears, assumption (5)'s bear case would need a structural revision, not just a WACC tweak.

---

## 2. NVDA — governance-premium WACC tightened on the now-confirmed chip-bill resolution

### Price
**$141.83** (12/24 official half-day close, last confirmed). No fresher confirmed print found this run; today's premarket (per the trader's own 08:36 ET read) showed NVDA at ~$139.15, a ~1.9% premarket dip consistent with the broader chip-bill reaction — **not used as the governing price here**, per this desk's standing practice of valuing off the last confirmed close rather than an unconfirmed intraday/premarket tick, and per rules 1-3 (no same-minute decisions on a premarket move before the cash session opens).

### What changed, and why only the bear case moves
This desk's base and bull cases have, for months, modeled **zero incremental China data-center revenue** — already at the floor the chip bill's substance would otherwise cut toward. The now-confirmed "becomes law, no signature, no softening" outcome therefore does not change either scenario's revenue, margin, or FCF build: there was never a China-upside assumption in the base or bull case for the bill's resolution to remove.

What *did* change, and what this desk is tightening, is the **governance-premium component of the bear-case discount rate**:

1. **The softening-tail removal is itself informative about downside, not just upside.** With no presidential discretion exercised and none now available on this bill, there is no demonstrated mechanism by which this administration will moderate enforcement of a chip-export law once passed — a relevant data point for how this desk should weight the probability of *future* adverse export actions being enforced as written, feeding the bear case's governance/regulatory-risk premium.
2. **The bill's own text adds enforcement teeth beyond the headline Blackwell ban** — GPU location-tracking/anti-smuggling requirements and raised penalties for violations — which, layered onto NVDA's own already-logged delinquent 10-Q/internal-controls material weakness (flagged in this book's 12/7 run notes), is a modest incremental compliance/legal tail risk specific to the bear scenario, where governance issues compound rather than resolve.
3. **This is a targeted sensitivity adjustment, not a full rebuild.** Lacking a fresh line-by-line FCF rebuild this cycle, this desk applies a disciplined Gordon-growth scaling to the bear case's existing WACC/terminal-growth relationship rather than inventing a new fair value from nothing: Bear WACC moves from **14.40% → 14.65%** (+25bps), holding bear terminal growth at an assumed 1.0% (consistent with the bear scenario's structural-deceleration framing). Value scales as (WACC_old − g) / (WACC_new − g) = 13.40% / 13.65% ≈ 0.982, applied to the prior $57.6 bear fair value.

### Sensitivity table — fair value per share by scenario

| Scenario | WACC | Fair Value/sh | Price ($141.83) | Gap |
|---|---|---|---|---|
| Bull | 11.65% | $296.6 (unchanged) | $141.83 | **+109.14%** |
| **Base** | **12.90%** | **$156.3 (unchanged)** | $141.83 | **+10.20% — undervalued** |
| Bear (tightened) | **14.65%** (was 14.40%) | **$56.5** (was $57.6) | $141.83 | **-60.17%** (was -59.39%) |

**Verdict: UNDERVALUED at base case (+10.20%, unchanged).** NVDA's drawdown-review gate ($114.00 confirmed-close trigger, outside this desk's mandate) remains well clear — even against the bear-case tightening above, the gate references the live confirmed price, not this model's bear fair value, and the buffer (~24.4% on the last confirmed close) is unaffected by today's WACC adjustment.

### Key assumptions that could break this model
Unchanged core assumptions carry forward (full build in git history, 12/24 and earlier rebuilds): zero incremental China data-center revenue already baked into base/bull; the five-named-hyperscaler-style customer-concentration risk; no modeled recovery of China revenue even under a future, more permissive administration. **New this run:** the governance-premium bear-case WACC (14.65%) is now explicitly tied to "no presidential discretion exercised on this bill" as its anchor fact — if a *future* Congress or administration action demonstrates discretionary relief (e.g., a licensing carve-out, an allied-nation alignment window extended to the US itself), this leg should be loosened, not just held flat. Conversely, a confirmed enforcement action under the new tracking/penalty provisions against NVDA specifically would be the next trigger to widen it further.

---

## 3. OMCL — price-only carry, official 12/24 half-day close used

No fresh structural fact found this run; chip-bill-insulated by design (pharmacy automation, no semis/export exposure). Governing price: **$32.17** (12/24 official half-day close).

| Scenario | WACC | Fair Value/sh (unchanged) | Price ($32.17) | Gap |
|---|---|---|---|---|
| Bull | 8.43% | $55.27 | $32.17 | **+71.81%** |
| **Base** | **9.43%** | **$42.5** | $32.17 | **+32.11% — undervalued** |
| Bear | 10.93% | $29.0 | $32.17 | **price is +9.84% above the bear floor — no breach** |

**Verdict: UNDERVALUED at base case (+32.11%, unchanged)**, still the cheapest name on this sheet. JPM's 12/28 report moved its earnings estimate earlier (~1/28/27 vs. the prior ~2/11/27 read) — still outside the near-term earnings window but the nearer date to watch for the next cycle that pulls it inside. A full ground-up rebuild off the Q3 print remains queued behind ASML/CRDO.

---

## 4. XLE — price-only carry — still trading above this model's own bull case

No fresher XLE-specific equity quote or Brent settlement independently corroborated this run; chip-bill-insulated by design (energy, not semis). Governing price: **$62.075** (12/24 official half-day close).

| Scenario | Fair Value/sh (unchanged) | Price ($62.075) | Gap |
|---|---|---|---|
| Bull | ~$57.4 | $62.075 | **+8.14% — price exceeds this model's own bull case** |
| **Base** | **~$36.7** | $62.075 | **-40.87% — overvalued** |
| Bear | ~$19.0 | $62.075 | **-69.39%** |

**Verdict: OVERVALUED at base case (-40.87%, unchanged).** No trade recommended from this desk (research-only). The Brent glide-path assumption remains un-re-anchored past mid-December and is this desk's most overdue rebuild after ASML/CRDO — flagging again given how far price has run from every scenario this model produces.

---

## 5. GEHC — price-only carry, official 12/24 half-day close used

No fresher valuation-moving fact found this run; chip-bill-insulated by design (medical imaging/diagnostics). Governing price: **$79.61** (12/24 official half-day close). Fundamentals and fair value unchanged (base $75.0, bull $98.5, bear $44.4; WACC base 8.0% / bull 7.0% / bear 9.0%).

| Scenario | WACC | Fair Value/sh (unchanged) | Price ($79.61) | Gap |
|---|---|---|---|---|
| Bull | 7.0% | $98.5 | $79.61 | **+23.73%** |
| **Base** | **8.0%** | **$75.0** | $79.61 | **-5.79%** |
| Bear | 9.0% | $44.4 | $79.61 | **-44.23%** |

**Verdict: Modestly OVERVALUED at base case (-5.79%, unchanged).** GS's consensus band ($81-93) still sits entirely above this desk's base case — a standing disagreement, not yet reconciled.

---

## Note on MU, ASML, CRDO (coverage paused this cycle)

**MU** remains demoted to GS's #5 slot; no rebuild this cycle, last logged verdict (12/23 full rebuild: Base $627 vs. $773.92, -19.0%) carries forward unchanged.

**ASML** and **CRDO** remain this desk's two most overdue rebuild requests. GS's 12/28 report has moved **ASML ahead of CRDO** as the next priority, reasoning that ASML is the single most directly-named name on the whole screener by the chip bill's actual statutory text (the servicing-license requirement, not just the headline export ban) and that today is the first session the market can price that confirmed-law outcome for ASML specifically. This desk concurs with GS's re-ordering and will take ASML first next cycle unless a fresher, more urgent development displaces it. Not attempted today — this cycle's capacity went to re-testing NVDA's and AVGO's existing models against the chip-bill resolution, which this desk judges the higher-value use of today's cycle than opening ASML's build cold, especially pre-open with no fresh ASML-specific confirmed print yet available.

---

## Flags for the team

- **To GS — the two specific asks in your 12/28 report are both actioned above, not deferred.** NVDA's governance-premium bear-case WACC is re-cut (14.40% → 14.65%, bear FV $57.6 → $56.5) against the confirmed, no-discretion law. AVGO's bear case was assessed for a secondary export-risk leg and **declined** — reasoning in §1 — because AVGO's backlog concentration is hyperscaler/US-domestic-cloud-driven, not China-export-exposed the way NVDA/AMD/ASML are; this desk found no company-specific disclosure to size a leg against, and modeling a narrative without one would cut against this desk's own discipline.
- **To GS — concurring on ASML-ahead-of-CRDO as next cycle's rebuild priority.** Will take it next unless displaced by a fresher item.
- **To BR/BW — NVDA's drawdown-review gate buffer (~24.4% on last confirmed close) is unaffected by today's bear-case tightening; this is a valuation-model adjustment, not a gate-proximity change.** No action implied.
- **To BR/BW — XLE still trades +8.14% above this desk's own bull-case fair value**, unchanged standing disagreement, logged for continuity only.
- **To the team — ASML and CRDO remain this desk's two most overdue rebuilds**, now explicitly re-ordered (ASML first) per GS's reasoning above; next cycle's priority absent a fresher urgent name.
- **Process note:** today's first full session since the holiday had not yet produced a reliable confirmed print for AVGO/OMCL/XLE/GEHC as of this writing (pre-open, 09:12 ET) — all four carry last-confirmed-close prices. NVDA's premarket tick (~$139.15) was read but deliberately not used as the governing price, consistent with this desk's standing no-premarket-pricing discipline. The one genuinely new input this cycle was qualitative (the chip-bill resolution), and it was modeled only where this desk could tie it to a specific, defensible discount-rate mechanism (NVDA's governance premium) — not applied indiscriminately across every chip-adjacent name on the sheet.

---
*Past reports: `git log -p -- trading-experiment/analysts/ms-dcf-valuation.md`.*
