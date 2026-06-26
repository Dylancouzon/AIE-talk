# NVIDIA ARM Home/Desktop AI Hardware — Mid-2026 Picture

**Research date:** 2026-06-09. For the AIE World's Fair talk "The Frontier Is Coming Home" (Dylan Couzon, Qdrant), Act I "the lag."

**Bottom line up front:** NVIDIA's big 2026 ARM move is the **RTX Spark** consumer platform (the chip rumored as "N1/N1X"), unveiled by Jensen Huang at Computex / GTC Taipei on **June 1, 2026**, shipping **fall 2026**. It is a genuinely important *ecosystem* event — CUDA-native, Blackwell-class AI on a Windows-on-ARM laptop/desktop. But on the one spec that gates local-LLM token speed — **memory bandwidth** — the top RTX Spark chip is **~273 GB/s**, the *same* as DGX Spark's GB10. That is below even a mid-range Apple M5 Max (460–614 GB/s) and a fraction of a discrete RTX 5090 (~1.79 TB/s). So: a real platform leap for CUDA-on-ARM and small/MoE models, **not** a leap for fast big-dense-model decode. Don't let "huge step to bring models home" outrun the bandwidth number.

---

## 1. The 2026 NVIDIA ARM home/desktop lineup

| Chip / System | ARM CPU | GPU | Unified RAM | **Mem bandwidth** | FP4 / AI perf | Price | Ship date | Status |
|---|---|---|---|---|---|---|---|---|
| **RTX Spark Superchip (top, ex-"N1X")** | 20-core Grace (10× Cortex-X925 + 10× A725), Armv9.2, MediaTek-codesigned | Blackwell RTX, 6,144 CUDA cores (= RTX 5070 shader count), 5th-gen Tensor (FP4) | up to 128 GB LPDDR5X-8533 | **~273 GB/s** (256-bit bus, 16ch) | 1 PFLOP FP4 (sparse) | OEM; Morgan Stanley est. **≥$2,899** for N1X systems (NVIDIA has NOT confirmed) | **Fall 2026** | **Confirmed platform** (June 1 2026); per-SKU bandwidth from pre-launch leaks matching GB10 |
| **RTX Spark (lower, ex-"N1")** | 10–12 core Arm configs | Blackwell RTX (fewer SMs) | up to 128 GB LPDDR5X | lower (narrower bus; not separately confirmed) | < top SKU | Morgan Stanley est. **≥$1,799** (unconfirmed) | Fall 2026 (Acer, GIGABYTE shortly after) | Confirmed platform; SKU details leak-based |
| **DGX Spark (GB10)** — already shipping | 20-core Grace (10× X925 + 10× A725) | Blackwell, ~1,000 TOPS / 1 PFLOP FP4 | 128 GB LPDDR5X | **273 GB/s** (256-bit) | 1 PFLOP FP4 | **$3,999 launch → $4,699** (Mar 2026, +$700, memory-cost-driven) | Shipping (Best Buy, Micro Center, Newegg, OEMs) | **Confirmed** |
| **DGX Station for Windows (GB300 Grace-Blackwell Ultra)** | 72-core Grace (Arm) | Blackwell Ultra (B300), ~20 PFLOPS AI | 252 GB HBM3e + 496 GB LPDDR5X = **748 GB coherent** | **~7.1 TB/s** (HBM3e side; shipping unit uses 7-of-8 HBM stacks, ~12% below full GB300) | trillion-param-class local inference | ~**$85k–$97k** (MSI XpertStation WS300; NVIDIA price not official) | **Q4 2026** (HP targeting Aug); ASUS, Dell, GIGABYTE, MSI, Supermicro | **Confirmed product, shipping soon** |

**Roadmap (confirmed framing, specifics not disclosed):** Huang committed to a Spark chip in *every future generation*: Gen 1 Grace-Blackwell (now) → Gen 2 **Vera Rubin RTX Spark with LPDDR6** → Gen 3 **Rosa Feynman**. LPDDR6 is the most credible path to higher consumer bandwidth, but **no GB/s figures or dates** were given. Treat Rubin/Feynman bandwidth gains as promised-not-quantified.

**Naming note for the talk:** the chip widely leaked as "N1 / N1X" was officially branded **RTX Spark** at launch. The top N1X SKU is essentially the GB10 in a Windows-on-ARM PC form factor. Use "RTX Spark"; mention "N1X" only as the rumor name.

---

## 2. THE KEY QUESTION — does it move the needle for capable models at home?

**Bandwidth gates decode.** LLM token generation is memory-bandwidth-bound: each token streams the active weights from memory. Tokens/sec for a dense model scales with bandwidth ÷ active-bytes-per-token. So bandwidth is the right lens, and here NVIDIA ARM consumer hardware sits at the bottom of the stack:

| Platform | Memory bandwidth | Tier |
|---|---|---|
| RTX Spark (top) / DGX Spark GB10 | **~273 GB/s** | low |
| Apple M5 (base, Oct 2025) | 153.6 GB/s | low |
| Apple M5 Pro (Mar 2026) | ~307 GB/s | low-mid (beats RTX Spark) |
| Apple M5 Max 32-core GPU (Mar 2026) | ~460 GB/s | mid |
| Apple M5 Max 40-core GPU (Mar 2026) | **~614 GB/s** | mid (~2.25× RTX Spark) |
| RTX 5080 (16 GB GDDR7) | ~960 GB/s | high |
| RTX 5090 (32 GB GDDR7) | **~1,792 GB/s (~1.79 TB/s)** | high (~6.6× RTX Spark) |
| DGX Station GB300 (HBM3e) | ~7,100 GB/s | data-center-on-desk |

**Real measured tokens/sec on DGX Spark / GB10 (Signal65 first-look, Oct 2025; corroborated by NVIDIA dev-forum + Apertus):**
- **Llama 3.3 70B (dense)** — **~5.2 tok/s** decode (FP4 TensorRT-LLM); ~3.8 tok/s (INT4 llama.cpp); ~2.7 tok/s in some configs. TTFT <0.2s (FP4). **This is the headline weakness: a 70B dense model is sluggish.**
- **GPT-OSS 120B (sparse MoE)** — **~32–33 tok/s** decode (4-bit). Far faster than the 70B *because* MoE activates few params/token, so it dodges the bandwidth wall. Worth flagging: the bottleneck bites *dense* models hardest.
- General rule (multiple reviewers): <20B = interactive (15–40 tok/s); 20–70B dense = usable-but-slow (3–10 tok/s).
- RTX 5090 for contrast: ~213 tok/s single-stream on a comparable mid-size model, 10k+ tok/s prefill — a different league for raw speed (but only 32 GB VRAM, so it can't *hold* a 70B+ model the way the 128 GB unified box can).

**Where NVIDIA ARM WINS:**
- **CUDA-native local dev on ARM** — full NVIDIA software stack (TensorRT-LLM, CUDA, NIM) on a Windows/ARM laptop. This is the real story: the data-center programming model on a personal device. Apple/MLX can't run CUDA.
- **Capacity over speed** — 128 GB unified lets you *load* models a 16–32 GB discrete GPU simply can't (70B–120B, big context, fine-tuning/QLoRA — DGX Spark hit ~5,079 tok/s QLoRA fine-tune throughput on Llama-70B).
- **FP4 + 5th-gen Tensor Cores**, 1 PFLOP — strong *compute* (prefill, fine-tune, batch/concurrency), where it's not bandwidth-starved.
- **Ecosystem / availability / Windows-on-ARM at scale** — 30+ laptops, ~10 desktops, every major OEM, Microsoft co-launch.

**Where NVIDIA ARM LOSES:**
- **Big *dense* model decode speed** — 273 GB/s caps it at single-digit tok/s on 70B dense. An M5 Max (614 GB/s) is ~2.25× the bandwidth; a 5090 is ~6.6×. For "fast chat with a big model at home," Apple Silicon and discrete GPUs win.
- **Price right now** — DRAM crunch (below) makes the 128 GB the expensive part.

---

## 3. Strategic framing for the talk

**Yes, it strengthens "the frontier is coming home" — but as an *access/ecosystem* arc, not a *speed* arc.** The honest, defensible thesis: NVIDIA is putting its *data-center architecture and programming model* (Grace ARM + Blackwell + CUDA, the exact stack behind frontier training) onto a device you own and a Windows laptop you can buy. The capability *class* is coming home; the *decode speed* for the biggest dense models is still gated by consumer memory bandwidth. That tension is itself the Act I "lag" point — the hardware path home is real and accelerating, the last gap is bandwidth.

**Quotable framing (all June 1, 2026, Computex/GTC Taipei):**
- **Satya Nadella (Microsoft CEO):** *"Our goal is to deliver unmetered intelligence to every home and every desk with Windows. RTX Spark marks a real breakthrough towards that vision."* — near-perfect for "the frontier is coming home."
- **Jensen Huang:** *"The PC is being reinvented. For forty years, you launched apps... With RTX Spark and Microsoft Windows, you ask — and the PC does the work."*
- **Jensen Huang:** *"Local agents. Frontier models. Creative workflows. RTX games. All on a laptop. This is the new PC. The personal AI computer."* — note he explicitly says *"Frontier models … on a laptop."*
- DGX Spark / DGX Station positioning: NVIDIA's own product line is **"a Grace Blackwell AI supercomputer on your desk"** / **"personal AI supercomputer"** (originally previewed as **"Project DIGITS"** at CES Jan 2025).
- DGX Station for Windows newsroom framing: *"a trillion-parameter AI supercomputer on every enterprise desk."*

---

## 4. Honest caveats — what NOT to overclaim

1. **Bandwidth, not TOPS, gates home LLM speed.** RTX Spark's 1 PFLOP FP4 sounds huge; the ~273 GB/s memory bus is what limits 70B-class dense decode to single digits. Lead with bandwidth when judging local-LLM impact.
2. **RTX Spark consumer bandwidth = DGX Spark bandwidth (~273 GB/s).** It does NOT fix the bottleneck our June 2 research flagged — it ports the *same* memory-limited GB10-class profile into laptops. The "600 GB/s" figure circulating is **NVLink-C2C CPU↔GPU interconnect**, *not* memory bandwidth — don't conflate them.
3. **MoE vs dense matters.** The 120B-MoE-at-33-tok/s number is real but misleading if presented as "120B models are fast on this." Dense 70B is ~5 tok/s. Be specific.
4. **Pricing is rumored / inflated by the DRAM crunch.** N1X ≥$2,899 and N1 ≥$1,799 are **Morgan Stanley estimates, NOT NVIDIA-confirmed.** 2026 DRAM contract prices jumped 90–95% in Q1 and a forecast further 58–63% this quarter; LPDDR5X saw record QoQ hikes; memory is now ~35% of PC build cost (up from 15–18%). DGX Spark already took a $700 hike to $4,699 citing memory. SK Group chair: shortage "through 2030." A 128 GB unified box is expensive *because of* the memory, exactly when memory is most expensive.
5. **RTX Spark hasn't shipped.** Platform unveiled June 1 2026; products land **fall 2026**. Real consumer tok/s benchmarks don't exist yet — current numbers are from the GB10 DGX Spark, which the top RTX Spark SKU mirrors. Say "based on the GB10 it's built on."
6. **DGX Station GB300 is not "home" hardware.** 748 GB coherent, 7.1 TB/s, ~$85k–$97k, Q4 2026 — a deskside *enterprise* workstation. Real but doesn't support a consumer "models at home" claim.
7. **Future roadmap is qualitative.** Rubin (LPDDR6) and Rosa Feynman are committed but **no bandwidth numbers or dates**. LPDDR6 is the credible fix for the bandwidth gap — frame it as "the path NVIDIA has signaled," not a delivered spec.

---

## Sources
- Tom's Hardware — RTX Spark Superchip unveiled at Computex 2026 (Arm + Blackwell + 128GB): https://www.tomshardware.com/laptops/nvidia-unveils-rtx-spark-superchip-at-computex-2026-new-platform-promises-to-turn-windows-into-an-agentic-ai-os-with-arm-cpu-blackwell-gpu-and-128gb-unified-memory (Jun 1 2026)
- NVIDIA Newsroom — NVIDIA & Microsoft Reinvent Windows PCs / RTX Spark (Nadella + Huang quotes, specs, fall 2026, OEMs): https://nvidianews.nvidia.com/news/nvidia-microsoft-windows-pcs-agents-rtx-spark (Jun 1 2026)
- NVIDIA Blog — GTC Taipei at Computex 2026 live (RTX Spark 6,144 CUDA, 1 PFLOP; DGX Station; quotes): https://blogs.nvidia.com/blog/nvidia-gtc-taipei-computex-2026-news/ (Jun 1 2026)
- Tom's Hardware — RTX Spark roadmap (Gen1 Grace-Blackwell → Rubin/LPDDR6 → Rosa Feynman; "every future generation"): https://www.tomshardware.com/pc-components/cpus/nvidia-unveils-dgx-sparrk-roadmap-for-laptops-and-desktop-pcs-at-computex-2026-three-generations-outlined-rubin-followed-by-rosa-feynman (Jun 1 2026)
- Tom's Hardware — N1/N1X spec leak (273 GB/s, 256-bit, 20-core, 6,144 CUDA, top SKU = rebadged GB10): https://www.tomshardware.com/pc-components/cpus/nvidias-long-awaited-n1-n1x-soc-specs-leak-ahead-of-computex-launch-n1-to-feature-up-to-20-arm-based-cores-standard-n1-equipped-with-12-and-10-core-configs (May 31 2026)
- Notebookcheck — N1X/N1 full leak (256-bit LPDDR5X-8533 ≈ 273 GB/s, 16ch, 48 SMs): https://www.notebookcheck.net/Nvidia-s-N1X-and-N1-processors-leak-in-full-ahead-of-launch.1311497.0.html (May 2026)
- VideoCardz — RTX Spark/N1X pricing (Morgan Stanley ≥$2,899 / ≥$1,799, unconfirmed): https://videocardz.com/newz/nvidia-rtx-spark-laptops-may-start-above-1799-n1x-systems-reportedly-above-2899 (Jun 2026)
- Signal65 — DGX Spark first look benchmarks (70B ~5.2 tok/s FP4; 120B MoE ~32–33 tok/s; 273 GB/s): https://signal65.com/research/nvidia-dgx-spark-first-look-a-personal-ai-supercomputer-on-your-desk/ (Oct 2025)
- NVIDIA Developer Forums — Llama 70B at ~3 tok/s on GB10: https://forums.developer.nvidia.com/t/trouble-with-llama-70b-3-3-instruct-fp8-model-at-3-tokens-per-second/360643
- Tom's Hardware — DGX Spark $700 hike to $4,699 (memory-driven): https://www.notebookcheck.net/Nvidia-GB10-powered-DGX-Spark-with-128-GB-LPDDR5X-memory-gets-700-price-hike.1236870.0.html (2026)
- Tom's Hardware — DRAM crunch & local agentic computing (RTX Spark/Gorgon Halo, 58–63% further hike, memory = 35% of PC cost, shortage "through 2030"): https://www.tomshardware.com/pc-components/dram/amds-gorgon-halo-pushes-on-device-ai-memory-to-192gb-as-dram-prices-hit-15-year-high (Jun 3 2026)
- Wikipedia — Apple M5 family bandwidth (M5 153.6 / M5 Pro 307 / M5 Max 460–614 GB/s): https://en.wikipedia.org/wiki/Apple_M5
- Apple Newsroom — M5 Pro & M5 Max debut (Mar 3 2026): https://www.apple.com/newsroom/2026/03/apple-debuts-m5-pro-and-m5-max-to-supercharge-the-most-demanding-pro-workflows/
- Runpod / Puget Systems / hardware-corner — RTX 5090 1.79 TB/s, ~213 tok/s; RTX 5080 960 GB/s ~132 tok/s: https://www.runpod.io/articles/guides/nvidia-rtx-5090 ; https://www.pugetsystems.com/labs/articles/nvidia-geforce-rtx-5090-amp-5080-ai-review/
- ServeTheHome / TechRadar — DGX Station GB300 (748 GB coherent, 252 GB HBM3e @ 7.1 TB/s; MSI WS300 ~$85k–$97k; Q4 2026): https://www.servethehome.com/nvidia-dgx-station-systems-available-at-last-gb300-gb200-workstations-for-your-desktop/ ; https://www.techradar.com/pro/msi-re-launches-usd85-000-nvidia-dgx-station-workstation-with-the-nvidia-gb300-ultra-a-pair-of-400gbe-lan-ports-and-768gb-of-ram
- NVIDIA Newsroom — DGX Station for Windows "trillion-parameter AI supercomputer on every enterprise desk": https://nvidianews.nvidia.com/news/nvidia-dgx-station-for-windows-puts-a-trillion-parameter-ai-supercomputer-on-every-enterprise-desk
