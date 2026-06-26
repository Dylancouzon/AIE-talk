# Local Inference Reality — Mid-2026
*Stream C: Hardware & inference landscape for "The Frontier Is Coming Home"*
*Researched: 2026-06-02 | All prices USD | Flag: RUMORED = not yet shipping/confirmed*

---

## 1. Apple Silicon: What's Shipping Mid-2026

### M5 Chip Family — Confirmed Shipping

Apple shipped M5 MacBook Pro on **March 11, 2026** (pre-orders opened March 4). M5 MacBook Air shipped earlier in early 2026. M5 Mac Mini and M5 Mac Studio are **not yet shipping** as of June 2026 (see below).

**M5 chip specs (base):**
- 10-core CPU, enhanced GPU with Neural Accelerator
- Up to 32 GB unified memory, 153.6 GB/s memory bandwidth
- 16-core Neural Engine

**M5 Pro:**
- 15–18-core CPU, 16–20-core GPU
- Up to 64 GB unified memory, **307 GB/s** memory bandwidth
- 16-core Neural Engine

**M5 Max:**
- 18-core CPU, 32–40-core GPU
- Up to 128 GB unified memory, **460–614 GB/s** memory bandwidth (40-core GPU config)
- 16-core Neural Engine

Apple claims M5 Pro/Max deliver "up to 6.7–6.9x faster LLM prompt processing" vs. M1 and "up to 4x AI performance vs. previous generation."
Source: [Apple Newsroom, March 2026](https://www.apple.com/newsroom/2026/03/apple-introduces-macbook-pro-with-all-new-m5-pro-and-m5-max/)

### Mac Hardware Pricing Table (Mid-2026)

| Device | Chip | Memory | Price (USD) | Status |
|--------|------|--------|-------------|--------|
| MacBook Air 13" | M5 | 16 GB (start) | $1,099 | **Shipping** |
| MacBook Pro 14" | M5 | 16 GB | $1,699 | **Shipping** |
| MacBook Pro 14" | M5 Pro | 24 GB (start) | $2,199 | **Shipping** |
| MacBook Pro 14" | M5 Max | 36 GB (start) | $3,599 | **Shipping** |
| MacBook Pro 14" | M5 Max | 128 GB | ~$4,599+ | **Shipping** (configured up) |
| MacBook Pro 16" | M5 Pro | 24 GB (start) | $2,699 | **Shipping** |
| MacBook Pro 16" | M5 Max | 36 GB (start) | $3,899 | **Shipping** |
| Mac Mini M4 | M4 | 16 GB | $799 | **Shipping** (current gen) |
| Mac Mini M4 Pro | M4 Pro | 24 GB | $1,399 | **Shipping** (current gen) |
| Mac Mini M5 | M5 | 16 GB | ~$699–$799 | **RUMORED** — H2 2026 |
| Mac Studio M5 Max | M5 Max | 36 GB (start) | TBD | **RUMORED** — Oct 2026 (delayed by DRAM shortage) |

Sources: [Apple Support Specs](https://support.apple.com/en-us/126318), [Macworld M5 MacBook Pro guide](https://www.macworld.com/article/2942089/macbook-pro-m5-pro-max-release-specs-price.html), [Macworld Mac Mini M5 rumor](https://www.macworld.com/article/2964754/2026-mac-mini-m5-pro-design-specs-release-date.html), [Macworld Mac Studio M5 rumor](https://www.macworld.com/article/2973459/2026-mac-studio-m5-release-date-specs-price-rumors.html)

> **IMPORTANT NOTE:** Mac Studio with M5 Ultra (expected ~192 GB unified memory) is delayed to ~October 2026 due to global DRAM supply shortages. As of June 2026, the top shipping Apple Silicon system is MacBook Pro M5 Max with 128 GB.

---

## 2. Full Hardware Landscape & Prices (Mid-2026)

### NVIDIA DGX Spark (formerly Project DIGITS)

| Spec | Value |
|------|-------|
| Architecture | Grace Blackwell (GB10 Superchip) |
| CPU | 20-core ARM (10×Cortex-X925 + 10×Cortex-A725) |
| GPU | Blackwell, 6,144 CUDA cores, 5th-gen Tensor Cores |
| Memory | 128 GB LPDDR5x unified, 256-bit |
| Memory Bandwidth | 273 GB/s |
| Peak AI Perf | ~1 PFLOP FP4 |
| Storage | 4 TB NVMe (Founders Edition), 1 TB (partner models) |
| Networking | 200 Gbps ConnectX-7, 10 GbE RJ-45 |
| Form Factor | 150×150×50.5 mm, 1.2 kg |
| Power | 140 W (chip), 240 W PSU |
| Price | **$4,699** (Founders Edition, current as of Feb 2026) |
| Launch Price | $3,999 (GTC March 2025); announced at CES 2025 as $2,999 |

**Price history:** Announced $2,999 → shipped $3,999 → raised to $4,699 in February 2026 due to memory supply constraints. Partner versions (Acer Veriton GN100, ASUS Ascent GX10, Dell Pro Max GB10, MSI EdgeXpert MS-C931) available at ~$3,999–$4,499 with 1 TB storage.

**Critical LLM inference caveat:** Despite 128 GB memory, 273 GB/s bandwidth is the bottleneck. Llama 3.1 70B FP8 decodes at **2.7 tokens/sec** (confirmed by LMSYS review and Apertus independent test). Small models (8B–14B) run well: Llama 3.1 8B at ~368 tok/s batch, DeepSeek-R1 14B at ~83 tok/s single. For 70B+ work, Mac Studio M4 Ultra (at 819 GB/s) runs 3× faster despite a lower MSRP.

Sources: [NVIDIA DGX Spark product page](https://www.nvidia.com/en-us/products/workstations/dgx-spark/), [TechPowerUp price hike](https://www.techpowerup.com/346833/nvidia-raises-dgx-spark-pricing-to-usd-4-700), [LMSYS DGX Spark review](https://www.lmsys.org/blog/2025-10-13-nvidia-dgx-spark/), [ToolHalla DGX Spark Guide](https://toolhalla.ai/blog/nvidia-dgx-spark-complete-guide-2026), [Micro Center listing](https://www.microcenter.com/product/699008/nvidia-dgx-spark)

### AMD Ryzen AI Halo (Strix Halo) Mini PCs

| Spec | Value |
|------|-------|
| CPU | Ryzen AI MAX+ 395 (16-core Zen 5) |
| GPU | Integrated Radeon 8060S (40 CUs) |
| Memory | Up to 128 GB LPDDR5x unified |
| Memory Bandwidth | ~256 GB/s |
| NPU | 50 TOPS |
| Price | **$3,999** (AMD Ryzen AI Halo mini PC) |
| Status | **Announced CES January 2026; shipping June 2026** |

AMD positioned the Ryzen AI Halo as a direct DGX Spark competitor at $3,999 with the same 128 GB ceiling but higher memory bandwidth than Spark (256 vs 273 GB/s — comparable). The key advantage over DGX Spark for large models: same memory ceiling, more competitive bandwidth, AMD ROCm ecosystem. Key advantage for developers: CUDA is absent; ROCm maturity lags.

Minisforum also showed a desktop Mini-ITX board with Ryzen AI MAX+ 395 and 128 GB LPDDR5x. Other mini-PC OEMs (ASUS, MSI) shipping Strix Halo platforms.

Sources: [TechSpot Ryzen AI Halo June launch](https://www.techspot.com/news/112287-amd-ryzen-ai-halo-mini-pc-coming-june.html), [TechPowerUp AMD vs DGX Spark](https://www.techpowerup.com/344790/amd-ryzen-ai-halo-more-than-a-mini-pc-an-ai-development-platform-challenging-nvidias-dgx-spark), [VideoCardz Minisforum board](https://videocardz.com/newz/minisforum-shows-desktop-mini-itx-board-with-ryzen-ai-max-395-strix-halo-and-128gb-lpddr5x-memory)

### NVIDIA RTX 5090 (Consumer GPU)

| Spec | Value |
|------|-------|
| Architecture | Blackwell |
| VRAM | 32 GB GDDR7 |
| Memory Bandwidth | 1,792 GB/s |
| CUDA Cores | 21,760 |
| MSRP (Jan 2025 launch) | $1,999 |
| Current street price | **$2,500–$5,000+** (supply-constrained; widespread scalping and memory shortage markup) |

For local LLM use: best bandwidth-per-dollar on market at list price, but street price has inflated dramatically. 32 GB VRAM fits 70B Q4 models only with aggressive quantization (they require ~35–40 GB cleanly); most 70B runs require partial CPU offload on 5090. RTX 5090 is optimal for 7B–30B models: 1,792 GB/s bandwidth gives 3× the throughput of any Mac on these model sizes.

Sources: [NVIDIA RTX 5090 page](https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5090/), [Wccftech RTX 5090 roundup](https://wccftech.com/roundup/nvidia-geforce-rtx-5090/), [Tom's Hardware price hike](https://www.tomshardware.com/desktops/mini-pcs/nvidia-dgx-spark-gets-18-percent-price-increase-as-memory-shortages-bite-founders-edition-now-usd4-699-up-from-usd3-999)

### Comparison Table: $2,000–$5,000 Local AI Hardware Mid-2026

| System | Memory | Bandwidth | Best for | Price | 70B tok/s |
|--------|--------|-----------|----------|-------|-----------|
| Mac Mini M4 Pro (24 GB) | 24 GB | 273 GB/s | 7B–14B | $1,399 | N/A (OOM) |
| MacBook Pro M5 Pro (64 GB) | 64 GB | 307 GB/s | 7B–70B | ~$3,200 | 14–24 |
| MacBook Pro M5 Max (128 GB) | 128 GB | 614 GB/s | 7B–109B (Scout) | $3,599+ | 25–32 |
| NVIDIA DGX Spark | 128 GB | 273 GB/s | 7B–30B (CUDA dev) | $4,699 | 2.7 (FP8) |
| AMD Ryzen AI Halo mini PC | 128 GB | 256 GB/s | 7B–70B (ROCm) | $3,999 | ~5–8 est. |
| RTX 5090 (build your own) | 32 GB VRAM | 1,792 GB/s | 7B–30B | $2,500–$5,000 | partial offload only |

---

## 3. What Runs Locally: Quantization Reality & Model Fits

### Quantization Tradeoffs (2026 consensus)

| Format | Size reduction | Quality loss | Use case |
|--------|----------------|--------------|----------|
| GGUF Q4_K_M | ~75% vs FP16 | ~1–2% perplexity | Standard daily use; best quality/speed balance |
| GGUF Q5_K_M | ~69% vs FP16 | <1% perplexity | When RAM allows; preferred for 70B+ |
| GGUF Q8 | ~50% vs FP16 | Negligible | 7B–13B on 16 GB; best quality at size |
| MLX 4-bit | ~75% vs FP16 | ~1–2% | Apple Silicon native; 2–2.5× faster than llama.cpp on same hardware |
| MLX Q5 | ~69% vs FP16 | <1% | Preferred for 70B on M5 Max |
| FP16 | — | Reference | Only practical for 7B on 16 GB RAM; too slow for 70B |

MLX delivers roughly 2–2.5× faster prompt eval and generation vs. Ollama/llama.cpp on Apple Silicon, with slightly lower peak memory usage due to zero-copy unified memory tensor operations.
Source: [MLX Apple Silicon blog (yage.ai, March 2026)](https://yage.ai/share/mlx-apple-silicon-en-20260331.html)

### What Fits in Unified Memory by Config

| RAM | What fits (Q4) | Best model rec | Practical speed |
|-----|---------------|----------------|-----------------|
| 16 GB | Up to ~9B | Qwen 3.5 9B Q4 (~6.6 GB) | 20–40 tok/s |
| 24–32 GB | Up to ~20B dense / ~35B MoE | Qwen 3.6-35B-A3B Q4 (~20 GB) | 35–55 tok/s |
| 48–64 GB | Up to ~40B dense / 70B with Q4 | Llama 3.3 70B Q4 (~35 GB) | 14–24 tok/s |
| 128 GB | Up to ~120B dense / 235B MoE Q4 | Llama 4 Scout (109B/17B active), Qwen3 235B Q4 | Scout: ~32 tok/s; Qwen3-235B Q4: ~5.5 tok/s |

Rule of thumb: unified memory should be ≥1.5× the model file size at chosen quantization to preserve context and system headroom.

### M5 Max (128 GB) Benchmark Table (MLX, Q4_K_M unless noted)

| Model | tok/s (gen) | Notes |
|-------|------------|-------|
| Llama 3 8B Q4 | ~82 | Comfortable interactive speed |
| Mistral 7B Q8 | ~68 | High quality small model |
| Phi-5 Mini | ~140 | Fastest small model |
| Qwen 3.5 30B-A3B Q4 | ~58 | MoE; only 3B active params per token |
| Qwen 3.6-35B-A3B Q4 | ~55 | Current best 32GB-class MoE |
| Llama 4 Scout Q4 | ~32 | 109B total, 17B active; 10M ctx |
| Llama 3.3 70B Q4 | ~18–25 | Usable; strong quality |
| Llama 4 Maverick Q4 | 15–20 | 400B total, ~85B active; frontier quality |
| Qwen 3.5 235B A22B Q4 | ~5.5 | Large MoE; 22B active; slow but frontier-competitive |

Sources: [llmcheck.net M5 Max guide](https://llmcheck.net/blog/apple-silicon-m5-max-local-ai-guide/), [presenc.ai benchmarks](https://presenc.ai/research/local-llm-tokens-per-second-benchmarks-2026), [hardware-corner.net Llama 4 on M3 Ultra](https://www.hardware-corner.net/llama-4-on-mac-m3-ultra-speed/)

---

## 4. The Money Question: Best Local Model Per Device Class

### (a) $2,000–$4,000 Mac — The "Frontier on a Laptop" Answer

**Optimal system:** MacBook Pro 14" M5 Max with 128 GB — base config starts at $3,599, shipping March 2026.

**Best model:** Llama 4 Maverick (400B MoE, ~85B active parameters), 4-bit quantized via MLX.
- Generation speed: **15–20 tokens/sec** on M5 Max 128 GB
- Context window: up to 1M tokens (Maverick); practically usable context with 128 GB is ~200K+ tokens
- RAM needed: ~85–90 GB at Q4_K_M
- Quality: "90% as good as Claude Sonnet 4.6 on code, 95% as good on general chat" (independent betonai.net evaluation)

**Alternative for faster interaction:** Llama 4 Scout (109B total, 17B active params)
- Generation speed: **~32 tokens/sec** on M5 Max 128 GB
- Context window: 10M tokens (advertised); practically dependent on KV cache
- RAM needed: ~45–50 GB at Q4
- Quality: MMLU 79.6 (vs GPT-4.5 ~89); strong reasoning, behind frontier on coding

**Is "last year's frontier runs on a laptop" literally true?**

*Closest honest version:* "GPT-4o-class capability runs locally on a $3,599 MacBook Pro in 2026."

Qwen 3.5 235B A22B Q4 scores within **3% of GPT-4o** averaged across MMLU, HumanEval, MT-Bench, and GSM8K (86.1% vs 88.7%). It fits in 128 GB with ~124 GB usage. Speed is 5.5 tok/s — slow but interactive. For the stage claim: Llama 4 Maverick on M5 Max 128 GB is the best single example — it's a model that didn't exist on consumer hardware 18 months ago, and its quality rivals Claude 3.5 Sonnet (a 2024 frontier model) in everyday tasks.

GPT-4 (original, 2023) scored ~86–87 MMLU. Llama 4 Maverick scores 80.5 MMLU Pro (a harder benchmark) — these are not directly comparable, but in practical task comparisons, Maverick is competitive with GPT-4-era performance. The more defensible specific claim: **Llama 3.3 70B Q4 on M5 Max = GPT-4-0314 (March 2023) quality, at 18–25 tok/s**. That model was frontier 2.5 years ago and now runs locally at conversational speed.

Sources: [betonai.net MacBook Pro M5 128GB guide](https://betonai.net/is-local-ai-the-next-big-frontier-macbook-pro-m5-ollama-128gb-ram-your-own-private-gpt-2026-guide/), [insiderllm.com Mac 2026 guide](https://insiderllm.com/guides/best-local-llms-mac-2026/), [aimagicx.com local AI 2026](https://www.aimagicx.com/blog/local-ai-models-2026-qwen-mistral-llama-hardware-guide), [Llama 4 benchmarks](https://www.llama.com/models/llama-4/)

### (b) Flagship Phone — Mid-2026

| Device | Chip | LLM RAM | Best model | Speed | Context |
|--------|------|---------|-----------|-------|---------|
| iPhone 16 Pro / 17 (rumored) | A19 Pro (16-core Neural Engine, 35 TOPS) | ~4 GB app budget | Gemma 4 E4B / Phi-4 Mini 3.8B | ~27–30 tok/s | 8K |
| Google Pixel 10 | Tensor G5 | ~4 GB | Gemini Nano 4 Fast (2B) | ~19 tok/s | 4K |
| Samsung Galaxy S26 Ultra | Snapdragon 8 Gen 5 (~200 TOPS NPU) | ~4 GB | Gemini Nano 4 / Llama 3.2 3B | 15–30 tok/s | 8K |

The A19 Pro GPU generates 51.28 tok/s; Snapdragon 8 Elite Gen 5 at 48.55 tok/s in direct comparison tests. The practical model ceiling on phones is 3B–7B parameters due to the ~4 GB RAM budget available to apps (12 GB+ total RAM on flagship). Qualcomm has announced next-gen Snapdragon targeting 200 tok/s for on-device inference — RUMORED, not yet shipping in listed devices.

Sources: [o-mega.ai best phones for AI 2026](https://o-mega.ai/articles/best-phones-for-ai-professionals-2026), [Android Authority Gemini Nano 4 benchmarks](https://www.androidauthority.com/gemini-nano-4-benchmarks-3655763/), [v-chandra on-device LLMs](https://v-chandra.github.io/on-device-llms/)

---

## 5. On-Device / Edge Platform Momentum

### Apple Intelligence + Foundation Models Framework (WWDC 2025)

Apple announced the **Foundation Models framework** at WWDC June 2025, shipping in iOS 18.x / macOS 15.x updates. This is the public API to the on-device model powering Apple Intelligence.

**What it exposes:**
- Direct Swift API to Apple's on-device foundation model (the model running Apple Intelligence features)
- Guided generation: structured output in Swift native types
- Tool calling: model can autonomously call developer-defined Swift functions
- Multi-turn stateful sessions
- Available on: iOS, iPadOS, macOS, visionOS
- Privacy: all data stays on-device; works offline
- As few as 3 lines of Swift code to start

**What it does NOT expose:**
- Model size/parameters (Apple has not disclosed)
- Raw logits or fine-tuning capability
- Context length specification (not publicly documented in September 2025 launch)

Apple stated the model is "powerful, fast, built with privacy, and available when users are offline." Independent iOS developer reviews note it handles summarization, classification, and structured generation well, but falls short of cloud models on complex multi-step reasoning.

Sources: [Apple Developer Foundation Models docs](https://developer.apple.com/documentation/FoundationModels), [WWDC25 session 286](https://developer.apple.com/videos/play/wwdc2025/286/), [MacRumors Foundation Models](https://www.macrumors.com/2025/06/09/foundation-models-framework/), [Apple Newsroom Foundation Models](https://www.apple.com/newsroom/2025/09/apples-foundation-models-framework-unlocks-new-intelligent-app-experiences/)

### Gemini Nano on Android (2026)

Google has shipped **Gemini Nano 4** on Android via AICore (a system service managing model updates and hardware dispatch):

| Version | Params | Size | Speed | Use case |
|---------|--------|------|-------|----------|
| Nano 4 Fast (E2B) | ~2B | 4.2 GB | ~19 tok/s | Real-time replies, summarization |
| Nano 4 Full (E4B) | ~4B | 5.9 GB | ~5.3 tok/s | Complex tasks, accuracy-sensitive |
| Nano 3 (prev gen) | — | — | ~9.6 tok/s | Baseline comparison |

Hardware minimum for Gemini Intelligence features: 12+ GB RAM + flagship chipset (Snapdragon 8 Elite / Tensor G5 / MediaTek Dimensity 9400). Supported on: Pixel 10, Galaxy S26, OnePlus 15, select Oppo/realme/Honor/Motorola flagships.

Capabilities: document summarization (up to 3,000 words), smart replies, text rewriting (tone/style adjustment), on-device image understanding. All runs without cloud connectivity.

Sources: [Android Developers Blog Nano GenAI APIs (Aug 2025)](https://android-developers.googleblog.com/2025/08/the-latest-gemini-nano-with-on-device-ml-kit-genai-apis.html), [Android Authority Nano 4 benchmarks](https://www.androidauthority.com/gemini-nano-4-benchmarks-3655763/), [AndroidHeadlines Gemini Intelligence requirements](https://www.androidheadlines.com/2026/05/google-gemini-intelligence-android-hardware-requirements-support.html)

### Microsoft Copilot+ PCs / Windows AI (2026)

**Current state (mid-2026):**
- **Phi Silica 1.2605.856.0** deployed via Windows Update KB5096568 (May 2026) to Qualcomm Snapdragon X Elite/Plus Copilot+ PCs — handles summarization, contextual suggestions, NLU, all on-device via NPU
- Qualcomm Snapdragon X Elite NPU: 45 TOPS; runs Phi Silica efficiently
- **Aion 1.0** announced at Microsoft Build 2026 (May 2026): 14B param on-device SLM, 32K context, tool-calling, ships in-box on capable devices "in coming months" — ANNOUNCED, not yet shipping
- **WSL 3** (also Build 2026): near-native GPU and NPU passthrough for Linux on Windows, enabling Ollama/llama.cpp inside WSL at near-native speed — Qualcomm Snapdragon X Elite and Intel Meteor Lake supported at launch
- **Windows AI Models API**: free on-device inference now first-class at Build 2026

Sources: [Windows News KB5096568 Phi Silica](https://windowsnews.ai/article/kb5096568-may-2026-phi-silica-updates-local-ai-on-qualcomm-copilot-pcs.419848), [ChatForest Windows AI Models Build 2026](https://chatforest.com/builders-log/microsoft-build-2026-windows-ai-models-aion-local-inference-builder-guide/), [TechTimes WSL 3 Build 2026](https://www.techtimes.com/articles/317598/20260602/wsl-3-build-2026-near-native-gpu-npu-passthrough-brings-local-ai-windows.htm)

### Qualcomm / Snapdragon

- Snapdragon 8 Elite (in Galaxy S25, Pixel phones): 45 TOPS NPU, ~15–30 tok/s for 3B–7B models
- Next-gen Snapdragon (unannounced): targeting 200 tok/s — **RUMORED, not shipping**
- Snapdragon X Elite (PC): NPU enables Phi Silica and Windows on-device AI features natively

---

## 6. Where Local Inference Still Loses

### Context Length
- Local models: practical context is bounded by KV cache memory. At 128 GB with a 70B model, usable context under production conditions is ~32K–128K tokens for comfortable interactive use; claimed 10M token contexts (Llama 4 Scout) require enormous KV cache that may consume remaining RAM.
- Cloud APIs: 1M–2M token context (Gemini 2.5 Pro, GPT-4.1) with no memory penalty on client side.
- Practical implication: long document analysis, multi-file codebases, very long agents loops — cloud wins clearly.

### Throughput Under Load / Multi-User
- Local hardware is single-user by design. A MacBook Pro M5 Max at 25 tok/s serves one person; a cloud API endpoint serves thousands in parallel.
- Memory bandwidth is the hard ceiling: 614 GB/s on M5 Max vs 3.35 TB/s on H200. That's a ~5.5× bandwidth gap that maps directly to throughput under concurrent requests.
- vLLM and similar continuous batching systems are not practical on laptop/desktop class hardware. For multi-user serving, even a single H100 (~$25K) outperforms $50K worth of Mac hardware on throughput.

### Quality at the Top of the Curve
- Qwen 3.5 235B Q4 scores within 3% of GPT-4o on average benchmarks, but the latest frontier (GPT-5.2, Gemini 3 Deep Think, Claude 5) has moved further ahead on complex reasoning, multi-step agents, and tool use. The gap is not zero.
- Local models are "3–6 months behind frontier on most benchmarks" as a general pattern (mindstudio.ai assessment).
- Highly specialized tasks (competitive math, advanced code generation, long-horizon agent tasks) still favor cloud frontier models.

### Tool / Agent Ecosystems
- CUDA-native tooling (PyTorch, HuggingFace transformers, vLLM) runs best on NVIDIA GPUs. Mac Metal/MPS support in PyTorch remains incomplete: `torch.compile` with Inductor backend reportedly broken on Mac as of mid-2026 (DGX Spark vs Mac Studio comparison).
- Agent frameworks (LangChain, LlamaIndex, AutoGen, CrewAI) work against local models via OpenAI-compatible APIs (Ollama, LM Studio serve these) — ecosystem is functional but lags behind cloud integrations in reliability and tooling depth.
- Function/tool calling quality on local models is improving (Qwen 3.6, Llama 4 have good tool calling) but consistency on complex multi-step tool chains lags frontier cloud models.

### Battery / Thermals (Mobile Especially)
- iPhone: thermal throttling documented — loses "nearly half throughput within two iterations" of sustained inference. Practical for short bursts, not sustained agentic workloads.
- MacBook: sustained LLM inference draws 60–80 W on M5 Max, giving ~1–1.5 hours on battery for heavy inference. Tolerable for interactive chat; problematic for long batch jobs.
- Sustained thermal load on phones: 10–15 minutes before throttling kicks in, reducing speed 20–40% (general edge LLM research finding).

Sources: [mindstudio.ai local vs cloud 2026](https://www.mindstudio.ai/blog/local-ai-vs-cloud-ai-2026), [blog.starmorph.com local LLM guide](https://blog.starmorph.com/blog/local-llm-inference-tools-guide), [promptquorum.com laptop LLM thermals](https://www.promptquorum.com/local-llms/local-llm-on-laptop), [aimultiple DGX Spark vs Mac comparison](https://aimultiple.com/dgx-spark-alternatives)

---

## Hardware Comparison Table (Summary)

| System | Price | Unified Memory | Bandwidth | Best 70B tok/s | Best for |
|--------|-------|----------------|-----------|----------------|----------|
| Mac Mini M4 Pro | $1,399 | 24 GB | 273 GB/s | OOM | 7B–14B models |
| MacBook Pro M5 Pro 64 GB | ~$3,200 | 64 GB | 307 GB/s | 14–24 | 70B models, portability |
| MacBook Pro M5 Max 128 GB | $3,599+ | 128 GB | 614 GB/s | 25–32 | 70B–120B, Scout/Maverick |
| AMD Ryzen AI Halo (mini PC) | $3,999 | 128 GB | 256 GB/s | ~5–8 est. | 70B+ ROCm dev, budget 128 GB |
| NVIDIA DGX Spark | $4,699 | 128 GB | 273 GB/s | 2.7 (FP8) | CUDA dev, small model batches |
| RTX 5090 (DIY build) | $2,500–$5,000 | 32 GB VRAM | 1,792 GB/s | Partial offload | 7B–30B at max speed |
| iPhone A19 Pro | (phone) | ~4 GB app | — | N/A | 3B–4B models, 27–30 tok/s |
| Android Snapdragon 8 Gen 5 | (phone) | ~4 GB app | — | N/A | 2B–7B models, 15–30 tok/s |

---

## Best Local Model Per Device Class (Quick Reference)

| Device | Best model | tok/s | RAM used | Quality positioning |
|--------|-----------|-------|----------|---------------------|
| $1,399 Mac Mini M4 Pro 24 GB | Qwen 3.6-35B-A3B Q4 | 35–55 | ~20 GB | GPT-3.5-class; strong reasoning |
| $2,199 MacBook Pro M5 Pro 24 GB | Qwen 3.6-35B-A3B Q4 | 35–55 | ~20 GB | GPT-3.5-class; strong reasoning |
| ~$3,200 MacBook Pro M5 Pro 64 GB | Llama 3.3 70B Q4 | 14–24 | ~35 GB | GPT-4-0314 class (2023 frontier) |
| $3,599 MacBook Pro M5 Max 128 GB | Llama 4 Maverick Q4 | 15–20 | ~85 GB | Claude 3.5 Sonnet class (2024 frontier) |
| $3,599 (alt: speed over quality) | Llama 4 Scout Q4 | ~32 | ~45 GB | Strong open-weight; MMLU 79.6 |
| Flagship phone (A19 Pro / SD 8 Gen 5) | Gemma 4 E4B / Phi-4 Mini 3.8B | 19–30 | ~4 GB | GPT-3.5-mini class; useful for on-device features |

---

## Uncertainties & Flags

1. **M5 Mac Mini/Studio pricing** — not yet announced; estimates $699–$999 for mini, unconfirmed for Studio. Studio delayed to ~October 2026.
2. **DGX Spark 70B speed** — 2.7 tok/s FP8 is confirmed by LMSYS. This is slower than many Mac configurations for large model work — the bandwidth (273 GB/s) is the constraint, not the memory size.
3. **RTX 5090 street price** — highly variable ($2,500–$5,000+). MSRP was $1,999 but effectively unavailable at that price. Use $3,000+ as a planning number.
4. **Qwen 3.5 235B "within 3% of GPT-4o"** — sourced from aimagicx.com aggregated benchmark; not independently re-verified across all sub-benchmarks. Treat as directionally correct, not a hard claim.
5. **Llama 4 Maverick "90% as good as Claude Sonnet 4.6"** — sourced from betonai.net evaluation; methodology not fully published. Reasonable directional claim for talk purposes but not a peer-reviewed benchmark.
6. **Aion 1.0 (Microsoft)** — announced at Build 2026, not yet shipping as of June 2026.
7. **Snapdragon 200 tok/s** — Qualcomm claim/roadmap, not yet shipping hardware.
8. **Apple Foundation Models context length** — Apple has not disclosed publicly; treat as unknown.
9. **M5 chip Neural Accelerator speed claims** — Apple's "4x AI performance vs previous generation" is a marketing figure; real-world LLM speedup over M4 is 20–35% per third-party benchmarks, not 4×. The 4× refers to specific Neural Engine tasks, not general LLM token generation.

---

## Sources

- [Apple Newsroom M5 MacBook Pro launch (March 2026)](https://www.apple.com/newsroom/2026/03/apple-introduces-macbook-pro-with-all-new-m5-pro-and-m5-max/)
- [Apple Support MacBook Pro M5 Pro/Max Tech Specs](https://support.apple.com/en-us/126318)
- [Apple Newsroom M5 Pro and Max chip announcement](https://www.apple.com/newsroom/2026/03/apple-debuts-m5-pro-and-m5-max-to-supercharge-the-most-demanding-pro-workflows/)
- [Macworld M5 MacBook Pro complete guide](https://www.macworld.com/article/2942089/macbook-pro-m5-pro-max-release-specs-price.html)
- [Macworld Mac Mini M5 rumor roundup](https://www.macworld.com/article/2964754/2026-mac-mini-m5-pro-design-specs-release-date.html)
- [Macworld Mac Studio M5 Ultra rumor](https://www.macworld.com/article/2973459/2026-mac-studio-m5-release-date-specs-price-rumors.html)
- [Apple Wikipedia M5 chip](https://en.wikipedia.org/wiki/Apple_M5)
- [NVIDIA DGX Spark product page](https://www.nvidia.com/en-us/products/workstations/dgx-spark/)
- [NVIDIA DGX Spark Marketplace](https://marketplace.nvidia.com/en-us/enterprise/personal-ai-supercomputers/dgx-spark/)
- [LMSYS DGX Spark in-depth review (Oct 2025)](https://www.lmsys.org/blog/2025-10-13-nvidia-dgx-spark/)
- [TechPowerUp DGX Spark price hike Feb 2026](https://www.techpowerup.com/346833/nvidia-raises-dgx-spark-pricing-to-usd-4-700)
- [Tom's Hardware DGX Spark price hike](https://www.tomshardware.com/desktops/mini-pcs/nvidia-dgx-spark-gets-18-percent-price-increase-as-memory-shortages-bite-founders-edition-now-usd4-699-up-from-usd3-999)
- [Constellation Research DGX Spark launch](https://www.constellationr.com/insights/news/nvidia-dgx-spark-now-available-3999-real-impact-will-be-ai-edge)
- [ToolHalla DGX Spark 2026 guide](https://toolhalla.ai/blog/nvidia-dgx-spark-complete-guide-2026)
- [Micro Center DGX Spark listing](https://www.microcenter.com/product/699008/nvidia-dgx-spark)
- [TechSpot AMD Ryzen AI Halo mini PC June 2026](https://www.techspot.com/news/112287-amd-ryzen-ai-halo-mini-pc-coming-june.html)
- [TechPowerUp AMD Ryzen AI Halo vs DGX Spark](https://www.techpowerup.com/344790/amd-ryzen-ai-halo-more-than-a-mini-pc-an-ai-development-platform-challenging-nvidias-dgx-spark)
- [VideoCardz Minisforum Strix Halo 128 GB board](https://videocardz.com/newz/minisforum-shows-desktop-mini-itx-board-with-ryzen-ai-max-395-strix-halo-and-128gb-lpddr5x-memory)
- [AMD Ryzen AI Halo product page](https://www.amd.com/en/products/processors/desktops/ryzen/ryzen-ai-halo.html)
- [NVIDIA RTX 5090 product page](https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5090/)
- [Wccftech RTX 5090 specs roundup](https://wccftech.com/roundup/nvidia-geforce-rtx-5090/)
- [presenc.ai Local LLM tokens/sec benchmarks 2026](https://presenc.ai/research/local-llm-tokens-per-second-benchmarks-2026)
- [llmcheck.net Apple Silicon benchmarks](https://llmcheck.net/benchmarks)
- [llmcheck.net M5 Max local AI guide](https://llmcheck.net/blog/apple-silicon-m5-max-local-ai-guide/)
- [hardware-corner.net Llama 4 on M3 Ultra](https://www.hardware-corner.net/llama-4-on-mac-m3-ultra-speed/)
- [InsiderLLM Best Local LLMs for Mac 2026](https://insiderllm.com/guides/best-local-llms-mac-2026/)
- [InsiderLLM Llama 4 Scout/Maverick guide](https://insiderllm.com/guides/llama-4-guide-scout-maverick/)
- [betonai.net MacBook Pro M5 local GPT guide](https://betonai.net/is-local-ai-the-next-big-frontier-macbook-pro-m5-ollama-128gb-ram-your-own-private-gpt-2026-guide/)
- [aimagicx.com Local AI models 2026](https://www.aimagicx.com/blog/local-ai-models-2026-qwen-mistral-llama-hardware-guide)
- [yage.ai MLX Apple Silicon blog (March 2026)](https://yage.ai/share/mlx-apple-silicon-en-20260331.html)
- [Ollama MLX preview](https://ollama.com/blog/mlx)
- [Meta Llama 4 models page](https://www.llama.com/models/llama-4/)
- [Bind AI Llama 4 comparison](https://blog.getbind.co/2025/04/06/llama-4-comparison-with-claude-3-7-sonnet-gpt-4-5-and-gemini-2-5/)
- [Apple Developer Foundation Models documentation](https://developer.apple.com/documentation/FoundationModels)
- [WWDC25 session 286 Foundation Models](https://developer.apple.com/videos/play/wwdc2025/286/)
- [WWDC25 session 301 Foundation Models deep dive](https://developer.apple.com/videos/play/wwdc2025/301/)
- [MacRumors Foundation Models announcement](https://www.macrumors.com/2025/06/09/foundation-models-framework/)
- [Apple Newsroom Foundation Models launch](https://www.apple.com/newsroom/2025/09/apples-foundation-models-framework-unlocks-new-intelligent-app-experiences/)
- [Android Developers Blog Gemini Nano GenAI APIs (Aug 2025)](https://android-developers.googleblog.com/2025/08/the-latest-gemini-nano-with-on-device-ml-kit-genai-apis.html)
- [Android Authority Gemini Nano 4 benchmarks](https://www.androidauthority.com/gemini-nano-4-benchmarks-3655763/)
- [AndroidHeadlines Gemini Intelligence requirements](https://www.androidheadlines.com/2026/05/google-gemini-intelligence-android-hardware-requirements-support.html)
- [WebProNews Google Gemini Nano 4 / AppFunctions](https://www.webpronews.com/google-reshapes-android-as-an-intelligence-system-with-gemini-nano-4-and-appfunctions/)
- [Windows News KB5096568 Phi Silica (May 2026)](https://windowsnews.ai/article/kb5096568-may-2026-phi-silica-updates-local-ai-on-qualcomm-copilot-pcs.419848)
- [ChatForest Windows AI Models Build 2026](https://chatforest.com/builders-log/microsoft-build-2026-windows-ai-models-aion-local-inference-builder-guide/)
- [TechTimes WSL 3 Build 2026](https://www.techtimes.com/articles/317598/20260602/wsl-3-build-2026-near-native-gpu-npu-passthrough-brings-local-ai-windows.htm)
- [Windows News Build 2026 local AI](https://windowsnews.ai/article/build-2026-how-microsoft-plans-to-turn-windows-11-into-a-local-ai-powerhouse-for-developers.421248)
- [o-mega.ai best phones for AI professionals 2026](https://o-mega.ai/articles/best-phones-for-ai-professionals-2026)
- [v-chandra.github.io on-device LLMs 2026](https://v-chandra.github.io/on-device-llms/)
- [mindstudio.ai local vs cloud AI 2026](https://www.mindstudio.ai/blog/local-ai-vs-cloud-ai-2026)
- [blog.starmorph.com local LLM inference guide](https://blog.starmorph.com/blog/local-llm-inference-tools-guide)
- [aimultiple.com DGX Spark vs Mac Studio](https://aimultiple.com/dgx-spark-alternatives)
- [apertus.ai DGX Spark review](https://apertus.ai/en/blog/nvidia-dgx-spark-review-vs-ai-box/)
- [artificialanalysis.ai Qwen3 vs GPT-4o comparison](https://artificialanalysis.ai/models/comparisons/qwen3-235b-a22b-instruct-reasoning-vs-gpt-4o-chatgpt-03-25)
