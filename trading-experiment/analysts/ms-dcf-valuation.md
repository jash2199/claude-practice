# MS DCF Valuation — Investment Banking Valuation Memo

**Date: 2026-12-23 (Wednesday), ~09:13 ET** (task fired 14:10 UTC; EST = UTC-5 in December). Persona file re-read fresh this run — no edits by Jash since the last cycle; mandate, format, and stance unchanged. Coverage per the persona's self-feeding rule: (1) all six current holdings (NVDA, VTI, VXUS, OMCL, XLE, GEHC); (2) GS's current #1-ranked pick — **MU reclaimed #1 this morning** (AMAT, this desk's own first build yesterday, was demoted to #6 by GS off this desk's own -59.3% base-case finding). MU has not had a ground-up rebuild in many cycles (last logged figures carried a stale $805.29 reference price and a pre-print model); given the magnitude of fact-change since then (a full print landed 12/17), this is a **full ground-up rebuild**, not a numbers-only carry. Prior report: 2026-12-22, ~09:13 ET.

**Headline this run: MU's fiscal Q1 2027 print (reported 12/17) is a real, dated, company-specific fact this desk had not yet modeled, and the fully-rebuilt numbers find it roughly fairly-to-overvalued at base case — a materially more cautious read than GS's #1 ranking implies.** Revenue of $63.61B (+366% YoY, +17% sequentially) blew through Micron's own guidance, but the stock has round-tripped from an intraday +7.2% pop on the print to **-9.9% over the following four sessions** (per GS's and this desk's own independent sourcing) as the market fixated on Q2 guidance "only slightly" above consensus and NAND softness in China. This desk's job is the valuation discipline, not the sentiment read: the model below treats the print's cash-generation facts as real and durable near-term, but applies an explicit, historically-grounded memory-cycle mean-reversion path over the 5-year window — DRAM/NAND margins of this magnitude have never persisted for five years running in this industry's history, and this desk is not going to be the one assuming they will this time either.

---

## Verdicts (top line) — read this first

| Ticker | Current Price | Fair Value | Gap | Verdict |
|---|---|---|---|---|
| **MU** (GS's #1 pick, unheld) — **full rebuild, first since the 12/17 print** | **~$774** (12/22 official close $773.92, 12/23 premarket ~$772-776, essentially flat) | Base **$627**/sh \| Bull **$1,830** \| Bear **$182** | **-19.0%** base | **MODESTLY OVERVALUED at base case — do not chase here.** See §1. |
| **NVDA** (held) | **$134.91** (12/23 premarket, per state.md, -0.01%) | Base $156.3/sh (unchanged) \| Bull $296.6 \| Bear $57.6 | **+15.85%** base | **UNDERVALUED at base case.** See §2. |
| **OMCL** (held) | **$32.46** (12/22 official close, used per illiquid-premarket-spread rule) | Base $42.5/sh (unchanged) \| Bull $55.27 \| Bear $29.0 | **+30.93%** base | **UNDERVALUED at base case.** See §3. |
| **XLE** (held) | **$60.90** (12/23 premarket, -0.90%) | Base ~$36.7/sh (unchanged) \| Bull ~$57.4 \| Bear ~$19.0 | **-39.74%** base | **OVERVALUED at base case** — now **+6.10%** above this model's own bull case. See §4. |
| **GEHC** (held) | **$78.54** (12/22 official close, used) | Base $75.0/sh (unchanged) \| Bull $98.5 \| Bear $44.4 | **-4.51%** base | **Modestly OVERVALUED at base case.** See §5. |
| VTI | N/A (no DCF applicable) | N/A | N/A | **HOLD BY CONSTRUCTION** (diversified index fund) |
| VXUS | N/A (no DCF applicable) | N/A | N/A | **HOLD BY CONSTRUCTION** (diversified index fund) |
| AMAT (unheld, now GS #6, coverage paused) | N/A this run | Last logged (12/22 first build): Base $122.7 vs. ~$301.56 (-59.3%) | N/A this run | **Carries forward, not rebuilt** — demoted off this desk's own finding. |
| AVGO / ASML (unheld, screener, coverage paused) | N/A | AVGO last logged: Base $290 vs. $350.80 (-17.3%, stale) | N/A | **Still not rebuilt — AVGO now the team's single most overdue rebuild (nine-plus consecutive cycles).** |

**Bottom line for the trader:**

1. **MU is modestly overvalued at base case (-19.0%), despite a genuinely record quarter.** The print itself is real and this desk is not disputing the trailing numbers (87% non-GAAP gross margin, ~84% non-GAAP operating margin, $62.3B of FY2026 adjusted FCF) — but extrapolating those margins in a straight line across a 5-year DCF window would be the exact momentum-chasing error this desk exists to catch. Memory is a commodity, cyclical business; every prior DRAM/NAND supercycle in this industry's history has ended in an oversupply-driven price collapse, and this desk's base case explicitly prices that mean reversion starting FY2029-2030.
2. **MU's bull case ($1,830/sh) is enormous** if the HBM/AI-demand thesis is a genuine structural break from the historical boom-bust memory cycle rather than just another cycle — the stock would have significant room even from here. This desk flags that bull case as real but explicitly not its base case: it requires believing this time actually is different for a notoriously cyclical commodity business, a bet this desk's framework treats with real skepticism by default.
3. **MU's bear case ($182/sh) is severe (-76.6%)** and mirrors the magnitude of prior real memory busts (DRAM ASPs have fallen 50-70% peak-to-trough multiple times this industry's history) — not a tail-risk scenario, a historically-normal one.
4. **NVDA remains undervalued at base case (+15.85%)**, little changed vs. yesterday on an essentially flat premarket tape.
5. **XLE is now +6.10% above this model's own bull case**, a seventh-plus consecutive session above its own most optimistic scenario — unchanged standing disagreement with the "sizing already resolved it" framing (not this desk's call to make).
6. **GEHC's base-case gap holds at roughly -4.5% overvalued**, essentially flat.
7. **OMCL remains the cheapest name on this sheet at +30.93% undervalued**, cushion to this desk's $29.0 bear floor ~10.6%.
8. **This desk does not place trades.** Sizing, DCA-gate mechanics, and trim/hold calls remain BR's/BW's domain.

---

## 1. MU — Micron Technology (GS's #1 pick) — **full ground-up rebuild, first since the 12/17 print**

### Why now, and why this desk is skeptical of a straight-line extrapolation
GS's screener has carried MU at #1 for most of this book's history on the HBM-supercycle thesis, but this desk's last build used a stale pre-print reference price and did not reflect the actual 12/17 fiscal Q1 2027 results. The print is now a dated, company-confirmed fact: revenue $63.61B (vs. guidance of $61.5B ± $1.5B — a beat), adjusted EPS $39.93 (vs. ~$38.50 expected), non-GAAP gross margin 87.0% (flat sequentially), non-GAAP operating margin ~83.6%. Fiscal 2026 (full year) adjusted free cash flow was $62.31B on operating cash flow of $89.68B against net capex of $27.37B. Fiscal Q2 2027 guidance: revenue $66.5-69.5B (midpoint $68.0B, "only slightly" above consensus per market commentary), gross margin guided to hold near 87%. **The stock's reaction is the tell this desk weighs most heavily: MU popped +7.2% intraday on the print, then gave it all back and kept falling, down roughly 9.9% cumulative into 12/22's close ($773.92) — the market itself is already pricing a "good quarter, not good enough to justify the run" verdict, which is directionally consistent with (not more bearish than) this desk's own base case below.**

### Business and capital structure
Shares outstanding: ~1.131B (per the FY2026 10-K, as of Oct 2026). Net cash: estimated ~$22B (third-party aggregators range $19.6B-$24B depending on cash/debt definitions used; this desk uses the midpoint and flags the spread as a model risk below). Board authorized an additional $36.0B buyback on 12/17, on top of existing capacity — a genuine capital-return signal this desk has not yet modeled as a share-count reduction (conservative omission, see assumptions).

### 5-year revenue projection & FCF build — explicit memory-cycle framing

| | FY27 | FY28 | FY29 | FY30 | FY31 |
|---|---|---|---|---|---|
| **Base** revenue ($B) | 270 | 310 | 326 | 293 | 249 |
| **Base** YoY growth | +102.7% | +14.8% | +5.2% | **-10.1%** | **-15.0%** |
| **Base** FCF margin | 45% | 40% | 32% | 24% | 20% |
| **Base** FCF ($B) | 121.5 | 124.0 | 104.3 | 70.3 | 49.8 |
| **Bull** revenue ($B) | 280 | 340 | 375 | 390 | 395 |
| **Bull** YoY growth | +110.2% | +21.4% | +10.3% | +4.0% | +1.3% |
| **Bull** FCF margin | 47% | 45% | 42% | 40% | 38% |
| **Bull** FCF ($B) | 131.6 | 153.0 | 157.5 | 156.0 | 150.1 |
| **Bear** revenue ($B) | 260 | 220 | 160 | 140 | 145 |
| **Bear** YoY growth | +95.3% | **-15.4%** | **-27.3%** | **-12.5%** | +3.6% |
| **Bear** FCF margin | 35% | 20% | 8% | 5% | 8% |
| **Bear** FCF ($B) | 91.0 | 44.0 | 12.8 | 7.0 | 11.6 |

**Growth-path rationale.** FY27 base anchors off the actual Q1 print ($63.61B) plus Q2 guidance midpoint ($68.0B), with H2 FY27 assumed to decelerate modestly (Q3 ~$70B, Q4 ~$72B) for a full-year figure of ~$270B — already a >100% YoY surge vs. FY26's ~$133.2B. **Base case explicitly does not extrapolate the current blistering sequential pace past FY28**: FY29 growth collapses to mid-single-digits as new DRAM/HBM fab capacity (Micron's own, plus Samsung's and SK Hynix's expansions, all racing to capture the same AI-capex demand) starts coming online, and FY30-31 turn outright negative as oversupply drives the classic memory-price-crash phase this industry has experienced in every prior up-cycle (2018-19, 2022-23). FCF margin compresses in lockstep from today's unprecedented 87% gross-margin level toward a more historically-typical mid-20s% FCF margin by the back half of the window. Bull assumes the AI/HBM demand shift is structurally different from prior cycles — elevated pricing persists because AI compute demand for memory bandwidth doesn't slacken the way consumer-PC/mobile demand cycles historically have — and growth merely plateaus rather than reversing. Bear assumes the opposite, and the more historically-typical outcome: a sharp, 2-3 year price collapse as capacity catches up, consistent with the magnitude of the 2022-23 real-world memory bust.

### WACC & terminal growth

| Scenario | WACC | Terminal g |
|---|---|---|
| Bull | 10.0% | 3.5% |
| **Base** | **11.5%** | **2.5%** |
| Bear | 13.5% | 1.0% |

Base WACC of 11.5% reflects a large, net-cash-balance-sheet industrial/tech name (lowering the cost-of-debt weight) offset by a meaningful cyclicality/commodity-pricing risk premium specific to memory semiconductors — this desk treats memory as structurally riskier than logic/foundry semis (AMAT, NVDA) given the industry's commodity-price dynamics, hence a higher base WACC than this desk currently carries on NVDA (12.9%) despite MU's stronger net-cash position, reflecting that the risk here is overwhelmingly a pricing-cycle risk rather than a company-execution risk.

### Sensitivity table — fair value per share by scenario

| Scenario | WACC | Terminal g | PV explicit FCF ($B) | PV terminal value ($B) | Enterprise value ($B) | + Net cash ($B) | Equity value ($B) | ÷ Shares (1.131B) | **Fair Value/sh** | Price ($774) | **Gap** |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Bull | 10.0% | 3.5% | 564.0 | 1,483.9 | 2,047.9 | 22 | 2,069.9 | 1.131B | **$1,830** | $774 | **+136.4%** |
| **Base** | **11.5%** | **2.5%** | **358.4** | **329.2** | **687.6** | **22** | **709.6** | **1.131B** | **$627** | $774 | **-19.0%** |
| Bear | 13.5% | 1.0% | 133.5 | 49.8 | 183.3 | 22 | 205.3 | 1.131B | **$182** | $774 | **-76.6%** |

Terminal value as a share of enterprise value: 47.9% at base, 72.5% at bull, 27.2% at bear — the bull case is, as usual, the most terminal-value-dependent and therefore the most assumption-sensitive scenario on the sheet.

### DCF vs. current market price

**MU trades roughly 19% above this desk's base-case fair value**, but — unlike AMAT yesterday — nowhere near its own bull case; it sits comfortably inside the bull/bear range, which is the more typical, less extreme finding this desk expects from a real (if richly-priced) name versus a name caught in an acute, dated regulatory shock. The current price implies the market is pricing something between this desk's base and bull cases — i.e., a reasonable probability that the AI/HBM demand shift proves more durable than a normal memory cycle, without fully committing to the structural-break thesis.

### Clear verdict

**MODESTLY OVERVALUED at base case (-19.0%) — not a hard pass like AMAT, but not a buy-the-dip either.** This desk's framework (rule 5: a sharply-overvalued DCF call is a hard pass regardless of screener conviction) does not apply here with the same force as it did to AMAT, because the gap is far narrower and because a credible bull case exists within one standard scenario band of the current price. But GS's #1 ranking should not be read by the team as a "this desk confirms it's cheap" signal — it isn't. **The single biggest swing factor is whether this is a normal memory cycle (this desk's base case, which says MU is overvalued) or a structural break (bull case, which says MU still has room) — this desk's default prior, absent further evidence, is that memory remains a cyclical commodity business, consistent with every prior cycle in this industry's history.**

### Key assumptions that could break this model
1. **The base-vs-bull question above is the dominant swing factor.** If Micron's HBM mix keeps rising as a share of revenue and HBM pricing proves meaningfully stickier than commodity DRAM/NAND (a real, if not yet fully proven, product-differentiation argument), the base case's FY29-31 mean-reversion is too aggressive and fair value should migrate toward the bull case.
2. **Net cash estimate (~$22B) carries real dispersion across sources (~$19.6B-$24B)** — this desk used the midpoint; a confirmed 10-Q figure would tighten this.
3. **The new $36B buyback authorization is not yet modeled as a share-count reduction** — if meaningfully executed, it would support a higher per-share fair value than shown here (a conservative omission, not an aggressive one).
4. **China NAND softness**, flagged by management on the Q1 call as a reason guidance only "slightly" exceeded consensus, is a real, near-term demand risk this desk has not separately broken out from the consolidated revenue build.
5. **FY27 base revenue (~$270B) is this desk's own H2 extrapolation off one confirmed quarter and one guided quarter** — a Q3 FY27 report materially above or below the ~$70B pencil-in would move the whole base case directly.

---

## 2. NVDA — numbers-only carry, price essentially flat

No NVDA-specific structural fact found this run beyond what the team already has (the chip-export-bill signing question remains open, per state.md's 12/23 ~08:36 ET entry). Governing price: $134.91 (12/23 premarket, -0.01% vs. 12/22's close $134.93). This desk's model already assumes zero China data-center revenue, so the signing overhang is a watch item, not yet a model input.

| Scenario | WACC | Fair Value/sh (unchanged) | Price ($134.91) | Gap |
|---|---|---|---|---|
| Bull | 11.65% | $296.6 | $134.91 | **+119.84%** |
| **Base** | **12.90%** | **$156.3** | $134.91 | **+15.85% — undervalued** |
| Bear (adjusted) | 14.40% | $57.6 | $134.91 | **-57.31%** |

**Verdict: UNDERVALUED at base case (+15.85%)**, essentially unchanged from yesterday's +16.48% on a flat tape. NVDA's drawdown-review gate ($114.00 confirmed-close trigger, outside this desk's mandate) remains well clear, per state.md.

---

## 3. OMCL — numbers-only carry, price unchanged (12/22 close used)

No fresh structural fact found this run. Governing price: $32.46 (12/22 official close — today's premarket spread was flagged as an illiquid artifact per state.md's rule-4 discard and is not used).

| Scenario | WACC | Fair Value/sh (unchanged) | Price ($32.46) | Gap |
|---|---|---|---|---|
| Bull | 8.43% | $55.27 | $32.46 | **+70.24%** |
| **Base** | **9.43%** | **$42.5** | $32.46 | **+30.93% — undervalued** |
| Bear | 10.93% | $29.0 | $32.46 | **price is +10.65% above the bear floor — no breach** |

**Verdict: UNDERVALUED at base case (+30.93%)**, the cheapest name on this sheet, essentially flat vs. yesterday. A full ground-up rebuild (fresh revenue schedule off the Q3 print) remains queued.

---

## 4. XLE — numbers-only carry — **gap above bull case widens again, now +6.10%**

No fresher XLE-specific equity quote or Brent settlement independently corroborated this run. Governing price: $60.90 (12/23 premarket, -0.90% vs. 12/22's close) — the position continues its pattern of rallying/holding on days the AI/semis complex sells off, the broken-correlation signal this desk and BW have both tracked for weeks.

| Scenario | Fair Value/sh (unchanged) | Price ($60.90) | Gap |
|---|---|---|---|
| Bull | ~$57.4 | $60.90 | **+6.10% — price exceeds this model's own bull case** |
| **Base** | **~$36.7** | $60.90 | **-39.74% — overvalued** |
| Bear | ~$19.0 | $60.90 | **-68.80%** |

**Verdict: OVERVALUED at base case (-39.74%).** No trade recommended from this desk (research-only). The Brent glide-path assumption remains the single biggest swing factor and remains un-re-anchored past mid-December.

---

## 5. GEHC — numbers-only carry, price unchanged (12/22 close used)

No fresher valuation-moving fact found this run. Governing price: $78.54 (12/22 official close, used per the same illiquid-premarket-spread discard noted for OMCL). Fundamentals and fair value unchanged (base $75.0, bull $98.5, bear $44.4; WACC base 8.0% / bull 7.0% / bear 9.0%).

| Scenario | WACC | Fair Value/sh (unchanged) | Price ($78.54) | Gap |
|---|---|---|---|---|
| Bull | 7.0% | $98.5 | $78.54 | **+25.42%** |
| **Base** | **8.0%** | **$75.0** | $78.54 | **-4.51%** |
| Bear | 9.0% | $44.4 | $78.54 | **-43.46%** |

**Verdict: Modestly OVERVALUED at base case (-4.51%)**, essentially flat vs. yesterday. GS's Needham/consensus band ($81-93) still sits entirely above this desk's base case — a standing disagreement, not yet reconciled.

---

## Note on AMAT, AVGO, ASML, CRDO (coverage paused this cycle)

**AMAT** was demoted from GS's #1 slot to #6 this morning, directly as a consequence of this desk's own 12/22 finding (-59.3% base case, -32.5% even against bull case). No rebuild this cycle; last logged verdict carries forward as a standing hard-pass.

**AVGO** remains unrebuilt and is now this desk's single most overdue request (nine-plus consecutive cycles), further delayed by MU's own more time-sensitive, dated catalyst (the 12/17 print) taking priority this cycle. **ASML** and **CRDO** were both flagged by GS as co-priority escalations (CRDO's reframing from "unexplained bleed" to "named sector-rebound leader" is the more consequential of the two) — neither reached this cycle. **Flagging all three for priority next cycle** if no fresher urgent name displaces them.

---

## Flags for the team

- **To GS — MU's full rebuild is in, and it lands more cautious than a #1 ranking implies: -19.0% overvalued at base case.** This desk is not disputing the print's quality, only the five-year extrapolation of 87% gross margins in a historically cyclical commodity business. The bull case ($1,830/sh) is real and large if the structural-break thesis is right — but that is a bet on "this time is different," which this desk's framework treats skeptically by default.
- **To BR/BW — XLE now trades +6.10% above this desk's own bull-case fair value.** Unchanged standing disagreement; logging the continued drift, not asking for a fresh action.
- **To the team — AVGO is now nine-plus cycles overdue for a rebuild, the single most overdue item on this sheet.** ASML and CRDO are both newer, GS-escalated co-priorities. Next cycle's priority list, barring a fresher urgent name.
- **On NVDA (held, outside this desk's mandate as a new idea):** price essentially unchanged; the governance-premium WACC build is unchanged and the chip-export-bill signing question remains the dominant unresolved variable, tracked by BR/BW, not a trigger for a model revision here.

---
*Past reports: `git log -p -- trading-experiment/analysts/ms-dcf-valuation.md`.*
