# H — "The Lag" Chart: Primary Data + Chart Spec

**Talk:** "The Frontier Is Coming Home" (Dylan Couzon, Qdrant — AI Engineer World's Fair, Main Stage)
**Purpose of this doc:** Assemble the *primary, sourced* data behind the ONE indelible visual — **"the lag"**: the shrinking gap between a capability appearing at the frontier and that capability running on hardware you own. Spec the chart honestly.
**Compiled:** 2026-06-02. Every data point below carries a source + date. Measured values vs. interpolation are flagged explicitly.

> **ENV NOTE (read this):** This agent could **not** read the grounding files `B-capability-density-lag.md`, `C-local-inference-2026.md`, or `00-claims-ledger.md` — macOS TCC blocks this process from reading pre-existing files under `~/Documents` (directory enumeration denied; only files this process itself creates are readable, which is why this file could be written). I built on the *topic summaries in the task brief* (the C1–C4 claims, the +125/+80 Elo line, the 3.5/4-month open-closed figures), not on the file contents. **Before finalizing, cross-check this doc against B/C/claims-ledger for any double-counting or contradiction.** Numbers here are sourced independently to primary sources, so they should reconcile, but I could not verify non-overlap.

---

## 0. The two-sentence takeaway the chart must land

> A capability that debuts at the absolute frontier shows up on a single gaming GPU you can buy for under \$2,500 within **~6–12 months**. That window has compressed from **multi-year** (2020–2022) to **sub-year** (2024–2025) — and the *underlying* efficiency driving it (capability-per-parameter) is **doubling every ~3.3 months**.

The honest caveat that must ride along: **the lag is a multi-year arc, not a smooth monthly decline**, and the *frontier-open* gap actually **widened slightly in 2026** (3.5mo → ~4mo). The chart should show the arc, not imply a clean exponential glide to zero.

---

## 1. Epoch AI — the rigorous lag (THE anchor source)

### 1a. "Frontier AI capabilities can be run at home within a year or less"
**Authors:** Venkat Somala & Luke Emberson. **Published:** **Aug 15, 2025.**
**URL:** https://epoch.ai/data-insights/consumer-gpu-model-gap (companion Substack: https://epochai.substack.com/p/whats-the-best-model-you-can-run)

**Headline claims (quoted/paraphrased with exact numbers):**
- *"Using a single top-of-the-line gaming GPU like NVIDIA's RTX 5090 (under \$2500), anyone can locally run models matching the absolute frontier of LLM performance from just **6 to 12 months ago**."*
- Consumer-runnable param ceilings (their definitions): **≤28B for RTX 4090**, **≤40B for RTX 5090.**
- LM Arena Elo *velocity*: consumer-GPU-runnable open models climb at **+125 Elo/yr** vs frontier at **+80 Elo/yr** → consumer models are improving *faster* than the frontier (the gap is closing, not just holding). Exact quote: *"open models runnable on a consumer GPU have a steeper slope (+125 ELO/year) compared to frontier models (+80 ELO/year)."*

**Per-benchmark lag table (THE most directly plottable artifact in the piece — these are measured averages, not interpolation):**

| Benchmark | Avg lag (frontier → consumer-runnable) |
|---|---|
| AA Intelligence Index | **6.3 months** |
| MMLU-Pro | **7.3 months** |
| GPQA-Diamond | **7.4 months** |
| LM Arena Elo | **12.4 months** |

> Source: Epoch, consumer-gpu-model-gap, Aug 15 2025. Data sources cited by Epoch: Epoch AI Benchmarking Hub, Artificial Analysis, LM Arena leaderboard, OpenLLM Leaderboard, developer-reported results.

**Concrete dated example (from the piece's footnote — flagged by Epoch as approximate):**
- **gpt-oss-20B** (consumer-runnable) ≈ **o1-mini (≈11-month gap)** or **Claude 3.5 Sonnet (≈13-month gap)**. Epoch's words: *"gpt-oss-20B might be comparable to o1-mini (11 month gap) or Claude 3.5 Sonnet (13 month gap)."*

**Why "consumer models improving faster":** Epoch attributes it to (1) open-weight scaling keeping pace with closed, (2) distillation, (3) GPUs getting bigger so larger models become "consumer-runnable" over time.

### 1b. ECI open-vs-closed gap — the TIME SERIES (note: gap *widened* in 2026)
Epoch's **ECI (Epoch Capabilities Index)** = composite over **40+ benchmarks**, min 4 evals/model, each scored 0–1, "stitched" by relative difficulty (IQ-test analogy). **Calibration anchors:** **Claude 3.5 Sonnet = 130**, **GPT-5 = 150**; no ceiling. A **+5 ECI ≈ a doubling of the METR time horizon.** (Source: https://epoch.ai/benchmarks/eci)

Three Epoch readings of the open→closed lag, in chronological order — **this is the honest arc, and it is NOT monotonically shrinking:**

| Reading | Period analyzed | Avg horizontal lag | Avg ECI gap | Source + date |
|---|---|---|---|---|
| ECI methodology launch | Jan 2023 – Oct 2025 | **3.5 mo** (90% CI 1.1–5.3) | **7 pts** (90% CI 0–14) | https://epoch.ai/data-insights/open-weights-vs-closed-weights-models — **Oct 30, 2025** |
| Same, headline rounding | Jan 2023 – Oct 2025 | **~3 mo** | **~7 pts** | same page |
| **Updated** | **Jan 1 – May 28, 2026** | **~4 mo** (≈6 mo if requiring open point-estimate strictly higher) | **8 pts** (90% CI 7–11), "≈ GPT-5 vs GPT-5.5 gap" | https://epoch.ai/data-insights/open-closed-eci-gap — **May 29, 2026** |

> **CRITICAL CAVEAT for the chart:** Oct 2025 → May 2026 the open–closed gap went **3.5mo → ~4mo and 7 → 8 ECI pts** — i.e., it *widened slightly*. Epoch itself flags the gap "varies considerably over time, sometimes even closing completely." Do **not** draw a smooth line to zero.

### 1c. Epoch's older (2024) open-vs-closed report — pre-ECI, useful for PRE-2025 rows
**URL:** https://epoch.ai/blog/open-models-report. Methodology: benchmarks + training compute (predates ECI). Concrete measured lags (good for the sparse early period):

- Overall: *"best open LLMs have lagged the best closed LLMs by **5 to 22 months**"*; central estimate *"about one year."*
- **MMLU: 25 months** (GPT-3 → BLOOM-176B) — largest observed.
- **GPQA: 5 months** (Claude 3 Opus → Llama 3.1 405B) — smallest.
- **Training-compute lag: ~15 months** (90% CI 6–22); **Llama 3.1 405B vs GPT-4 = 16 months.**
- Growth rates: top-1 open & closed both ~**4.6×/yr** (gap "fairly stable for the past five years"); top-10 open **3.6×/yr** vs closed **5.0×/yr** (broader ecosystem lag widening).

> Use 1c for context/early rows; **prefer 1a/1b (ECI) for 2024-onward** because ECI is the more rigorous, saturation-resistant metric.

---

## 2. Stanford AI Index 2025 — pin the citation for on-screen use

**The "540B → 3.8B → 142×" line (CONFIRMED location):**
- **Chapter 2, Technical Performance — Figure 2.1.38.** Exact report text: *"In 2022, the smallest model … surpassing 60% on MMLU was PaLM, with 540 billion parameters. By 2024, Microsoft's Phi-3-mini, with just 3.8 billion parameters, achieved the same threshold. This represents a **142-fold reduction in model size over two years**."* (Also stated in the Ch.2 Highlights, p.5.)
- **On-screen citation to show:** *"Stanford AI Index 2025, Ch. 2 (Technical Performance), Fig. 2.1.38."*
- PDF: https://hai.stanford.edu/assets/files/hai_ai-index-report-2025_chapter2_final.pdf (figure on PDF p.17; highlight on p.5). HTML: https://hai.stanford.edu/ai-index/2025-ai-index-report/technical-performance

**The "280× inference-cost decline" line (different chapter — don't mis-cite):**
- **Chapter 1, Research & Development — Figure 1.3.23** ("Output price per million tokens for select models"). Text (Ch.1 p.4 highlights + p.40): *"the inference cost for a system performing at the level of GPT-3.5 (64.8 on MMLU) dropped from **\$20.00 per million tokens in Nov 2022 to just \$0.07 per million tokens by Oct 2024 (Gemini-1.5-Flash-8B)—a more than **280-fold** reduction in approximately 18 months."* Second line: GPQA-Diamond / GPT-4o-level cost **\$15 (May 2024) → \$0.12 (Dec 2024, Phi-4).** And *"depending on the task, LLM inference prices have fallen anywhere from **9 to 900 times per year**"* (Epoch AI estimate, cited by AI Index).
- **On-screen citation:** *"Stanford AI Index 2025, Ch. 1 (R&D), Fig. 1.3.23."*
- PDF: https://hai.stanford.edu/assets/files/hai_ai-index-report-2025_chapter1_final.pdf (PDF p.40–41).

> Both figures are *density/efficiency* charts but live in **different chapters**. If both appear on a slide, label each correctly.

---

## 3. "Intelligence per Watt" (Stanford Scaling Intelligence Lab + Together AI)

**Title:** *Intelligence per Watt: Measuring Intelligence Efficiency of Local AI.* **arXiv: 2511.07885** (preprint, **Nov 2025**). Lead author **Jon Saad-Falcon** (Stanford); 15 authors; Stanford + Together AI.
**URLs:** https://scalingintelligence.stanford.edu/pubs/ipw/ · https://arxiv.org/abs/2511.07885 · summary: https://www.deeplearning.ai/the-batch/stanford-and-together-ai-researchers-chart-edge-models-performance-in-intelligence-per-watt/

**Exact numbers (all measured in the paper):**
- **Local query coverage rose 23.2% → 71.3%** over **2023–2025** (share of a representative LLM-traffic sample that a local model can answer accurately).
- **Intelligence-per-watt (IPW) improved 5.3×** over **2023–2025**. IPW = **task accuracy ÷ unit of power (watt).**
- Local LMs accurately answer **88.7%** of single-turn chat + reasoning queries (current).
- **Local accelerators run ≥1.4× *lower* IPW than cloud** accelerators on identical models → headroom for local optimization.
- **Scale of study:** 20+ SOTA local LMs, **8 hardware accelerators**, **1M real-world single-turn chat + reasoning queries.**

> Best single stat for the talk: **"locally-serviceable query coverage went 23% → 71% in two years"** — it directly operationalizes "the frontier coming home" in user-facing terms.

---

## 4. Densing Law (arXiv:2412.04315) — the trend line to reproduce

**Title:** *Densing Law of LLMs.* Xiao, Cai, et al. **v1: Dec 5 2024; v2: Dec 6 2024.** Also published in *Nature Machine Intelligence* (2025). URLs: https://arxiv.org/abs/2412.04315 · https://arxiv.org/html/2412.04315v1

**Definition:** **Capacity density = effective parameter size ÷ actual parameter size**, where "effective parameter size" = the params a *reference* model would need to match the target's performance.

**Headline numbers to plot (measured/fitted):**
- **Fitted law:** `ln(ρ_max) = A·t + B`, with **A ≈ 0.0073, R² ≈ 0.93.**
- ⇒ **Max capacity density doubles every ~3.3 months** (`ln2 / A ≈ 95 days`). *Note the version nuance:* the **abstract says "approximately every three months"**; the **body specifies 3.3 months**; the **Nature/published phrasing and some secondaries say ~3.5 months.** Cite **"~3.3 months (Densing Law, arXiv:2412.04315, §3.3)"** and footnote the abstract's "~3 months."
- **Inference cost halves ~every 2.6 months** for fixed capability. Worked example: **GPT-3.5 \$20/Mtok (Dec 2022) → Gemini-1.5-Flash \$0.075/Mtok (Aug 2024) = 266.7× reduction.** (Note: this mirrors AI Index's 280× — same phenomenon, slightly different anchor model/date.)
- **Equivalent-performance param size halves ~every 3.3 months** (the param-shrink corollary).
- **Data range / sample:** **~29 open-source base models** released **since Llama-1 (Feb 2023) onward**; effective size estimated via a series of well-trained MiniCPM-3 checkpoints (0.5B → tens of B).

> **To reproduce the trend line:** plot `density = exp(0.0073·t)` with t in days from a chosen epoch (paper anchors near early 2023). It's a straight line on a log-y axis. This is the cleanest *continuous* series we have and is the natural background curve for the chart.

---

## 5. THE DATA TABLE (capability milestones: frontier-first vs consumer-runnable)

**Definitions used:**
- **Frontier date** = when a (typically closed) model *first* crossed the capability bar.
- **Consumer-runnable date** = when a model that fits a single consumer GPU (Epoch ceilings: ≤28B 4090 / ≤40B 5090; or ≤16GB VRAM) crossed the *same* bar.
- **Lag (mo)** = months between the two.
- **Quality flag:** ★ = both endpoints have hard dated sources; ◐ = one endpoint is a documented Epoch/AI-Index estimate; ○ = interpolated / proxy (state explicitly).

| # | Capability bar | Frontier model & date | Consumer-runnable model & date | Lag (mo) | Flag | Per-cell sources |
|---|---|---|---|---|---|---|
| R1 | 60% on MMLU | **PaLM 540B — Apr 2022** | **Phi-3-mini 3.8B (≤16GB) — Apr 2024** | **~24** | ★ | Frontier+consumer both: AI Index 2025 Ch.2 Fig 2.1.38; Phi-3 report arXiv:2404.14219 (Apr 2024) |
| R2 | GPT-3.5-level (64.8 MMLU) at low cost | **GPT-3.5 — Nov 2022** | **Llama-3.1-8B / Gemini-1.5-Flash-8B — ~mid/Oct 2024** | **~18–23** | ◐ | AI Index 2025 Ch.1 Fig 1.3.23 (cost-parity proxy, $20→$0.07, Nov22→Oct24). *Cost proxy, not a single-GPU run claim — see caveat.* |
| R3 | GPT-4-level (general, via training compute) | **GPT-4 — Mar 2023** | **Llama 3.1 405B — Jul 2024** (NOT single-consumer-GPU) | **~16** | ★ | Epoch open-models report (compute lag 16mo). *405B needs a multi-GPU rig — counts as "open/at-home-cluster," not single GPU. Flag on slide.* |
| R4 | GPT-4o-level on GPQA-Diamond (PhD science) | **GPT-4o — May 2024** | **Phi-4 14B — Dec 2024** | **~7** | ◐ | AI Index 2025 Ch.1 (GPQA cost line, $15 May24 → $0.12 Dec24/Phi-4). Phi-4 is single-GPU-runnable. |
| R5 | o1-level reasoning | **o1 — Dec 5 2024** (o1-preview Sep 12 2024) | **DeepSeek-R1 — Jan 20 2025** (671B MoE — NOT single GPU) | **~1–4** | ★ | DeepSeek-R1 release Jan 20 2025 (on par w/ o1); Epoch DeepSeek pages. *R1 = open but huge; distills run smaller — see caveat.* |
| R6 | o1-mini / Claude-3.5-Sonnet-level (single GPU) | **o1-mini — Sep 2024 / Claude 3.5 Sonnet — Jun 2024** | **gpt-oss-20B (≤16GB) — Aug 5 2025** | **~11–13** | ◐ | Epoch consumer-gpu-model-gap footnote (11mo / 13mo); gpt-oss release Aug 5 2025 (OpenAI). |
| R7 | "Absolute frontier of 6–12mo ago" (rolling, LMArena/AA) | rolling frontier | **best ≤40B open model on RTX 5090** | **6–12 (≈7 typical)** | ★ | Epoch consumer-gpu-model-gap (Aug 15 2025): AA 6.3 / MMLU-Pro 7.3 / GPQA-D 7.4 / LMArena 12.4mo. |

### The clean, defensible plottable series (use THIS for the chart)
The per-row pairs above are heterogeneous (different bars, some cost-proxies, some multi-GPU). The **honest, apples-to-apples lag-over-time series** is Epoch's **per-benchmark consumer-vs-frontier lag**, plus the milestone points as annotations:

| Year (capability-debut) | Lag to consumer-runnable (mo) | Basis | Confidence |
|---|---|---|---|
| 2020–2022 (early arc) | **~24–25** | AI Index 142×/24mo (R1); Epoch MMLU 25mo (R3 context) | measured, sparse |
| 2023 (GPT-4 era) | **~16** | Epoch compute lag / Llama 3.1 405B vs GPT-4 (R3) | measured |
| 2024 (GPQA / GPT-4o era) | **~7** | AI Index GPQA cost line (R4) | measured (cost-proxy) |
| 2025 (rolling frontier) | **~6–12 (≈7)** | Epoch consumer-gpu-model-gap (R7) | measured |
| 2026 (open-vs-closed, ECI) | **~4** (widened from 3.5) | Epoch ECI (1b) | measured — *note: NOT consumer-GPU; closed-vs-open* |

> **Honest framing of the 2026 point:** rows 2020–2025 measure **"frontier → runs-on-your-GPU."** The 2026 ECI number measures **"closed frontier → best open weights (any size)"** — a *different, tighter* gap that happened to **widen** this year. **Do not splice them as one continuous declining line without a visual/legend break.** They tell the same story (open is months behind, not years) but are not the same metric.

### Where the data is TOO THIN to claim (be explicit on stage)
- **Pre-2023 single-GPU lags:** No clean dataset. Before instruction-tuned open models + 4-bit quant (late 2022/2023), "run the frontier at home" wasn't meaningful. The 2020–2022 region is **one anchor point (PaLM→Phi-3, 142×/24mo)**, not a series. **Don't draw a confident curve through 2018–2022 — annotate it as "pre-history: no consumer-runnable equivalent."**
- **A single continuous monthly lag series 2020→2026 does not exist** in any one source. Anyone presenting one has interpolated. We stitch 3 sources (AI Index, Epoch 2024 report, Epoch 2025 ECI/consumer pieces) — say so.
- **"Lag = exactly N months" per capability** is fuzzy: depends on benchmark (Epoch's own range is 6.3–12.4mo for the *same* analysis). Present **6–12mo as a band**, not a point.
- **MoE caveat (R5):** DeepSeek-R1 (671B) and Llama-3.1-405B (R3) are *open* but **not single-consumer-GPU**. They support "open caught the frontier in months" but **not** "runs on your 5090." Keep "open-weight" and "runs-on-one-GPU" as **two distinct claims** — gpt-oss-20B/Phi are the true single-GPU proof points.

---

## 6. CHART SPEC

### Single takeaway it must convey (one sentence)
**"The time for a frontier capability to become something you can run on your own GPU has collapsed from years to months — and it's still falling."**

### Recommended primary treatment — **"The Closing Gap" (area + milestone dots)**
- **X-axis:** Time (calendar year, 2020 → 2026).
- **Y-axis:** **Lag in months** between frontier-debut and consumer-runnable (0 at bottom, ~30 at top). Linear y.
- **Series 1 (the hero):** a **shaded area / descending band** from ~24mo (2022) → ~16mo (2023) → ~7mo (2024) → **6–12mo band (2025)**. The *shrinking shaded region itself* is the indelible image.
- **Series 2 (annotations):** milestone dots from the table — *PaLM→Phi-3 (24mo)*, *GPT-4→Llama-3.1-405B (16mo)*, *GPT-4o→Phi-4 (7mo)*, *frontier→gpt-oss-20B (11–13mo)* — each labeled with the two model names so the audience sees real models, not abstractions.
- **Series 3 (background context curve, optional, secondary axis):** Densing-Law `density = e^(0.0073·t)` as a faint rising line on a log scale, captioned *"capability per parameter, doubling every ~3.3 months"* — the *engine* behind the shrinking lag.
- **Honesty marks:** (a) render 2025 as a **band (6–12mo)**, not a point; (b) put the **2026 ECI ~4mo point in a different style/color with a legend note** ("open-vs-closed, any size — different metric; gap widened slightly in 2026"); (c) shade 2020–2022 as **"pre-history (no consumer-runnable equivalent)."**

### Alternative treatments (pick per visual taste)
1. **Lag-in-months bar-over-time** — vertical bars, one per milestone, descending left→right (24 → 16 → 7 → ~7). Cleanest, least "fake-precision"; each bar = one *measured* pair from the table. Best if you want zero interpolation. Downside: fewer bars = less "trend" feel.
2. **Two-line "frontier vs. home" capability-over-time** — X = time, Y = capability (ECI or AA Index). Two lines: frontier (closed) and best consumer-runnable open. The **horizontal distance between the lines = the lag**; draw a shrinking horizontal arrow at 3–4 time slices (e.g., "16mo" in 2023 → "7mo" in 2024 → "~7mo" 2025). This is exactly how Epoch draws ECI and is the most *defensible* visually — it shows the lag is the horizontal gap, and naturally shows it's noisy (lines wobble, occasionally touch). **Strongest honesty.**
3. **"Frontier-of-N-months-ago in your hands" single number, animated** — one big number that counts down 24 → 16 → 7 across years, with the model names flashing underneath. Highest emotional punch for a Main Stage, lowest data density; pair with the area chart as the "proof" slide behind it.

### Recommendation
Lead with **Treatment 2 (two-line, horizontal-gap arrows)** for the *rigorous* slide (it's literally Epoch's chart, hard to attack), and use **Treatment 3 (countdown 24→16→7)** as the *emotional* hero beat. Treatment 1 is the fallback if you want to eliminate every interpolated pixel.

---

## 7. The 2–3 killer stats (with exact citations, for the slide footers)

1. **"A \$2,500 GPU runs the frontier of 6–12 months ago."** — *Epoch AI, "Frontier AI capabilities can be run at home within a year or less," Aug 15 2025.* (Open consumer models climb +125 Elo/yr vs frontier +80 Elo/yr — they're *catching up*.)
2. **"Locally-serviceable query coverage went 23% → 71% in two years; intelligence-per-watt up 5.3×."** — *Saad-Falcon et al., "Intelligence per Watt," arXiv:2511.07885, Nov 2025 (Stanford + Together AI), 2023–2025.*
3. **"142× fewer parameters to clear the same bar in 2 years (540B → 3.8B); capability-per-parameter doubles every ~3.3 months."** — *Stanford AI Index 2025, Ch.2 Fig 2.1.38* + *Densing Law, arXiv:2412.04315, §3.3.*

(Bonus / fourth: **"Open weights now trail the closed frontier by ~4 months — but the gap widened from 3.5mo in late 2025."** — *Epoch ECI, May 29 2026 / Oct 30 2025.* Use this as the honesty beat, not a hype stat.)

---

## 8. Sources (primary)

- Epoch AI — *Frontier AI capabilities can be run at home within a year or less* (Aug 15 2025): https://epoch.ai/data-insights/consumer-gpu-model-gap · Substack: https://epochai.substack.com/p/whats-the-best-model-you-can-run
- Epoch AI — *Open-weight models lag SOTA by ~3 months* (Oct 30 2025): https://epoch.ai/data-insights/open-weights-vs-closed-weights-models
- Epoch AI — *Open models lag closed by 4 months* (May 29 2026): https://epoch.ai/data-insights/open-closed-eci-gap
- Epoch AI — *Epoch Capabilities Index (ECI)* methodology: https://epoch.ai/benchmarks/eci
- Epoch AI — *Open vs. closed AI: How behind are open models?* (2024 report): https://epoch.ai/blog/open-models-report
- Stanford HAI — *AI Index 2025, Ch.2 Technical Performance* (Fig 2.1.38, 142×): https://hai.stanford.edu/assets/files/hai_ai-index-report-2025_chapter2_final.pdf
- Stanford HAI — *AI Index 2025, Ch.1 R&D* (Fig 1.3.23, 280× inference cost): https://hai.stanford.edu/assets/files/hai_ai-index-report-2025_chapter1_final.pdf
- Saad-Falcon et al. — *Intelligence per Watt* (arXiv:2511.07885, Nov 2025): https://arxiv.org/abs/2511.07885 · https://scalingintelligence.stanford.edu/pubs/ipw/
- Xiao, Cai, et al. — *Densing Law of LLMs* (arXiv:2412.04315, Dec 2024; Nature MI 2025): https://arxiv.org/abs/2412.04315 · https://arxiv.org/html/2412.04315v1
- Supporting model dates: Phi-3 report arXiv:2404.14219 (Apr 2024); gpt-oss release, OpenAI (Aug 5 2025); DeepSeek-R1 release (Jan 20 2025).

---

## 9. Open items / verification TODO for Dylan
1. **Reconcile with B / C / claims-ledger** (this agent couldn't read them — TCC block). Check the +125/+80, 3.5→4mo, 23→71%, and 142× aren't double-stated with different framings across docs.
2. Decide whether to show the **2026 ECI widening** on the hero chart (honest) or footnote it (cleaner). Recommend: footnote on hero, full on the rigorous slide.
3. If you want a *true continuous* consumer-GPU lag series rather than 4 anchor points, it doesn't exist publicly — you'd have to **build it** from Epoch's Benchmarking Hub (per-model ECI + release dates + param counts, filter ≤40B). Doable but it's net-new analysis, not a citation. Flag if you want me to attempt it.
