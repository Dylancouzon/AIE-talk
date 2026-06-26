# Synthesis — Day 2 (2026-06-02)

Consolidated intelligence from the seven Day-2 deep-dive agents (G–M). Read after
`SYNTHESIS-day1.md`. Full detail per topic is in the lettered files; this is the
distilled, decision-ready layer + the corrections that change what we say on stage.

> **Provenance caveat:** several Day-2 agents could not read the Day-1 files (the
> macOS TCC outage mid-run) and sourced independently to primaries. That's a feature
> (independent corroboration) but means a few numbers may need a final dedupe against
> the Day-1 files. Flagged inline where relevant.

---

## 1. Quote bank (G) — verbatim, with the attribution traps

**Use these; they're verified verbatim unless flagged.**
- **Karpathy, memory (THE line):** *"They don't have continual learning. You can't just tell them something and they'll remember it."* — Dwarkesh, "AGI is still a decade away," Oct 2025. ✅
- **Karpathy, amnesia:** LLMs *"suffer from anterograde amnesia"*; a coworker who *"goes home and sleeps, and consolidates knowledge — LLMs don't natively do this"*; *"context windows are really kind of like working memory."* — Software 3.0, YC, Jun 17 2025. ✅ (video timestamp ~25–27 min, not yet pinned)
- **Karpathy, LLM-OS:** the **embedding store = the filesystem/disk** ("RAM: 128Ktok · Filesystem: Ada002"). — X, **Nov 10 2023** (NOT the 2025 talk — cite the 2023 tweet). ✅
- **Harrison Chase (bottleneck moved off the model):** *"Most of the time when an agent is not performing reliably the underlying cause is that the appropriate context, instructions and tools have not been communicated to the model."* — "The rise of context engineering," LangChain, Jun 23 2025. ✅ And the lag-flavored clause: model mistakes are caused by missing context *"more often than not (especially as the models get better)."* ✅
- **Karpathy, context engineering:** *"the delicate art and science of filling the context window with just the right information for the next step."* — Jun 25 2025. ✅
- **Silver & Sutton (scale camp points at memory):** *"Powerful agents should have their own stream of experience that progresses, like humans, over a long time-scale."* — "Welcome to the Era of Experience," Apr 2025. ✅
- **Sutton, Bitter Lesson:** *"general methods that leverage computation are ultimately the most effective … The ultimate reason for this is Moore's law."* — Mar 13 2019. ✅ → our line: *"Compute wins. It never said the compute had to be rented."*
- **Willison (lag, vibes form):** *"Llama 3.3 70B is a genuinely GPT-4 class model that runs on my laptop … 20 months ago … GPT-3 class on that same machine."* — Dec 9 2024 (64GB M2). ✅
- **Nathan Lambert:** open vs closed economies *"operating on different exponentials"*; RSI-gives-closed-labs-an-unassailable-lead claims are *"overblown."* — Interconnects, Jun 1 2026. ✅

**Attribution traps — DO NOT misuse:**
- "Context is the moat" is **not** Chase's — don't attribute to him.
- swyx "coding agents breaking containment" — paraphrase only; pin to transcript before stage use.
- Dylan Patel "$/intelligence" — could not verify verbatim; cite the *finding* (inference $/intelligence falling ~10×/yr), not a Patel quote. He's a foil, not an ally.

---

## 2. The lag chart (H) — the one indelible visual

**Plottable lag-over-time (stitched from 3 sources; honest, not a single continuous series):**
- 2020–22: **~24 mo** (PaLM 540B → Phi-3 3.8B; AI Index Fig 2.1.38) — a single anchor, not a series
- 2023: **~16 mo** (GPT-4 → Llama-3.1-405B; Epoch compute-lag)
- 2024: **~7 mo** (GPT-4o → Phi-4 on GPQA; AI Index Fig 1.3.23)
- 2025: **6–12 mo, ≈7 typical** (Epoch consumer-GPU: AA 6.3 / MMLU-Pro 7.3 / GPQA-D 7.4 / LMArena 12.4)
- 2026: **~4 mo** (Epoch ECI) — *different metric (closed-vs-open, any size) and it WIDENED from 3.5 mo; keep separate.*

**Best chart concept:** Epoch-style **two lines over time** (frontier vs. best consumer-runnable open), the **shrinking horizontal gap** annotated **24 → 16 → 7**. It's literally Epoch's own chart shape → hardest to attack, and it honestly shows the lines wobble. Pair with a "24→16→7" countdown as the emotional hero beat.

**3 killer stats (exact cites):**
1. *"A $2,500 GPU runs the frontier of 6–12 months ago."* — Epoch AI, Aug 15 2025 (consumer open +125 Elo/yr vs frontier +80).
2. *"Locally-serviceable query coverage 23% → 71% in two years; intelligence-per-watt up 5.3×."* — Saad-Falcon et al., **arXiv:2511.07885**, Nov 2025 (Stanford + Together).
3. *"142× fewer params for the same bar; capability/param doubles ~every 3.3 mo."* — AI Index 2025 Ch.2 Fig 2.1.38 + Densing Law **arXiv:2412.04315** §3.3 (R²≈0.93). (Paper says "~3 mo" abstract / "3.3 mo" body / "~3.5 mo" Nature — cite **3.3** and footnote the range.)

**⚠️ The easiest factual attack on the talk, and how to avoid it:** do NOT conflate
*"open-weight caught the frontier"* (DeepSeek-R1 671B, Llama-405B — **multi-GPU**) with
*"runs on your one machine"* (gpt-oss-20B, Phi, Qwen3-4B — **the true proof points**).
Keep the two lanes visually distinct. No single continuous monthly lag series exists in
any source — if we show one, say it's interpolated. Don't curve through pre-2023 (no
quantized open instruct models existed; label it "pre-history").

---

## 3. Memory landscape (I) — the proof and the counter

**The timeline that makes the argument ("labs bolted on MEMORY, not capability"):**
ChatGPT Memory v1 (2024-02-13) · Gemini "reference past chats" (2025-02-13) · ChatGPT
cross-chat "reference chat history" (2025-04-10) · Grok memory (2025-04-16) · Claude
Memory (Team/Ent 2025-09-11 → Pro/Max 2025-10-23 → free 2026-03-02).
- **Best stage line:** *"In spring 2025, three frontier labs bolted memory on within nine weeks of each other — and not one of them shipped a smarter base model that quarter."* (Gemini Feb 13, ChatGPT Apr 10, Grok Apr 16.)
- Claude's own pitch verb: *"eliminating the need to re-explain context."* The recurring product verb everywhere is **"remember."**

**Memory tools (one-liners + funding) — the market is still raising 18 mo in (a proof-point):**
- **Letta** (ex-MemGPT): stateful-agent OS, tiered memory. $10M seed, Felicis, Sep 2024.
- **mem0**: drop-in memory API, vector+graph. $24M Oct 2025; 41k★, 14M downloads; AWS's exclusive Agent-SDK memory.
- **Zep/Graphiti**: temporal knowledge graph. YC W24.
- **Cognee**: self-improving memory graph. $7.5M, Pebblebed, **Feb 2026** (category still raising).
- **Supermemory**: universal memory router. $2.6M Oct 2025 (Jeff Dean backing).

**RAG-vs-long-context verdict (2026):** long context killed *naive* RAG, not retrieval.
Evidence the audience respects: lost-in-the-middle (2307.03172), RULER (GPT-4-128K effective
≈64K), NoLiMa (GPT-4o 99.3%→69.7%), Chroma "Context Rot" (Jul 2025, 18 models). **On-device
the retrieval case is *strictly stronger*** — tiny window, every token costs compute/battery,
small models have less context competence to spare.

**Strongest counter to pre-empt — continual learning (Karpathy's preferred fix):**
weight-based continual learning is **research-only in 2026** (Google "Nested Learning/Hope,"
NeurIPS 2025 — a paper, not a product; no lab ships per-user online weight updates). The twist
that *helps us*: the continual-learning frontier is itself converging on **updating context,
not weights** (Letta: *"updates to learned context, not weights, should be the primary
mechanism"*; JitRL beats fine-tuning at 30× lower cost, no gradients). **Don't say "retrieval
beats continual learning" — say "the continual-learning frontier is retrieval wearing a lab
coat, and retrieval ships today."**

---

## 4. Competitive / differentiation (J)

- **Chipstrat, "Cloud to Desk in Five Years" (Jan 8 2026)** — same cloud→desk trickle-down,
  cites DGX Spark/Station ($30–100K, **workstation-class**), Ryzen AI Max+. Key line: *"Models
  that could only run on AI clusters eventually trickled down to the edge."* **Omits memory/
  retrieval/privacy entirely.** Leapfrog: (1) cite its cadence, undercut with Epoch's 6–12-mo
  (not 5 yr); (2) note its hardware is workstation-class, not consumer edge; (3) the real
  question is what a local model *does with memory* — the half it never asks.
- **Allies to cite:** Epoch (the lag data), Apple WWDC 2025 + Qualcomm Snapdragon Summit Sep
  2025 (context-locality/privacy from the platform side).
- **Differentiate from:** **ObjectBox** "On-Device Vector Databases in 2026" (May 8 2026) —
  product-altitude on-device-vector-DB case (and a direct Qdrant Edge rival). We frame at
  *thesis* altitude (the temporal inversion), not product altitude.
- **Verdict on our two "fresh" claims:** both genuinely unclaimed as a thesis. "Memory was
  local-ready before the models" is a *framing move* (the dates are public; no one has made it
  a spine) — its value is **being said first on a main stage.** The synthesis of all three
  pillars is also unclaimed. **The real scoop risk is someone publishing it in the next 4 weeks**
  → bias toward locking the framing early.
- **One-sentence differentiator:** *Every existing piece covers the model half or the hardware
  half; none synthesizes the temporal inversion — vector memory was consumer-ready years before
  frontier models were, so the missing piece that completes the local stack is already here.*

---

## 5. Qdrant Edge (K) — accurate description + what Dylan must confirm

> **⚠️ CORRECTION (Dylan, 2026-06-02): the "laptop-only / no mobile SDK / demo on a laptop" claims in this section and §6 are RETRACTED.** Qdrant Edge runs on the true edge — mobile, robots, Raspberry Pi, NVIDIA Jetson (Qdrant has Jetson demos), and car hardware. The error came from inferring platform support from public PyPI wheels. Re-researched in `N-qdrant-edge-corrected.md`; a phone/edge demo IS viable. Treat the platform/mobile statements below as superseded.

**Verified, quotable, on-brand:** Qdrant Edge is *"a lightweight, in-process vector search
engine designed for embedded devices, autonomous systems, and mobile agents … minimal memory
footprint, no background services, and optional synchronization with Qdrant Cloud."* It *"runs
as a library, not a service … no background optimizers or update threads … all operations
synchronous"* (blog 2025-07-29). Docs tagline: **"SQLite, but for vector search."** Capabilities:
custom filterable HNSW, hybrid sparse+dense, multivector, multimodal, multitenancy-aware,
snapshots, optional server sync; API unit = `EdgeShard`. **License Apache-2.0.** Code in the
`qdrant/qdrant` monorepo at `lib/edge/`.

**Status (mid-2026): STILL OPEN BETA, no GA.** `qdrant-edge-py` v0.7.2 (first 2025-12-16),
crate `qdrant-edge` v0.7.2 (2026-06-01). Public wheels: macOS x86_64/ARM64, Linux x86_64/
aarch64, Windows AMD64 — **no iOS/Android wheels** (despite the "mobile" framing).

**⚠️ Dylan must confirm internally before stage (do NOT assert these):** any memory-MB/RAM
ceiling; latency/throughput numbers; on-device size limits; iOS/Android SDK; whether Edge uses
**Gridstore** (publicly unnamed for Edge — and **this contradicts the Day-1 E-stream claim**;
treat as uncertain); storage-format/API parity with server; quantization in Edge; pricing; GA
timeline; production-readiness.

**Messaging landmines:** (1) **Drop "first vector search engine for embedded AI"** — ObjectBox
claimed "first on-device vector database" (2024-05-16); FAISS/sqlite-vec predate it. (2) No
MB/latency numbers exist — don't invent. (3) **Don't promise an iPhone/Android demo** — no
mobile SDK; demo on a laptop. (4) Not GA — say "open beta, Apache-2.0." (5) Don't claim
"Gridstore" or "identical API"; say "same engine / same query model." (6) Brand (`qdrant-
messaging`): **no em dashes**, say "vector search engine" not "database," avoid "server-grade."
Closest rival = LanceDB; strongest mobile rival = ObjectBox.

**Defensible one-liner:** *"The in-process, embedded build of the Qdrant search engine: the same
composable hybrid (sparse + dense), multimodal, multitenant vector search, running on-device and
offline, with optional cloud sync."*

---

## 6. Talk craft (L) + demo (M)

**7 craft rules:** (1) state the thesis by minute 2; (2) the lag chart is the spine — show it
~min 4, name the axes aloud, 3 touchpoints; (3) specificity is the anti-hype signal (model name
+ number + scenario, no unanchored adjectives); (4) open with a calibration/"here's what I got
wrong" signal, not a credential; (5) design one portable phrase; (6) end with a command, not a
summary; (7) one absurd-but-true observation per beat (humor = trust for this crowd — Willison
won Best Speaker 2025 with pelicans).

**Recommended opener:** disconnect from wifi *visibly, live*, then "Everything I'm about to show
runs on this laptop. No API. No network." + a surprising local-download stat → straight to the
lag chart.
**Recommended closer:** return to the lag chart, 3 seconds of silence, "This is where the line
crossed. The frontier is coming home. Pull [model] tonight — 20 minutes." Step away. No recap.
**Portable phrase candidate:** *"The frontier is coming home — and when it arrives, you own it."*

**Demo — the two agents diverge; my reconciliation:**
- **L says** pre-record (a live demo that's slow/mediocre *undermines* the "it's ready" thesis),
  with a live-pivot option.
- **M says** go live (only live proves the network is off), conditioned on 5 clean full-cycle
  rehearsals, MacBook **Pro** not Air, model pre-warmed.
- **Recommended hybrid:** lead with a tight **pre-recorded** 45–60s segment for the heavy lifting
  (reliable, narrated, recorded on this laptop), then a **~15s live** "this is right now — wifi's
  off, watch it recall" beat for the irreplaceable authenticity. Reliability + the live moment.

**Demo stack (M)** *(NOTE: the "laptop-only / no phone" framing is RETRACTED — see §5 correction; a phone / Jetson / edge demo is viable. M's laptop stack below is one valid option, not the only one):*
- Model: **Qwen3.5 4B Q4** via Ollama+MLX (35–50 tok/s on M4 Max; ~2s warm load). Fallback: Phi-4-mini 3.8B.
- Embedder: **EmbeddingGemma 150M int8 ONNX** (<200MB, <15ms/embed CPU). Fallback: all-MiniLM-L6-v2.
- Store: **Qdrant Edge `qdrant-edge-py` v0.7.2** (beta). Fallback: `qdrant-client(path=...)` local mode (18 mo stable) — swap 3 lines.
- HW: **MacBook Pro M4 Max 64GB** (NOT Air — throttles). Gotcha: call `optimize()`/flush after every write or points may not survive restart.
- **Script (60–90s):** airplane mode on (visible) → "Remember: my daughter Maya just started kindergarten" → kill process, restart app (8s reload) → "What do you know about my family?" → it recalls Maya, network counter still 0 → show the on-disk index in Finder. **The money moment: post-restart recall of "Maya," network provably off, model has no training data about her — the only path is the local store.**

---

## 7. Updated open decisions / action items (supersedes Day-1 §5)

**Dylan-only (time-sensitive):**
1. **Confirm slot length** with organizers (15–20 vs ~25–30). Still open.
2. **Confirm Qdrant Edge internally** — GA/beta status (currently: open beta, no GA), and which §5 "uncertain" items are share-able. We cite nothing unpublished.

**Directional (react when ready):**
3. Sign off on "memory is the half you're not watching" as the hill (research strongly supports it).
4. Demo: approve the **pre-recorded + 15s-live hybrid**? And is a laptop-only demo fine (no phone)?
5. Headline-stat open: approve the AI-Index → Chinchilla → Densing-Law → hardware-lag layering.
6. **Speed vs. polish:** given the 4-week scoop risk, consider whether to stake a small public flag early (a teaser tweet/post) — tradeoff: protects priority but tips the thesis. Dylan's call.

**Next build steps (once Dylan reacts):** draft the full talk script to the approved spine; build the lag chart from the §2 data; spec the demo repo; run `/qdrant-messaging` on the Qdrant-facing language; (high-stakes) consider `/codex:adversarial-review` on the final argument + claims.
