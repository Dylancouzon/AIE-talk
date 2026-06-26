# A: Conference & Audience Research
*Research stream for "The Frontier Is Coming Home" — Dylan Couzon, Qdrant*
*Compiled 2026-06-02*

---

## 1. History & Scale

### The AI Engineer Summit (October 2023)
The inaugural event was conceived directly from swyx's June 2023 essay. It sold out with **500 attendees** in San Francisco, with a 10:1 applicant-to-ticket ratio. The tight cap was deliberate — curating a signal-dense, practitioner-only crowd. Online, the recordings drove ~500k views, establishing that the format had virality potential beyond the room.

- Source: https://www.ai.engineer/about (fetched 2026-06-02)

### World's Fair 2024 (June 25–27, 2024)
Held in San Francisco. Attendance: **~2,000 in-person** (sold out; one source says 3,000+ including expo, another says 2k Engineers). swyx confirms the event sold out only on June 24 after Andrej Karpathy tweeted endorsement — ticket sales were 25% by May 1, 41% by June 1. Tracks expanded to **9 simultaneous sessions across 18 tracks** over the event. Track names included: RAG/Frameworks, Open Models, CodeGen & Dev Tools, AI in the Fortune 500, Multimodality, GPUs & Inference, Evals & LLMOps, AI Agent Applications, AI Leadership.

- Source: https://www.swyx.io/aiewf-2024 (swyx's own organizer retrospective)
- Source: https://www.ai.engineer/worldsfair/2024 (primary)
- Source: https://medium.com/99p-labs/reflections-on-the-2024-ai-engineering-worlds-fair-d93eee7239f5

### World's Fair 2025 (June 3–5, 2025)
Venue: Marriott Marquis, San Francisco. Confirmed attendance: **~3,098 in-person** (one field notes source) with up to **10 simultaneous sessions** and **18 tracks**. Tracks included: Tiny Teams, MCP, LLM RecSys, Agent Reliability, AI Infrastructure, Product Management, Voice, GraphRAG (Day 1); Retrieval + Search, Design Engineering, SWE Agents, Evals, Security, Generative Media, Reasoning + RL, Autonomy + Robotics (Day 2). The 2025 event was framed as "~2x the size of 2024." Dominated thematically by MCP, agentic systems, and GraphRAG. Simon Willison won the inaugural Best Speaker award. Greg Brockman generated the most viral clip (Jensen Huang cameo).

- Source: https://wf2025.ai.engineer/worldsfair/2025 (primary)
- Source: https://www.latent.space/p/aiewf-2025-keynotes (swyx's own keynote debrief)
- Source: https://www.motivenotes.ai/p/ai-engineer-worlds-fair-2025-field

### World's Fair 2026 (June 29 – July 2, 2026) — **CONFIRMED DATES**
Venue: **Moscone West**, San Francisco, CA. Day 0 (Sunday June 28): New Engineer Orientation (NEO). Main programming: June 30 – July 2 (3 days). **29 tracks total, 300 speakers, 100+ expo partners, 6,000+ expected attendees** (AI Engineers, founders, VPs of AI). Expo is "3× bigger than last year's."

**Full track list by day:**

*Day 2 (June 30):* Coding Agents & Software Factories | Claws & Personal Agents | Vision & OCR | Search & Retrieval | Graphs | AI PMs | LLM Recsys | Forward Deployed Engineering | Data Quality | AI-Native Enterprises | AI Architects: Show my Workflow

*Day 3 (July 1):* Autoresearch | Sandbox & Platform Engineering | Robotics & World Models | **Memory and Continual Learning** | Evals | AI Designers/Design Engineers | Computer Use | Context Engineering | Posttraining & Midtraining | AI-Native Enterprises | AI Architects: Tokenmaxxing

*Day 4 (July 2):* Harness Engineering | Generative Media | Agentic Commerce | AI in Finance | Security | AI in GTM | AI in Healthcare | SemiAnalysis | **Inference** | AI-Native Enterprises | AI Architects: AI Factories

Confirmed keynote speakers include Sean Groove, Greg Brockman, Boris Cherny, Thomas Dohmke, Sarah Guo, and others (full list not yet published as of research date).

Ticket tiers: Leadership $2,399 | Engineering + Workshops $1,999 | Engineering $1,499 | Expo Explorer $299.

- Source: https://www.ai.engineer/worldsfair/2026 (primary)
- Source: https://www.ai.engineer/worldsfair/2026/llms.md (machine-readable schedule)
- Source: https://www.latent.space/p/ainews-ai-engineer-worlds-fair-autoresearch

### Overall Growth Arc
| Year | Event | Attendees | Tracks |
|------|-------|-----------|--------|
| Oct 2023 | Summit | 500 | 1 |
| Jun 2024 | World's Fair | ~2,000 | 18 |
| Jun 2025 | World's Fair | ~3,000+ | 18 |
| Jun-Jul 2026 | World's Fair | 6,000+ (projected) | 29 |

Digital footprint: 10 million YouTube views total (2025 figure), 1.2 million unique viewers, 100k+ newsletter subscribers.

- Source: https://www.ai.engineer/about

---

## 2. What Makes a Great AIE Main-Stage Talk

### Format Norms (Confirmed)
- **Stage talk: 15–20 minutes** (described as "most talks" in 2026 call for speakers)
- **No on-stage Q&A** (confirmed for 2025; likely same for 2026)
- **Lightning talk: 5–10 minutes** (launches, hot takes, rants)
- **Workshops: 1–2 hours** (Day 1, hands-on)
- MCs introduce speakers — speakers are expected to **dive immediately into content** with minimal self-introduction
- All talks are professionally recorded and published on YouTube, X, and LinkedIn

- Source: https://sessionize.com/aiewf2026/ (official 2026 call for speakers)

### What Has Landed (Examples)

**Simon Willison — "Open Challenges for AI Engineering" (2024 keynote)**
Themes: the "GPT-4 barrier" — how OpenAI's monopoly broke down as Claude 3.5 Sonnet, GPT-4o, and Gemini 1.5 Pro converged. Prompt injection. The slop problem. Format: heavy live demos (Code Interpreter, animation tools), rhetorical questions, humor (fan art, Excel World Championships tangent). Framing: "It's on us [AI Engineers] to establish patterns." Won Best Speaker at 2025 (separate award cycle suggests continued prominence). Willison's approach — one clear systemic observation, demonstrated with live tools, moral call to action — is a replicable template.
- Source: https://simonwillison.net/2024/Jun/27/ai-worlds-fair/

**Eugene Yan et al. — "What We've Learned From a Year of Building with LLMs" (2024 closing keynote)**
Six co-authors in a "2×2×2 paired speaker format" (not a panel — paired delivery). Key thesis: "The model is not the moat — the system around it is." Organized as tactics / operations / strategy. The oreilly.com write-up became the canonical reference document for production LLM teams.
- Source: https://www.oreilly.com/radar/what-we-learned-from-a-year-of-building-with-llms-part-i/
- Source: https://eugeneyan.com/speaking/aie-2024/

**Greg Brockman (OpenAI) — 2025 keynote**
Most viral clip from WF 2025 featured Jensen Huang's appearance. Less noted for technical content, more for signal value (OpenAI attendance itself). Still generated heavy engagement.
- Source: https://www.latent.space/p/aiewf-2025-keynotes

**Sarah Guo (Conviction) — 2025 keynote**
On startup economics: "companies going from 0 to $100M in run rate faster than we've ever seen." Framing: reasoning as new vector for scaling.
- Source: https://evoailabs.medium.com/ai-engineer-worlds-fair-2025-key-notes-857984b9f71d

**Nikhil Thota (Perplexity) — 2024 RAG session**
"At scale, building production-grade LLM applications is largely a systems issue." Concrete, production-specific, no fluff. Praised by attendees for density.
- Source: https://medium.com/99p-labs/reflections-on-the-2024-ai-engineering-worlds-fair-d93eee7239f5

### Patterns in Successful Talks
1. **One big, falsifiable idea** stated in the first 2 minutes
2. **Production specificity** — numbers, failure modes, real systems (not demos of demos)
3. **Live demos work**, but only when they illustrate the point rather than substitute for one
4. **Humor + humility** — Willison's style is the archetype: self-aware, funny, deeply credible
5. **Communal framing** — "we" (AI engineers) vs. abstract "the industry" earns trust
6. **Critique is respected** — David Cramer (Sentry) on MCP limitations resonated more than pure advocacy
7. **Avoid self-promotion** — the organizers explicitly warn against "talks that look at home at generic AI conferences"

### YouTube View Counts
Specific per-talk view counts are not publicly reported in aggregate by the channel. The AI Engineer channel (youtube.com/@aiDotEngineer) reports 10M total views (2025 organizational stat). The 2023 Summit recordings drove ~500k views total. The format produces compilation videos (full-day keynotes + track) rather than per-talk uploads, which makes individual view count benchmarking unreliable from search. **Unverified claim from search context**: talks "regularly reach 100k+ YouTube views" — this appears in the talk prompt context but could not be confirmed against a primary source.

---

## 3. swyx's "AI Engineer" Thesis

### The Original Essay (June 30, 2023)
Published: https://www.latent.space/p/ai-engineer

Core argument: "a wide range of AI tasks that used to take five years and a research team could now be accomplished with API docs and a spare afternoon." This essay coined the term "AI Engineer" as a distinct job category — a software engineer who builds *with* AI rather than building AI itself.

Key definitional points:
- AI Engineers succeed without deep ML backgrounds — they orchestrate, prompt-engineer, and architect software on top of pre-trained models
- Andrej Karpathy endorsed it: "In numbers, there's probably going to be significantly more AI Engineers than ML Engineers. One can be quite successful in this role without ever training anything."
- Predicted this becomes "the highest-demand engineering job of the decade"
- Estimated: ~5,000 LLM researchers globally vs. ~50M software engineers = massive latent supply for conversion
- Predicted the ML Engineer / AI Engineer job ratio would invert within 5 years

### Evolution Through 2025–2026

By 2025, swyx's 2025 RedMonk interview defines **three types**:
1. Software engineers enhanced by AI tools
2. Software engineers building AI products  
3. Non-human AI systems autonomously creating software (new addition)

He noted: *"I haven't had to change [the definition] in the last two years"* — the framework held. The field moved from exploratory to established. Essential characteristic is unchanged: *"It remains a full-time job to follow AI models, tools, and products."*

**Software 3.0 framing (2024–2025):** swyx's conference talk "Software 3.0 and the AI Engineer Landscape" extended the thesis into a paradigm shift narrative — from Software 1.0 (explicit code) to 3.0 (natural language interfaces, emergent behavior). Disciplines: prompt engineering, AI UX, open-source hosting, fine-tuning, evals, agents.

**2026 thesis ("coding agents breaking containment"):** In swyx's 2026 framing, if 2025 was "the year of coding agents," 2026 is those agents "breaking containment to do everything else." The conference track list reflects this — fewer pure LLM/RAG tracks, more vertical and systems tracks (Agentic Commerce, Autoresearch, AI in Finance/Healthcare/GTM).

- Source: https://www.latent.space/p/ai-engineer (original essay)
- Source: https://redmonk.com/blog/2025/07/23/shawn-swyx-wang-ai-engineer/ (2025 update)
- Source: https://www.swyx.io/ai-landscape (Software 3.0 talk notes)
- Source: https://www.latent.space/p/2026 (2026 framing)

---

## 4. Audience Composition

### Who Attends
From multiple sources synthesized:

**Primary segments (from ai.engineer/about):**
1. AI engineers and developers building with LLMs and APIs
2. Founders and technical leaders making infrastructure decisions
3. AI researchers and scientists from top laboratories
4. Enterprise architects navigating organizational AI transformation

**2025 event data (Motive Notes field notes):**
- ~3,098 attendees
- **22% principal/staff engineer** representation (signals mainstream, not novelty)
- **~20% C-level** (from Latent Space 2025 debrief)
- Heavy startup representation; small-team ($6M ARR with 4 people) success stories resonated loudly
- The 2024 organizer post notes "50% female keynote speakers and track hosts" — diversity is deliberately engineered into the speaker side

**Skill level:** The crowd is past "what is an LLM." They have shipped systems, hit scaling walls, dealt with evals debt. They are not students or passive observers.

- Source: https://www.ai.engineer/about
- Source: https://www.motivenotes.ai/p/ai-engineer-worlds-fair-2025-field
- Source: https://www.latent.space/p/aiewf-2025-keynotes
- Source: https://www.swyx.io/aiewf-2024

### What Earns Respect vs. What Reads as Marketing

**Earns respect:**
- Production failure stories ("we shipped X, it broke in way Y, here's what we learned")
- Concrete numbers (latency, cost/token, error rates, team size vs. ARR)
- Principled critique — David Cramer's MCP pushback was praised because it was grounded
- Framing problems the audience already feels but hasn't articulated
- Engineer-first framing; "we" language
- Live demos that expose real behavior (including failure)

**Reads as marketing:**
- Generic AI conference energy — organizers explicitly warn against submissions that "look at home at generic AI conferences"
- Announcing product features as if they're insights
- Vague "the future of AI" framing without falsifiable claims
- Statistics that aren't backed by methodology
- Self-promotional intro overruns (the MC handles intros; speakers should skip them)

**Key quote from field research:** "Engineers actively avoid executive-heavy events because the signal-to-noise is wrong." The AIE self-brand is specifically "highest signal-to-noise" — that's the promise speakers must uphold.

---

## 5. Adjacent Prior Talks (Differentiation Map)

### Local / Edge / Small Models

**Simon Willison (2025):** Mentioned Mistral Small 3 matching larger model capabilities — embedded in a broader model commoditization talk, not a dedicated edge/local session. Not a primary focus.
- Source: https://evoailabs.medium.com/ai-engineer-worlds-fair-2025-key-notes-857984b9f71d

**Open Models Workshop (2024, Daniel Han / Unsloth):** Hands-on finetuning with Gemma, Phi-3, Llama — focused on optimization techniques for open weights, not on-device deployment economics.
- Source: https://www.ai.engineer/worldsfair/2024

**GPUs & Inference Track (2024):** Session description: "Almost everybody is GPU poor, but you can make a lot out of the GPUs you can get. Optimize your inference and training costs." — Cost framing from the cloud/cluster side, not personal device side.
- Source: https://www.ai.engineer/worldsfair/2024

**Inference Track (2026, Day 4):** Dedicated inference track in the 2026 program — no speakers confirmed yet. This is the closest competitive overlap. Dylan's talk should either differentiate from or directly set up this track.
- Source: https://www.ai.engineer/worldsfair/2026/llms.md

### RAG / Memory

**Nikhil Thota / Perplexity (2024):** Scalable RAG at production scale — systems framing, not memory/persistence angle.

**GraphRAG track (2025):** Full dedicated track on knowledge graphs + RAG. Heavily covered: explainability, hierarchical retrieval, temporal databases for agent state. **Daniel (Zepai):** Temporal graphs for agent memory, explicitly addressing RAG's inability to track state changes.
- Source: https://evoailabs.medium.com/ai-engineer-worlds-fair-2025-key-notes-857984b9f71d

**Memory and Continual Learning track (2026, Day 3):** Dedicated track — no confirmed speakers yet. Directly adjacent to Qdrant Edge's positioning. This is both an opportunity (warm audience) and a risk (overlap if the talk just says "use a vector DB").
- Source: https://www.ai.engineer/worldsfair/2026/llms.md

### Inference Cost / Commoditization

**George (Artificial Analysis, 2025):** "Two frontiers today: reasoning and non-reasoning models. >500× spread in cost to run the same benchmark." Heavy model benchmarking framing.

**Sarah Guo (2025):** "Last year's model is a commodity." GPT-4 dropped from $30 to $2/million tokens. DeepSeek R1 forcing multi-model strategy. This is the **most adjacent existing narrative** — the frontier commoditizes. Dylan's talk needs to extend this, not repeat it.

**Motive Notes 2025 synthesis:** "GPT-4-class reasoning costs ~100× less than 2023, yet per-request compute is up 20× due to longer contexts, reasoning token multiplication (~10×), and agentic chaining." This exact framing is in the audience's recent memory.
- Source: https://www.motivenotes.ai/p/ai-engineer-worlds-fair-2025-field

### What Has NOT Been Covered
Based on the research:
- **On-device deployment economics** (the $200/month breakeven calculation) — no prior AIE talk has framed this
- **Personal/local memory as a distinct architecture class** (vs. session context or hosted vector DB) — touched by GraphRAG and agent memory discussions but not from a hardware-ownership angle
- **The lag curve** (time from frontier capability to commodity local hardware) — Simon Willison has touched the commoditization point but not the temporal thesis
- **Anti-cloud framing that isn't anti-scale** — the "it's not either/or" angle appears novel in this context

---

## 6. Format Norms

### Talk Structure
- **Main stage talks: 15–20 minutes** (confirmed by 2026 call for speakers and 2025 practice of 18 minutes)
- **No on-stage Q&A** (confirmed for 2025 format; MC-facilitated intros mean speakers start content immediately)
- **Workshops: 1–2 hours** (Day 1 only, hands-on)
- **Lightning talks: 5–10 minutes** (launches, opinions, product announcements)
- The 2024 organizer retrospective notes the most common speaker complaint was "slots were too short" — meaning content density is expected; don't waste the 15 minutes

### Slides
- No explicit "no slides" rule; professional slide decks are standard
- The successful talks use slides as scaffolding for a live narrative, not as speaker notes
- Live demo culture is present but demos serve to *illustrate* a point, not replace argument
- Charts/data are welcome and credible when sourced; the audience is quantitatively literate

### Demo Culture
- Live demos are done and valued — particularly when they expose model behavior directly (Willison's Code Interpreter demo is the model)
- Pre-recorded demos are also used, especially for robotics/multimodal tracks
- Demos that fail live are not penalized if handled with humor and honesty — this audience understands stochastic systems

### Keynote vs. Track Talk
- Keynotes bookend day 1 and day 2 (morning opening, evening closing)
- Main-stage keynotes run longer (implied 20–30 min from multi-speaker formats described)
- Track talks run 15–20 min, typically recorded in breakout rooms, all published to YouTube
- Jensen Huang's cameo-style appearance at 2025 suggests the biggest names do drop-in keynote moments, not full-track talks

### Q&A
- No on-stage Q&A for standard slots (confirmed 2025)
- Hallway/social time is the de facto Q&A — the 2024 organizer retrospective called for more hallway space (following SaaStr model)
- Some formats use pre-registered session slots for deeper conversations

### Recording & Distribution
- All talks professionally recorded; published on YouTube, X, LinkedIn
- Latent Space podcast produces audio + written summaries for high-priority talks
- This audience watches/reads conference content asynchronously in volume — the talk has a second life as a YouTube artifact

---

## Sources

Primary:
- https://www.ai.engineer/worldsfair/2026 — 2026 event page (accessed 2026-06-02)
- https://www.ai.engineer/worldsfair/2026/llms.md — machine-readable 2026 schedule
- https://wf2025.ai.engineer/worldsfair/2025 — 2025 event page
- https://www.ai.engineer/worldsfair/2024 — 2024 event page
- https://www.ai.engineer/about — organization history & stats
- https://www.latent.space/p/ai-engineer — swyx's original "Rise of the AI Engineer" (June 30, 2023)
- https://www.swyx.io/aiewf-2024 — swyx's own 2024 organizer retrospective

Secondary / Analysis:
- https://simonwillison.net/2024/Jun/27/ai-worlds-fair/ — Willison's own account of his 2024 keynote
- https://eugeneyan.com/speaking/aie-2024/ — Eugene Yan's account of the 2024 closing keynote
- https://medium.com/99p-labs/reflections-on-the-2024-ai-engineering-worlds-fair-d93eee7239f5 — attendee reflection 2024
- https://www.latent.space/p/aiewf-2025-keynotes — swyx's 2025 keynote debrief
- https://evoailabs.medium.com/ai-engineer-worlds-fair-2025-key-notes-857984b9f71d — 2025 key notes
- https://www.motivenotes.ai/p/ai-engineer-worlds-fair-2025-field — 2025 field notes with inference cost data
- https://www.vellum.ai/blog/top-takeaways-from-the-ai-engineer-worlds-fair — 2025 takeaways
- https://redmonk.com/blog/2025/07/23/shawn-swyx-wang-ai-engineer/ — swyx 2025 definition update
- https://www.swyx.io/ai-landscape — Software 3.0 talk notes
- https://www.latent.space/p/2026 — swyx's 2026 "Scaling without Slop" essay
- https://www.latent.space/p/ainews-ai-engineer-worlds-fair-autoresearch — 2026 call for speakers announcement
- https://sessionize.com/aiewf2026/ — 2026 official call for speakers (format norms)
- https://www.oreilly.com/radar/what-we-learned-from-a-year-of-building-with-llms-part-i/ — 2024 keynote paper (O'Reilly)

**Unverified / flagged uncertain:**
- Claim that individual AIE talks reach "100k+ YouTube views" — not confirmed against primary source; aggregate channel stats (10M total) are verified but per-talk breakdowns are not publicly indexed
- "3,000+ attendees" for 2024 vs. "2,000" — two sources give different figures; the 2,000 figure comes from swyx's own retrospective (more authoritative); 3,000+ may include online/expo
- 2026 attendance projection of 6,000+ is from the conference marketing page and is a target, not a confirmed number
