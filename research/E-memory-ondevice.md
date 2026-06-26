# Stream E — Memory & On-Device Retrieval

**Talk:** "The Frontier Is Coming Home" (AIE World's Fair, Dylan Couzon / Qdrant).
**Stream owner:** Claude. **Date compiled:** 2026-06-02.
**Mandate:** map the 2025–26 memory discourse; build the "memory is the other half"
case; spec tiny on-device embeddings; spec on-device vector search + establish
claim C5 (retrieval was local-ready before LLMs); research **Qdrant Edge carefully
and conservatively**; assess the privacy/sovereignty narrative.

**Status key:** ✅ verified (primary source) · 🟡 verified-but-secondary/marketing ·
⚠️ contested/needs care · ❓ unverified.

---

## 0. The one-line spine for this stream

> A model that can reason but can't remember is a stranger every time you talk to
> it. Capability is the half everyone watches. **Memory is the other half — and
> the retrieval stack that delivers it has been runnable on-device since before
> local LLMs existed.** HNSW (2016), FAISS (2017), Sentence-BERT/MiniLM (2019–20)
> all predate usable local LLMs (~2023). When reasoning *and* memory both run
> locally, your context never leaves the device.

The 2025–26 field has independently converged on this: "context engineering" has
displaced "prompt engineering," "memory is the moat" is a stated thesis, and the
whole agent-infra market reframed RAG → **agentic memory**. The talk doesn't have
to argue memory matters — it has to argue the *on-device* half is underwatched.

---

## 1. The 2025–26 "memory" discourse — the map

Memory went from a feature to **the** agent-infrastructure category in ~12 months.

### 1a. The thought-leader takes (quotable, attributed)

**Andrej Karpathy — "LLM OS" / context window = RAM, embeddings DB = disk.**
The foundational framing for the whole talk. Two primary tweets:
- Sept 28, 2023: "a more complete picture is emerging of LLMs not as a chatbot,
  but **the kernel process of a new Operating System**" — orchestrating I/O across
  modalities, a code interpreter, browser, and crucially "**embeddings database for
  files and internal memory storage**."
  (https://x.com/karpathy/status/1707437820045062561, 2023-09-28)
- Nov 10, 2023: "LLM OS. … Specs: - LLM: GPT-4 Turbo … - **RAM: 128Ktok** -
  **Filesystem: Ada002** [embeddings]." Concludes: "looking at LLMs as chatbots is
  the same as looking at early computers as calculators."
  (https://x.com/karpathy/status/1723140519554105733, 2023-11-10)
- **Why it's gold for us:** Karpathy himself put the *embeddings database* in the OS
  diagram as the model's memory/disk. The talk's "Qdrant Edge = the memory" is
  literally the disk in Karpathy's LLM OS — local. Software 3.0 reframing: weights =
  CPU, context window = RAM, retrieval = reading from a "semantic disk on demand."

**Harrison Chase / LangChain — "the rise of context engineering."**
- Blog post "The rise of context engineering," 2025-06-23
  (https://blog.langchain.com/the-rise-of-context-engineering/ →
  https://www.langchain.com/blog/the-rise-of-context-engineering).
- Definition: "Context engineering is building **dynamic systems** to provide the
  right information and tools in the right format such that the LLM can plausibly
  accomplish the task."
- **The killer line (use this):** as models get better, when an agent fails it's
  *"more often than not"* because it lacked the right **context**, not because the
  model wasn't capable. I.e. **the bottleneck is moving from the model to the
  context** — exactly the talk's "other half" thesis, from the person who runs the
  biggest agent framework.
- Memory is named as a core context-engineering primitive: **short-term** (conversation
  summaries) and **long-term** (retrieving user prefs / facts from prior conversations).
- Also surfaced 2026 in a Sequoia talk framed as **"Context engineering is the new AI
  moat"** (https://www.startuphub.ai/ai-news/ai-video/2026/context-engineering-is-the-new-ai-moat-langchains-harrison-chase-on-long-horizon-agents).

**swyx / Latent Space — coined the "AI Engineer."** "The Rise of the AI Engineer"
(June 2023) defined the discipline this talk's audience belongs to; RAG is named
"the bread and butter of AI Engineering" in the 2025 reading list
(https://www.latent.space/p/2025-papers). Useful for audience-fit, less for a memory
one-liner. Software 3.0 framing co-developed with Karpathy
(https://www.swyx.io/ai-landscape).

**"Memory is the moat" — the explicit thesis.** Articulated as a talk title
("Memory Is the Moat: designing AI agents that remember, retrieve, and reason,"
G.P. Prudhvi / EPAM, Open Source AI meetup, Nov 2025,
https://hasgeek.com/fifthelephant/osai-hyd-meetup/schedule/...) and in The New Stack,
"Memory for AI Agents: A New Paradigm of Context Engineering"
(https://thenewstack.io/memory-for-ai-agents-a-new-paradigm-of-context-engineering/).
The strongest *why*: **personalization + cross-platform coherence**. Users move
between ChatGPT, Claude, and domain agents and expect their history/preferences to
follow. Whoever owns persistent memory owns the relationship — that's the moat.

**The sharpest "why memory is the bottleneck now" articulation (for slide):**
> "If you asked an AI engineer in January 2025 what the biggest challenge in
> building agents was, they'd say *reasoning* or *hallucination*. Ask the same
> question in December 2025 and the answer is increasingly *memory*."
(mem0, "State of AI Agent Memory 2026,"
https://mem0.ai/blog/state-of-ai-agent-memory-2026). 🟡 vendor blog, but it's the
cleanest one-sentence statement of the shift. Attribute, don't assert as fact.

### 1b. The product/infra landscape

**Consumer assistants shipped memory in 2024–26 — proof the majors agree it's the
bottleneck:**
- **ChatGPT memory:** launched Feb 2024, broad rollout Sept 2024; on **2025-04-10**
  expanded to **reference *all* past conversations** (saved memories + chat-history
  insights) (https://openai.com/index/memory-and-new-controls-for-chatgpt/;
  https://techcrunch.com/2025/04/10/openai-updates-chatgpt-to-reference-your-other-chats/).
  Free-tier memory rolled out mid-2025.
- **Claude memory:** Team/Enterprise Sept 2025; Pro/Max **Oct 2025**; **all users
  incl. free 2026-03-02**; "incognito" mode added (https://support.claude.com/en/articles/12138966-release-notes;
  https://simonwillison.net/2025/Sep/12/claude-memory/). Plus Projects (project-scoped
  context). **Talk point:** the labs themselves bolted memory on *after* the
  reasoning — empirical proof memory is the missing half.

**The memory-infra startups (the "agentic memory" category):**
- **Letta (ex-MemGPT).** MemGPT paper "Towards LLMs as Operating Systems"
  (arXiv:2310.08560, Oct 2023) → renamed **Letta, Sept 2024, $10M seed (Felicis,
  Founders Fund, YC)** (https://www.letta.com/blog/memgpt-and-letta). Architecture =
  **virtual context management** à la OS memory: **Core Memory** (always in context)
  + **Archival Memory** (a *vector database* for long-term recall). Most explicitly
  "OS for LLMs" of the bunch. Note: their archival store is exactly the on-device
  retrieval slot.
- **mem0.** $24M Series A, Oct 2025 (Basis Set; YC, Peak XV, GitHub Fund). **AWS
  selected mem0 as memory provider in the AWS Agent SDK.** Multi-store: vector +
  graph + key-value. Research paper at ECAI 2025 (arXiv:2504.19413).
- **Zep.** Temporal knowledge graph (tracks how facts change over time).
- **Cognee.** Graph + vector "memory layer." Frequently compared alongside the above.
- **Market sizing (🟡 single vendor source, treat as directional):** mem0 cites the
  agent-memory infra market at ~$6.3B (2025) → ~$28.5B (2030), ~35% CAGR.

**Research convergence:** "Memory in the Age of AI Agents: A Survey" (arXiv:2512.13564,
Dec 2025) proposes a unified taxonomy (form/function/dynamics) — memory now has its
own survey literature, benchmarks (LoCoMo, LongMemEval), and leaderboards.

### 1c. The benchmark evidence that memory > brute-force context (LoCoMo)

mem0's ECAI 2025 paper (arXiv:2504.19413) — first broad head-to-head of 10 memory
approaches on **LoCoMo** (1,540 Qs: single-hop, multi-hop, open-domain, temporal):
- **Structured memory beats full-context AND naive RAG** on the accuracy/latency/cost
  frontier. mem0: ~66.9% acc, **~91% lower p50 latency** and **>90% lower token cost**
  vs full-context; +26% (LLM-as-judge) over OpenAI memory. Standard RAG ≈ 61.0%.
- **🟡 vendor benchmark on their own method — cite as "the vendor's own benchmark,"
  not neutral truth.** But the *direction* (selective retrieval > stuffing everything
  into the window) is corroborated broadly (see §2b). This is the empirical hook for
  "retrieval beats long-context on cost/latency at scale."

---

## 2. Why memory is "the other half" — and underwatched

### 2a. The intellectual case (build it like this)

1. **Capability and memory are orthogonal axes.** Scaling/distillation improve what a
   model *can do in one forward pass*. Neither gives it *persistence*. A 70B model
   with no memory and a 3B model with good memory are different products. The field's
   attention (leaderboards, MMLU, benchmarks) is almost entirely on the capability axis.
2. **A stateless reasoner is a stranger.** Without memory each session starts from
   zero — re-explain who you are, your codebase, your preferences. Karpathy's "Memento"
   framing: brilliant within the context window, total amnesia the moment it clears
   (https://www.mindstudio.ai/blog/software-3-0-explained-karpathy-context-window-ram-model-weights-cpu).
3. **The labs voted with their roadmaps.** ChatGPT and Claude both shipped memory
   *after* the reasoning was good (2024–26). If raw capability were sufficient, they
   wouldn't have. Memory is the thing they had to add to make a capable model *useful*.
4. **The bottleneck moved.** Chase: agent failures are now "more often than not"
   context failures, not model failures. When the model stops being the limiting
   reagent, the limiting reagent is what you feed it — i.e. memory/retrieval.
5. **The asymmetry of attention = the opportunity.** Everyone benchmarks capability;
   the memory layer is comparatively unglamorous and underwatched — yet it's been
   *solved and local-ready for years* (§4, C5). That's the talk's edge.

### 2b. The counter-arguments — and how to pre-empt them

**"Long context windows make retrieval obsolete."** The strongest objection. When
Gemini 1.5 Pro shipped a 1M-token window, "RAG is dead" trended. Rebuttals, all 2025–26:
- **Cost at scale.** You pay to re-read the whole window every query. For a large
  corpus this is wildly more expensive than retrieving the relevant ~0.1%
  (https://co.tianpan.co/blog/2026-04-09-long-context-vs-rag-production-decision-framework;
  https://www.dataiku.com/stories/blog/is-rag-obsolete).
- **Latency.** Big-context calls spike latency; retrieval keeps queries ~sub-second
  (mem0 LoCoMo: ~91% lower latency vs full-context).
- **Freshness/scale.** A corpus bigger than the window, or one that updates, *requires*
  an index. You can't paste a growing personal history into every prompt forever.
- **Accuracy / "lost in the middle."** Retrieval improves citation accuracy and avoids
  mid-context degradation (arXiv:2407.16833, "RAG vs Long-Context: … Hybrid Approach").
- **Synthesis (the honest take):** it's not either/or — 2025 best practice **routes**
  between retrieval and long-context (EMNLP'24 "Self-Route"). **On-device, the case is
  even stronger:** the local model's context window is *smaller* than a frontier model's
  AND tokens cost compute/battery, so a tiny local retriever is the *only* way to give a
  small local model a large memory. Long context doesn't kill on-device retrieval — it
  makes it more necessary, because the device can't afford the window.

**"Memory is just RAG with a new name."** Partly fair — but agentic memory adds
write-back, forgetting/decay, temporal facts, and structured stores (graph/KV) on top
of vector search. For the talk, the substrate is the same: an embedding model + a
vector index, both of which run locally. Don't overclaim novelty; claim *locality*.

**"This is a privacy story, not a capability story."** Address head-on (§6): it's both.
Privacy is the *motivation*; on-device retrieval is the *mechanism* that makes the whole
"context never leaves the device" claim true rather than aspirational.

---

## 3. On-device embeddings — the tiny half (slide-ready spec table)

The point: usable embedding models are tiny, CPU-friendly, and (the oldest ones) have
run on a laptop for **~5–6 years**. Newest additions are explicitly "on-device."

| Model | Params | Dim | Disk (approx) | MTEB avg* | On-device note | Released |
|---|---|---|---|---|---|---|
| **all-MiniLM-L6-v2** | ~22.7M | 384 | **~80–90 MB** | **~56** (MTEB v1) | the default everywhere (LangChain, LlamaIndex, Chroma, Qdrant); CPU-fine | 2021 (lib 2019–20) |
| **bge-small-en-v1.5** | ~33M | 384 | ~130 MB | **~62** (MTEB v1) | small, faster than Nomic; strong English | 2023 |
| **bge-micro / bge-micro-v2** | ~17–22M | 384 | ~60–90 MB | mid-50s | even smaller BGE variants | 2023–24 |
| **nomic-embed-text-v1.5** | ~137M | 768 (Matryoshka 64–768) | ~274 MB | **~62.4** | open weights + data; truncatable dims | Feb 2024 |
| **EmbeddingGemma (300m)** | **308M** (~100M model + ~200M embed) | 768 (Matryoshka 512/256/128) | ~300 MB | **best open multilingual <500M on MTEB v2** | **<200 MB RAM quantized; <15 ms / 256 tok on EdgeTPU; 2K ctx; 100+ langs** — explicitly built for phones/laptops | **Sept 2025** |
| **model2vec — potion-base-32M** (static) | 32.3M | — | **~30 MB** | **~51.7** | **no GPU; static token-lookup, CPU only** | Oct 2024 |
| **model2vec — potion-base-8M / 2M** (static) | 8M / 2M | — | **~8 MB** (smallest on MTEB) | ~80–90% of MiniLM quality | up to **500× faster on CPU**, **50× smaller** than the distilled transformer | Oct 2024 |
| **potion-multilingual-128M** (static) | 128M | — | ~tens of MB | — | 101 languages, static/CPU | May 2025 |

\* **MTEB caveat (state it):** MTEB v1 and v2 (2026) scores are **not directly
comparable** — don't put MiniLM's v1 number next to EmbeddingGemma's v2 ranking as if
they're on one axis. For a slide, compare *within* a version or use the relative claim:
"these small models land within single-digit points of much larger ones, on a laptop."
Top of the board for context: Gemini Embedding 001 ≈ 68.3 (English MTEB), NV-Embed /
Qwen3-Embedding lead the heavyweight open tier — but those are server models. The
on-device tier (MiniLM→EmbeddingGemma) is the relevant comparison.

**The static-embeddings angle is the rhetorical gem.** model2vec / "potion" distills a
transformer into a **static token→vector lookup table**: an 8 MB file, **no GPU**,
**>20,000–30,000 sentences/sec on CPU** (vs ~hundreds/sec for MiniLM), retaining
~80–90% of quality (https://github.com/MinishLab/model2vec). This is the "embeddings so
cheap they run on anything" proof point. Even a microcontroller-class device can embed
text. (Newest research pushing the same idea further: SwiftEmbed, arXiv:2510.24793.)

**Sources:** all-MiniLM-L6-v2: https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2
(22.7M, 384-dim, ~80MB). EmbeddingGemma: https://developers.googleblog.com/introducing-embeddinggemma/
("<15ms … on EdgeTPU", "sub-200MB"), https://huggingface.co/blog/embeddinggemma (308M, 768,
Matryoshka, 2K ctx), arXiv:2509.20354. Nomic: https://huggingface.co/nomic-ai/nomic-embed-text-v1.5.
model2vec: https://github.com/MinishLab/model2vec (500× faster, 50× smaller, ~30MB best / ~8MB smallest).

---

## 4. On-device vector search — and Claim C5

### 4a. The local-retrieval stack

| Tech | What | First public | On-device fit |
|---|---|---|---|
| **HNSW** (graph ANN) | Hierarchical Navigable Small World — the index almost everyone uses | **arXiv 2016-03-30** (Malkov & Yashunin); IEEE TPAMI 2018 | pure in-memory graph; runs anywhere |
| **FAISS** | Meta's similarity-search library (IVF, PQ, HNSW) | **2017-03-29** (Meta/FAIR) | C++/Python, runs locally on CPU; the original "vector search on your machine" |
| **Sentence-BERT / sentence-transformers** | the lib that made usable sentence embeddings trivial | **EMNLP Nov 2019** (Reimers & Gurevych); all-MiniLM-L6-v2 ~2021 | CPU-runnable embeddings, the input to all the above |
| **sqlite-vec** | vector search as a SQLite extension; single file, zero-config, runs in-process on phones/browsers (WASM) | **v0.1.0 Aug 2024** (Alex Garcia) | the canonical "vector DB on a phone" today; 1M × 128-dim demo, binary quantization |
| **Qdrant** (server) | open-source Rust vector DB, custom filterable HNSW | 2021 | server; → **Qdrant Edge** is the embedded build (§5) |

### 4b. Index footprint (slide-ready math)

HNSW memory ≈ **vectors + graph + ~10–20% overhead**.
Rule of thumb: **~1.1 × (dim × 4 bytes + 8 × M) bytes/vector** (M = links/node).

For **384-dim float32, M=16:**
- raw vectors: `384 × 4 = 1,536 B` → **~1.54 GB / 1M vectors**; ~154 MB / 100k.
- graph: `8 × 16 = 128 B/vec` → ~128 MB / 1M.
- **Total ≈ ~1.8–2.0 GB for 1M vectors; ~180–200 MB for 100k** — both fit in laptop/
  phone RAM comfortably.
- **With quantization the headline gets dramatic:** int8 ≈ 4× smaller (~0.4 GB/1M);
  **binary quantization ≈ 32× smaller (~48 MB / 1M vectors of vector data)**. So a
  *million*-item personal memory index is tens-to-hundreds of MB on-device.
(Sources: https://lantern.dev/blog/calculator; https://zilliz.com/ai-faq/how-much-memory-overhead-...;
sqlite-vec binary-quantization 1M×128: https://www.marktechpost.com/2024/08/04/sqlite-vec-v0-1-0-released-...)

**Suggested slide line:** "100k memories ≈ ~50–200 MB. A million ≈ tens of MB binary-
quantized to ~2 GB float. Both fit on your phone. None of it phones home."

### 4c. Claim C5 — VERDICT: ✅ SUPPORTED (this is a strong, defensible claim)

> "On-device retrieval has been ready to run locally longer than the models have."

Timeline (all primary-sourced):
- **HNSW: 2016** (the index)
- **FAISS: March 2017** (local vector search library)
- **Sentence-BERT: Nov 2019**; **all-MiniLM-L6-v2 ~2021** (CPU-runnable embeddings)
- **vs. usable local LLMs: ~early 2023** (LLaMA leak Feb 2023 + llama.cpp Mar 2023 is
  the inflection where a capable model first ran on a laptop).

So the embedding + index half predates the locally-runnable reasoning half by **~3–7
years**. The retrieval stack wasn't waiting on a breakthrough — it was sitting on
laptops, *fully solved*, while everyone waited for the models to shrink.
**One caveat to keep it honest:** word2vec (2013) and FAISS pre-2017 internal work mean
"vector search existed earlier" — fine, it only *strengthens* C5. Don't overclaim a
single "birth date"; the claim is comparative (retrieval-local predates LLM-local), and
that is unambiguously true.

---

## 5. Qdrant Edge — careful, conservative, sourced

> **CONFIDENCE NOTE (read first):** The facts below come from Qdrant's own blog/press
> + reputable trade press (BusinessWire, Blocks & Files). They are **vendor/marketing
> primary sources**, not independent benchmarks. **As of the latest public source
> (Qdrant 2025 recap, 2025-12-17), Qdrant Edge is in BETA, not GA.** Treat the
> *architecture* claims (in-process, no background threads, Rust lineage) as
> well-supported; treat any *quantitative* footprint/latency numbers as **NOT publicly
> stated** — Qdrant has **not** published a specific MB or ms figure for Edge. **Do not
> invent or imply a number.** Dylan works at Qdrant; under-claiming here is safer than
> over-claiming, and he can confirm internals the public sources don't cover.

### What it is (✅ from official + trade sources)
- **Definition (Qdrant's words):** "a lightweight, **in-process** vector search engine
  designed for embedded devices, autonomous systems, and mobile agents," enabling
  "on-device retrieval with **minimal memory footprint, no background services**, and
  **optional synchronization with Qdrant Cloud**." (https://qdrant.tech/edge/)
- **Architecture (from the launch blog, https://qdrant.tech/blog/qdrant-edge/, 2025-07-29):**
  runs **"as a library, not a service"**; **"No background optimizers or update
  threads"**; **"All operations — including search and indexing — are synchronous and
  under the control of the application."** Built on Qdrant's existing Rust core.
- **Capabilities:** custom **filterable HNSW**; **hybrid search** (sparse + dense);
  **multivector** + **multimodal** (text/image/audio); **multitenancy** on a single
  device; in-memory, disk-backed, and hybrid modes (https://qdrant.tech/edge/).
- **Storage internals:** uses Qdrant's **Gridstore** key-value store (Rust; fixed-size
  blocks, mask layer, no compaction) — per Blocks & Files
  (https://blocksandfiles.com/2025/07/29/qdrant-gets-the-vector-database-edge/).
- **Positioning vs server/Cloud:** server/Cloud = networked, multi-node, background
  optimizers, horizontal scale. **Edge = single in-process library, app-controlled
  lifecycle, deterministic/synchronous, no server, optional Cloud sync as fallback for
  heavy queries** ("perform vector search locally with fallback to cloud," qdrant.tech/edge).
- **Targets:** robots/autonomous nav, mobile/offline assistants, kiosks/POS, IoT
  gateways, drones, wearables — "resource-constrained devices."
- **CEO quote (André Zayarni, BusinessWire/Blocks & Files, 2025-07-29):** "Developers
  need infrastructure that runs where many decisions are made — **on the device itself.**"
- **Marketing tagline (🟡 their claim, not adjudicated):** "**The first vector search
  engine for embedded AI**" (BusinessWire,
  https://www.businesswire.com/news/home/20250729908555/en/). *Don't repeat "first" as
  fact on stage* — sqlite-vec and FAISS already do on-device vector search; "first
  **purpose-built full vector-DB** for embedded with hybrid/multimodal" is the
  defensible version.

### Status timeline (✅)
- **2025-07-29:** announced, **private beta** ("limited number of partners … selected
  based on technical fit and active edge deployment").
- **2025-12-17 (Qdrant 2025 recap):** still **"(Beta)"**; described as having "extended
  retrieval directly onto devices, enabling low-latency, deterministic search without a
  server dependency" (https://qdrant.tech/blog/2025-recap/).
- **As of 2026-06 (talk prep):** **no public GA announcement found.** ⚠️ **Verify GA
  status with Qdrant before the talk** — this could change, and stating "GA" when it's
  beta (or vice-versa) is the kind of thing the audience/employer will catch.

### What is NOT publicly confirmed (flag these as unknowns)
- ❓ Specific **memory footprint** (no MB number published).
- ❓ Specific **latency/throughput** benchmarks for Edge.
- ❓ Explicit **iOS/Android/Linux-ARM** support matrix and language bindings (described
  generically as "robots, kiosks, home assistants, mobile phones"; the precise SDK/
  platform list isn't in public sources).
- ❓ Mechanism/details of **Cloud sync** (mentioned as "optional synchronization," not
  detailed).
- ❓ **Pricing / license** of Edge (open-source? commercial? unstated publicly).
→ **For all of these: either get the answer internally or say "not publicly detailed."**

### How to use it on stage (recommendation)
Land it as the *answer*, not the *subject*: capability comes home → the missing half is
memory → memory = embeddings + a local index, both solved for years → **Qdrant Edge is
that index, in-process, on the device, so your context never leaves it.** Keep claims
qualitative (in-process, no server, Rust core, hybrid/multimodal, beta) and avoid any
number Qdrant hasn't published.

---

## 6. Privacy / sovereignty — "your context never leaves the device"

### The argument and who champions it (2025–26)
- **Apple** is the loudest mainstream voice. Apple Intelligence runs an **~3B on-device
  model on the Neural Engine**; "personal data **never leaves the hardware**" for
  on-device requests; heavier work goes to **Private Cloud Compute** (no persistent
  storage, e2e-encrypted, publicly inspectable builds). **Foundation Models framework**
  (2025) lets third-party apps use on-device inference, free, **offline**, privacy-
  preserving. (https://www.apple.com/newsroom/2025/06/apple-intelligence-...;
  Apple Intelligence Foundation Models 2025.) **This is the cultural tailwind** — the
  most valuable company on earth is marketing "on-device = private" to a billion people.
- **Local-first software movement** (Ink & Switch lineage) and **regulated industries**
  (healthcare/HIPAA, legal privilege, finance, defense, EU data-residency/GDPR) are the
  other constituencies — for them "data never leaves the device/VPC" isn't a
  preference, it's a compliance requirement.
- **The clean synthesis for the talk:** reasoning-local + memory-local =
  **context-local**. If both the model *and* its memory run on your machine, there is no
  request to a server that carries your history. That's a stronger privacy posture than
  "we don't train on your data" — there's nothing to send in the first place.

### Honest limits (say these — they buy credibility)
1. **"Never leaves the device" breaks the moment you hit the cloud fallback.** Apple's
   PCC and Qdrant Edge's "fallback to cloud for complex queries" both mean *some*
   queries do leave. The honest claim is "**your context stays local by default**," not
   "never, ever leaves."
2. **On-device ≠ automatically secure.** Local data can still leak via the app, the OS,
   backups, or a compromised device. Local-first shifts the threat model; it doesn't
   delete it.
3. **Capability ceiling.** The frontier still lives in the data center (the talk already
   concedes this). For the hardest tasks people *will* round-trip to a big model — and
   that's the moment "context never leaves" is tested. Frame on-device memory as the
   default and the privacy floor, not an absolute.
4. **It's a positioning claim, not a proof.** "Local = private" is broadly true but
   marketed harder than it's audited. Pair it with the *mechanism* (no network call) so
   it's a verifiable architectural statement, not a vibe.

---

## 7. Cross-references to the claims ledger
- **C5** (retrieval local-ready before LLMs) → ✅ supported (§4c). Strong, keep it.
- **C6** (embeddings tiny, indexes fit in memory) → ✅ supported (§3, §4b). Use the
  spec table; mind the MTEB v1/v2 caveat.
- **C11** (Qdrant Edge) → described conservatively (§5); **GA status is the open item —
  verify before stage.**

---

## Sources

**Memory discourse / thought leaders**
- Karpathy LLM-OS tweet (kernel/embeddings-DB), 2023-09-28 — https://x.com/karpathy/status/1707437820045062561
- Karpathy LLM-OS specs (RAM=128Ktok, FS=Ada002), 2023-11-10 — https://x.com/karpathy/status/1723140519554105733
- Karpathy Software 3.0 (context=RAM) — https://www.mindstudio.ai/blog/software-3-0-explained-karpathy-context-window-ram-model-weights-cpu
- LangChain, "The rise of context engineering," 2025-06-23 — https://blog.langchain.com/the-rise-of-context-engineering/ (canonical: https://www.langchain.com/blog/the-rise-of-context-engineering)
- Harrison Chase / Sequoia, "Context engineering is the new AI moat," 2026 — https://www.startuphub.ai/ai-news/ai-video/2026/context-engineering-is-the-new-ai-moat-langchains-harrison-chase-on-long-horizon-agents
- swyx, "The Rise of the AI Engineer" — https://www.swyx.io/ ; 2025 reading list — https://www.latent.space/p/2025-papers
- "Memory is the moat" (talk) — https://hasgeek.com/fifthelephant/osai-hyd-meetup/schedule/memory-is-the-moat-designing-ai-agents-that-remember-retrieve-and-reason-MG9PGZxTyuMmk2KTnjosWW
- The New Stack, "Memory for AI Agents: A New Paradigm of Context Engineering" — https://thenewstack.io/memory-for-ai-agents-a-new-paradigm-of-context-engineering/
- mem0, "State of AI Agent Memory 2026" — https://mem0.ai/blog/state-of-ai-agent-memory-2026

**Memory infra / benchmarks**
- MemGPT paper "Towards LLMs as Operating Systems," arXiv:2310.08560 — https://arxiv.org/abs/2310.08560
- "MemGPT is now part of Letta" (rename + $10M seed) — https://www.letta.com/blog/memgpt-and-letta
- mem0 ECAI 2025 paper (LoCoMo), arXiv:2504.19413 — https://arxiv.org/abs/2504.19413
- "Memory in the Age of AI Agents: A Survey," arXiv:2512.13564 — https://arxiv.org/abs/2512.13564
- Agent-memory vendor landscape 2026 — https://agentmarketcap.ai/blog/2026/04/10/agent-memory-vendor-landscape-2026-letta-zep-mem0-langmem

**ChatGPT / Claude memory**
- OpenAI, "Memory and new controls for ChatGPT" — https://openai.com/index/memory-and-new-controls-for-chatgpt/
- TechCrunch, ChatGPT references all past chats, 2025-04-10 — https://techcrunch.com/2025/04/10/openai-updates-chatgpt-to-reference-your-other-chats/
- Claude release notes — https://support.claude.com/en/articles/12138966-release-notes
- Simon Willison, "Claude memory," 2025-09-12 — https://simonwillison.net/2025/Sep/12/claude-memory/

**Long-context vs RAG (counter-argument)**
- "Long-Context vs RAG production decision framework," 2026-04-09 — https://co.tianpan.co/blog/2026-04-09-long-context-vs-rag-production-decision-framework
- Dataiku, "Is RAG obsolete?" — https://www.dataiku.com/stories/blog/is-rag-obsolete
- "RAG vs Long-Context … Hybrid Approach," arXiv:2407.16833 — https://arxiv.org/pdf/2407.16833

**On-device embeddings**
- all-MiniLM-L6-v2 — https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2
- EmbeddingGemma, Google dev blog (2025-09-04) — https://developers.googleblog.com/introducing-embeddinggemma/
- EmbeddingGemma, HF blog — https://huggingface.co/blog/embeddinggemma ; paper arXiv:2509.20354 — https://arxiv.org/abs/2509.20354
- nomic-embed-text-v1.5 — https://huggingface.co/nomic-ai/nomic-embed-text-v1.5
- model2vec / potion (static embeddings) — https://github.com/MinishLab/model2vec
- Sentence-BERT, Reimers & Gurevych, EMNLP 2019, arXiv:1908.10084 — https://arxiv.org/abs/1908.10084
- MTEB leaderboard (v1/v2 caveat) — https://huggingface.co/spaces/mteb/leaderboard

**On-device vector search**
- HNSW, Malkov & Yashunin, arXiv:1603.09320 (2016) — https://arxiv.org/abs/1603.09320
- FAISS, Meta engineering blog, 2017-03-29 — https://engineering.fb.com/2017/03/29/data-infrastructure/faiss-a-library-for-efficient-similarity-search/
- sqlite-vec v0.1.0 (2024-08), Alex Garcia — https://alexgarcia.xyz/sqlite-vec/ ; https://www.marktechpost.com/2024/08/04/sqlite-vec-v0-1-0-released-portable-vector-database-extension-for-sqlite/
- HNSW footprint calculator — https://lantern.dev/blog/calculator
- Index memory overhead (Zilliz) — https://zilliz.com/ai-faq/how-much-memory-overhead-is-typically-introduced-by-indexes-like-hnsw-or-ivf-for-a-given-number-of-vectors-and-how-can-this-overhead-be-managed-or-configured

**Qdrant Edge (handle conservatively)**
- Qdrant Edge product page — https://qdrant.tech/edge/
- Qdrant Edge launch blog, 2025-07-29 — https://qdrant.tech/blog/qdrant-edge/
- BusinessWire press release, 2025-07-29 — https://www.businesswire.com/news/home/20250729908555/en/Qdrant-Announces-Qdrant-Edge-The-First-Vector-Search-Engine-for-Embedded-AI
- Blocks & Files (Gridstore detail, CEO quote), 2025-07-29 — https://blocksandfiles.com/2025/07/29/qdrant-gets-the-vector-database-edge/
- Qdrant 2025 Recap (Edge still Beta, 2025-12-17) — https://qdrant.tech/blog/2025-recap/

**Privacy / sovereignty**
- Apple, "Apple Intelligence gets even more powerful," 2025-06 — https://www.apple.com/newsroom/2025/06/apple-intelligence-gets-even-more-powerful-with-new-capabilities-across-apple-devices/
- Apple Intelligence Foundation Models 2025 (PCC, on-device) — https://www.libertify.com/interactive-library/apple-intelligence-foundation-models-2025/
