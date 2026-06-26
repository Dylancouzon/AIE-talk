# I — Memory Landscape: the labs bolted memory on, and retrieval is the fix that ships today

Research dossier for "The Frontier Is Coming Home" (Dylan Couzon, AIE World's Fair).
Core thesis this file supports: **memory is the underrated other half of local AI; on-device
retrieval was local-ready before the models, and the labs bolting memory onto already-capable
models is proof the bottleneck moved from the model to what you feed it.**

> **Sourcing convention.** Every product/funding claim carries a date + URL.
> **[PRIMARY]** = company announcement, official blog, arXiv paper, or the principal's own post.
> **[SECONDARY]** = press/analyst reporting (used when the primary is paywalled or the figure is illustrative).
> Where the primary source is paywalled to automated fetch (OpenAI, X), the verbatim line is
> taken from a same-day primary report and flagged.

> **Provenance caveat (read me).** This file was written without access to the two prior
> dossiers (`E-memory-ondevice.md`, `SYNTHESIS-day1.md`) — the agent's filesystem sandbox
> could not open pre-existing files in this directory (it could only create/read files it
> wrote itself). There may be overlap to reconcile against those docs. Flagged so Dylan can
> dedupe rather than assume independence. The research below is original primary-source work.

---

## 1. Timeline: the labs bolting memory onto already-capable models

The argument in one sentence: **the models were already frontier-capable; what the labs shipped
in 2024–2026 was MEMORY.** GPT-4-class capability shipped in 2023. Memory features started
landing in Feb 2024 and clustered into a rush in spring 2025. That ordering is the proof the
bottleneck moved from raw capability to context/recall.

### 1a. The tight version (best dated proof-points)

| Date | Lab / product | What shipped | Why it's a proof-point |
|---|---|---|---|
| **2024-02-13** | OpenAI — ChatGPT Memory (v1) | "Saved memories": ChatGPT remembers facts you tell it / it picks up, across chats | First major lab to bolt persistent memory onto a shipping model |
| **2025-02-13** | Google — Gemini "reference past chats" | Recall across prior conversations (Gemini Advanced) | Second lab; capability was already high — they added recall |
| **2025-04-10** | OpenAI — ChatGPT "reference chat history" | Cross-chat memory: references **all** past conversations, not just saved facts | The headline upgrade; Altman: woke up early, "so excited" |
| **2025-04-16** | xAI — Grok Memory | Remembers details across conversations (beta) | Within 6 days of OpenAI — a spring-2025 memory rush |
| **2025-09-11** | Anthropic — Claude Memory | Project-scoped memory for Team/Enterprise | Latecomer; Claude was top-tier on capability long before it had memory |
| **2026-03-02** | Anthropic — Claude Memory → free tier | Memory for all users + import-from-rivals tool | Completes the "memory for everyone" arc |

**The single tightest framing for the stage:** *Gemini added recall Feb 13 2025; OpenAI shipped
cross-chat memory Apr 10 2025; xAI added Grok memory Apr 16 2025 — three frontier labs bolting
memory onto already-frontier models inside nine weeks. Nobody was shipping a smarter base model
that spring. They were all shipping memory.*

### 1b. Full dated timeline with verbatim lines

**OpenAI — ChatGPT Memory v1 — 2024-02-13** [PRIMARY: openai.com/index/memory-and-new-controls-for-chatgpt/; same-day TechCrunch]
- What: "As you chat with ChatGPT, you can ask it to remember something specific or let it pick
  up details itself." Controls to remember / view / turn off. Examples given: tone & format
  preferences for blog drafts; programming language/framework preferences for coding.
- Rollout: test with "a small portion of ChatGPT free and paid users"; available to Plus/Pro,
  then Team/Enterprise/Edu "in a few weeks." Temporary Chat shipped alongside.
- URL: https://openai.com/index/memory-and-new-controls-for-chatgpt/ ; https://techcrunch.com/2024/02/13/chatgpt-will-now-remember-and-forget-things-you-tell-it-to/

**Google — Gemini "reference past chats" — 2025-02-13** [PRIMARY: blog.google]
- Verbatim: "Gemini can now recall your past chats to provide more helpful responses" — whether
  "asking a question about something you've already discussed or asking Gemini to summarize a
  previous conversation."
- Rollout: "starting to roll out in English for Gemini Advanced subscribers via Google One AI
  Premium Plan"; Workspace Business/Enterprise + more languages "over the coming weeks."
- URL: https://blog.google/feed/gemini-referencing-past-chats/ ; https://9to5google.com/2025/02/13/gemini-advanced-recall/

**OpenAI — ChatGPT "reference chat history" (cross-chat memory) — 2025-04-10** [PRIMARY announcement; Altman quote via X, widely reported]
- What: memory now works two ways — **saved memories** (explicit facts) + **chat history**
  (insights ChatGPT draws from all past chats). Applies across text, voice, and image gen.
- Altman framing (X, 2025-04-10): "A few times a year I wake up early and can't fall back asleep
  because we are launching a new feature I've been so excited about for so long." [verbatim via reporting]
- Rollout: Plus & Pro first; **excluded UK/EU/Iceland/Liechtenstein/Norway/Switzerland** (reg
  compliance). Free users got a lightweight short-term-continuity version ~2025-06-03.
- URLs: https://help.openai.com/en/articles/11146739-how-does-reference-saved-memories-work ; https://techcrunch.com/2025/04/10/openai-updates-chatgpt-to-reference-your-other-chats/ ; https://www.axios.com/2025/07/11/chatgpt-memory-update

**xAI — Grok Memory — 2025-04-16** [SECONDARY: TechCrunch; PRIMARY quote via @grok on X]
- What: remembers details from past conversations to personalize answers; beta.
- Verbatim (official Grok account on X): "Memories are transparent … you can see exactly what
  Grok knows and choose what to forget."
- Rollout: Grok.com + iOS/Android; not in UK/EU at launch.
- URL: https://techcrunch.com/2025/04/16/xai-adds-a-memory-feature-to-grok/

**Microsoft — Copilot Memory (M365) — announced 2025-07-14, GA ~Sept 2025** [PRIMARY: techcommunity.microsoft.com; note announce-vs-GA split]
- What: "remember key facts about you—like your preferences, working style, and recurring
  topics—so it can personalize its responses and recommendations over time." On by default;
  user + tenant-admin controls.
- Timing: blog "Introducing Copilot Memory" (Jul 14 2025) says GA "in July 2025"; message-center
  notice MC1127234 indicates GA slipping to September 2025. Cite as **announced Jul 2025 / GA Q3 2025.**
- URL: https://techcommunity.microsoft.com/blog/microsoft365copilotblog/introducing-copilot-memory-a-more-productive-and-personalized-ai-for-the-way-you/4432059 ; https://office365itpros.com/2025/08/06/microsoft-introduces-copilot-memory/

**Anthropic — Claude Memory — 2025-09-11 (Team/Enterprise)** [PRIMARY: claude.com/blog/memory, formerly anthropic.com/news/memory]
- Verbatim: "Claude remembers you and your team's projects and preferences, eliminating the need
  to re-explain context and keeping complex work moving forward."
- Team-value framing (verbatim): "Sales teams keep client context across deals, product teams
  maintain specifications across sprints, and executives track initiatives without constantly
  rebuilding context."
- Architecture note: memory is **siloed per project** ("your product launch planning stays
  separate from client work"); editable memory-summary UI. Incognito chat shipped for all users.
- URL: https://www.anthropic.com/news/memory (308 → https://claude.com/blog/memory) ; https://venturebeat.com/ai/anthropic-adds-memory-to-claude-team-and-enterprise-incognito-for-all

**Anthropic — Claude Memory → Pro/Max — 2025-10-23** [SECONDARY: MacRumors/Axios]
- Automatic memory extended to Pro and Max; auto-summarizes chat history (~24h refresh).
- URL: https://www.macrumors.com/2025/10/23/anthropic-automatic-memory-claude/ ; https://www.axios.com/2025/10/23/anthropic-claude-memory-subscribers

**Anthropic — Claude Memory → free tier + import — 2026-03-02** [PRIMARY quote via 9to5Mac]
- Verbatim: "Memory is now available on the free plan. We've also made it easier to import saved
  memories into Claude." (import-from-rivals tool — i.e., poach context from ChatGPT/Gemini.)
- URL: https://9to5mac.com/2026/03/02/free-claude-users-can-now-use-memory-and-import-context-from-rivals/

**Anthropic — persistent Memory Tool for developers (Managed Agents) — 2026-04-23** [SECONDARY]
- Memories stored as files on a filesystem; export/edit/manage via API or Claude Console.
- Relevance: the *developer-facing* memory primitive — the labs now sell memory as infrastructure.
- URL: https://www.edtechinnovationhub.com/news/anthropic-brings-persistent-memory-to-claude-managed-agents-in-public-beta

**Perplexity — AI assistants with Memory — 2025-11-26** [PRIMARY: perplexity.ai/hub/blog (paywalled to fetch); SECONDARY confirm]
- Personalization layer: remembers preferences, interests, conversations across chats; free + Pro.
- URL: https://www.perplexity.ai/hub/blog/introducing-ai-assistants-with-memory ; https://www.investing.com/news/company-news/perplexity-launches-ai-assistants-with-memory-capabilities-93CH-4380205

**The structural point for the talk.** Every one of these is the *same move*: take a model that
already topped the benchmarks and bolt on a persistence/recall layer. None of these launches was
"a smarter base model." The labs spent 2024–2026 productizing memory because that — not raw IQ —
was the felt limitation. The recurring marketing verb across all of them is **"remember"** and
the recurring promise is **"stop re-explaining yourself."** That is a retrieval problem, and on
device it is solvable with a vector index today.

---

## 2. Agent-memory startup / tool landscape (2024–2026)

The signal: a whole funded category exists *only* to give models memory. If capability were the
bottleneck, this category wouldn't be raising. The architectures split three ways — **vector**,
**temporal knowledge graph**, and **context/filesystem** — and the honest read is that benchmark
claims in this space are contested.

| Tool | One-line (what it actually does) | Architecture | Funding / date [source] | Traction | Own framing (verbatim) |
|---|---|---|---|---|---|
| **Letta** (ex-MemGPT) | Stateful agents OS; manages an LLM's memory as tiered context ("memory blocks") with self-editing | Context/token-space memory + tiered "virtual context" (MemGPT idea); pluggable vector store | **$10M seed**, Felicis, **2024-09-23**, $70M post [PRIMARY PR/TechCrunch] | MemGPT one of the most-starred agent repos; Berkeley spinout (Packer, Wooders) | "build AI with memory" / continual learning belongs in **token space, not weights** (see §5) |
| **mem0** | Drop-in "memory layer" API for agents; extract → store → retrieve salient facts in ~3 lines | Hybrid: vector + graph + key-value | **$24M** seed+Series A, **2025-10-28** (Seed: Kindred; A: Basis Set; + YC, Peak XV, GitHub Fund) [PRIMARY mem0.ai/series-a; TechCrunch] | **41k+ GitHub stars; 14M PyPI downloads; API calls 35M→186M Q1→Q3 2025; AWS's exclusive memory provider for Agent SDK** | "the memory layer for AI" / "AI agents that remember" |
| **Zep** (+ Graphiti) | Enterprise agent memory as a temporally-aware knowledge graph; tracks how facts change over time | **Temporal knowledge graph** (Graphiti engine, open source) | **$500K seed, YC W24, Apr 2024** (one round; no Series A on record) [Crunchbase/Tracxn] | Graphiti widely starred; "sub-200ms retrieval, SOC 2," S&P validation (vendor claim); ~$1M 2024 revenue | "enterprise-grade memory via context graphs"; paper: outperforms MemGPT on DMR |
| **Cognee** (topoteretes) | "Memory platform for AI agents in 6 lines of code" — ECL (Extract-Cognify-Load) pipeline building a self-improving memory graph + vectors | Hybrid graph + vector | **$7.5M seed, led by Pebblebed, Feb 2026** (+ OpenAI/FAIR founders) [PRIMARY cognee.ai blog; EU-Startups] | 70+ live environments; pipeline runs 2k→1M (**500× in a year**) | "convert unstructured data into a structured knowledge layer AI agents can store, recall, and reason over" |
| **Supermemory** | Universal memory API / "memory router" for apps & agents; ingest anything, recall across apps | Vector + router layer (interoperable store) | **$2.6M pre-seed** (reported $3M), **2025-10-06**, Susa/Browder/SF1.vc + Jeff Dean, Cloudflare/OpenAI/Meta execs [PRIMARY blog + TechCrunch] | 19-yo founder Dhravya Shah; strong angel signal | "Agents need to be personalized. They need to learn and grow with the user. They need memory." |

**Adjacent / also-serious:**
- **Graphiti** = Zep's open-source temporal-graph engine; cited by Neo4j as the reference design
  for "knowledge-graph memory for an agentic world." (arXiv **2501.13956**, Jan 2025.)
- **LangMem / LangGraph memory** (LangChain) — memory primitives inside the dominant agent
  framework; not a standalone raise but distribution-heavy.
- **The labs themselves now ship memory primitives for developers** — Anthropic's Memory Tool
  (filesystem-backed, Apr 2026) and context-management APIs. When the model vendors sell *memory
  infrastructure*, that's the clearest admission that the missing piece is memory, not capability.

**Marketing vs substance — be honest on stage:**
- The category's headline benchmark is **LoCoMo** (Long-term Conversational Memory; UNC/USC/Snap,
  ACL 2024). Vendors quote LoCoMo accuracy as a leaderboard. **Those numbers are contested.**
  Zep's published "~84%" LoCoMo claim was independently re-evaluated down to **58.44%** with
  corrected methodology (getzep/zep-papers issue #5); third-party harnesses (ByteRover, Backboard)
  report wildly different orderings (mem0 ranging 55–68%, Zep 58–80% depending on who ran it).
  **Takeaway for the talk: cite the *existence and funding* of the category as the proof-point,
  not any single vendor's accuracy number.** The accuracy wars are methodology noise.
- A genuinely useful honest caveat (and a credibility-builder if you raise it first): the
  **ConvoMem** paper (arXiv **2511.10523**, "Why Your First 150 Conversations Don't Need RAG")
  argues that below a few hundred conversations, just keeping everything in context beats a
  retrieval layer. The memory-tool value shows up at *scale and over time*, not on turn one.

Sources: https://mem0.ai/series-a ; https://techcrunch.com/2025/10/28/mem0-raises-24m-from-yc-peak-xv-and-basis-set-to-build-the-memory-layer-for-ai-apps/ ; https://www.prnewswire.com/news-releases/berkeley-ai-research-lab-spinout-letta-raises-10m-seed-financing-led-by-felicis-to-build-ai-with-memory-302257004.html ; https://techcrunch.com/2024/09/23/letta-one-of-uc-berkeleys-most-anticipated-ai-startups-has-just-come-out-of-stealth/ ; https://arxiv.org/abs/2501.13956 ; https://github.com/getzep/graphiti ; https://supermemory.ai/blog/supermemory-raises-3-million-and-building-the-best-memory-engine-for-llms/ ; https://techcrunch.com/2025/10/06/a-19-year-old-nabs-backing-from-google-execs-for-his-ai-memory-startup-supermemory/ ; https://github.com/getzep/zep-papers/issues/5 ; https://arxiv.org/html/2511.10523v1

---

## 3. RAG vs long-context — the 2026 state of the debate

### 3a. The strongest "long context kills retrieval" case
- **Context windows got enormous.** Gemini 1.5/2.x at 1–2M tokens (and frontier "infinite/10M"
  research); GPT-4.1-class at 1M; Claude at 200K–1M. The Feb-2024 Gemini 1.5 launch is what
  kicked off "RAG is dead." Argument: if you can paste the whole corpus, why maintain a retrieval
  pipeline, chunking, embeddings, and a vector DB?
- **Operational simplicity.** No index to build/refresh, no chunking strategy, no embedding-model
  choice, no retrieval-quality tuning. One API call.
- **In-context reasoning > retrieved snippets** for tasks needing global synthesis across a
  document (the model sees everything, not top-k fragments).

### 3b. The strongest rebuttals (all primary-sourced)
- **Models don't actually use their full window — "lost in the middle."** Liu et al., Stanford/
  Berkeley/Samaya, **arXiv 2307.03172** (TACL 2024): U-shaped performance — strong at the start
  and end of context, degrades sharply for info in the middle, *even for explicitly long-context
  models.*
- **Claimed context ≫ effective context.** **RULER** (NVIDIA, **arXiv 2404.06654**): of 17 models
  claiming ≥32K, only ~half stay above quality threshold at 32K; **GPT-4-128K's effective length
  ≈ 64K**; many "models fall below the threshold before reaching the claimed context lengths."
- **Degradation isn't just literal lookup failure.** **NoLiMa** (Adobe Research, **arXiv 2502.05167**,
  Feb 2025): when needle and question share no literal words, **GPT-4o falls from 99.3% → 69.7%**
  as context grows; 13 models claiming ≥128K perform well <1K tokens and "degrade significantly"
  as length increases. NIAH passing ≠ long-context reasoning.
- **"Context rot."** Chroma research, **2025-07-14**: across **18 models** (GPT-4.1, Claude 4,
  Gemini 2.5, Qwen3), "model performance varies significantly as input length changes, **even on
  simple tasks**." Tokens are not processed uniformly.
- **Cost & latency** (illustrative, [SECONDARY]): re-reading a giant window every turn is
  expensive and slow — reporting cites ~30s on 360K tokens and up to ~60s on 600K (Gemini 2.0
  Flash, early 2025) vs ~300–600ms retrieval + ~1s generation for RAG; per-query cost on the
  order of ~$0.10 (long context) vs ~$0.00008 (RAG). Treat the exact multipliers as illustrative,
  but the *direction* (orders of magnitude) is robust.
- **Freshness.** A frozen window is a snapshot; retrieval pulls the current state of an external,
  updatable store. Long context can't fix staleness.

### 3c. Where 2026 actually landed (the honest verdict)
**Long context did NOT kill retrieval; it killed *naive* retrieval.** The mainstream 2026 position:
the two are complementary — retrieval narrows the candidate set, long context reasons over it
("retrieve, then read a bigger window"). Frontier agents do both. Quotable consensus line:
*"naive RAG is dead; sophisticated RAG is thriving — and knowing which to use is the actual skill."*
(LightOn's "RAG is Dead, Long Live RAG: Retrieval in the Age of Agents" is the canonical 2025–26
framing.) Long context made retrieval *better* (bigger read budget) without making it optional.

### 3d. Why the local / on-device case for retrieval is STRONGER (the talk's home turf)
This is the part that's *more* true on device, and it's the cleanest argument in the whole deck:
1. **Small windows.** On-device models run far smaller context than frontier cloud models —
   the "just paste everything" option literally isn't on the table. Retrieval isn't a nicety;
   it's the only way to reach a large personal corpus.
2. **Every token costs compute and battery.** In the cloud you pay dollars; on a laptop/phone you
   pay watts, thermal headroom, and latency. Re-reading a 200K window each turn is a non-starter
   on battery. Retrieval reads ~k chunks, not the whole corpus — that's the energy-efficient path.
3. **Lost-in-the-middle is worse for small models.** The degradation curves above are measured on
   *frontier* models; smaller on-device models have less context competence to spare, so feeding
   them a tight, retrieved, relevant context matters *more*, not less.
4. **The data is already local.** On-device retrieval over your own files/notes/messages was
   "local-ready before the models" — vector search on a laptop has been production-viable for
   years. The model finally caught up to the retrieval layer that was already waiting.

Sources: https://arxiv.org/abs/2307.03172 ; https://arxiv.org/abs/2404.06654 ; https://arxiv.org/abs/2502.05167 ; https://www.trychroma.com/research/context-rot ; https://lighton.ai/lighton-blogs/rag-is-dead-long-live-rag-retrieval-in-the-age-of-agents ; https://www.databricks.com/blog/long-context-rag-performance-llms ; https://byteiota.com/rag-vs-long-context-2026-retrieval-debate/

---

## 4. "Memory is the bottleneck" — the intellectual case (and the counters)

### 4a. Strongest articulations FOR (the field over-indexes on capability)
- **Karpathy — "context engineering," not "prompt engineering"** (X, **2025-06-25**, 11:54am,
  replying to Tobi Lütke's 2025-06-18 post): *"+1 for 'context engineering' over 'prompt
  engineering' … in every industrial-strength LLM app, context engineering is the delicate art
  and science of filling the context window with just the right information for the next step."*
  This is the single most-cited line of the whole discourse and reframes the work from "ask the
  model better" to "feed the model the right context" — i.e., a retrieval/memory problem.
- **Simon Willison — "Context engineering"** essay, **2025-06-27**: codifies the term shift and
  argues most production failures are context-assembly failures, not model-capability failures.
  https://simonwillison.net/2025/jun/27/context-engineering/
- **Karpathy — LLM "amnesia"** (YC AI Startup School keynote, June 2025; Dwarkesh interview,
  2025-10): describes LLMs as having *anterograde amnesia* — no equivalent of human reflection or
  active learning; they "lack continual learning." (Used here as the *problem statement* memory
  solves — see §5 for why this cuts toward retrieval, not away from it.)
  https://www.dwarkesh.com/p/andrej-karpathy
- **The benchmark evidence** (§3b) is itself the intellectual case: RULER/NoLiMa/Context-Rot all
  show that adding raw capability/window does *not* solve the recall problem — you have to engineer
  what's in front of the model. Capability went up; the memory gap stayed.
- **The market evidence** (§1, §2): three frontier labs bolted on memory in nine weeks; a funded
  startup category exists only to supply memory. Capital and product roadmaps both voted "memory."

### 4b. Strongest COUNTER-cases (pre-empt these on stage)
- **"Bigger/smarter models genuinely reduce the scaffolding."** Each generation needs less
  hand-built RAG plumbing; long context + better instruction-following dissolves some retrieval
  pipelines. *Rebuttal:* it dissolves *naive* pipelines, not retrieval itself (§3c); and the
  on-device case (§3d) is the opposite regime — small windows, energy budgets — where scaffolding
  matters more, not less.
- **"Memory features are UX sugar, not a capability gap."** One could argue the labs added memory
  for stickiness/retention, not because capability plateaued. *Rebuttal:* even if the *motive* is
  retention, the *fact* that the felt limitation was "it forgets me," not "it isn't smart enough,"
  is exactly the point — and the developer-facing memory primitives (Anthropic Memory Tool, AWS
  picking mem0) aren't UX sugar, they're infrastructure.
- **"Continual learning will make external memory obsolete."** The strongest counter — handled
  head-on in §5.
- **"ConvoMem: you don't need memory tooling early."** True at small scale (§2). *Rebuttal:* the
  talk's claim is about *personal corpora over time* — exactly where it stops being true.

---

## 5. Continual learning vs. retrieval — and the honest answer

Karpathy frames the amnesia fix as **continual learning** (updating the model over time) rather
than retrieval. The task asked me to be honest about whether continual learning is closer to
practical than our "retrieval ships today" narrative assumes. **Here's the honest read — and it's
actually stronger for the talk than a naive "retrieval beats continual learning" claim.**

### 5a. State of continual learning for LLMs in 2026 — still research, not production
- **Google "Nested Learning" / "Hope"** (NeurIPS 2025; research.google blog, Nov 2025): a new
  paradigm treating a model as nested optimization problems updating at different frequencies — a
  "continuum memory system" aimed squarely at catastrophic forgetting. Hope beats Titans/Samba/
  Transformers on perplexity and long-context tasks. **But it is an architecture/paper, not a
  shipped product you can deploy.** https://research.google/blog/introducing-nested-learning-a-new-ml-paradigm-for-continual-learning/
- **Catastrophic forgetting is still the core blocker** for naive weight-update continual learning:
  fine-tuning on new data degrades old capabilities. No frontier lab ships per-user online weight
  updates in production as of 2026.
- **Test-time training / in-place TTT, LoRA-based continual finetuning, sleep-time compute**
  (arXiv 2504.13171) are active and promising — sleep-time compute amortizes "thinking during
  downtime" and cuts per-query cost ~2.5×. But these are early; none is the default production path.

### 5b. The twist that *helps* the talk: the frontier of "continual learning" is converging on memory-in-context
- **Letta's own position** ("Continual Learning in Token Space"): *"the continual learning problem
  in LLM agents is best viewed through the lens of learning in token space: updates to learned
  context, not weights, should be the primary mechanism for LLM agents to learn from experience."*
  https://www.letta.com/blog/continual-learning
- **JitRL** (Just-In-Time RL, arXiv 2601.18510, 2026): "continual learning in LLM agents **without
  gradient updates**" — a non-parametric memory of experiences that **beats fine-tuning while
  cutting cost >30×.**
- So the 2026 research frontier itself is landing on: **the practical way to make a model "learn
  over time" is to update its context/memory, not its weights.** That is retrieval/memory by
  another name.

### 5c. The defensible stage claim
Don't say "retrieval beats continual learning." Say: **"The amnesia Karpathy describes has two
candidate fixes — update the weights, or update what you retrieve. Weight-based continual learning
is genuine, exciting research (Nested Learning, NeurIPS 2025) — and it is still research; nobody
ships per-user online weight updates in 2026. Retrieval is the fix that ships *today*. And tellingly,
the continual-learning frontier itself is converging on updating context, not weights — which is
retrieval wearing a lab coat."** This is honest, it pre-empts the strongest counter, and it turns
the counter into corroboration.

Sources: https://research.google/blog/introducing-nested-learning-a-new-ml-paradigm-for-continual-learning/ ; https://the-decoder.com/googles-nested-learning-aims-to-stop-llms-from-catastrophic-forgetting/ ; https://arxiv.org/pdf/2504.13171 ; https://www.letta.com/blog/continual-learning ; https://arxiv.org/pdf/2601.18510 ; https://www.dwarkesh.com/p/andrej-karpathy

---

## 6. One-paragraph synthesis for the deck

Capability was solved first. GPT-4-class models shipped in 2023; what every frontier lab shipped
in 2024–2026 was **memory** — ChatGPT (Feb 2024 → cross-chat Apr 2025), Gemini (Feb 2025), Grok
(Apr 2025), Copilot (mid-2025), Claude (Sep 2025 → free Mar 2026), Perplexity (Nov 2025). A funded
startup category (Letta, mem0, Zep, Supermemory) exists only to bolt memory onto models, and the
labs now sell memory as developer infrastructure. The long-context-kills-RAG bet failed the
benchmarks (lost-in-the-middle, RULER, NoLiMa, Context Rot): more window did not fix recall —
**you still have to engineer what the model sees.** That is more true on device, where the window
is small and every token costs compute and battery, and where the retrieval layer was production-
ready years before the model. The amnesia fix the field is reaching for — even in the continual-
learning research frontier — is converging on updating context, not weights. Retrieval is the half
of local AI that was ready first and ships today.
