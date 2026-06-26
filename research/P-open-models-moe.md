# Stream P — Open Models, DeepSeek & MoE (the Act-I "frontier's edge" beat)

**Owner:** Claude (research) · **Last updated:** 2026-06-02
**Scope:** The new Act-I beat — the evolution of OPEN models (esp. DeepSeek) and MoE,
and the claim that open models are "almost as much at the edge of the technology as the
American frontier models." Built to be *super data-backed* and *honest* — Dylan flagged
this claim "maybe isn't fully true," so this doc separates verified fact from hype and
keeps the capability-frontier and runs-on-your-device questions strictly apart.

**Builds on (does not repeat):** B-capability-density-lag (Densing Law, the lag defs),
C-local-inference-2026 (hardware, what fits in RAM), H-lag-chart (Epoch lag time series),
F-discourse (Lambert/Karpathy framing). **Read those for the lag mechanics; this doc owns
the open-vs-closed gap, the DeepSeek story, and the MoE architecture argument.**

**Convention:** every number carries a source + date. "Verified" = primary or near-primary
source. "Claim" = vendor/secondary assertion, not independently cross-checked. "Self-reported"
= the model maker's own benchmark table (treat with the usual skepticism).

---

## HONEST VERDICT (read this first)

**Yes — with one hard line drawn.** On raw capability, the best *open-weight* models sit
roughly **3–4 months behind the closed frontier** as of mid-2026 (Epoch's ECI), and that gap
"sometimes closes completely." That is genuinely "at the edge." DeepSeek is the proof: V2 (May
2024) reached GPT-4's capability ~14 months after GPT-4; R1 (Jan 2025) matched OpenAI's o1 and
triggered a real market panic (Nvidia −18%, ~$600B wiped in a day); and the line has continued
through V3.2 ("GPT-5-level," Dec 2025) and V4 (1M-context MoE, Apr 2026). **But "open is at the
edge" is a statement about open *weights*, not about *your laptop*.** The open models that
actually rival the frontier are giant sparse-MoE systems — DeepSeek-V3/V4 (671B–1.6T total),
Kimi K2 (1T total) — that need a multi-GPU server, not a MacBook. The honest nuance Dylan asked
for is real and important: per Epoch, the open–closed gap is small but **widened slightly in
2026** (≈3 mo → ≈4 mo; 7 → 8 ECI points) as GPT-5.x pulled ahead — so "open caught the frontier"
is a directional truth on a noisy line, not a clean monotonic convergence, and definitely not
"open passed closed." Claim the months-not-years gap; cite Epoch out loud; never let "open
reached the frontier" slide into "the frontier runs on your machine." Those are two different
talks, and conflating them is the one move that gets fact-checked on stage.

---

## 1. OPEN vs CLOSED frontier gap over time (the hard data)

### 1a. Epoch ECI — the rigorous, named metric (THE citation)

Epoch's **ECI (Epoch Capabilities Index)** is a composite over 40+ benchmarks (≥4 evals/model),
calibrated so **Claude 3.5 Sonnet = 130, GPT-5 = 150**; **+5 ECI ≈ a doubling of the METR task-time
horizon**. (Methodology: <https://epoch.ai/benchmarks/eci>.) The open-vs-closed "lag" = how long
after the closed frontier hits capability X does the best open-weight model (any size) hit X.

| Reading | Period | Avg lag | ECI gap | Source + date |
|---|---|---|---|---|
| ECI launch | Jan 2023 – Oct 2025 | **3.5 mo** (90% CI 1.1–5.3) | **7 pts** (CI 0–14) | <https://epoch.ai/data-insights/open-weights-vs-closed-weights-models> — Oct 30 2025 |
| **Updated (current)** | **Jan 1 – May 28 2026** | **~4 mo** (≈6 mo if open must strictly exceed) | **8 pts** (CI 7–11), "≈ GPT-5 vs GPT-5.5 gap" | <https://epoch.ai/data-insights/open-closed-eci-gap> — May 29 2026 |

- **The honest nuance Dylan wanted, verbatim from Epoch:** Oct 2025 → May 2026 the gap went from
  **~3 mo / 7 pts to ~4 mo / 8 pts — it WIDENED slightly.** Epoch: the gap "varies considerably
  over time, sometimes even closing completely." (Before o1-mini, **Llama-3.1-405B reached parity
  with Claude 3.5 Sonnet**.) So: **small gap, but not strictly shrinking — it ticked up in 2026.**
- **Worked example (verified):** **DeepSeek-V2 matched GPT-4's capability ~14 months later**, at
  ECI 125 vs GPT-4's 126 (Epoch, Oct 30 2025). This is the cleanest single "open caught the
  frontier" data point.
- **Caveat Epoch itself flags:** the current gap may be *overstated* because the newest open models
  (gpt-oss-120b, MiniMax-M2, and now Kimi K2.6 / DeepSeek-V4) "lack sufficient evaluations" but
  "likely improve on DeepSeek R1." So 4 months is, if anything, a conservative (wide) estimate.

### 1b. Older Epoch framing (pre-ECI) — for the multi-year arc

Epoch's 2024 report (<https://epoch.ai/blog/open-models-report>, Nov 4 2024), benchmarks + compute:
best open lagged best closed **5–22 months, central ~1 year**; **MMLU lag 25 mo** (widest, GPT-3 →
BLOOM-176B), **GPQA lag 5 mo** (narrowest, Claude 3 Opus → Llama-3.1-405B); **training-compute lag
~15 mo** (Llama-3.1-405B vs GPT-4 = 16 mo). Top-1 open and closed both grew ~**4.6×/yr** — the gap
has been "fairly stable for the past five years."

**The arc that survives scrutiny:** open-vs-closed has compressed from **~12 months (2024 methods)
to ~3–4 months (2025–26 ECI)** — *years → a quarter* — but it is **noisy and ticked UP in 2026**.
Frame it as the arc + the honest 2026 wobble, cite Epoch, and it's bulletproof.

### 1c. LMArena (Chatbot Arena) Elo — mid-2026 snapshot

Frontier Elo band sits **~1,450–1,561** (mid-2026). **GPT-5 ≈ 1,561** (highest); **Claude Opus
4.6 ≈ 1,504**; Gemini 3.1 Pro and Grok 4 in the same cluster — top ranks are within CI of each
other (a 10–30 Elo gap at the top is noise). **DeepSeek-V3.2 is in that frontier range** — an open
model inside the top Elo band. **🔄 Best *open-weight* model (late-June 2026): GLM-5.2 (Z.ai),
NOT Kimi K2.6** — see §3a/§4 update below. The open leader trails the closed #1 by a modest,
single-digit-percent Elo margin, not a chasm. (Source: arena.ai / LMArena leaderboard, accessed Jun 2026 — note the live table is
JS-rendered; Elo values are from leaderboard reporting, treat ±a few points.)
<https://arena.ai/leaderboard> · <https://huggingface.co/spaces/lmarena-ai/arena-leaderboard>

> **Honest caveat on Arena:** it measures *human preference on chat*, which compresses at the top
> and flatters open models (style ≠ hard capability). For the rigorous gap, lead with ECI; use Arena
> Elo as the "even on human preference, open is right there" supporting point, not the headline.

### 1d. Hard benchmarks (the discriminators now that MMLU is saturated)

MMLU is ceiling'd (~87–89% for both frontier and good open models — DeepSeek-V3 88.5 vs GPT-4o
88.7). The live separators are **MMLU-Pro, GPQA-Diamond, AIME, SWE-bench, LiveCodeBench**. Example
(DeepSeek-V3 technical report, Dec 2024 — open model *beating* the contemporaneous closed flagships
on these): **MMLU-Pro 75.9 vs GPT-4o 72.6 / Claude-3.5-Sonnet 73.3; GPQA-Diamond 59.1 vs 49.9 /
51.1; MATH-500 90.2 vs 74.6 / 73.8.** (arXiv:2412.19437.) These are self-reported but widely
reproduced; they're the concrete "open is at the edge" numbers.

---

## 2. DeepSeek trajectory (verified fact vs hype)

**One-line arc:** a quant fund's lab went from a Llama clone (Nov 2023) to **defining the open
frontier and rivaling GPT-5/Gemini-3** (Dec 2025–Apr 2026), and made *MoE + extreme training
efficiency* the story of the field.

| Model | Released | Total / Active params | What it matched | Notes / source |
|---|---|---|---|---|
| DeepSeek-LLM (7B/67B) | Nov 29 2023 | dense | — | ~Llama architecture; the starting point. (Wikipedia) |
| **DeepSeek-V2** | **May 2024** | **236B / 21B** | **GPT-4 (~14 mo later, ECI 125 vs 126)** | First w/ **MLA + DeepSeekMoE** (2 shared + 160 routed experts); 128K ctx. **Triggered China's LLM price war** — API ~$0.14/M input, ≈ GPT-4o-mini. arXiv:2405.04434; Epoch |
| DeepSeek-V2-Lite | May 2024 | 15.7B / 2.4B | — | Research-scale MoE |
| DeepSeek-V2.5 | Sep 2024 | (236B/21B) | — | Merged V2-Chat + Coder-V2 |
| DeepSeek-R1-Lite-Preview | Nov 20 2024 | — | (o1-preview-ish) | First reasoning preview |
| **DeepSeek-V3** | **Dec 2024** | **671B / 37B** | **GPT-4o / Claude-3.5-Sonnet** (beats both on MMLU-Pro, GPQA, MATH — §1d) | 14.8T tokens; multi-token prediction; MIT license. **$5.576M pretraining** claim (see §2a). arXiv:2412.19437 |
| DeepSeek-V3-0324 | Mar 24 2025 | 671B / 37B | (↑ over V3) | MIT-licensed refresh |
| **DeepSeek-R1** | **Jan 20 2025** | (671B/37B MoE base) | **OpenAI o1** (on AIME/MATH-500/SWE-bench; o1 wins 6/11 quoted benchmarks — a near-tie) | **THE "Sputnik moment."** MIT license; open reasoning traces. AIME'24 79.8, MATH-500 97.3, Codeforces 96.3 pctile (self-reported). arXiv + Epoch |
| DeepSeek-R1-0528 | May 28 2025 | (671B/37B) | (↑ reasoning) | R1 update; the un-shipped "R2" became this |
| DeepSeek-V3.1 | Aug 21 2025 | (671B/37B) | hybrid | One model, **thinking + non-thinking** toggle |
| DeepSeek-V3.1-Terminus | Sep 22 2025 | (671B/37B) | — | Fixes language-mixing |
| **DeepSeek-V3.2** | **Dec 1 2025** | (671B/37B class) | **"GPT-5-level"** (general) | **DSA (DeepSeek Sparse Attention)**; thinking-in-tool-use. arXiv:2512.02556 ("Pushing the Frontier of Open LLMs") |
| **DeepSeek-V3.2-Speciale** | **Dec 1 2025** | (same) | **"rivals Gemini-3.0-Pro"**; **gold in IMO, CMO, ICPC World Finals & IOI 2025** | API-only reasoning variant. Self-reported; competition-gold claims are striking but vendor-stated — flag |
| **DeepSeek-V4-Flash** | **Apr 24 2026** | **284B / 13B** | reasoning ≈ V4-Pro | **1M context** default; token-wise compression + DSA. api-docs news260424 |
| **DeepSeek-V4-Pro** | **Apr 24 2026** | **1.6T / 49B** | **"rivals top closed-source"; trails only Gemini-3.1-Pro on world knowledge** | 1M ctx; at 1M tokens uses only ~27% of V3.2's FLOPs & ~10% of its KV cache. Open weights on HF. Preview. api-docs news260424 |

### 2a. The "$5.6M" cost claim — VERIFIED NUMBER, MISLEADING HEADLINE (be careful)

- **Verified:** DeepSeek-V3's technical report states the **final pretraining run cost ~$5.576M**
  = **2.788M H800 GPU-hours** (2,048 H800s, <2 months, 14.8T tokens, assumed $2/GPU-hr).
  arXiv:2412.19437. For contrast, Meta's Llama-3-405B used **30.8M GPU-hours** (>16K-GPU cluster) —
  DeepSeek did it with **~1/10th the training compute**. *That* efficiency is the real, defensible
  story.
- **The hype trap (do NOT repeat un-caveated):** the $5.6M is **pretraining compute only**. It
  explicitly **excludes** prior R&D, architecture/data ablations, R1-Lite synthetic-data runs,
  cluster capex, electricity, and salaries. **Nathan Lambert (Interconnects) estimates DeepSeek's
  true annual operating cost at "closer to $500M, or even $1B+,"** with ablations alone "2–4× the
  reported" compute and a **20K–50K A100-equivalent GPU fleet (>$1B capex)**.
  <https://www.interconnects.ai/p/deepseek-v3-and-the-actual-cost-of>
- **Honest stage line:** "DeepSeek trained a GPT-4o-class model on ~1/10th the training compute of
  Llama-3 — about $6M for the final run." TRUE. **Do not say "they built a frontier model for $6M"**
  — that's the version a knowledgeable audience will (correctly) shred. The *marginal* run was cheap;
  the *enterprise* was not.

### 2b. The "Sputnik moment" — real event, calibrate the language

- **Verified market event:** R1's late-Jan-2025 virality (DeepSeek hit #1 free app on US iOS) →
  **Jan 27 2025, Nvidia −18% in a day, ~$600B market-cap wiped — largest single-company one-day
  loss in US history.** (Wikipedia; widely reported.) Marc Andreessen called R1 "AI's Sputnik
  moment."
- **Honest calibration:** "Sputnik moment" is *someone's framing*, and it's contested (cost claims
  oversold, distillation-from-frontier debated). What's *not* contested: an **open-weight, MIT-licensed**
  Chinese model matched the closed reasoning frontier (o1) and rattled markets. Attribute the phrase
  ("Andreessen called it…"), state the verified −18%/$600B fact, and you're safe.

---

## 3. MoE — why sparse activation is what brings the frontier toward the edge

**The mechanism (state it simply):** a Mixture-of-Experts model has huge *total* capacity (many
expert FFNs) but a router fires only a few experts per token, so **active** params — what you pay for
per token in compute and memory bandwidth — are a small fraction of total. Big brain, cheap-per-token
thinking. This is *the* architectural reason near-frontier open quality is even *thinkable* on
non-hyperscaler hardware: a 671B model that only ever does 37B-worth of math per token.

**Mixtral mainstreamed it (Dec 2023):** Mixtral-8x7B = **47B total / 13B active** (2 of 8 experts/
token), matched Llama-2-70B & GPT-3.5; Mixtral-8x22B = **141B / 39B active**. "MoE can match models
~5× larger at a fraction of the per-token compute." arXiv:2401.04088; mistral.ai.

### 3a. The model table (total/active + what runs them) — verified params

| Model | Total / Active | Released | Key benchmark vs frontier | Runnable on? |
|---|---|---|---|---|
| **Mixtral-8x7B** | **47B / 13B** | Dec 2023 | ≈ Llama-2-70B / GPT-3.5 | **Single high-RAM machine** (≈28GB Q4; 64GB Mac / 2×24GB GPU comfortable) |
| **Mixtral-8x22B** | **141B / 39B** | Apr 2024 | best open-weight at launch | **Multi-GPU / 128GB Mac** (≈80GB Q4) |
| **DeepSeek-V2** | **236B / 21B** | May 2024 | GPT-4-class (~14 mo lag) | **Multi-GPU server** (≈130GB+ Q4) |
| **DeepSeek-V3 / V3.2** | **671B / 37B** | Dec 2024 / Dec 2025 | GPT-4o → "GPT-5-level" | **Multi-GPU rig only** (~350–400GB Q4; NOT a laptop) |
| **Llama-4 Scout** | **109B / 17B** (16 experts) | Apr 5 2025 | > Gemma-3 / Gemini-2.0-Flash-Lite | **Single 128GB Mac** (≈45–50GB Q4, ~32 tok/s on M5 Max) |
| **Llama-4 Maverick** | **400B / 17B** (128 experts) | Apr 5 2025 | beats GPT-4o & Gemini-2.0-Flash; ≈ DeepSeek-V3 on reason/code | **128GB Mac, slowly** (~85–90GB Q4, ~15–20 tok/s) — fits b/c only 17B active |
| **Llama-4 Behemoth** | **~2T / 288B** (16 experts) | (in training) | Meta: > GPT-4.5 / Claude-3.7 / Gemini-2.0-Pro on STEM | **Datacenter only** |
| **Qwen3-235B-A22B** | **235B / 22B** (128 experts) | Apr 29 2025 | most-intelligent *open* on AA Index at launch (62); beats DeepSeek-V3-Base & Maverick on 14/15 | **128GB Mac, slow** (~5.5 tok/s Q4) / multi-GPU |
| **Qwen3-30B-A3B** | **30B / 3B** | Apr 29 2025 | strong mid-tier reasoning | **Single 24–32GB machine** (~20GB Q4, 35–55 tok/s) — sweet spot |
| **gpt-oss-120b** | **117B / ~5.1B** (4 of 128 experts) | Aug 5 2025 | GPQA-D 80.1; OpenAI's first open weights since GPT-2 | **Single 80GB GPU / 128GB Mac** (≈63GB; very low active params = fast) |
| **gpt-oss-20b** | **21B / ~3.6B** (4 of 32) | Aug 5 2025 | GPQA-D 71.5; ≈ o1-mini/Claude-3.5-Sonnet (11–13 mo lag, Epoch) | **Single consumer GPU / ≤16GB** — true single-device proof point |
| **Kimi K2 / K2.6** | **1T / 32B** (8 of 384 + 1 shared) | Jul 2025 / Apr 2026 | **best open-weight on LMArena mid-2026**; agentic ≈/> frontier (self-reported) | **Multi-GPU server** (ships INT4; ~0.5–0.6TB even at INT4) |
| **DeepSeek-V4-Pro** | **1.6T / 49B** | Apr 24 2026 | rivals top closed; trails only Gemini-3.1-Pro on world knowledge | **Datacenter / large multi-GPU** |
| **DeepSeek-V4-Flash** | **284B / 13B** | Apr 24 2026 | reasoning ≈ V4-Pro | **Multi-GPU; not a laptop**, but 13B active = cheap per token |
| **🔄 GLM-5.2** (Z.ai/Zhipu) | **744B / 40B** (256 experts, 8 active; "744B-A40B", HF widget ~753B) | **Jun 16 2026** | **new #1 OPEN** (AA Index 51, #6 overall; LMArena text ~1470); beats GPT-5.5 on a few coding benches (SWE-bench Pro 62.1), trails Opus 4.8 broadly | **Datacenter / multi-GPU** (~744 GB FP8, ~370–400 GB Q4) — **NOT a 128 GB Mac.** MIT, 1M ctx |

*(Quant/RAM fit & tok/s cross-referenced with C-local-inference-2026; "runnable on" assumes 4-bit.)*

### 3b. The pattern that matters for the talk

- **Low active-param MoE is the bridge.** gpt-oss-120b (117B total but **~5.1B active**) and
  Qwen3-30B-A3B (**3B active**) deliver way above their active-param weight on a *single* machine,
  because compute/bandwidth scale with *active*, not total. This is the architectural "why" behind
  Densing Law / the lag — MoE is a big lever on capability-per-active-param.
- **But total params still gate memory.** You must *hold all experts in RAM/VRAM* even though you
  only fire a few. So DeepSeek-V3 (671B) and Kimi K2 (1T) are "cheap to run *if* you can afford to
  load them" — which on consumer kit you mostly can't. **MoE shrinks the compute bill, not the
  memory bill.** That's the crux of the §4 distinction.

---

## 4. THE CRUCIAL DISTINCTION (get this exactly right)

Two different questions, two different answers. **Do not conflate them.**

### (a) Best *near-frontier OPEN* model, mid-2026 — multi-GPU
**🔄 As of late June 2026 the open #1 is GLM-5.2 (Z.ai, 744B/40B, MIT, Jun 16 2026)** — #1 open on
the AA Intelligence Index (51) and LMArena text (~1470), displacing Kimi K2.6. **DeepSeek-V4-Pro
(1.6T/49B, Apr 2026)** and **Kimi K2.6 (1T/32B)** remain in the brushing-the-frontier cluster (V4-Pro
"trails only Gemini-3.1-Pro on world knowledge"). DeepSeek-V3.2 ("GPT-5-level," Dec 2025) sits in the
frontier Elo band. **All need a multi-GPU server** (hundreds of GB even quantized — GLM-5.2 is ~744 GB
FP8 / ~370–400 GB Q4). Capability gap to closed #1: **~4 months / 8 ECI points** (Epoch, May 2026;
GLM-5.2 itself not yet ECI-scored). **This is what "open is at the edge" means — and it requires a rig.**

### (b) Best near-frontier model that runs on ONE consumer machine, mid-2026
Two tiers (from C-local-inference-2026):
- **128GB Mac (≈$3,600 M5 Max):** **Llama-4 Maverick** (400B/**17B active**, ~85GB Q4, 15–20 tok/s)
  or **gpt-oss-120b** — roughly **Claude-3.5-Sonnet / GPT-4o-class (2024 frontier)**. The big-MoE-on-
  one-box answer, viable *only because active params are tiny*.
- **Single consumer GPU / ≤16–32GB (RTX 5090, $2.5k):** **gpt-oss-20b** (≈ o1-mini / Claude-3.5-
  Sonnet, ~11–13 mo behind frontier per Epoch) or **Qwen3-30B-A3B** — the honest "runs on hardware
  you own" proof points.

**The crisp version for the talk:**
> "The best *open* model is within a few months of the frontier — but it's a 1.6-trillion-parameter
> server. The best model that runs on the laptop in front of you is about *last year's* frontier.
> Open caught the frontier; your hardware caught **last year's** frontier. Both are true; they're
> not the same sentence."

**What makes the laptop version possible is the same thing that makes the open frontier possible —
sparse MoE.** That's the unifying point: MoE is why a 400B model fits on a Mac *and* why open quality
scaled so fast. But total-param memory is why the very top open models still live in a datacenter.

---

## 5. "American frontier vs open/Chinese models" — capability + data, brief & neutral

- **Capability framing (the only one for the talk):** the closed frontier is currently US labs
  (OpenAI GPT-5.x, Anthropic Claude Opus 4.x, Google Gemini 3.x, xAI Grok 4). The **open frontier is
  now overwhelmingly Chinese** — **DeepSeek, Qwen (Alibaba), Kimi (Moonshot), GLM (Zhipu), MiniMax**.
  Nathan Lambert: 2025 was a **"Cambrian explosion"** of open weights, and **DeepSeek R1 + Qwen 3
  made Chinese open models household names**; he argues closed-lab "recursive self-improvement gives
  an unassailable advantage" claims are "overblown," and notes it's "surprising the top closed models
  did not show a growing capability margin over open." (F-discourse; interconnects.ai.)
- **Neutral geopolitical note (one sentence max on stage):** the open frontier being Chinese-led is a
  notable shift, but the talk's point is *architecture + efficiency + licensing* (MIT/Apache open
  weights you can run yourself), **not** national-security commentary. Keep it about who's at the
  capability edge and how cheaply, not politics.
- **Don't editorialize** on export controls / chip bans / data-provenance — it's a rabbit hole that
  adds fact-check surface and distracts from "the frontier is coming home."

---

## What NOT to claim (the fragile-but-flashy traps)

1. **"Open models have *caught* / *passed* the closed frontier."** No — **~4 months / 8 ECI points
   behind in mid-2026, and the gap WIDENED slightly this year** (Epoch). Say "within a few months,"
   "at the edge," "near-frontier." Never "caught up" flat, never "ahead."
2. **"DeepSeek built a frontier model for $6M."** The $5.576M is **final-pretraining compute only**;
   true spend is **$500M–$1B+/yr** (Lambert). Say "~1/10th Llama-3's *training compute*."
3. **"This open model runs on your laptop"** about DeepSeek-V3/V4, Kimi K2, Qwen3-235B, or even
   Maverick-at-speed. The near-frontier open models are **multi-GPU**. Single-device honest picks:
   **gpt-oss-20b, Qwen3-30B-A3B** (GPU/small Mac); **Maverick / gpt-oss-120b** (128GB Mac, ~last
   year's frontier). **MoE cuts the *compute* bill, not the *memory* bill** — you still must load all
   experts.
4. **"Maverick activates ~85B params."** **WRONG — and it's in the brief and in C-local-inference.**
   Meta's spec is **400B total / 17B active / 128 experts** (ai.meta.com/blog/llama-4 + 2 independent
   confirms). The "~85B" figure is an error; Maverick fits on a Mac *because* active is only 17B.
   **(Flag to fix in C-doc tables.)**
5. **DeepSeek-V3.2-Speciale "IMO/IOI/ICPC gold" & V4 "rivals Gemini-3.1."** **Self-reported, very
   recent, thin third-party eval** (Epoch flags exactly these as under-evaluated). Use as "the open
   frontier is now claiming competition-gold reasoning" with an explicit "self-reported" hedge — do
   not state as established fact.
6. **"Sputnik moment" as your own characterization.** Attribute it (Andreessen) and anchor it to the
   verified **−18% / $600B / Jan 27 2025** Nvidia fact; the label itself is contested.

---

## The 3–4 best citable stats for a 60–90s data-backed Act-I beat

1. **"Open-weight models now trail the closed frontier by about four months — a year ago that gap was
   measured in years."** — *Epoch AI, ECI, May 29 2026 (was ~3 mo Oct 2025; honest note: it ticked
   UP from 3→4 mo this year).* The rigorous, named-metric anchor.
2. **"DeepSeek-V2 reached GPT-4's capability roughly 14 months after GPT-4 shipped — as open weights
   anyone could download."** — *Epoch AI, Oct 30 2025 (ECI 125 vs 126).* The cleanest single
   "open caught the frontier" data point.
3. **"DeepSeek-V3 hit GPT-4o-class quality on ~one-tenth of Llama-3's training compute — about $6M for
   the final run."** — *DeepSeek-V3 tech report, arXiv:2412.19437, Dec 2024* (vs Meta's 30.8M GPU-hrs).
   The efficiency shock. (Pair with: "their *real* annual spend is ~$500M–$1B+ — Lambert" so it can't
   be torn down.)
4. **(The MoE punchline)** **"The open model rivaling the frontier — DeepSeek-V4 — is 1.6 trillion
   parameters but only fires 49 billion per token. That sparse trick is why a 400-billion-param model
   like Llama-4 even fits on a $3,600 laptop."** — *DeepSeek api-docs (Apr 24 2026); Meta Llama-4 blog
   (Apr 2025).* Bridges "open frontier" to "the edge."

**Honesty beat to include (don't skip):** "Best *open* model? Within months of the frontier — on a
multi-GPU server. Best model on the laptop in front of you? About *last year's* frontier. Same
engine — sparse MoE — drives both; they're just not the same sentence."

---

## Flagged uncertainties / could-not-fully-confirm

1. **DeepSeek-V4 params (1.6T/49B Pro; 284B/13B Flash) and V3.2-Speciale competition-gold claims** are
   from DeepSeek's own API docs / very recent (Dec 2025–Apr 2026) — **minimal independent eval**.
   Epoch explicitly notes the newest open models are under-evaluated. Treat as vendor-stated.
2. **Exact mid-2026 LMArena Elo values and the precise open-vs-closed Elo gap** — the live leaderboard
   is JS-rendered (WebFetch couldn't read the table); values (GPT-5 ~1561, Opus 4.6 ~1504, frontier
   band 1,450–1,561, Kimi K2.6 = top open) are from leaderboard *reporting*, not a direct table scrape.
   Confidence: directional. If you put a specific Elo gap on a slide, re-pull the live table first.
3. **gpt-oss active-param figures (~5.1B / ~3.6B)** are community-derived from the architecture (4
   experts/token), consistent with OpenAI's model card framing but not a single headline OpenAI number.
4. **Qwen3-235B "AA Index 62 = most intelligent open at launch"** was true *at launch* (Apr–May 2025);
   superseded since by DeepSeek-V3.2/V4 and Kimi K2.6. Use it as a 2025 datapoint, not the 2026 leader.
5. **Maverick "~85B active" appears in this project's own brief and C-local-inference** — I'm treating
   it as an error vs Meta's official 17B-active spec. If Dylan has a source for 85B, reconcile; I
   could not find one and three sources say 17B.

---

## Sources

**Epoch (open-vs-closed / lag):**
- ECI open–closed gap (4 mo, 8 pts; widened from 3) — <https://epoch.ai/data-insights/open-closed-eci-gap> (May 29 2026)
- ECI launch / DeepSeek-V2 ~14mo example (3.5 mo, 7 pts) — <https://epoch.ai/data-insights/open-weights-vs-closed-weights-models> (Oct 30 2025)
- ECI methodology — <https://epoch.ai/benchmarks/eci>
- 2024 open-models report (5–22 mo) — <https://epoch.ai/blog/open-models-report> (Nov 4 2024)

**DeepSeek (primary + analysis):**
- DeepSeek-V3 Technical Report (671B/37B; $5.576M; benchmarks vs GPT-4o/Claude) — <https://arxiv.org/abs/2412.19437> (Dec 2024)
- DeepSeek-V2 (236B/21B; MLA+MoE; price war) — <https://arxiv.org/pdf/2405.04434> (May 2024)
- DeepSeek-V3.2 ("Pushing the Frontier of Open LLMs"; DSA) — <https://arxiv.org/pdf/2512.02556> (Dec 2025); release news — <https://api-docs.deepseek.com/news/news251201>
- DeepSeek-V4 preview (V4-Pro 1.6T/49B; V4-Flash 284B/13B; 1M ctx; DSA) — <https://api-docs.deepseek.com/news/news260424> (Apr 24 2026)
- DeepSeek timeline / Sputnik / Nvidia −18%/$600B — <https://en.wikipedia.org/wiki/DeepSeek>
- Lambert, "DeepSeek V3 and the actual cost of frontier AI" (true cost ~$500M–$1B+) — <https://www.interconnects.ai/p/deepseek-v3-and-the-actual-cost-of>
- R1 "Sputnik moment" / o1 parity — FDD <https://www.fdd.org/analysis/policy_briefs/2025/01/30/ais-sputnik-moment-chinese-ai-model-deepseek-r1-reportedly-surpasses-leading-u-s-ai-models/>; TechCrunch <https://techcrunch.com/2025/01/27/deepseek-claims-its-reasoning-model-beats-openais-o1-on-certain-benchmarks/>; Epoch "What went into training DeepSeek-R1" <https://epochai.substack.com/p/what-went-into-training-deepseek>

**MoE models (primary):**
- Mixtral of Experts (8x7B 47B/13B; 8x22B 141B/39B) — <https://arxiv.org/abs/2401.04088>; <https://mistral.ai/news/mixtral-8x22b/>
- Llama 4 (Scout 109B/17B; Maverick 400B/17B/128 experts; Behemoth ~2T/288B) — <https://ai.meta.com/blog/llama-4-multimodal-intelligence/> (Apr 5 2025)
- Qwen3 (235B/22B & 30B/3B; 128 experts) — <https://qwenlm.github.io/blog/qwen3/>; report <https://arxiv.org/abs/2505.09388> (Apr 2025); AA Index 62 — <https://x.com/ArtificialAnlys/status/1922317655643717887>
- gpt-oss-120b/20b (117B/~5.1B; 21B/~3.6B; GPQA 80.1/71.5) — OpenAI model card <https://cdn.openai.com/pdf/419b6906-9da6-406c-a19d-1bb078ac7637/oai_gpt-oss_model_card.pdf> (Aug 5 2025)
- Kimi K2 / K2.6 (1T/32B; 384 experts) — <https://moonshotai.github.io/Kimi-K2/> (Jul 2025); HPCwire <https://www.hpcwire.com/2025/07/16/chinas-moonshot-ai-releases-trillion-parameter-model-kimi-k2/>; Simon Willison K2-Thinking <https://simonwillison.net/2025/Nov/6/kimi-k2-thinking/>

**Arena / leaderboards (mid-2026, directional):**
- LMArena — <https://arena.ai/leaderboard> · <https://huggingface.co/spaces/lmarena-ai/arena-leaderboard>

**Discourse (open-frontier framing):** Lambert, "State of Open Models 2025" / "My bets on open models, mid-2026" — see F-discourse-thought-leaders.md for full cites.
