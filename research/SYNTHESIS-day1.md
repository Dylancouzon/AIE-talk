# Synthesis — Day 1 (2026-06-02)

Cross-stream synthesis of all six research streams (A–F), the strategic positioning,
and a **proposed v0 talk spine**. This is the bridge from research → talk. Detail lives
in the per-stream files; the claims behind every number are in `00-claims-ledger.md`.

---

## 1. The one strategic finding that should drive everything

**Our three-pillar synthesis is unclaimed — and the closest competitor leaves out the pillar that's ours.**

- Each pillar is individually well-covered in the 2025–26 discourse:
  - **The lag** (frontier → local, shrinking): owned in rigorous form by **Epoch AI**, in vibes form by **Simon Willison**.
  - **Memory / context** as the bottleneck: owned by the agent-infra crowd (Letta, mem0, Zep; "context engineering," "memory is the moat").
  - **Local-first / "data never leaves your machine"**: owned by the local-LLM privacy crowd.
- **No single talk or essay joins all three.** The capability-lag people are model-only. The memory people are cloud/agent-infra-only. The local-first people talk *model* privacy, not *memory* locality. **The intersection is our flag to plant.**
- **Scoop risk, named:** Austin Lyons / *Chipstrat*, **"When Frontier AI Goes From Cloud to Desk in Five Years"** (Jan 8 2026) — same cloud→desk trickle-down, same hardware. But (a) he says **five years**, we say **months** (and Epoch backs us), and (b) **he omits memory entirely.** The half he leaves out is the half we build the talk on. Cite him, then leapfrog.

**Implication:** the talk's job is *not* to reveal that the frontier is going local — that's saturated. The job is to **reframe the conversation around the half nobody's watching: memory** — and show it's been local-ready the whole time. That's the thought-leadership move, and it lands exactly on Qdrant Edge without a pitch.

---

## 2. The argument, tightened (with the load-bearing evidence)

**Premise 1 — Capability comes home, on a measurable and shrinking lag.**
- Hook stat (authority): Stanford **AI Index 2025** — 142× fewer params to clear the 60% MMLU bar in two years (PaLM 540B → Phi-3-mini 3.8B).
- Honesty move (credibility with this crowd): *pre-empt the gotcha.* Chinchilla 70B cleared 60% in 2022, so it's really ~18×. "The exponent isn't the point; the direction is."
- Rigor (don't claim to have discovered the lag — cite it): **Epoch AI (Aug 15 2025)** — a <$2,500 consumer GPU runs the frontier-of-**6–12-months-ago**, and **consumer models are improving *faster* than the frontier** (+125 vs +80 Elo/yr). Use the **6–12-month consumer-hardware** figure, NOT the 3–4-month open/closed gap (which actually *widened* into 2026 — using it invites a fact-check).
- Make it physical: **Llama 3.3 70B on a MacBook = GPT-4 (Mar 2023) quality, local, ~20 tok/s.** The frontier of ~2.5 years ago is in your bag today.
- Backbone (most rigorous framing of "the lag"): **Densing Law** — capability *density* doubles ~every 3.3 months.

**Premise 2 — The economics flip, at today's prices.**
- $200/mo seats are real (ChatGPT Pro, Claude Max 20×).
- Heavy coding really costs that — **Anthropic's own Claude Code docs: $150–250 / developer / month.** (Their number, not ours.)
- A **$1,999 Mac pays for itself in ~10 months.**
- Honest hedge (don't hide it): cloud $/token is falling fast, but *subscription* prices are sticky. The case holds today; recalculate if subs halve by 2028.

**The pivot — capability + economics is only half. A model that reasons but can't remember is a stranger every session.**

**Premise 3 — The other half is memory, and it was local-ready first.**
- The proof memory is now the bottleneck, not capability: **the labs bolted memory onto already-capable models** — ChatGPT cross-chat memory (Apr 10 2025), Claude memory (rolled to all users Mar 2 2026). If raw capability were enough, they wouldn't have. The bottleneck moved from the model to what you feed it.
- **The inversion (our freshest line):** on-device retrieval has been ready *longer than the models have.* HNSW (2016), FAISS (2017), Sentence-BERT (2019) all predate usable local LLMs (~2023). The memory half has been sitting on your hard drive for years.
- It's tiny: embedding models are **8–90 MB** (model2vec runs on a CPU at 20k+ sentences/sec); **a million memories fit in tens of MB** binary-quantized — on a phone.
- The frame everyone already has, made local: **Karpathy's "LLM OS"** — context window = RAM, **the embeddings database = the disk.** On-device, a small model *can't afford* a giant context window, so a tiny local index is the *only* way to give it a large memory. Retrieval isn't optional locally — it's the mechanism.

**The landing — Qdrant, earned.**
- "The one thing a local model can't do on its own is remember." That's the half you add.
- When reasoning AND memory both live on your machine, **your context never leaves the device** — *local by default* (honest phrasing; it breaks at any cloud fallback, so don't say "never").
- **Qdrant Edge = the disk, made local.** (Conservative, accurate description only — see C11; no unpublished numbers on stage.)

**The cap (defuse the scale objection up front or at the end):**
- Not a bet against scale or the Bitter Lesson. Distillation *is* a compute-leveraging method — it doesn't violate Sutton, it fulfills him. The frontier still grows in the data center.
- Line: **"The Bitter Lesson says compute wins. It never said the compute had to be rented."**

---

## 3. Saturated vs. fresh (so we don't sound like everyone else)

**SATURATED — do not present as reveals (the room has heard these):**
- "Last year's frontier runs on a laptop." (True, but everyone says it — it's our *setup*, not our *insight*.)
- "Inference is ~10×/yr cheaper." · "Small is beautiful." · "DeepSeek closed the gap." · "Scaling hit a wall."
- **"Data never leaves your machine"** — verbatim standard local-LLM marketing. Our privacy line must out-phrase it.
- "Context engineering > prompt engineering" · "Memory is the moat" (for agents).

**FRESH — claimable white space:**
- **The synthesis** (lag + on-device *memory* + context-locality) — nobody's joined these.
- **"Memory was local-ready *before* the models were"** — the inversion. Genuinely under-said.
- **"The labs bolted memory onto already-capable models"** as proof the bottleneck moved — sharp, unimpeachable.
- **"Intelligence per Watt"** (Stanford + Together, Nov 2025): locally-serviceable query coverage **23% → 71%**, 5.3× efficiency gain. Rigorous and under-cited — a strong, fresh supporting stat.
- Reframing Karpathy's **"anterograde amnesia"** (Software 3.0, Jun 2025): he prescribes *continual learning* as the fix; **we counter that the fix — local retrieval — already exists and ships today.** A respectful disagreement with Karpathy is exactly the kind of move this room rewards.

---

## 4. Proposed v0 talk spine ("The Frontier Is Coming Home")

Designed for a **tight ~18 min** core (the AIE track-talk norm) that can stretch to ~25 if it's a longer main-stage slot. **One big idea (memory is the half you're not watching), escalating rigor, lands on Qdrant without a pitch.** Five beats:

| # | Beat | ~min | Core move | Key evidence / line |
|---|------|------|-----------|---------------------|
| 0 | **Cold open** | 1.5 | Show, don't tell: last year's frontier answering on the laptop on stage, airplane mode ON. "This model would've cost nine figures to train. It's running on this laptop, offline." | Llama 3.3 70B / a 2026 4B ≈ GPT-4 |
| 1 | **The Lag** | 4 | Name the phenomenon; prove it's real and shrinking; defuse the gotcha. | AI Index 142× → pre-empt Chinchilla (18×) → Epoch 6–12-mo + consumer-faster-than-frontier → Densing Law (density ×2 / 3.3 mo) |
| 2 | **The Economics** | 3 | Why you'll actually do it. The payback math, honestly hedged. | $200/mo real → Anthropic's own $150–250/dev/mo → $1,999 Mac pays back in ~10 mo → "subs are sticky, holds today" |
| — | **Pivot** | 0.5 | "Capability and cost are only half. A model that reasons but can't remember is a stranger every time you open it." | Karpathy: anterograde amnesia |
| 3 | **The Other Half: Memory** | 5 | The reframe. Memory is the bottleneck; it was local-ready first; it's tiny. | Labs bolted memory on → inversion (HNSW '16/FAISS '17/MiniLM '19 predate local LLMs) → 8–90 MB models, 1M memories in tens of MB → LLM OS: embeddings DB = disk |
| 4 | **Coming Home** | 3 | Land it. Reasoning + memory both local → context never leaves the device. Qdrant Edge = the memory. Demo the memory across sessions, offline. | "local by default" · Qdrant Edge (conservative) · close: "on a lag, with a memory of its own, for close to free. Not a bet against scale — a bet on the copy that remembers you." |

**Alternative openings to test:** (a) the stat cold ("In 2022 it took 540 billion parameters…"), (b) the offline demo cold (above — strongest for this room), (c) a personal "stranger every session" story about losing context.

---

## 5. Open decisions & action items (for Dylan)

1. **⚠️ Confirm the talk slot length** with organizers (track talk 15–20 min vs main-stage/keynote ~25–30). Drives the whole structure. Designing for tight-18-stretch-25 until known.
2. **⚠️ Verify Qdrant Edge internally** — current GA/beta status and whether *any* footprint/latency numbers are public or share-able. We will NOT cite unpublished numbers on stage (reputational). Also confirm the cleanest accurate one-liner for what Edge is.
3. **Demo: yes/no, and live vs pre-recorded?** A 60-sec offline "frontier model + Qdrant Edge memory across sessions" demo could be the spine (Willison-archetype, very AIE). Live is higher-impact/higher-risk; pre-recorded is safe. This changes what I prep next.
4. **React to the spine** — is "memory is the half you're not watching" the hill, or do you want capability/economics to carry more weight?
5. **Headline-stat approach** — sign off on the layered AI-Index-→-Chinchilla-→-Densing-Law open (my recommendation), or pick a single cleaner stat.

---

## 6. Known risks / things still to verify (Day-2 targets)
- Exact AI Index page/figure for the 142× line (for an accurate on-screen citation).
- Build *our own* version of "the lag" chart from primary data (Epoch + AI Index) — the one indelible visual.
- Deep, timestamped quotes from Karpathy / Chase / Sutton-Silver / swyx (Day-1 was a survey).
- Full read of the Chipstrat piece + "Intelligence per Watt" + Densing Law paper + Epoch's lag posts.
- Embedded-vector-DB competitive landscape (sqlite-vec, LanceDB, ObjectBox, Chroma) so the Qdrant-Edge differentiation claim is honest.
- Whether a 2026 phone-class model + on-device embeddings is *demoably* good enough for the cold open.
