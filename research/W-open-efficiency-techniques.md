# Stream W — Open-Ecosystem Efficiency & Edge Techniques (the "technique layer")

**Owner:** Claude (research) · **Created:** 2026-06-26 (Dylan asked: we credit open models as "behind ~4 months" but never credit the *technical* advances they're driving).
**Scope:** The architecture / efficiency / runtime techniques — especially open-led ones — that bring near-frontier capability onto hardware you own. Fills the gap between `C-local-inference-2026.md` (hardware) and `P-open-models-moe.md` (the open-vs-closed capability gap): this doc owns the **techniques**. Claims tagged ✅ verified/peer-reviewed · 🟡 vendor/self-reported · 🔴 thin/hype.

---

## HONEST VERDICT (read first)

Open-weight models are **not technically ahead** of the frontier labs on raw capability — they trail ~4 months (Epoch ECI; gap *widened* into 2026). Do NOT say "open is ahead." What the open ecosystem genuinely leads is **efficiency in public**, in two distinct ways, and the split is clean:

1. **It pioneers specific efficiency techniques** — Multi-head Latent Attention (MLA) and GRPO appeared in *open papers first*, with no evidence a closed lab had them earlier.
2. **It publishes/reproduces/democratizes the frontier's best ideas — the ones closed labs hide.** The cleanest proof: **OpenAI deliberately hid o1's raw reasoning** (stated reason: so others couldn't train against it, Sep 12 2025[sic 2024]); **DeepSeek-R1 published the entire recipe + open weights ~4 months later** (Jan 20 2025).

**Defensible stage line:** *"Open isn't ahead of the frontier. It's the force that pries the frontier open — pioneering the efficiency tricks, and publishing the recipes the closed labs keep secret — until the frontier's best ideas get small enough to come home."* And the provenance hedge: *"The open community didn't invent quantization or speculative decoding — universities and the big labs did. What it did was ship them to your hardware the week the paper dropped."*

---

## Dylan's three seeds — verdict

- **DeepSeek MoE → ✅ on-thesis, use it (already in the talk).** Lineage stronger than MoE alone (see table).
- **arXiv 2602.21548 "DualPath" → ❌ CUT.** A *datacenter* disaggregated-serving paper (RDMA, NICs, multi-engine cluster) — makes big-iron inference cheaper, does nothing for "runs on your hardware." 🟡 fresh DeepSeek+PKU+Tsinghua preprint, self-reported 1.87×–1.96× serving throughput. Off-thesis.
- **github.com/RecursiveMAS/RecursiveMAS → ❌ CUT (or "exploring" only).** Recursive multi-agent framework (latent-state passing). Credible authors (UIUC/Stanford/NVIDIA/MIT), MIT license, but 🔴 ~2-month-old preprint (arXiv 2604.25917, Apr 28 2026), ~813★, 3 contributors, not peer-reviewed, round-number claims (+8.3%, 2.4×, 75% token cut) with only PR-flavored coverage. Agent orchestration, not edge efficiency. Do NOT put its numbers on a main stage.

---

## The genuinely strong, on-thesis material

### Architecture — DeepSeek lineage (mostly self-reported tech reports, but heavily reproduced/adopted)
| Technique | What it does | Why it matters for edge | Source + date | Cred |
|---|---|---|---|---|
| **DeepSeekMoE** (fine-grained + shared experts) | Many small experts + a few always-on shared ones | Matched LLaMA2-7B at **~40% of FLOPs** | arXiv 2401.06066 (Jan 2024), **ACL 2024** | ✅ peer-reviewed |
| **Multi-head Latent Attention (MLA)** | Compresses KV-cache into a low-rank latent | Slashes the #1 inference-memory bottleneck → big models on less VRAM. **Genuinely open-pioneered.** | DeepSeek-V2, arXiv 2405.04434 (May 2024) | 🟡 (widely reproduced) |
| **GRPO** | RL without a critic network; group-normalized rewards | Cheap reasoning post-training; **open recipe the closed labs adopted** | DeepSeekMath, arXiv 2402.03300 (Feb 2024) | 🟡 (now industry-standard) |
| **DeepSeek Sparse Attention (DSA)** | Lightning indexer selects tokens to attend to | Cuts long-context compute; >50% API price cut at parity | DeepSeek-V3.2-Exp (Sep 29 2025) | 🟡 |
| **FP8 training** | 8-bit training w/ fine-grained scaling | ~2× cheaper training; V3 ≈ 2.79M H800-hrs | DeepSeek-V3, arXiv 2412.19437 (Dec 2024) | 🟡 |

### Capability-on-edge — distillation & quantization (the spine of "fits on your machine")
- **R1 reasoning distillation** ✅ — 800K R1 traces fine-tuned into small open models. **R1-Distill-Qwen-32B: AIME'24 72.6, MATH-500 94.3** (beats GPT-4o/Claude-3.5-Sonnet on reasoning); a 32B reasoning model runs on a 24–36GB Mac. DeepSeek's own finding: distillation > RL-from-scratch for small models. (DeepSeek-R1, Jan 2025; community-reproduced: HF open-r1.)
- **Open reasoning datasets** ✅ — purely open-led; frontier labs don't publish these. **OpenThoughts3-1.2M** (ICLR 2026), OpenR1-Math-220k. (arXiv 2506.04178.)
- **Unsloth dynamic quantization** 🟡 — per-layer mixed bit-width (keep ~12% high-precision, crush ~88% to 1.58-bit). **DeepSeek-R1 671B → 131GB (−80%)**; 3-bit V3.1 GGUF scored 75.6 on Aider Polyglot. **Strongly open-led** (small open team). (unsloth.ai, Jan 27 2025.)
- **QAT (quantization-aware training)** ✅/🟡 — Google Gemma 3/4 QAT cut VRAM ~72% at near-original quality → puts Gemma-4 on a 16GB laptop. Frontier-led, openly released; Unsloth shipped the first local GGUF.
- **BitNet / 1.58-bit ternary** 🟡 — Microsoft Research, MIT-licensed (bitnet.cpp). 100B ternary on a CPU at 5–7 tok/s *claimed*; the strong native-ternary models don't exist yet. **Use as trajectory, not "download today."**

### Runtimes (open-led; what actually runs it on your metal)
- **llama.cpp + GGUF** ✅ (purely open-led, ggml-org) — gpt-oss-120b (MXFP4 ~4.25 bits) on a single 16GB GPU + CPU offload at 25+ tok/s; 2026 MoE expert-paging from SSD is PoC-stage (flag as emerging).
- **exo** 🟡 (open-led) — distributes a model across the Macs you own. **DeepSeek-V3 671B at 5.37 tok/s on 8× M4 Pro Mac Minis.** The most vivid "frontier on hardware you own" demo; numbers self-reported.
- **MLX** (Apple + community, ~4,800 converted models); **ExecuTorch** (Meta, on-device → phones/glasses).

### Inference acceleration (speed, supporting cast — academic-led, open-operationalized)
- **Speculative decoding** (EAGLE-3 NeurIPS 2025, Medusa): 2–3× lossless decode. **KV-cache compression** (KVQuant/H2O ✅; Google TurboQuant 🔴 — fails independent eval at 3-bit). **AWQ/GPTQ** ✅ (MIT Han Lab / IST Austria) — the foundational 4-bit methods; lineage, not headline.

---

## The o1-hidden vs R1-open contrast (the talk's clippable fact)
- **OpenAI o1 (Sep 12 2024)** deliberately hid raw chain-of-thought; stated rationale = avoid others training against their reasoning work. (Simon Willison, Sep 12 2024; OpenAI "Learning to reason with LLMs.") ✅
- **DeepSeek-R1 (Jan 20 2025, MIT)** published full `<think>` traces + the RL recipe + open weights — first open model to match o1-class reasoning. ✅
- ~4-month gap. This is the verified, on-stage, clippable proof that "the frontier's best ideas get out."

---

## Folded into the talk (2026-06-26)
The Act I DeepSeek beat now extends with the o1-hidden/R1-open contrast: *"…they published how. OpenAI had hidden the way o1 reasons, on purpose, so no one could learn from it. DeepSeek gave the whole recipe away. … the frontier's best ideas don't stay locked in a lab. They get out, they get reproduced, and they get small enough to come home."* Funded by cutting the densing-law line. **Deliberately NOT a technique tour** (a list of MLA/quant/distillation/runtimes reads as a lecture and kills momentum). Logged in ledger C20.

⚠️ **Stage pins:** verify the o1 hidden-CoT rationale wording (Willison/OpenAI); never claim "open is ahead of the frontier" (it trails ~4 mo); never claim the open community *invented* quantization/speculative decoding (it shipped them); MLA + GRPO are the safe "open genuinely pioneered" examples.

---

## Sources
- Epoch open-vs-closed ECI gap (~4 mo) — epoch.ai/data-insights/open-closed-eci-gap
- DeepSeekMoE arXiv 2401.06066 (ACL 2024) · DeepSeek-V2/MLA 2405.04434 · DeepSeekMath/GRPO 2402.03300 · DeepSeek-V3/FP8 2412.19437 · DeepSeek-V3.2-Exp/DSA (Sep 2025)
- DeepSeek-R1 + distills (Jan 2025); HF open-r1; OpenThoughts arXiv 2506.04178 (ICLR 2026)
- Unsloth dynamic quant — unsloth.ai/blog/deepseekr1-dynamic (Jan 27 2025); Gemma QAT — developers.googleblog.com; BitNet — github.com/microsoft/BitNet
- llama.cpp gpt-oss — github.com/ggml-org/llama.cpp/discussions/15396; exo — exolabs.net; MLX — machinelearning.apple.com; ExecuTorch — github.com/pytorch/executorch
- EAGLE-3 arXiv 2503.01840; Medusa 2401.10774; AWQ 2306.00978 (MLSys 2024); KVQuant 2401.18079
- o1 hidden CoT — simonwillison.net/2024/Sep/12/openai-o1/
- Off-thesis seeds: DualPath arXiv 2602.21548; RecursiveMAS arXiv 2604.25917 / github.com/RecursiveMAS/RecursiveMAS
