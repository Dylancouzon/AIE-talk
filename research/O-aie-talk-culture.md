# O — AIE Talk Culture: Thought-Leadership vs Demos on the Main Stage
### Research stream for "The Frontier Is Coming Home" — Dylan Couzon, Qdrant
### Compiled 2026-06-02

**The question:** Do AIE main-stage / keynote talks actually *do* thought-leadership, or live demos / launches? Dylan's intuition: "very thought-leadership; I rarely see demos — but that might just be the recordings I've seen." This file settles it with a catalog and a count, then gives a clear verdict on a ~60–90s closing demo.

**TL;DR:** Dylan's intuition is **correct, with one refinement.** Pure-vision and idea-with-framework talks dominate the AIE main stage. *Standalone* live demos as a full keynote are rare (~1 per year, and they're the exception, not the rule). But the *winning* main-stage pattern is not "no demos ever" — it's the **hybrid**: an idea-first talk with a short demo used to *prove the thesis*. That is exactly the slot a 60–90s closing demo occupies. **Recommendation: yes, do it — as a short proof-of-thesis closer, pre-recorded with a live-pivot option, announced as offline. Not a full-talk demo.**

---

## 1. Catalog of AIE Talks (Classification)

**Format codes:** **TL** = pure thought-leadership/vision · **DEMO** = live-demo-driven (the demo *is* the talk) · **LAUNCH** = product/launch announcement · **DEEP** = technical deep-dive/tutorial · **HYBRID** = idea + a short demo or live moment that proves the point.

**Stage codes:** **K** = main-stage keynote (the bookend / plenary slots Dylan is asking about) · **T** = track / breakout talk.

### AI Engineer Summit 2023 (Oct 9–10, SF · single-track-ish, 500 people)

| # | Speaker | Org | Talk / topic | Stage | Format |
|---|---------|-----|--------------|-------|--------|
| 1 | swyx | Latent.Space | "Rise of the AI Engineer" framing keynote | K | TL |
| 2 | Simon Willison | Datasette | "Open Questions for AI Engineering" (closing) | K | TL |
| 3 | Eugene Yan | Amazon | "Building Blocks for LLM Systems & Products" | K | DEEP |
| 4 | Amelia Wattenberger | Adept | AI UX: augmentation & abstraction | K | TL |
| 5 | Harrison Chase | LangChain | LangChain Expression Language / levels of automation | K | DEEP |
| 6 | Jerry Liu | LlamaIndex | Component + end-to-end evaluation | K | DEEP |
| 7 | Mario Rodriguez | GitHub | Goal-based vs rule-based systems (Copilot) | K | TL |
| 8 | Linus Lee | Notion | Text editing in latent space | T | DEMO |
| 9 | Hassan El Mghari | Vercel | Weekend AI projects reaching scale | T | LAUNCH |
| 10 | Shreya Rajpal | Guardrails AI | Guardrails for LLM outputs | K | DEEP |

*Sources: https://www.ai.engineer/summit/2023 · https://medium.com/@eric.christopher.ness/ai-engineer-summit-45ac40679d18 · https://simonwillison.net/2023/Oct/17/open-questions/. The summit was repeatedly described as "ideas-heavy with substantial technical depth"; Linus Lee's latent-space demo was the rare live-demo moment.*

### AI Engineer World's Fair 2024 (Jun 25–27, SF · ~2,000 people, 18 tracks)

| # | Speaker | Org | Talk / topic | Stage | Format |
|---|---------|-----|--------------|-------|--------|
| 11 | Simon Willison | Independent | "The GPT-4 Barrier" / Open Challenges (opening keynote) | K | HYBRID (idea + live Claude 3.5 viz demo) |
| 12 | Chris Lattner | Modular | AI infra + Mojo (Day 3 keynote) | K | HYBRID (vision + product) |
| 13 | Amazon team | Amazon | AI in software development | K | TL |
| 14 | Anthropic team | Anthropic | Claude advancements | K | TL |
| 15 | OpenAI team | OpenAI | **GPT-4o (Omni) live multimodal demo** (closing keynote) | K | DEMO |
| 16 | Eugene Yan + 5 co-authors | (multi) | "What We Learned From a Year of Building with LLMs" (closing) | K | TL |
| 17 | Stephen Hood / Mozilla | Mozilla | llamafile (local model execution) | K/T | LAUNCH |
| 18 | Scott Wu | Cognition | Devin / coding agents ("belle of the ball") | K | LAUNCH/TL |
| 19 | Nikhil Thota | Perplexity | Production RAG at scale ("a systems issue") | T | DEEP |
| 20 | Ishan Anand | (indie) | "Spreadsheets are all you need" (GPT-2 in Excel) | T | DEEP/DEMO |

*Sources: https://www.swyx.io/aiewf-2024 · https://medium.com/99p-labs/reflections-on-the-2024-ai-engineering-worlds-fair-d93eee7239f5 · https://simonwillison.net/2024/Jun/27/ai-worlds-fair/. Note swyx's own organizer rule for 2024: **"no prerecorded demos from bigco please"** — they actively push against canned demos on the main stage.*

### AI Engineer World's Fair 2025 (Jun 3–5, SF · ~3,000 people, 12–18 tracks)

**Main-stage keynotes (the set Dylan is asking about):**

| # | Speaker | Org | Talk | Stage | Format |
|---|---------|-----|------|-------|--------|
| 21 | swyx + Laurie Voss | Latent.Space / LlamaIndex | State of AI engineering; "beyond GPT wrappers" | K | TL |
| 22 | Sarah Guo | Conviction | "State of Startups & AI 2025" (usage > hype) | K | TL |
| 23 | Simon Willison | Independent | "Last Six Months in LLMs, by Pelicans on Bicycles" (Best Speaker) | K | TL (reproducible benchmark, no live demo) |
| 24 | Greg Brockman | OpenAI | "#define AI Engineer" + Jensen Huang fireside cameo | K | TL |
| 25 | Asha Sharma | Microsoft | "Spark to System: the Open Agentic Web" | K | HYBRID (vision + demos; ran overtime) |
| 26 | Logan Kilpatrick | Google | "A Year of Gemini" + Gemini 2.5 Pro | K | LAUNCH |
| 27 | Jack Rae | Google | "Thinking Deeper in Gemini" (reasoning) | K | DEEP |
| 28 | Antje Barth | Amazon | "Building Agents at Cloud-Scale" + Strands/Alexa+Claude | K | HYBRID/LAUNCH |
| 29 | Solomon Hykes | Dagger | "Containing Agent Chaos" (container-use OSS) | K | LAUNCH |
| 30 | Jesse Han | Morph Labs | "Infrastructure for the Singularity" | K | LAUNCH |
| 31 | George Cameron | Artificial Analysis | "Trends Across the AI Frontier" (>500× cost spread) | K | TL |
| 32 | Barr Yaron | Amplify | "State of AI Engineering 2025" (survey data) | K | TL |
| 33 | Alex Atallah | OpenRouter | "Fun Stories from Building OpenRouter" | K | TL |
| 34 | Sean Grove | OpenAI | "The New Code" (specs as the real artifact) | K | TL |

**Notable track talks (demos cluster HERE, not in keynotes):**

| # | Speaker | Org | Talk | Stage | Format |
|---|---------|-----|------|-------|--------|
| 35 | Theo Chu | Anthropic | "History & Future of MCP" | T | DEEP |
| 36 | David Cramer | Sentry | Critique of MCP limitations | T | TL |
| 37 | Harald Kirschner | VS Code/MS | MCP dynamic tool discovery | T | DEMO (landed) |
| 38 | Alex (Neo4j) | Neo4j | Real-time GraphRAG build in Claude desktop | T | DEMO (landed) |
| 39 | Daniel | Zep | "Graphiti" temporal graph for agent memory | T | LAUNCH/DEMO |
| 40 | Ola Mabad | Cisco | Multi-agent network change mgmt | T | DEMO (landed) |
| 41 | Kevin Hou | Codeium/Windsurf | "Windsurf Everywhere" + SWE-1 | K/T | HYBRID |
| 42 | Sid Bendre | Alie | $6M ARR, 4-person team (Tiny Teams) | T | TL |

*Sources: https://www.latent.space/p/aiewf-2025-keynotes (swyx's own keynote debrief — primary for the keynote set) · https://www.vellum.ai/blog/top-takeaways-from-the-ai-engineer-worlds-fair · https://evoailabs.medium.com/ai-engineer-worlds-fair-2025-key-notes-857984b9f71d.*

**Catalog size: 42 talks** (10 from 2023, 10 from 2024, 22 from 2025), with the 2025 main stage captured near-completely (14 keynotes).

---

## 2. The Quantified Mix

### Main-stage / keynote talks only (the set Dylan asked about)

Counting the keynote (**K**) rows above — the bookend/plenary slots — across all three years (n ≈ 31 keynote-classified talks, treating the few K/T ambiguous as keynote):

| Format | Count | Share of keynotes |
|--------|-------|-------------------|
| **TL** (pure thought-leadership/vision) | ~15 | **~48%** |
| **DEEP** (technical deep-dive) | ~5 | ~16% |
| **LAUNCH** (product/launch) | ~6 | ~19% |
| **HYBRID** (idea + short demo) | ~3 | ~10% |
| **DEMO** (standalone live demo *is* the talk) | ~2 | **~6%** |

**The cleanest cut — "ideas vs demos" on the main stage:**
- **Idea-led talks (TL + DEEP + the idea half of HYBRID): ~70–75% of keynotes.**
- **Pure standalone demo keynotes: ~6%** (essentially OpenAI GPT-4o 2024, and arguably one per year max).
- **Product launches: ~15–20%** — and these are mostly big labs (Google/Gemini, AWS/Strands, Dagger), not the typical speaker slot.

This is **counted from the catalog above**, with the strong caveat in §2.3.

### 2.2 Demos exist — but they live in the TRACKS, not the keynotes

The single most important structural finding: **at WF 2025 every live demo I could identify was a track talk, not a keynote** — Neo4j GraphRAG, Cisco multi-agent, Harald Kirschner's MCP tool discovery, Zep's Graphiti. The keynote stage was ~all ideas + a few launches. This is exactly why Dylan "rarely sees demos": the *promoted, bookend, most-watched* slots are idea talks, and the demos are one level down in the GraphRAG/MCP/Voice rooms.

Three independent recaps converge on this:
- Vellum: *"the conference emphasized ideas and frameworks over live demonstrations."* (https://www.vellum.ai/blog/top-takeaways-from-the-ai-engineer-worlds-fair)
- Latent Space (swyx's own debrief): main-stage skew = **9 thought-leadership vs 4 product launches**, "most successful presentations being hybrids combining vision with brief demonstrations." (https://www.latent.space/p/aiewf-2025-keynotes)
- 99P Labs (2024): the GPT-4o demo "commanded significant audience attention" precisely *because* it was the rare demo-as-keynote. (https://medium.com/99p-labs/reflections-on-the-2024-ai-engineering-worlds-fair-d93eee7239f5)

### 2.3 Selection bias — does YouTube skew the picture? (honest caveat)

**Yes, and it skews *toward* thought-leadership, reinforcing Dylan's impression.** Reasons:
1. **The channel posts keynotes prominently and bundles track talks into long day-stream videos.** Keynotes (idea-heavy) get standalone, well-titled uploads; track demos are buried inside multi-hour livestream VODs that are harder to find and accrue fewer views. So the *discoverable* corpus over-represents idea keynotes vs the live demo density.
2. **The viral clips are idea/personality moments**, not demos: Willison's pelican benchmark (Best Speaker 2025), Brockman's Jensen Huang cameo, Sarah Guo's no-slides AV-fail "best save." None are product demos. What circulates on X/LinkedIn is the *idea*, which is what Dylan has been watching.
3. **Per-talk view counts are not publicly indexed** by the channel (aggregate: ~10M views, 1.2M unique viewers per the org's 2025 stats — https://www.ai.engineer/about). So "thought-leadership gets more views" is a **reasoned inference from what's discoverable and what went viral, not a measured per-talk number.** Flagging that explicitly.

**Net:** the live conference is a bit more demo-rich than the recordings suggest — but only in the tracks. For the *keynote* stage specifically, both the live reality and the recordings agree: ideas dominate. Dylan's intuition holds for the slot he's actually pitching for.

---

## 3. Best Thought-Leadership Exemplars to Emulate

These are the primary models — talks that landed as *ideas*, not demos. (Deeper beat-by-beat dissections of #1 and #2 already exist in `L-talk-craft.md` §1.1–1.2; summarized here for the format argument.)

### 3.1 Simon Willison — "Last Six Months in LLMs, by Pelicans on Bicycles" (WF 2025) — **THE model**
*https://simonwillison.net/2025/Jun/6/six-months-in-llms/ · https://www.youtube.com/watch?v=YpY83-kA7Bo · Best Speaker, WF 2025.*
- **Open:** "I originally pitched this as 'the last year in LLMs.' That was foolish." Admits a prior wrong → instant trust. Then the scope number ("30+ models in six months").
- **Structure:** one absurd-but-rigorous proxy (the pelican-on-a-bicycle SVG benchmark) carries the whole talk; chronological model walk; pivot to risks ("Lethal Trifecta"); closing loop (the benchmark itself is now at risk of contamination).
- **The one idea:** "Build your own evals — leaderboards don't capture your use case. I ran mine on a MacBook for 18 cents."
- **No live demo.** The "demo" is a *pre-run, reproducible artifact* he shows results from. This is the safest, most credible substitute for a live demo — and it won Best Speaker.
- **Close:** "They're on to me. I'm going to have to switch to something else." Self-aware, then tool links so the audience can replicate. Audience-as-protagonist.
- **Steal for us:** the reproducible-artifact-instead-of-live-demo move; the "that was foolish" calibration open; the time-series visual that *is* the chart. **Our lag chart + a measured offline benchmark is the direct analog.**

### 3.2 Simon Willison — "Open Challenges / The GPT-4 Barrier" (WF 2024) — **the hybrid model**
*https://simonwillison.net/2024/Jun/27/ai-worlds-fair/ · https://www.youtube.com/watch?v=eTTMUWP5B0s.*
- **Open:** a confession-as-constraint ("OpenAI pulled out; I built this in 24 hours"). Disarms, lowers stakes, reads as authentic not polished.
- **One idea:** "Models are now competitive, free, and *dangerous* — and you, the engineer, are accountable for what ships."
- **The demo:** a *single short* live Claude 3.5 Sonnet visualization — a **meta-demo** where the subject of the talk is also the tool used onstage. It illustrates the point; it is not the talk.
- **Close:** "It's on us to establish patterns… and help everyone else get on board." Protagonist handoff.
- **Steal for us:** this is the **exact template for our talk** — idea-led, one short demo that *proves* the thesis (his: models are this good now; ours: the frontier runs offline on this laptop), responsibility/agency close. It is the most successful idea+demo hybrid in AIE history and it's by the speaker the audience trusts most.

### 3.3 Eugene Yan et al. — "What We Learned From a Year of Building with LLMs" (WF 2024 closing) — **the density model**
*https://eugeneyan.com/speaking/aie-2024/ · https://www.oreilly.com/radar/what-we-learned-from-a-year-of-building-with-llms-part-i/.*
- **One idea:** "The model is not the moat — the system around it is." (Directly compatible with our "memory is the other half" beat.)
- **Structure:** tactics → operations → strategy; six co-authors in paired delivery (not a panel).
- **Why it's a model:** zero demos, pure distilled production wisdom, became *the* canonical reference doc. Proof that a no-demo talk can be the most-cited artifact of the event.
- **Steal for us:** the "the obvious thing everyone watches (the model) is not the thing that matters (the system / the memory)" reframe is structurally identical to our thesis. Use the same misdirection.

**Honorable mention / negative case — Karpathy "Software Is Changing (Again)":** memorable frame ("Software 3.0," "everyone is now a programmer"), *no* live demos (anecdotes instead), but criticized on HN for a diffuse through-line. **Lesson: even the most credible speaker loses this audience if the spine isn't stated by ~sentence 5.** (`L-talk-craft.md` §1.3.)

**Common DNA of the winners:** (1) one falsifiable idea in the first 90s; (2) a calibration/confession open, never a credential; (3) specificity as anti-hype (model names, numbers, hardware); (4) humor as a credibility proxy; (5) a protagonist-handoff close ("it's on us / you can do this tonight"); (6) at most *one short* demo or a reproducible artifact, used to prove — never to fill.

---

## 4. When Demos Appear on the Main Stage — How They're Used

### Full-talk demo (the demo *is* the keynote) — rare, high-variance
- **The canonical win:** OpenAI **GPT-4o** closing keynote, WF 2024 — two escalating live multimodal interactions (infer location from a hand-drawn Golden Gate sketch; read a random book page). Most-shared clips of the conference. **But:** this only works when (a) the capability is genuinely jaw-dropping and net-new, and (b) you're OpenAI. There is no narrative safety net if it stumbles. (`L-talk-craft.md` §1.4.)
- This is the **~6% case** and it is not a template a vendor DevRel talk should imitate. The audience grants OpenAI a demo-only slot; they would read the same structure from a vector-DB company as a product pitch.

### Short proof-of-thesis demo inside an idea talk (the HYBRID) — the durable winner
- Willison's 24-hour-notice Claude viz (2024) and Asha Sharma's agentic-web demos (2025) are idea talks with demos as *evidence*. swyx's own debrief: **"most successful presentations being hybrids combining vision with brief demonstrations."** (https://www.latent.space/p/aiewf-2025-keynotes)
- Asha Sharma is also the **cautionary version**: her demos **ran overtime and cut off the most-anticipated one.** Lesson: a demo on the main stage must be *short and on a timer*, or it eats the talk. The 15–20 min slot with no Q&A is unforgiving.

### Track demos — where live demos actually thrive
- Neo4j (live GraphRAG build in Claude desktop), Cisco (multi-agent network mgmt), Harald Kirschner (MCP dynamic tool discovery) all **landed well** — in *tracks*, where the audience is self-selected for that topic and the slot is a deep-dive, not a bookend.

### Demo-fail / demo-win lore
- **Win (non-demo):** Sarah Guo, WF 2025 — total AV failure, lost all slides, delivered the keynote anyway without running over. Won an informal "best save." *Reinforces that on the main stage the **idea and the speaker** carry the slot, not the AV.* (https://www.latent.space/p/aiewf-2025-keynotes)
- **Win (demo):** GPT-4o 2024 (above).
- **Soft-fail:** Asha Sharma's overtime demos (above) — not a crash, but the demo cost her the payoff.
- **Organizer signal:** swyx's 2024 rule **"no prerecorded demos from bigco please"** — the bar is *authentic* demos that show real behavior, not canned marketing reels. Our offline demo is authentic by construction (you disconnect wifi on stage), which is exactly the kind they want.

---

## 5. Verdict — Should "The Frontier Is Coming Home" Have a ~60–90s Closing Demo?

**YES — a short (~60–90s) proof-of-thesis closer is a fit, not a distraction. Conditions attached.** Reasoning, grounded in the data above:

1. **It matches the winning main-stage pattern, not the rare risky one.** The thing that does *not* work for a vendor is the full-talk demo-as-keynote (the ~6% GPT-4o case). The thing that *does* work — repeatedly, including the audience's single most-trusted speaker (Willison 2024) — is **idea-led + one short demo that proves the thesis.** A 60–90s offline demo at the *close* is textbook hybrid.

2. **The demo answers the one objection the thesis invites.** "The frontier runs on your laptop, offline, with its own memory" is a claim the audience will instinctively discount. A live/recorded 60–90s run — disconnect wifi on stage, frontier-class local model + on-device memory retrieval, no network — converts an assertion into evidence. This is the **meta-demo** move (the subject of the talk is the tool onstage) that made Willison 2024 land. It is the strongest possible *callback close* paired with the lag chart.

3. **Offline is a feature the format rewards.** The audience filters hard on authenticity (`A-conference-audience.md` §4) and the organizers explicitly want real demos over canned ones. Physically pulling the network on stage is the most credible demo premise available — it can't be faked and it *is* the thesis.

4. **The risk is real but fully mitigable** — and the failure mode here is unusually safe: **the *premise* (offline, on-device) is the argument, not the real-time output quality.** A mediocre token or a slow first-token doesn't undermine "this ran with no network." So:
   - **Pre-record it with a live-pivot option** (the recommendation already in `L-talk-craft.md` §5.2). Announce it proudly: *"I recorded this on this laptop on the flight here — no wifi."* That framing is itself on-brand for AIE.
   - **Hard-cap it at 60–90s and put it at the close, on a timer.** Asha Sharma's overtime is the cautionary tale; in a 15–20 min slot with no Q&A, a runaway demo eats the payoff.
   - **Name the stack out loud** (model, quantization, hardware, "no API call") — specificity is the anti-hype signal this audience rewards.
   - **Make it reproducible** — end with the pull command (the Willison-pelican "you can do this tonight" close). That converts the demo from spectacle into the protagonist handoff.

5. **What would make it a distraction (avoid these):** turning it into a *product* demo of Qdrant features rather than a *thesis* demo of the capability; running it long; going live with no backup; or putting it in the middle where dead-air transitions kill momentum (`L-talk-craft.md` §6.3). Keep it a 60–90s closer, framed as proof, not pitch.

**One-line recommendation:** *Idea-led talk, lag chart as the spine, and a ~60–90s offline proof-of-thesis demo as the callback close — pre-recorded with live-pivot, hard-capped, stack named, ending on a one-line "run it yourself tonight." This is the Willison-2024 hybrid, which is the most reliably successful main-stage shape at AIE.*

---

## 6. The 2026 Room We're Walking Into

*Source: https://www.ai.engineer/worldsfair/2026 (accessed 2026-06-02) · https://www.ai.engineer/worldsfair/2026/llms.md · `A-conference-audience.md` §1.*

- **Confirmed/featured 2026 keynote names** (per the event page speaker grid): Sean Grove (OpenAI), Greg Brockman, Boris Cherny, Thomas Dohmke, Sarah Guo, Malte Ubl, Alex Albert, Emil Eifrem, Michael Truell (Cursor), Peter Steinberger, Jack Rae, Mario Zechner. (Full lineup not yet published.)
- **Keynote themes by day:** Day 2 = Coding Agents; Day 3 = Autoresearch; Day 4 = Harness Engineering. The macro frame is swyx's "coding agents breaking containment to do everything else."
- **Two tracks directly adjacent to our thesis:**
  - **"Memory and Continual Learning"** (Day 3) — on-device/personal memory is our positioning; this is a warm audience *and* the overlap risk if the talk just says "use a vector DB."
  - **"Inference"** (Day 4) — closest competitive overlap on the local/cost angle.
- **The conference's own 2026 framing is a gift for our format choice:** the page brands it as *"talks from Engineers Who Ship"* with *"no theoretical promissory hoopla."* That is an explicit demand for *shown, not promised* — i.e., it actively rewards a short proof-of-thesis demo over a pure vision essay. It is the single best argument *for* including the offline demo: in 2026 the room is being told to expect engineers who ship, not futurists.

---

## Sources

**Primary / organizer:**
- https://www.ai.engineer/about — org stats (10M views, 1.2M unique viewers)
- https://www.ai.engineer/summit/2023 — 2023 Summit speaker list
- https://www.swyx.io/aiewf-2024 — swyx's 2024 organizer retrospective ("no prerecorded demos from bigco")
- https://www.latent.space/p/aiewf-2025-keynotes — swyx's 2025 keynote debrief (primary keynote set + format skew)
- https://www.ai.engineer/worldsfair/2026 — 2026 lineup, themes, "Engineers Who Ship / no theoretical promissory hoopla"
- https://www.ai.engineer/worldsfair/2026/llms.md — 2026 track list (Memory & Continual Learning, Inference)

**Talk dissections / speaker accounts:**
- https://simonwillison.net/2024/Jun/27/ai-worlds-fair/ — Willison 2024 (hybrid model)
- https://simonwillison.net/2025/Jun/6/six-months-in-llms/ — Willison 2025 (Best Speaker, no-live-demo model)
- https://www.youtube.com/watch?v=YpY83-kA7Bo — Willison 2025 pelican talk (video)
- https://www.youtube.com/watch?v=eTTMUWP5B0s — Willison 2024 Open Challenges (video)
- https://simonwillison.net/2023/Oct/17/open-questions/ — Willison 2023 closing keynote
- https://eugeneyan.com/speaking/aie-2024/ + https://www.oreilly.com/radar/what-we-learned-from-a-year-of-building-with-llms-part-i/ — Yan et al. 2024 (density model)

**Recaps / attendee accounts (classification cross-validation):**
- https://www.vellum.ai/blog/top-takeaways-from-the-ai-engineer-worlds-fair — "ideas and frameworks over live demonstrations"
- https://evoailabs.medium.com/ai-engineer-worlds-fair-2025-key-notes-857984b9f71d — 2025 keynote + track breakdown (demos = track talks)
- https://medium.com/99p-labs/reflections-on-the-2024-ai-engineering-worlds-fair-d93eee7239f5 — 2024 incl. GPT-4o closing demo
- https://medium.com/@eric.christopher.ness/ai-engineer-summit-45ac40679d18 — 2023 Summit ("ideas-heavy")
- https://www.bestaievents.com/blog/ai-engineer-worlds-fair-2025-a-comprehensive-summary — 2025 keynote/track structure

**Sample / honesty limitations:**
- Per-talk YouTube view counts are **not** publicly indexed; "thought-leadership over-represented in recordings" is a reasoned inference from discoverability + which clips went viral, **not** a measured per-talk metric.
- Not every track talk is individually findable; track demos are bundled into multi-hour day-stream VODs, so the track-demo count is a floor, not a complete census.
- 2026 keynote lineup is partial (speaker grid only; talk titles/formats not yet published).
- A few 2024/2025 talks were classified from recap summaries rather than from watching the full video; classifications marked HYBRID/LAUNCH at the K/T boundary carry the most uncertainty.
