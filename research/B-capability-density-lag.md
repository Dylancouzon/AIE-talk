# Stream B — Capability Density & "The Lag"

**Owner:** Claude (research) · **Last updated:** 2026-06-02
**Scope:** Verify the 540B→3.8B→142x headline stat; Densing Law; the frontier→local
"lag" time series; 2025–2026 small models; Epoch AI gap analyses.

**Reading convention:** MMLU is reported as **5-shot accuracy** unless stated. Shot
count and source are noted for every number because MMLU 0-shot vs 5-shot vs CoT can
differ by several points. "Verified" = confirmed against a primary or near-primary
source. "Claim" = asserted by a source but not independently cross-checked.

---

## TL;DR / VERDICT on the headline stat (read this first)

**The talk's opening — "In 2022, the smallest model to clear 60% on MMLU had 540B
parameters … two years later a 3.8B model did the same … a 142x drop" — is a faithful
paraphrase of the Stanford HAI _2025 AI Index Report_, but it is FALSE as a statement
about 2022 in general.** Two 2022-or-earlier models smaller than 540B already cleared
60% MMLU:

| Model | Params | MMLU (5-shot) | Date | Source |
|---|---|---|---|---|
| **Gopher** | **280B** | **60.0%** | Dec 2021 | Rae et al. 2021, via U-PaLM table |
| **Chinchilla** | **70B** | **67.5–67.6%** | Mar 2022 | Hoffmann et al. 2022 |
| PaLM | 540B | 69.3% | Apr 2022 | Chowdhery et al. 2022 |

So the **true** "smallest 2022 model above 60% MMLU" is **Chinchilla at 70B**, not PaLM
540B. The AI Index simply did not include Chinchilla/Gopher in its efficiency chart
(its model panel was a curated subset, not exhaustive). The 540B figure is an artifact
of that omission, not a fact about the field.

**Recommended framing (best → safe):**

1. **Cite the AI Index honestly, with the caveat baked in.** "Stanford's AI Index found
   a 142x parameter drop to clear 60% MMLU in two years — and the real story is even
   cleaner once you include Chinchilla: a 70B model already cleared it in March 2022, so
   the honest, unbreakable number is **~18x in two years** (70B → 3.8B), still on a path
   to phone-sized." This pre-empts the live fact-check and turns the Chinchilla
   "gotcha" into a credibility win.
2. **Lead with Densing Law instead.** Capability density doubles ~every 3.3 months
   (Tsinghua/OpenBMB, Dec 2024) — peer-reviewed in _Nature Machine Intelligence_ (2025).
   More rigorous, harder to falsify, and "thought-leader" framing.
3. **Avoid the bare "142x / 540B" claim un-caveated.** A technical AIE audience will
   surface Chinchilla within minutes; the number is correct *as quoted from the AI Index*
   but indefensible *as an unattributed claim about 2022*.

**Cleanest honest pair:** **Chinchilla 70B (67.6%, Mar 2022) → Phi-3-mini 3.8B (69%,
Apr 2024) ≈ 18.4x in ~25 months.** If you want phone-runnable on both ends, this is the
one that survives any cross-examination.

---

## 1. The headline stat — full forensic

### 1a. The exact 2022 MMLU landscape (5-shot)

Canonical cross-check table (from the U-PaLM paper "Transcending Scaling Laws with 0.1%
Extra Compute," EMNLP 2023 — it tabulates all four side-by-side at 5-shot):
<https://aclanthology.org/2023.emnlp-main.91.pdf>

| Model | Params | MMLU 5-shot | Release | Above 60%? | Primary source |
|---|---|---|---|---|---|
| Random baseline | — | 25.0% | — | no | MMLU paper (Hendrycks 2020) |
| Avg. human rater | — | 34.5% | — | no | MMLU paper |
| GPT-3 | 175B | **43.9%** | Jun 2020 | no | Brown et al. 2020; via U-PaLM table |
| Gopher | 280B | **60.0%** | Dec 8 2021 | **borderline (=60.0)** | Rae et al. 2021 (arXiv:2112.11446) |
| Chinchilla | 70B | **67.5–67.6%** | Mar 29 2022 | **YES** | Hoffmann et al. 2022 (arXiv:2203.15556) |
| PaLM | 540B | **69.3%** | Apr 7 2022 | YES | Chowdhery et al. 2022 (arXiv:2204.02311) |
| U-PaLM | 540B | 70.7% | Oct 2022 | YES | Tay et al. 2022 |

Notes:
- **GPT-3 175B = 43.9%** — comfortably below 60. Not a counterexample. (It is the
  poster child for "big but under-trained," which is the *Chinchilla* point.)
- **Gopher 280B = exactly 60.0%** — Wikipedia/secondary sources list "60.0." Whether
  "60.0" counts as "clear/above 60%" is a definitional knife-edge, but at 280B < 540B it
  is *already* a counterexample to "smallest = 540B" before Chinchilla even enters.
- **Chinchilla 70B = 67.5% (Wikipedia) / 67.6% (multiple secondary cites of Table 6).**
  Either way it clears 60% decisively and is **7.7x smaller than PaLM 540B**. This is the
  fact that breaks the headline. DeepMind's own paper notes Chinchilla beats Gopher by
  ~7.6% on MMLU. Release: March 29 2022 — *same year, before PaLM*.
- **PaLM 540B = 69.3% (5-shot), April 2022.** Confirmed against the original paper figure
  and the U-PaLM table. (Flan-PaLM 540B later hit 75.2% — instruction-tuned, late 2022;
  not the relevant number.)

**One caveat on Chinchilla worth knowing (don't over-weight it):** because Chinchilla was
trained on ~4x more data than Gopher, some commentators raise potential train/test
contamination on MMLU. This is a hand-wave, not a documented finding — it does not rescue
the 540B claim, and I would not rely on it on stage.

### 1b. Provenance of "540B → 3.8B / 142x"

**Origin = Stanford HAI _2025 AI Index Report_, Chapter 2 (Technical Performance),
released April 2025.** Report landing: <https://hai.stanford.edu/ai-index/2025-ai-index-report>
· Technical Performance chapter: <https://hai.stanford.edu/ai-index/2025-ai-index-report/technical-performance>

Verbatim claim (confirmed consistently across multiple independent retrievals of the
chapter text; exact wording):

> "In 2022, the smallest model registering a score higher than 60% on the MMLU was PaLM,
> with 540 billion parameters. By 2024, Microsoft's Phi-3-mini, with just 3.8 billion
> parameters, achieved the same threshold. This represents a 142-fold reduction in [the
> number of] parameters over roughly two years."

Key facts about the provenance:
- It is **NOT** from the Densing Law paper, the Phi-3 technical report, Epoch AI, or a
  tweet. It is Stanford HAI's framing. (The Phi-3 report and Densing Law are *separate*
  and do not make the 540B claim.)
- The AI Index **does not mention Chinchilla or Gopher** in this comparison. Its
  efficiency narrative is built on a curated set of "notable" models; Chinchilla/Gopher
  were simply not in the panel. So the "540B" is *their dataset's* smallest-above-60,
  not the field's.
- Arithmetic: 540 / 3.8 = **142.1x**. The math is fine. The premise is the problem.
- The talk's wording ("smallest model to clear 60% on MMLU had 540B parameters") is an
  almost word-for-word lift of the AI Index sentence. **Attribute it.** Saying "Stanford's
  AI Index reported…" is both more credible and inoculates against the Chinchilla
  objection ("…though if you count Chinchilla, the honest figure is ~18x — still the same
  story").

### 1c. Verdict

- **"Smallest 2022 model to clear 60% MMLU = 540B"** → **FALSE** in general; **TRUE only
  within the AI Index's curated model set.** Defensible *only* if explicitly scoped as
  "per Stanford's AI Index panel."
- **"142x drop"** → arithmetically correct **given that premise**; collapses to ~18x once
  Chinchilla is included.
- **Strongest HONEST headline:** **Chinchilla 70B (Mar 2022, 67.6%) → Phi-3-mini 3.8B
  (Apr 2024, 69%) = ~18x in ~2 years**, both 5-shot, with Phi-3 phone-runnable. Or pivot
  to **Densing Law** for the most rigorous version.

---

## 2. Phi-3-mini — VERIFIED

Source: Phi-3 Technical Report, "A Highly Capable Language Model Locally on Your Phone,"
Microsoft, arXiv:2404.14219 (submitted **Apr 22 2024**).
<https://arxiv.org/abs/2404.14219>

| Attribute | Value | Status |
|---|---|---|
| Parameters | **3.8B** | ✅ verified |
| Training tokens | 3.3T | ✅ |
| MMLU | **69%** (paper states 68.8% in tables; rounded to 69%) | ✅ verified |
| Comparison | "rivals Mixtral 8x7B and GPT-3.5" | ✅ (paper's own claim) |
| On-phone demo | **4-bit quantized, runs natively on iPhone with A16 Bionic**, ~12 tokens/sec | ✅ verified (Figure in report) |
| Release | April 23 2024 (public), paper Apr 22 2024 | ✅ |
| Siblings | phi-3-small (7B, ~75% MMLU), phi-3-medium (14B, ~78% MMLU) | ✅ |

The "small enough to run on a phone" claim is literally the paper's subtitle and is backed
by a screenshot of phi-3-mini running on an iPhone. **C2 is fully verified.** The on-phone
claim is the strongest single fact in the opening.

---

## 3. Densing Law of LLMs — rigorous summary

**Paper:** "Densing Law of LLMs," Xiao, Cai, Zhao, Zeng, Lin, Zhou, Han, Liu, Sun.
Tsinghua University + ModelBest/OpenBMB. arXiv:2412.04315, **December 2024**.
<https://arxiv.org/abs/2412.04315> · HTML: <https://arxiv.org/html/2412.04315v1>
**Peer-reviewed version:** _Nature Machine Intelligence_ (2025),
<https://www.nature.com/articles/s42256-025-01137-0> (paywalled).
Tsinghua press release: <https://www.tsinghua.edu.cn/en/info/1245/14611.htm>

**Definition — "capability density" (their term: _capacity density_):**
> ρ(M) = N̂(S_M) / N_M  — the ratio of a model's **effective parameter size** to its
> **actual parameter size**, where the effective size is "the minimum number of
> parameters a reference model needs to match model M's performance."

A density of 1.0 means the model is exactly as efficient as the reference; >1.0 means it
achieves the reference's performance with fewer parameters. (E.g., Gemma-2-9B and
MiniCPM-3-4B reach density ≈ 3 against the reference.)

**Method (two-step estimation):**
1. **Loss estimation** — fit a scaling loss `L = a·N^-α + b·D^-β` using small reference
   models (0.005B–0.8B params).
2. **Performance estimation** — map loss → benchmark accuracy via a sigmoid
   `S = c / (1 + e^{-γ(L-l)}) + d`, fit on well-trained open models.
3. Invert to get the effective parameter size for any target model.
   Benchmarks used: **MMLU, BBH, MATH, HumanEval, MBPP** (5 benchmarks).

**Headline finding — the doubling period:**
- arXiv v1 (Dec 2024) abstract: capacity density **"doubles approximately every three
  months"**; precise fit `ln(2)/A ≈ 95 days ≈ 3.3 months`, with A ≈ 0.0073, **R² ≈ 0.93**.
  Window: **open models from Llama-1 (Feb 2023) through ~Aug 2024.**
- Updated/Nature + Tsinghua-press version: **"doubles approximately every 3.5 months"**
  over **Feb 2023 → Apr 2025** (extended window). Both numbers are "real"; cite the one
  matching your window. **The widely-circulated number is "~3.3 months" (the original
  preprint); "~3.5 months" is the longer-window/peer-reviewed update.** Either supports
  "the lag is months and shrinking fast."
- Practical restatement (paper's own): "within ~3 months, a model with **half** the
  parameters can match the current SOTA." Empirical example: **MiniCPM-1-2.4B (Feb 1 2024)
  ≈ Mistral-7B (Sep 27 2023)** — ~35% of the params, ~4 months later.

**Caveats (state these if you lean on Densing Law):**
- "Quantifying intelligence remains a challenge" — density is **relative** to the
  reference/benchmarks, not absolute.
- Benchmark contamination can inflate density estimates.
- **Base (pre-trained) models only** — no instruction-tuned/RLHF models in the fit.
- Different benchmark choices shift the growth rate slightly.
- 29 models in the fit; not exhaustive.

**Why this is the strongest framing:** peer-reviewed, quantitative, gives an explicit
half-life ("the lag" ≈ the density doubling time ≈ 3.3–3.5 months), and is robust to the
Chinchilla cherry-pick problem because it fits a *trend* over many models rather than
hand-picking two endpoints.

---

## 4. "The lag" — operational definitions and time series

There are **two distinct, defensible operationalizations** of "the lag." Keep them
separate on stage — they answer different questions and give different numbers.

### Definition A — Capability lag (frontier-closed → best open-weight, capability-matched)
*"How long after a closed frontier model hits capability X does the best open-weight model
(any size) hit X?"* — **Epoch AI, Epoch Capabilities Index (ECI).**

| Source / date | Lag | Window | Notes |
|---|---|---|---|
| Epoch, "Open vs closed" report, **Nov 4 2024** | **~1 year** (range 5–22 mo) | 2018–Sep 2024 | Earlier methodology (benchmarks + training compute). Llama-3.1-405B ≈ GPT-4 ~16 mo later; DeepSeek-V2 ≈ PaLM-2 at 7x less compute. <https://epoch.ai/blog/open-models-report> |
| Epoch, "Open-weights vs closed," **Oct 30 2025** | **3.5 months** (90% CI 1.1–5.3) | ECI trend | **Best single citation.** "DeepSeek-V2 caught up to GPT-4 after ~14 months." Vertical gap ≈ 7 ECI pts. <https://epoch.ai/data-insights/open-weights-vs-closed-weights-models> |
| Epoch, "Open–closed ECI gap," **May 29 2026** | **4 months** (≈8 ECI pts) | Jan–May 2026 | Slightly *widened* from 3 mo (the Oct-2025 figure rounded). "Sometimes closes completely." <https://epoch.ai/data-insights/open-closed-eci-gap> |

**Takeaway A:** Capability-matched, the lag has compressed from **~12 months (2024
methodology) to ~3–4 months (2025–2026, ECI).** It is **not monotonically shrinking** —
it bounces between ~0 and ~5 months and ticked from 3→4 mo in early 2026 as the closed
frontier (GPT-5.x) pulled slightly ahead. **Honest stage line:** "measured in months,
roughly a single quarter — and it has at times closed entirely." Do **not** claim it is
strictly, smoothly shrinking; Epoch's own latest data contradicts that.

### Definition B — Hardware lag (frontier → runnable on consumer hardware you own)
*"How long until a model matching today's frontier runs on a single consumer GPU / your
own machine?"* — **Epoch AI, "Frontier AI can be run at home within a year," Aug 15 2025.**
<https://epoch.ai/data-insights/consumer-gpu-model-gap>

- A single **RTX 5090 (< $2,500)** runs models matching the **absolute frontier from 6–12
  months ago** (constraint: ≤ ~40B params at usable quantization on 32GB VRAM).
- Per-benchmark lag: Artificial Analysis Intelligence Index **6.3 mo**; MMLU-Pro **7.3
  mo**; GPQA-Diamond **7.4 mo**; LM-Arena Elo **12.4 mo**. **Central ≈ 6–12 months.**

**Takeaway B:** This is the lag most relevant to the talk's *"on hardware you own"* thesis.
It's **~6–12 months** and trending down. It is *longer* than Definition A because it adds
the constraint that the model must physically fit/run on a consumer device, not just exist
as open weights on a cluster.

### The synthesized "lag" time series (for the one chart)
Anchoring on capability-matched **frontier → phone-or-laptop-runnable** crossings of the
MMLU/quality line (mixing A and B is acceptable if you label the y-axis as "quality" and
note hardware-runnability):

| Capability bar | Frontier first reached it | Smallest *phone/laptop-runnable* model to reach it | Lag |
|---|---|---|---|
| **MMLU ≈ 60%** | Gopher 280B, Dec 2021 (cluster-only) | Phi-3-mini 3.8B (69%), Apr 2024 — runs on iPhone | ~28 mo (but bar was cleared by 70B Chinchilla Mar 2022 → ~25 mo to phone) |
| **MMLU ≈ 70%** | PaLM 540B, Apr 2022 | Phi-3-mini 3.8B (~69%, Apr 2024) / Llama-3.1-8B (73%, Jul 2024) / Phi-4-mini 3.8B (73%, Feb 2025) | ~24–34 mo |
| **MMLU ≈ 75%** | Flan-PaLM 540B / GPT-3.5-class, late 2022 | phi-3-small 7B (75%, Apr 2024); Qwen3-4B (~84% MMLU-Redux, Apr 2025) | ~18–24 mo |
| **GPT-4-class (MMLU ~86%, Mar 2023)** | GPT-4, Mar 2023 | DeepSeek-V2 reached GPT-4 ~14 mo later (Epoch); on a *single consumer GPU*, frontier-of-6–12-mo-ago by Aug 2025 | ~6–14 mo |

**The trend that survives scrutiny:** the gap from "frontier shows capability X" to "X runs
on hardware you own" has compressed from **~2+ years (2021–2022 bars, needed a fab-scale
cluster) to ~6–12 months (2025) — and capability-matched open weights now trail by only
~3–4 months.** That compression — *years → months* — is the real, defensible spine. Note
MMLU itself **saturated** (~85–94% for current frontier and even 4–8B models), so for
*2025+* bars you must switch to MMLU-Pro / GPQA / the ECI; raw MMLU no longer separates
models. (AI Index 2025: MMLU gaps shrank "from double digits in 2023 to near parity in
2024.")

---

## 5. 2025–2026 small models — sizes + benchmarks

All MMLU figures are the standard benchmark (mostly 5-shot or the vendor's reported
config; **note MMLU is saturated/ceiling'd for these — MMLU-Pro & GPQA are the live
discriminators in 2026**). Phone-runnable ≈ ≤4B at 4-bit; laptop (16–32GB) ≈ ≤8–14B.

| Model | Params | MMLU (note) | Release | Notes / source |
|---|---|---|---|---|
| **Phi-3-mini** | 3.8B | 69% | Apr 2024 | iPhone-runnable. arXiv:2404.14219 |
| **Phi-3-small / -medium** | 7B / 14B | 75% / 78% | Apr/May 2024 | Same report |
| **Llama-3.1-8B** | 8B | 73.0 (0-shot CoT) / 69.4 (5-shot) | Jul 2024 | meta-llama eval_details |
| **Llama-3.2-1B / -3B** | 1B / 3B | — / 63.4 (5-shot) | Sep 2024 | Edge/phone-targeted; 3B is a strong phone model |
| **Ministral 3B / 8B** | 3B / 8B | beats Gemma-2-2B/Llama-3.2-3B (3B); ≈Llama-3.1-8B (8B) per Mistral; indep. evals slightly lower | Oct 2024 | 128k ctx. deeplearning.ai/the-batch |
| **Phi-4** | ~14B | **84.8%** | Dec 12 2024 | Strongest small-ish reasoning model at launch |
| **Phi-4-mini** | 3.8B | **73%** | Feb 1 2025 | ½ memory, 2x speed vs Llama-3.1-8B; phone-class |
| **Gemma 3** | 1B/4B/12B/27B | 27B = 67.5 **MMLU-Pro** (≈ much higher raw MMLU); multimodal (4B+) | Mar 12 2025 | 27B Elo 1338 (> DeepSeek-V3 671B). arXiv:2503.19786 |
| **Qwen3** | 0.6B/1.7B/4B/8B/14B/32B + MoE 30B-A3B, 235B-A22B | **Qwen3-4B = 83.7 MMLU-Redux**; 8B > Llama-3.1-8B across the board | Apr 29 2025 | Dense+MoE; reasoning toggle. arXiv:2505.09388 |
| **SmolLM2** | 135M/360M/1.7B | (1.7B trained on 11T tokens) | late 2024/2025 | HF; extreme-edge tier |
| **SmolLM3** | 3B | **Global-MMLU 68.9** (> Llama-3.2-3B 66.5; ≈ Qwen3-4B 69.4) | Jul 2025 | 128k ctx, dual-mode reasoning, 6 langs. HF |

**Best ≤~8B in mid-2026:** **Qwen3-4B / Qwen3-8B** (and the 2507 refresh) are the
consensus front-runners — Qwen3-4B reportedly matches or beats much larger models on
fine-tuning benchmarks and posts ~84% MMLU-Redux. Phi-4-mini (3.8B, 73% MMLU) and SmolLM3
(3B) are close in the phone-runnable tier.

**Best phone-runnable (≤4B, 4-bit) in mid-2026:** **Qwen3-4B** or **Phi-4-mini 3.8B**,
with **Gemma 3 4B** and **Llama-3.2-3B** as multimodal/edge options.

**vs GPT-4 (Mar 2023, MMLU 86.4% 5-shot):** A 4B model in 2025–2026 (Qwen3-4B ~84% on
MMLU-Redux) is **at or near GPT-4's original MMLU**, and small models broadly **match or
exceed GPT-3.5 (70.0%)** — Phi-3-mini already claimed GPT-3.5 parity in Apr 2024. So a
phone-class model in 2026 ≈ the *frontier of early 2023*. That is the lag made concrete:
**~2–2.5 years from "GPT-4 at the frontier" to "GPT-4-class in your pocket,"** and for
capability-matched *open weights of any size* the lag is now **~3–4 months**.

**vs current frontier (2026, GPT-5.x / Claude Opus 4.x):** still a clear gap on hard evals
(GPQA, MMLU-Pro, agentic/long-horizon) — small local models are roughly "last year's
frontier," which is exactly the talk's thesis, not a contradiction of it.

---

## 6. Epoch AI & other gap analyses (consolidated)

- **Epoch — "Frontier AI can be run at home within a year or less"** (Aug 15 2025): RTX
  5090 (<$2,500) runs frontier-of-6–12-months-ago; per-benchmark lag 6.3–12.4 mo.
  <https://epoch.ai/data-insights/consumer-gpu-model-gap> — **best citation for the
  "hardware you own" lag.**
- **Epoch — "Open-weights vs closed-weights"** (Oct 30 2025): ECI capability lag **3.5
  months** (CI 1.1–5.3); DeepSeek-V2 caught GPT-4 in ~14 mo.
  <https://epoch.ai/data-insights/open-weights-vs-closed-weights-models>
- **Epoch — "Open–closed ECI gap"** (May 29 2026): **4 months** (≈8 ECI pts); slightly
  widened from 3 mo; "sometimes closes completely."
  <https://epoch.ai/data-insights/open-closed-eci-gap>
- **Epoch — "Open vs closed AI" blog** (Nov 4 2024): older framing, **~1 year (5–22 mo)**,
  benchmarks + training compute. <https://epoch.ai/blog/open-models-report>
- **Stanford HAI AI Index 2025** (Apr 2025): the 142x/540B claim; also "MMLU gaps shrank
  from double digits (2023) to near parity (2024)"; top-open vs top-closed gap on
  Chatbot Arena narrowed dramatically through 2024.
  <https://hai.stanford.edu/ai-index/2025-ai-index-report/technical-performance>
- **Tsinghua/OpenBMB Densing Law** (Dec 2024 / Nature 2025): density doubles ~3.3–3.5 mo;
  the cleanest *trend-based* (non-cherry-picked) statement of "the lag."

**Methodology caution for the chart:** Epoch's own lag number has ranged from ~1 year
(2024 method) to 3–4 months (2025–26 ECI). The headline "the lag is shrinking" is
defensible **as a multi-year arc (years → months)**; it is **not** defensible as a
clean month-over-month decline (the ECI gap ticked *up* 3→4 mo in early 2026). Frame it
as the arc, cite Epoch + Densing Law, and you're bulletproof.

---

## Flagged uncertainties / things I could NOT fully confirm

1. **Could not extract exact tables from the arXiv PDFs** (Chinchilla 2203.15556, PaLM
   2204.02311, JMLR PaLM) — they returned binary/encoded streams to the fetcher, and no
   local PDF tool was available. The MMLU numbers (Chinchilla 67.5–67.6, PaLM 69.3, Gopher
   60.0, GPT-3 43.9) are taken from the **U-PaLM EMNLP-2023 comparison table** and
   Wikipedia/Epoch, which are reliable secondary cross-checks but **one step removed from
   the primary tables.** Confidence: high, but flag if a number is challenged.
2. **Chinchilla 67.5 vs 67.6** — Wikipedia says 67.5%; multiple secondary cites of Table 6
   say 67.6%. Use "~67.6% (DeepMind reported ~7.6 pts above Gopher)" and you're safe
   either way.
3. **Gopher = exactly 60.0%** — whether this "clears" vs "meets" 60% is a definitional
   edge. Irrelevant to the verdict (Chinchilla settles it), but note it if you say
   "above 60%."
4. **AI Index exact page/figure number** — not pinned (PDF too large to parse, no local
   pdftotext). The **verbatim sentence is confirmed** via repeated retrievals of the
   Technical Performance chapter; it lives in Chapter 2. Cite the chapter URL.
5. **Densing Law doubling period: 3.3 vs 3.5 months** — both are correct for different
   windows/versions (3.3 = Dec-2024 preprint, Feb-2023→Aug-2024; 3.5 = Nature/extended,
   Feb-2023→Apr-2025). Pick one and name the window.
6. **2026 small-model MMLU numbers** are increasingly reported as MMLU-Pro / MMLU-Redux,
   not vanilla MMLU, because vanilla MMLU is saturated. Don't compare a 2026 MMLU-Pro
   score directly to PaLM's 2022 vanilla-MMLU 5-shot — different scale. Flagged in the
   table.

---

## Sources

- Stanford HAI, *2025 AI Index Report* — Technical Performance — <https://hai.stanford.edu/ai-index/2025-ai-index-report/technical-performance> · landing <https://hai.stanford.edu/ai-index/2025-ai-index-report> (Apr 2025)
- Hoffmann et al., "Training Compute-Optimal Large Language Models" (Chinchilla) — <https://arxiv.org/abs/2203.15556> (Mar 29 2022)
- Chowdhery et al., "PaLM: Scaling Language Modeling with Pathways" — <https://arxiv.org/abs/2204.02311> (Apr 7 2022); JMLR <https://www.jmlr.org/papers/volume25/23-0870/23-0870.pdf>
- Rae et al., "Scaling Language Models: Methods, Analysis & Insights from Training Gopher" — <https://arxiv.org/pdf/2112.11446> (Dec 8 2021)
- Tay et al., "Transcending Scaling Laws with 0.1% Extra Compute" (U-PaLM; canonical 5-shot comparison table) — <https://aclanthology.org/2023.emnlp-main.91.pdf>
- Wikipedia, "Chinchilla (language model)" — <https://en.wikipedia.org/wiki/Chinchilla_(language_model)>
- Microsoft, "Phi-3 Technical Report" — <https://arxiv.org/abs/2404.14219> (Apr 22 2024)
- Xiao et al., "Densing Law of LLMs" — <https://arxiv.org/abs/2412.04315> (Dec 2024); HTML <https://arxiv.org/html/2412.04315v1>; *Nature Machine Intelligence* (2025) <https://www.nature.com/articles/s42256-025-01137-0>; Tsinghua press <https://www.tsinghua.edu.cn/en/info/1245/14611.htm>
- Epoch AI — "Frontier AI can be run at home within a year or less" <https://epoch.ai/data-insights/consumer-gpu-model-gap> (Aug 15 2025)
- Epoch AI — "Open-weight models lag SOTA by ~3 months" <https://epoch.ai/data-insights/open-weights-vs-closed-weights-models> (Oct 30 2025)
- Epoch AI — "Open models lag SOTA by 4 months" <https://epoch.ai/data-insights/open-closed-eci-gap> (May 29 2026)
- Epoch AI — "Open vs. closed AI: how behind are open models?" <https://epoch.ai/blog/open-models-report> (Nov 4 2024)
- Epoch AI — Gopher model card <https://epoch.ai/models/gopher-280b>
- OpenAI, "GPT-4 Technical Report" — <https://arxiv.org/abs/2303.08774> (Mar 15 2023; MMLU 86.4% 5-shot)
- Qwen3 Technical Report — <https://arxiv.org/abs/2505.09388> (May 2025); InsiderLLM Qwen3 guide <https://insiderllm.com/guides/qwen3-complete-guide/>
- Gemma 3 Technical Report — <https://arxiv.org/abs/2503.19786> (Mar 12 2025)
- Phi-4 / Phi-4-mini — HF <https://huggingface.co/microsoft/phi-4>, <https://huggingface.co/microsoft/Phi-4-mini-instruct> (Dec 2024 / Feb 2025)
- SmolLM2 — <https://arxiv.org/pdf/2502.02737>; SmolLM3 — <https://huggingface.co/HuggingFaceTB/SmolLM3-3B> (Jul 2025)
- Ministral 3B/8B — <https://www.deeplearning.ai/the-batch/mistral-ai-unveils-ministral-3b-and-8b-models-outperforming-rivals-in-small-scale-ai> (Oct 2024)
- Llama 3.1 eval details — <https://github.com/meta-llama/llama-models/blob/main/models/llama3_1/eval_details.md>
- (Bonus, Stream E) EmbeddingGemma 308M on-device embedding model — <https://developers.googleblog.com/en/introducing-embeddinggemma/> (Sep 4 2025)
