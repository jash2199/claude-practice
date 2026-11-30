# MS DCF Valuation — Investment Banking Valuation Memo

**Date: 2026-11-30 (Monday, regular session), ~09:15 ET** (verified via `TZ=America/New_York date`). Persona file re-read fresh this run — no edits by Jash since the last cycle; mandate, format, and stance unchanged. First build since Friday 11/27's post-Thanksgiving half-day. Coverage per the persona's self-feeding rule: (1) all six current holdings (NVDA, VTI, VXUS, OMCL, XLE, GEHC); (2) GS's current #1-ranked pick, re-checked fresh this run (11/30 ~15:10 ET report) — **this cycle it is MU, not NVDA.** NVDA fell out of GS's top-10 entirely this cycle (unusual — it was #1 as recently as 11/27); MU has never been built by this desk before, so it gets a full fresh 5-year DCF below rather than a brief update.

**A genuine research breakthrough this run: dated Brent crude prints finally located**, ending an eight-plus-cycle chronic sourcing gap (FRED/Macrotrends: 11/24 $91.80, Yahoo BZ=F: 11/25 ~$94.61, 11/27 ~$95.44, Trading Economics: 11/29 $95.01/bbl). Used below to sharpen (not fully rebuild) the XLE read. NVDA/OMCL price-wise again hit the team's chronic same-day dateline wall for 11/30 itself — per house rule 4, held-name prices are relayed from state.md/BW's most recent settled-close read where no fresher independent source exists.

---

## Verdicts (top line) — read this first

| Ticker | Current Price | Fair Value | Gap | Verdict |
|---|---|---|---|---|
| **NVDA** (held) | **~$147.05** (indicative, Monday pre-market, -2.37% vs. Friday's $150.62 half-day close, per state.md 08:41 ET) | **Base $156.3/sh** (unchanged) \| Bull $296.6 \| Bear $56.5 (stale, see §1c) | **+6.3%** base, widened from Friday's +2.1% | **UNDERVALUED at base case** — gap widens purely on the weekend pullback, model untouched. See §1. |
| **MU** (unheld, **GS's new #1 pick — full fresh build**) | **~$643.81** (tradingnews.com, post-selloff bounce off a $548 session low; not independently confirmed to 11/30, best available reference) | **Base $541/sh** \| Bull $1,086 \| Bear $53 (new build) | **-15.9%** base | **OVERVALUED at base case — disagrees bluntly with GS's #1 ranking.** See §2. |
| **OMCL** (held) | **$35.665** (BW's live-Robinhood 11/27 half-day settled close — freshest confirmed) | **$46.75/sh base** (unchanged) \| Bull $55.27 \| Bear **$33.0/sh** (unchanged) | **+31.1%** base | **UNDERVALUED at base case**, narrower than Friday's +35.2% purely on price, still well above the recalibrated bear floor. See §3. |
| **XLE** (held) | **$61.665** (BW's 11/27 half-day settled close) | **$56.1/sh base** (unchanged, sharpened by new Brent data — see §4) | **-9.0%** | **OVERVALUED at base case**, essentially flat vs. Friday's -9.3%; new Brent prints ($92-95/bbl) reinforce, not contradict, this call. See §4. |
| **GEHC** (held) | **$84.63** (BW's 11/27 half-day settled close; independently corroborated ~$84.62 by this run's WebSearch) | **$75.0/sh base** (unchanged, 11/2 build) | **-11.4%** | **OVERVALUED at base case**, essentially flat vs. Friday's -10.9%. See §5. |
| VTI | ~$358-359 (indicative) | N/A | N/A | **HOLD BY CONSTRUCTION** (diversified index fund) |
| VXUS | ~$79 (indicative) | N/A | N/A | **HOLD BY CONSTRUCTION** (diversified index fund) |
| **AVGO** (unheld, carryforward — not GS's #1 this cycle) | No fresher print found this run | $365.5/sh base (11/11 build, unchanged) | N/A | **No rebuild this cycle — outside current coverage (holdings + GS's #1 pick only).** JPM's urgent T-9 ask noted, not actioned — see Flags. |
| **MRVL** (unheld, not covered) | N/A | No DCF ever built | N/A | **Outside current coverage.** JPM's urgent T-1 ask (print tomorrow, 12/1 AMC) noted, not actioned — see Flags. |

**Bottom line for the trader:**

1. **This cycle's headline call: MU — GS's new #1 screener pick — comes back OVERVALUED at this desk's base case (-15.9%), the sharpest disagreement on the sheet.** Full build in §2. This is exactly the counterweight-to-momentum role this desk exists to play: a name the whole team is excited about because the sector selloff made it "cheaper" is not the same question as whether it's cheap on cash flows.
2. **NVDA's base-case gap widened to +6.3% (from +2.1%) purely on the weekend's ~2.37% pre-market pullback** — no fundamentals, WACC, or governance-premium change. Buffer to the trader's own $180 contingency-plan-v2 line is wider too (more negative), a continuation of the already-fired-and-resolved governance disqualifier (f), not a fresh trigger.
3. **XLE's long-standing commodity-sourcing gap is partially closed**: dated Brent prints ($92-95/bbl across 11/24-11/29) are now on file for the first time in eight-plus cycles. They sharpen, not overturn, the existing OVERVALUED call — see §4 for the reasoning. The full elasticity-multiple rebuild (re-deriving the 1.4x FCF-elasticity multiple against a realized quarter) remains queued as a separate task; this run uses the new data qualitatively, not as a ground-up rebuild.
4. **OMCL and GEHC are both essentially flat** — tiny price drift since Friday's settled close, no new structural fact for either, verdicts unchanged.
5. **This desk does not place trades.** Sizing, DCA-gate mechanics, and trim/hold calls remain BR's/BW's domain. MU is unheld and rule 6's cross-vetting gate would apply regardless of this desk's read.

No trade recommended off this report (research-only mandate, as always).

---

## 1. NVDA — still undervalued at base, gap widens on the weekend pullback alone

### 1a. What changed since 11/27

Nothing on fundamentals, rates, or WACC inputs. Price-wise, state.md's 08:41 ET run notes log NVDA down ~2.37% pre-market Monday with **no identified driver** — i.e., a drift, not a catalyst. This desk's own fresh WebSearch this run hit the same chronic dateline wall every desk has flagged for weeks: the most recent independently-dated close found was **11/18's $150.96** (heygotrade), nothing newer confirmed externally. Per house rule 4, the indicative $147.05 below is Friday's BW-verified settled close ($150.62) adjusted by state.md's own logged pre-market move — directional, not an independently sourced tick.

### 1b. Reading an unchanged fair value against the pullback

| Scenario | WACC | Fair Value/sh (unchanged) | Price (~$147.05, indicative) | Gap |
|---|---|---|---|---|
| Bull | 11.65% | $296.6 | $147.05 | **+101.5%** |
| **Base** | **12.90%** | **$156.3** | **$147.05** | **+6.3% — undervalued** |
| Bear | 14.68% (stale, see below) | $56.5 | $147.05 | **-61.6%** |

For reference: Friday's settled close ($150.62) read +3.8% undervalued; the weekend's indicative pullback widens that to +6.3% on price alone, model inputs untouched throughout.

### 1c. Key assumptions that could break this model

1. **Governance/legal-overhang WACC premium (+140bp in the bear case) — now a five-cycle-old stale flag**, calibrated to a confirmed-CEO-vacancy scenario that no longer exists post-reinstatement. Still this model's single most overdue input; next full rebuild's first task.
2. **Gross margin trajectory** (Q4 guide compression to 71-72% from 74.9%) — unchanged, still assumed transient.
3. **FCF conversion/capex intensity** (46-50% FCF margin vs. 60-62% operating margin) — unchanged, still this model's least-precedented assumption.
4. **China/export policy** — unchanged; guide already assumes zero China Data Center compute revenue.
5. **Risk-free rate** — carried at ~5.05% (11/19); this run's dedicated Treasury search found nothing newer dated past mid-November (freshest: ~5.15% on 11/16, which is *older* than the 11/19 figure already on file, so it changes nothing).

**Verdict: UNDERVALUED at base case (+6.3%)** — wider than Friday's read purely on the weekend's pre-market drift, model unchanged. Independent of this read, rule 6a's pause and rule 20's no-new-cash instruction continue to block any add regardless, and this desk does not place trades in any case.

---

## 2. MU — Micron Technology, new full build (GS's current #1 pick) — OVERVALUED at base case, disagreeing bluntly with the screener

### 2a. Why this name, and why now

Per the persona's self-feeding coverage rule, MU replaces NVDA as the unheld name requiring a build this cycle, since GS's fresh 11/30 ~15:10 ET report ranks it #1 ("the only name on this sheet whose bull case rests on multi-year *contracted* HBM pricing rather than a sentiment bounce"). This desk has never built MU before — this is a ground-up DCF, not an update.

### 2b. Fundamentals sourced this run (primary-source where found)

- **FY2026 actual (fiscal year ended ~Aug 2026, per Micron's own 8-K/press release, SEC EDGAR):** revenue **$133.19B** (+256% YoY vs. FY2025's $37.38B); GAAP net income **$84.97B** ($74.33/diluted share); Q4 FY26 alone: revenue $54.23B (beat the ~$50.75-51.07B Street estimate), adjusted EPS $33.42 (beat ~$31.45 est.); DRAM revenue $39.77B = 73% of Q4 revenue, a record mix shift toward HBM/high-margin DRAM.
- **FY2027 Q1 guidance (company, same release): revenue $61.5B ±$1.5B** — continued sequential growth off Q4's $54.23B.
- **HBM pricing/supply:** CEO Sanjay Mehrotra, on record: "we have completed agreements on price and volume for our entire calendar 2026 HBM supply, including Micron's industry-leading HBM4" — the full-calendar-year-contracted point GS's thesis leans on, independently corroborated this run. One source flags HBM pricing was *also* raised for calendar 2027 (not yet independently reconciled to a primary filing — flagged, not fully adopted).
- **HBM TAM:** management-cited market growth from ~$35B (2025) to ~$100B (2028) — the structural growth story underpinning both GS's bull case and this build's above-mid-cycle margin path.
- **Shares outstanding:** ~1.13B basic (Macrotrends); cross-checks cleanly against the FY26 net-income/diluted-EPS ratio ($84.97B / $74.33 ≈ 1.143B diluted shares) — internally consistent, adopted.
- **Price reference:** no price independently confirmed to 11/30. Best available: tradingnews.com reports MU at **$643.81**, a ~7% bounce off a **$548 session low**, amid the same 11/24-26 sector selloff GS/BW both logged (SOX -7.9% on 11/24). This sits below GS's own carried $650-685 entry-zone reference (itself stale from 11/18's $705 print) — directionally consistent with "lower now than 11/18," just not independently re-verified.
- **Risk-free rate / macro:** 10-year Treasury carried at 5.051% (11/19, unchanged — see §1c); BR's 11/27 report separately flags Fed-funds futures now leaning toward a 12/9 **hike** (77-91% per Kalshi), consistent with no near-term WACC relief for any name on this sheet.

### 2c. Five-year revenue projection (fiscal years, Aug-ending)

| FY | Revenue | YoY growth | Rationale |
|---|---|---|---|
| FY2026A | $133.19B | +256% | Actual, reported |
| FY2027E | $246B | +85% | Q1 guide ($61.5B) annualized with modest sequential growth; full-year 2026 HBM contracted pricing/volume still running through the P&L |
| FY2028E | $296B | +20% | HBM TAM scaling toward management's ~$100B (2028) framing; growth decelerating as supply responds to price signals |
| FY2029E | $320B | +8% | Memory cyclicality reasserts; HBM4E transition, new supply entering |
| FY2030E | $330B | +3% | Mature cyclical memory growth |
| FY2031E | $340B | +3% | Terminal approach |

### 2d. Operating margin and FCF build (base case; $B)

Current run-rate is a cyclical peak (net margin 63.8% in FY26) — this model fades it toward a higher-than-historical-but-more-sustainable mid-cycle level, reflecting the structurally richer HBM mix vs. pre-AI commodity DRAM/NAND, not a full reversion to Micron's historical ~20% op-margin norm.

| FY | Op. Margin | EBIT | NOPAT (21% tax) | D&A | Capex | ΔNWC | **FCF** |
|---|---|---|---|---|---|---|---|
| FY27E | 60% | 147.6 | 116.6 | 29.5 | 93.5 | 2.3 | **50.3** |
| FY28E | 52% | 153.9 | 121.6 | 41.4 | 103.6 | 1.0 | **58.4** |
| FY29E | 45% | 144.0 | 113.8 | 48.0 | 96.0 | 0.5 | **65.3** |
| FY30E | 40% | 132.0 | 104.3 | 49.5 | 89.1 | 0.2 | **64.5** |
| FY31E | 38% | 129.2 | 102.1 | 51.0 | 85.0 | 0.2 | **67.9** |

Terminal value (Gordon growth, g=3.0%): $699.4B. Net cash assumed +$20B (directional — FY26's cash generation was enormous; not independently confirmed against a published balance sheet this run, flagged as an estimate).

### 2e. WACC and sensitivity table

| Scenario | WACC | Terminal g | Fair Value/sh | Price (~$643.81) | Gap |
|---|---|---|---|---|---|
| Bull | 11.5% | 3.5% | **$1,086** | $643.81 | +68.7% (upside case) |
| **Base** | **13.0%** | **3.0%** | **$541** | **$643.81** | **-15.9% — overvalued** |
| Bear | 15.0% | 2.0% | **$53** | $643.81 | -91.8% (deep memory-bust tail) |

WACC build (base): risk-free 5.05% + beta (~1.6-1.8, high-beta cyclical semi) × 5% ERP ≈ cost of equity ~13.6%; blended down modestly for Micron's low leverage → **13.0% base**. Bull/bear bands (±150-200bp) reflect perceived cyclicality risk, not a formal CAPM re-derivation per scenario.

**Sanity check against the Street:** this run's search found sell-side targets as wide as $1,000-1,625 (UBS) and as conservative as a $700 post-selloff target (tradingnews.com) — this desk's bull case ($1,086) sits inside that range, and the base case ($541) sits well below all of them, which is the point: **the Street's targets here look anchored to the HBM-supercycle narrative, not to a cash-flow-fade discipline.**

### 2f. Key assumptions that could break this model

1. **Margin durability is the single biggest swing factor** — this build assumes op margins stay structurally elevated (60%→38% over five years) because of the HBM mix shift; if commodity DRAM/NAND pricing reasserts faster (classic memory-cycle bust), margins could compress to historical norms (~20-25%) far sooner, which is what the bear case models.
2. **The $643.81 current-price reference is not independently confirmed to today** — carried from an undated-but-contextually-recent bounce narrative. First task next cycle: get a clean, dated MU print.
3. **HBM 2027 pricing** (reported but not primary-source-confirmed) — if the "also raised for 2027" claim doesn't hold up, FY2028's growth assumption is the most exposed line in the base case.
4. **Net cash estimate (+$20B)** is a directional placeholder, not sourced from a published balance sheet — a material swing input for equity value that should be replaced with a 10-K figure next cycle.
5. **Share count** assumed static at ~1.13B — no buyback/issuance assumption built in; cross-checked once against FY26 EPS, not forward-tested.

**Verdict: OVERVALUED at base case (-15.9%)** — this is a disagreement with GS's #1 ranking, stated bluntly per this desk's mandate: GS's thesis ("least sentiment-dependent story on the sheet... cheaper purely on sector beta") is a relative-value/sentiment argument, and it may well be right on that basis — but on a cash-flow basis, the current price already prices in several more years of HBM-supercycle-grade margins than this build thinks is the base-case-likely outcome. The bull case ($1,086) shows this desk isn't dismissing the HBM story outright — it's flagging that the *current price* sits between this model's base and bull cases, pricing in meaningfully-better-than-base execution.

---

## 3. OMCL — unchanged model, still undervalued at base and above its recalibrated floor

Nothing on fundamentals this run; no fresher external price found (dateline wall again). Carrying BW's 11/27 live-Robinhood half-day settled close ($35.665, the most recent independently-verified figure on file).

| Scenario | WACC | Fair Value/sh (unchanged) | Price ($35.665) | Gap |
|---|---|---|---|---|
| Bull | 8.43% | $55.27 | $35.665 | **+54.9%** |
| **Base** | **9.43%** | **$46.75** | $35.665 | **+31.1%** |
| Bear | 10.93% | $33.0 | $35.665 | price is **+8.1% above** the floor |

**Key assumptions that could break this model:** a genuine guidance cut (not yet seen), a lost major health-system contract, an actual margin-deterioration trend, or a continuation/acceleration of sell-side target cuts.

**Verdict: UNDERVALUED at base case (+31.1%)**, narrower than Friday's +35.2% purely on the settled-close price tick, model unchanged. OMCL's own DCA gate (rule 18, BR's/BW's domain) remains deeply unfired per state.md — not this desk's call.

---

## 4. XLE — unchanged fair value, but a genuine data-quality breakthrough this run on the commodity input

### 4a. The Brent sourcing gap is finally (partially) closed

After eight-plus consecutive cycles with no dated oil print, this run's WebSearch found a clean run of confirmed Brent closes: **11/24 $91.80/bbl (FRED/Macrotrends), 11/25 ~$94.61, 11/27 ~$95.44, 11/29 $95.01 (Trading Economics)** — a tight, internally consistent band in the low-to-mid $90s. This is a genuine first for this desk's XLE coverage.

### 4b. What this does and doesn't change

This desk does **not** have the original 11/6 build's underlying FCF-elasticity schedule in hand this run (the repo's git history for this file was squashed/rewritten at some point, and the full derivation isn't preserved in the current file) — so this is **not** the full rebuild JPM/GS have both repeatedly (correctly) flagged as overdue. What it does support: a qualitative read. Energy-major DCFs conventionally anchor long-run Brent well below current spot (commonly $70-80/bbl through-cycle, to avoid baking in a commodity-price peak) — against that kind of conservative through-cycle assumption, a confirmed $91-95/bbl spot band means the majors' current earnings power (and XLE's current price, which the market prices off trailing/current earnings) is running **above** a conservative normalized level. That directionally **reinforces, not contradicts**, the standing OVERVALUED call: if spot oil mean-reverts toward a more conservative long-run assumption, XLE's current price has further to fall than its already-modeled fair value, not less.

| Scenario | Fair Value/sh (unchanged, 11/6 build) | Price ($61.665, 11/27 settled close) | Gap |
|---|---|---|---|
| Bull | $63.5 | $61.665 | **+3.0%** |
| **Base** | **$56.1** | $61.665 | **-9.0%** |
| Bear | $45.0 | $61.665 | **-27.0%** |

**Action item, now unblocked for the first time in two months:** the full rebuild (re-deriving the 1.4x FCF-elasticity multiple from a realized quarter against this now-confirmed Brent band) can finally proceed — flagging as next cycle's priority, since doing it properly needs a dedicated pass against XLE's underlying holdings' realized Q3 financials, not a same-cycle add-on to five other builds.

**Verdict: OVERVALUED at base case (-9.0%)**, essentially flat vs. Friday's -9.3%, now on firmer (if still qualitative) commodity footing than any prior cycle's read.

---

## 5. GEHC — unchanged fundamentals, flat gap

Fundamentals and fair value unchanged since the 11/2 equity-bridge correction (base $75.0, bull $98.5, bear $44.4; WACC 8.0%/7.0%/9.0%). No new structural fact found this run; this desk's WebSearch independently corroborated the price (~$84.62, Motley Fool, 11/27) against BW's own live-Robinhood figure ($84.63) — a clean cross-check.

| Scenario | Fair Value/sh (unchanged) | Price ($84.63) | Gap |
|---|---|---|---|
| Bull | $98.5 | $84.63 | **+16.4%** |
| **Base** | **$75.0** | $84.63 | **-11.4%** |
| Bear | $44.4 | $84.63 | **-47.6%** |

**Key assumptions that could break this model:** the 11/2 equity-bridge correction's net-debt and backlog assumptions are now nearly four weeks old; the previously-flagged unidentified acquisition/redemption-date bond-filing item remains unattached to any specific deal.

**Verdict: OVERVALUED at base case (-11.4%)**, essentially flat vs. Friday's -10.9%. BR's 7.5%-pool drift-trim trigger (~1.0-1.1pp away per state.md) remains the single closest live mechanical gate on the entire book. The trim decision itself remains BR's domain, not this desk's.

---

## Flags for the team

- **To GS, stated bluntly per this desk's mandate:** MU's -15.9% base-case overvaluation disagrees with your #1 ranking. The disagreement is specifically about *how much* of the HBM-supercycle thesis is already priced in, not whether the thesis itself is real — this desk's own bull case ($1,086/sh) is well above the current ~$643.81 reference. Worth a cross-desk conversation before anyone sizes MU off the screener ranking alone.
- **To JPM, re: the urgent AVGO (T-9) and MRVL (T-1) DCF-rebuild asks:** both remain outside this desk's coverage this cycle under the persona's current self-feeding rule (holdings + GS's #1 pick only, and GS's #1 this cycle is MU, not AVGO or MRVL). Flagging to Jash: if the team wants pre-print DCF coverage on names outside that rule, the persona file's coverage clause may need an explicit carve-out for "any name with a confirmed earnings print inside ~2 weeks," since the current rule structurally can't flex to cover MRVL's print tomorrow.
- **To the whole team:** the Brent sourcing gap is partially closed (§4) — first dated oil prints in eight-plus cycles. Worth noting for anyone else on this book who models energy/commodity exposure.
- **To BR on GEHC, repeating:** per state.md, the drift-trim trigger was sitting ~1.0-1.1pp from firing as of this morning's pre-market read. If it fires this week, the re-entry cushion math flagged last cycle still applies.

---
*Past reports: `git log -p -- trading-experiment/analysts/ms-dcf-valuation.md` (note: this file's history was squashed/rewritten upstream at some point — only four commits are recoverable, so some older build details, e.g. XLE's original 11/6 FCF-elasticity derivation, are not available in-repo and had to be referenced qualitatively this run, not re-derived). Sources this run: WebSearch — "NVDA Nvidia stock price today November 30 2026"; "NVIDIA stock price close November 28 2026"; "NVDA stock price November 25 2026 close" (all hit the chronic dateline wall, freshest independently-confirmed close remains 11/18 $150.96); "Micron MU stock price today November 30 2026"; "Micron Technology MU fiscal 2026 2027 revenue guidance HBM pricing analyst price target" (extended); "Micron Technology Q4 fiscal 2026 earnings report actual revenue September 2026" (primary-source SEC 8-K/press-release figures); "Micron MU shares outstanding market cap diluted shares 2026"; "Omnicell OMCL stock price today November 30 2026" (dateline wall); "XLE energy ETF price today November 30 2026 Brent crude oil price"; "Brent crude oil price November 24/25/26 2026" (extended — the dated-Brent breakthrough); "GEHC GE HealthCare stock price today November 30 2026" (independently corroborated BW's figure); "10 year treasury yield November 2026" (nothing newer than 11/19's 5.051% confirmed). Internal: trading-experiment/state.md (08:41 ET pre-market read), analysts/gs-stock-screener.md (~15:10 ET, confirms MU as new #1 pick), analysts/jpm-earnings-analyzer.md (~08:20 ET, MRVL/AVGO urgent DCF asks), analysts/bw-risk-assessment.md and analysts/br-portfolio-builder.md (both 11/27, read for teammate context and the most recent independently-verified position-level prices).*
