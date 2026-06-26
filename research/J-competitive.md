# J – Competitive Map: "The Frontier Is Coming Home"
_Research sweep for AIE World's Fair 2026 talk by Dylan Couzon / Qdrant_
_Generated: June 2, 2026_

---

## DIFFERENTIATOR STATEMENT

**The single sentence that makes this talk distinct from everything else:**

> Every existing piece covers the model half of local AI or the hardware half — none synthesizes the temporal inversion: vector memory was consumer-ready years before frontier models were, which means the missing piece that finally makes the local AI stack complete is already here and already shipping in Qdrant Edge.

---

## COMPETITIVE MAP

---

### 1. Austin Lyons / Chipstrat — "When Frontier AI Goes From Cloud to Desk in Five Years"
**URL:** https://www.chipstrat.com/p/when-frontier-ai-goes-from-cloud  
**Date:** January 8, 2026  
**Author:** Austin Lyons (independent semiconductor analyst, ~15k Substack subscribers)

**Thesis:**
Frontier AI model capability follows a repeatable ~5-year trickle-down cadence from cloud clusters to desktop workstations. The 2026 cycle brings GPT-4-class inference onto the desk via Nvidia DGX Spark and DGX Station. Key line: *"Models that could only run on AI clusters eventually trickled down to the edge."*

**Hardware cited:**
- Ryzen AI Max+ (laptop NPU, capable of 7B–70B with quantization)
- Nvidia DGX Spark (~$4K–$100K range, GB300)
- Nvidia DGX Station: GB300 GPU, 288 GB HBM3e, 496 GB LPDDR5X — "AI server-grade price tag of plausibly $30–100K"
- Dell Pro Max with GB300, liquid-cooled

**Timeline logic:**
Five-year cadence: 2019 cloud debut → 2024 GPT-2 arrives on laptops; 2021 GPT-3 era → 2026 GPT-4 arrives on workstation. The article treats the cadence as structural, not accelerating.

**What it omits — confirmed:**
Zero mention of: vector search, RAG, retrieval-augmented generation, on-device memory, context-locality, privacy as a workload driver, or the infrastructure side of local AI. The entire piece is inference-centric (compute, parameters, hardware specs). Memory/retrieval is a complete blind spot.

**Cite-or-differentiate verdict:** CITE AND LEAPFROG
- Cite for the cadence data and hardware specs — saves you 3 slides of sourcing work.
- Leapfrog on three axes: (1) accelerating timeline — Epoch AI data puts the lag at 6–12 months in 2025, not 5 years; (2) the piece is workstation/server-grade, not true consumer edge; (3) it has no answer for what a local model *does* with memory — our talk fills that gap entirely.

---

### 2. Epoch AI — "Frontier AI performance becomes accessible on consumer hardware within a year"
**URL:** https://epoch.ai/data-insights/consumer-gpu-model-gap  
**Date:** August 15, 2025  
**Author:** Epoch AI research team

**Thesis:**
Open-weight models runnable on a single consumer GPU match frontier performance within 6–12 months of frontier debut. The lag measured across four benchmarks: GPQA-Diamond 7.4 months, MMLU-Pro 7.3 months, AA Intelligence Index 6.3 months, LM Arena Elo 12.4 months. Driven by open-weight scaling parity and distillation. Key quote: *"Using a single top-of-the-line gaming GPU like NVIDIA's RTX 5090 (under $2500), anyone can locally run models matching the absolute frontier."*

**Hardware cited:**
RTX 4090 (~28B parameter ceiling), RTX 5090 (~40B ceiling).

**What it omits:**
No mention of memory, retrieval, RAG, vector search, or context-locality. The piece is purely benchmark-performance oriented — it measures capability lag but does not address what those on-device models need to be actually useful (persistent memory, retrieval, personal context).

**Cite-or-differentiate verdict:** CITE AS EVIDENCE
Best empirical source for the "lag is now months, not years" claim. Contradicts Chipstrat's five-year framing with hard data — use both together to show the cadence is accelerating. Then pivot: *this data shows the model half arrived; here's the memory half that was waiting.*

---

### 3. ObjectBox — "On-Device Vector Databases in 2026"
**URL:** https://objectbox.io/262454-2/  
**Date:** May 8, 2026  
**Author:** ObjectBox team (competitor/peer)

**Thesis:**
On-device vector databases have transitioned from experimental to essential infrastructure. NPUs are "no longer a differentiator but a standard" on flagship phones since 2025. Embedding models like EmbeddingGemma (308M) and Qwen3 Embedding (0.6B) are "MTEB-competitive and fit in a fraction of mobile RAM." Regulatory pressure (EU AI Act full enforcement August 2026) and cloud cost concerns are accelerating adoption.

**What it omits:**
Makes no argument about the timeline of readiness (memory-first inversion). Treats vector search on device as a current-state product decision, not as a historical inflection point. No synthesis with model capability lag. Primarily a product/market piece, not a thesis about why *now* is the moment.

**Cite-or-differentiate verdict:** DIFFERENTIATE (competitor)
ObjectBox is a direct product competitor to Qdrant Edge. Their piece validates the market (use as proof point) but frames it as "here's how to pick an on-device vector DB" — not "here is why the entire local AI stack only became complete in 2025–26." Our frame is higher altitude and more defensible.

---

### 4. Qualcomm — "Ecosystem of You" (Snapdragon Summit 2025)
**URL:** https://www.qualcomm.com/news/onq/2025/09/edge-essential-role-future-of-ai-snapdragon-summit-2025  
**Date:** September 2025  
**Author:** Qualcomm (CEO Cristiano Amon keynote)

**Thesis:**
On-device agentic AI at the edge creates a "dynamic adaptive network of intelligence" personalised per user. Snapdragon devices will run "personalized knowledge graphs" via "Personal Scribe" and expanded NPU capabilities. Privacy and personalisation are co-equal drivers.

**What it omits:**
Vendor keynote — no treatment of the capability lag timeline or the historical inversion argument. "Personal context" is discussed as a feature benefit, not as a structural argument about why local memory infrastructure preceded local model capability. No mention of vector databases or embedding models specifically.

**Cite-or-differentiate verdict:** CITE AS PROOF POINT (ally)
Qualcomm is validating the market from the hardware side. Cite the "Ecosystem of You" framing as evidence that the biggest chip company in mobile is betting on the same thesis. We own the software/infrastructure argument; they own the silicon roadmap.

---

### 5. Apple (WWDC 2025) — Foundation Models Framework + On-Device Personal Context
**URL:** https://machinelearning.apple.com/research/introducing-apple-foundation-models  
**Date:** June 2025 (WWDC 25)  
**Author:** Apple

**Thesis:**
Apple's on-device Foundation Models framework enables entirely on-device processing with access to personal context (notifications, emails, messages) that cloud models are explicitly denied. Real-time translation, personalized search, and dynamic generation all run on Neural Engine.

**What it omits:**
Apple frames this entirely around their own models and framework. No treatment of third-party vector search, open-weight model ecosystem, or the general argument about why local AI is now a complete stack. Privacy is a marketing claim, not a structural argument about the readiness sequencing of memory vs. models.

**Cite-or-differentiate verdict:** CITE AS PROOF POINT (ally)
Apple's "personal context denied to cloud" framing is the most mainstream version of our context-locality argument — cite it to show the thesis resonates at consumer scale. We extend it: not just Apple's proprietary context, but any user's context, any model, any platform.

---

### 6. EXO Labs — "Run Frontier AI Locally" (GitHub + product)
**URL:** https://exolabs.net / https://github.com/exo-explore/exo  
**Date:** Founded March 2024, active through 2026

**Thesis:**
Cluster multiple consumer machines (especially Apple Silicon Macs) via RDMA over Thunderbolt 5 to run frontier-scale models (DeepSeek v3.1 671B, Kimi K2) locally. Framing: democratize frontier inference without cloud dependency.

**What it omits:**
Pure inference play — no memory/retrieval layer, no treatment of the capability lag timeline as a thesis. "Local frontier" is a technical capability demonstration, not an argument about why the *moment* is now, or about the memory half.

**Cite-or-differentiate verdict:** DIFFERENTIATE (adjacent)
EXO is a technical tool, not a thesis. Useful as a concrete example of "frontier inference is already local" but it doesn't touch our core claim (memory inversion, context-locality). Not a scoop risk.

---

### 7. Dev.to / Devin Rosario — "RAG on Mobile: Local Vector DBs and Smart Search 2026"
**URL:** https://dev.to/devin-rosario/rag-on-mobile-local-vector-dbs-and-smart-search-2026-1ad7  
**Date:** 2026

**Thesis:**
Practical how-to: run RAG on mobile using local embedding models (EmbeddingGemma 308M, Qwen3 Embedding 0.6B) and local vector databases, with NPU acceleration. Emphasises offline capability, privacy, and EdgeRAG's IVF-DISK indexing for memory-constrained devices.

**What it omits:**
Tactical implementation guide — no historical framing, no timeline argument, no synthesis of why *now*. Does not make the "memory was ready first" inversion claim.

**Cite-or-differentiate verdict:** DIFFERENTIATE (practitioner piece)
Validates technical feasibility from the ground up. We fly at thesis altitude; this is implementation altitude. Cite as evidence the stack is working in practice.

---

### 8. EdgeRAG paper (arXiv 2412.21023)
**URL:** https://arxiv.org/html/2412.21023v1  
**Date:** December 2024

**Thesis:**
Academic paper proposing IVF-DISK indexing and embedding caching for mobile RAG workloads. Addresses memory footprint problem (vector DB holding 5.23M records = 18.5 GB index, too large for 4–12 GB mobile RAM).

**What it omits:**
Academic/systems paper, not a thesis talk. No historical framing. No "inversion" claim. No argument about why the moment is now.

**Cite-or-differentiate verdict:** CITE AS TECHNICAL EVIDENCE
Confirms that the engineering community is actively solving on-device memory constraints. Strengthens "the infrastructure half is being built" but doesn't scoop the strategic framing.

---

## PRIOR ART PRESSURE TEST

### Claim (a): "Memory was local-ready BEFORE the models were"

**Verdict: UNCLAIMED as a thesis, but the underlying facts are widely distributed.**

No piece found that explicitly frames the *inversion* — that Chroma/Qdrant/Weaviate could run on a 16GB laptop CPU in 2022–23, while the first usable local LLM (LLaMA 7B via llama.cpp) only became practical in March 2023, and a genuinely capable local model didn't land until Mistral 7B in September 2023. The sequence is documentable and nobody has made it the spine of an argument. Closest: the DEV.to RAG-on-mobile piece and ObjectBox piece describe the current state of on-device memory as "ready," but neither frames the chronology as an inversion or uses it rhetorically.

**Risk:** A well-researched practitioner could reconstruct this from public dates. The claim is not patentable — it's a framing move. Its value is in being said *first on a main stage*, which this talk can be.

---

### Claim (b): Hardware lag + on-device memory + context-locality as a unified frame

**Verdict: UNCLAIMED as a synthesis. The pieces exist; no one has assembled them.**

- The lag data exists: Epoch AI (Aug 2025) measures it at 6–12 months.
- On-device memory infrastructure is documented: ObjectBox, EdgeRAG, Qdrant Edge (July 2025).
- Context-locality / privacy argument exists: Apple WWDC 2025, Qualcomm Summit 2025.
- The Chipstrat piece covers hardware trickle-down but ignores memory.

No single piece combines all three into a unified argument. This is the genuine originality in the talk's structure. The risk is not prior art — it's that someone writes this synthesis between now and the talk date (June 29–July 2, 2026).

---

## SOURCES

- Austin Lyons / Chipstrat: https://www.chipstrat.com/p/when-frontier-ai-goes-from-cloud (Jan 8, 2026)
- Epoch AI, "Frontier AI performance becomes accessible on consumer hardware within a year": https://epoch.ai/data-insights/consumer-gpu-model-gap (Aug 15, 2025)
- ObjectBox, "On-Device Vector Databases in 2026": https://objectbox.io/262454-2/ (May 8, 2026)
- Qualcomm Snapdragon Summit 2025: https://www.qualcomm.com/news/onq/2025/09/edge-essential-role-future-of-ai-snapdragon-summit-2025 (Sep 2025)
- Apple Foundation Models / WWDC 2025: https://machinelearning.apple.com/research/introducing-apple-foundation-models (Jun 2025)
- EXO Labs: https://exolabs.net / https://github.com/exo-explore/exo (2024–2026)
- EdgeRAG arXiv: https://arxiv.org/html/2412.21023v1 (Dec 2024)
- Qdrant Edge announcement: https://qdrant.tech/blog/qdrant-edge/ (Jul 29, 2025)
- DEV.to RAG on Mobile: https://dev.to/devin-rosario/rag-on-mobile-local-vector-dbs-and-smart-search-2026-1ad7 (2026)
- AIE World's Fair 2026 schedule: https://www.ai.engineer/worldsfair/2026 (Jun 29–Jul 2, 2026)
