# Stream G — Verbatim Quote Bank

**Owner:** Claude · **Last updated:** 2026-06-02
**Mandate:** Stage-ready, *attributable, verbatim* quotes for "The Frontier Is Coming Home."
**Quality bar:** A quote is `✅ VERBATIM-CONFIRMED` only if the exact words were read in a
primary source or a faithful full-text reproduction of one. Otherwise `⚠️ PARAPHRASE / GIST`
with the source's wording. Every entry carries URL + date. Video timestamps flagged where
not yet pinned.

**Method note on the trickier ones:** The DeepMind "Era of Experience" PDF and Sutton's
"Bitter Lesson" (self-signed cert) would not parse through normal fetch; both were confirmed
verbatim by reading the *actual primary documents* rendered to text via the jina.ai reader
(`r.jina.ai/<url>`), cross-checked against independent secondary quotations. The Karpathy
Software 3.0 lines are from a **full-transcript reproduction** (singjupost), not the
tweet-collage writeup — the spoken wording differs slightly from his earlier tweet and both
versions are given.

---

## THEME 1 — Karpathy: memory / amnesia (the motivator for our second half)

> "They also kind of suffer from anterograde amnesia. … if you have a co-worker who joins
> your organization, this co-worker will, over time, learn your organization … And they go
> home and they sleep, and they consolidate knowledge, and they develop expertise over time.
> LLMs don't natively do this, and this is not something that has really been solved in the
> R&D of LLMs … And so context windows are really kind of like working memory."
>
> — **Andrej Karpathy**, "Software Is Changing (Again)" (Software 3.0), YC AI Startup School,
> **June 17, 2025**. Full transcript: https://singjupost.com/andrej-karpathy-software-is-changing-again/
> · Video: https://www.youtube.com/watch?v=LCEmiRjPEtQ (timestamp ~25–27 min, not yet pinned)
- **Use:** THE pivot quote into the memory half. Put the first sentence on a slide; deliver
  the rest. Then turn it: he prescribes continual learning; we say the fix — local retrieval —
  already ships.
- **Confidence:** ✅ VERBATIM-CONFIRMED (full-transcript reproduction).

> "In popular culture, I recommend people watch these two movies, Memento and 50 First Dates.
> In both of these movies, the protagonists, their weights are fixed, and their context windows
> gets wiped every single morning."
>
> — **Andrej Karpathy**, same talk (Jun 17 2025). https://singjupost.com/andrej-karpathy-software-is-changing-again/
- **Use:** Memorable, audience-friendly restatement of the amnesia point. Good as a spoken aside.
- **Confidence:** ✅ VERBATIM-CONFIRMED.

> "They don't have continual learning. You can't just tell them something and they'll remember it."
>
> — **Andrej Karpathy**, Dwarkesh Patel interview, "AGI is still a decade away," **published
> Oct 16/18, 2025**. https://www.dwarkesh.com/p/andrej-karpathy
> · Quoted identically by Simon Willison, Oct 18 2025: https://simonwillison.net/2025/Oct/18/agi-is-still-a-decade-away/
- **Use:** The tightest, most stage-able version of the amnesia idea — one breath, plain words.
  This is probably the single best memory quote in the deck. Confirmed from two independent sources.
- **Confidence:** ✅ VERBATIM-CONFIRMED (primary + Willison corroboration).

> "We're not building animals. We're building ghosts or spirits or whatever people want to call
> it, because we're not doing training by evolution."
>
> — **Andrej Karpathy**, Dwarkesh interview, Oct 2025. https://www.dwarkesh.com/p/andrej-karpathy
- **Use:** Optional color. A "different kind of intelligence" framing; useful if we lean into
  "a stranger every session." Lower priority.
- **Confidence:** ✅ VERBATIM-CONFIRMED.

---

## THEME 2 — Karpathy: the LLM OS (context = RAM, embeddings = the disk)

> "LLM OS. Bear with me I'm still cooking. Specs:
> - LLM: OpenAI GPT-4 Turbo 256 core (batch size) processor @ 20Hz (tok/s)
> - RAM: 128Ktok
> - Filesystem: Ada002"
>
> — **Andrej Karpathy**, X/Twitter, **Nov 10, 2023**. https://x.com/karpathy/status/1723140519554105733
- **Use:** THE primary-source proof for "embeddings database = the disk." In his own LLM-OS
  spec, the *filesystem* is **Ada-002** — OpenAI's embedding model. i.e., embeddings literally
  *are* the disk in Karpathy's analogy. This is the cleanest citation for our "LLM OS: the
  embeddings DB is the disk, made local" beat. Note: it's "Filesystem," not the words "vector
  database"; phrase the slide as "the embedding store = the filesystem (Karpathy's own LLM-OS spec)."
- **Confidence:** ✅ VERBATIM-CONFIRMED (his own tweet; cross-checked against two reproductions of the X card).

> "a more complete picture is emerging of LLMs not as a chatbot, but the kernel process of a
> new Operating System."
>
> — **Andrej Karpathy**, X/Twitter, **Sep 28, 2023**. https://x.com/karpathy/status/1707437820045062561
- **Use:** The origin of "LLM OS." Pairs with the spec tweet to establish the analogy before we
  localize it.
- **Confidence:** ✅ VERBATIM-CONFIRMED (his own tweet).

> "So the LLM is a new kind of a computer. … it's kind of like the CPU equivalent. The context
> windows are kind of like the memory. And then the LLM is orchestrating memory and compute for
> problem-solving …"
>
> — **Andrej Karpathy**, Software 3.0 talk, Jun 17 2025. https://singjupost.com/andrej-karpathy-software-is-changing-again/
- **Use:** The 2025 restatement (CPU + memory). NOTE: in the *2025 talk* he says context =
  "memory"/"working memory" and does NOT say "embeddings = disk" — that mapping is the **2023
  LLM-OS tweet** above. Don't attribute the disk line to the Software 3.0 talk.
- **Confidence:** ✅ VERBATIM-CONFIRMED.

---

## THEME 3 — Karpathy: Software 3.0 (framing the era)

> "Software 1.0 is the computer code that programs a computer. Software 2.0 are the weights
> which program neural networks. … your prompts are now programs that program the LLM."
>
> — **Andrej Karpathy**, Software 3.0 talk, Jun 17 2025. https://singjupost.com/andrej-karpathy-software-is-changing-again/
- **Use:** One-line orientation for the room ("you live in Software 3.0"). Low novelty, high
  familiarity — use as connective tissue, not a reveal.
- **Confidence:** ✅ VERBATIM-CONFIRMED.

> "LLMs are a bit like a coworker with Anterograde amnesia — they don't consolidate or build
> long-running knowledge or expertise … all they have is short-term memory (context window)."
>
> — **Andrej Karpathy**, X/Twitter (the *tweet* version, predates/overlaps the talk; quoted in
> the latent.space writeup). https://www.latent.space/p/s3
- **Use:** A tighter, slide-ready paraphrase-by-Karpathy of the spoken amnesia passage. If you
  want the amnesia point in ONE line on a slide, this is cleaner than the spoken transcript.
  Attribute to Karpathy (Twitter / Software 3.0 era, 2025).
- **Confidence:** ✅ VERBATIM-CONFIRMED (as his tweet text, reproduced by swyx/latent.space).
  ⚠️ Do NOT present this exact compact wording as the *spoken talk* line — use the THEME 1 quote for that.

---

## THEME 4 — Harrison Chase / LangChain: context engineering (agent failures ≠ model failures)

> "Most of the time when an agent is not performing reliably the underlying cause is that the
> appropriate context, instructions and tools have not been communicated to the model."
>
> — **Harrison Chase**, "The rise of context engineering," LangChain blog, **June 23, 2025**.
> https://blog.langchain.com/the-rise-of-context-engineering/
- **Use:** Proof that the bottleneck has moved off the model and onto *what you feed it* — i.e.,
  onto memory/context. Strongest single quote for "capability isn't the constraint anymore."
- **Confidence:** ✅ VERBATIM-CONFIRMED.

> "LLMs can mess up for two reasons: 1. The underlying model just messed up, it isn't good
> enough. 2. The underlying model was not passed the appropriate context to make a good output.
> … More often than not (especially as the models get better) model mistakes are caused more by
> the second reason."
>
> — **Harrison Chase**, same post (Jun 23 2025). https://blog.langchain.com/the-rise-of-context-engineering/
- **Use:** The explicit "it's context, not the model" breakdown — and note the *"as models get
  better"* clause, which is exactly our lag argument: when capability is cheap/local, context
  becomes the whole game. Excellent build slide.
- **Confidence:** ✅ VERBATIM-CONFIRMED.

> "Context engineering is building dynamic systems to provide the right information and tools in
> the right format such that the LLM can plausibly accomplish the task."
>
> — **Harrison Chase**, same post (Jun 23 2025). https://blog.langchain.com/the-rise-of-context-engineering/
- **Use:** Canonical definition if we name the skill. Saturated term — state it as given.
- **Confidence:** ✅ VERBATIM-CONFIRMED.
- **"Context is the moat":** ⚠️ NOT in this post — that exact phrase does not appear in Chase's
  piece. It circulates in *other* essays (e.g. 36Kr "Context: The Real Moat"). If we want a
  "moat" line, do not attribute it to Chase. Treat "context is the moat" as anonymous/discourse,
  not a Chase quote.

---

## THEME 5 — Sutton: The Bitter Lesson (align, don't oppose)

> "The biggest lesson that can be read from 70 years of AI research is that general methods that
> leverage computation are ultimately the most effective, and by a large margin. The ultimate
> reason for this is Moore's law, or rather its generalization of continued exponentially falling
> cost per unit of computation."
>
> — **Rich Sutton**, "The Bitter Lesson," **March 13, 2019**.
> http://www.incompleteideas.net/IncIdeas/BitterLesson.html
- **Use:** The canonical statement to *align with* up front. Sets up our cap line: "The Bitter
  Lesson says compute wins. It never said the compute had to be rented." Note the second sentence
  is about *falling cost per unit of compute* — which is precisely why the frontier comes home.
- **Confidence:** ✅ VERBATIM-CONFIRMED (primary source, cross-checked vs johndcook + cognitivemedium).

> "We want AI agents that can discover like we can, not which contain what we have discovered."
>
> — **Rich Sutton**, "The Bitter Lesson," Mar 13 2019. http://www.incompleteideas.net/IncIdeas/BitterLesson.html
- **Use:** Sutton's closing. Optional — useful if we touch the "memory = your discoveries vs the
  model's discovering" distinction. Lower priority for our spine.
- **Confidence:** ✅ VERBATIM-CONFIRMED.

---

## THEME 6 — Silver & Sutton: Era of Experience (the scaling camp locates the gap in memory)

> "We stand on the threshold of a new era in artificial intelligence that promises to achieve an
> unprecedented level of ability. A new generation of agents will acquire superhuman capabilities
> by learning predominantly from experience."
>
> — **David Silver & Richard S. Sutton**, "Welcome to the Era of Experience," **April 2025**
> (DeepMind; preprint chapter for MIT Press *Designing an Intelligence*).
> https://storage.googleapis.com/deepmind-media/Era-of-Experience%20/The%20Era%20of%20Experience%20Paper.pdf
- **Use:** Establish that even the scaling/RL camp says the *next* frontier is experience, not
  more human data. Setup for the pivot to persistent memory.
- **Confidence:** ✅ VERBATIM-CONFIRMED (abstract, read from primary PDF).

> "Powerful agents should have their own stream of experience that progresses, like humans, over
> a long time-scale."
>
> — **Silver & Sutton**, "Era of Experience," Apr 2025. https://storage.googleapis.com/deepmind-media/Era-of-Experience%20/The%20Era%20of%20Experience%20Paper.pdf
- **Use:** THE quote from this paper for us. "Stream of experience over a long time-scale" = a
  *continual-memory* argument from the scaling camp. We borrow it, then land: you don't have to
  wait for in-weights experiential learning — on-device retrieval gives a local model a persistent
  stream of *your* experience today.
- **Confidence:** ✅ VERBATIM-CONFIRMED (primary PDF).

> "Without this grounding, an agent, no matter how sophisticated, will become an echo chamber of
> existing human knowledge."
>
> — **Silver & Sutton**, "Era of Experience," Apr 2025. https://storage.googleapis.com/deepmind-media/Era-of-Experience%20/The%20Era%20of%20Experience%20Paper.pdf
- **Use:** Strong line if we argue that a model without *your* accumulated context is just a
  generic echo chamber. Optional but vivid.
- **Confidence:** ✅ VERBATIM-CONFIRMED (primary PDF).

> "Experience will become the dominant medium of improvement and ultimately dwarf the scale of
> human data used in today's systems."
>
> — **Silver & Sutton**, "Era of Experience," Apr 2025. https://storage.googleapis.com/deepmind-media/Era-of-Experience%20/The%20Era%20of%20Experience%20Paper.pdf
- **Use:** Supports "the data that matters next is interaction/experience, not the static corpus."
- **Confidence:** ✅ VERBATIM-CONFIRMED (primary PDF; also independently quoted by The Decoder / bdtechtalks).

---

## THEME 7 — swyx: the AI Engineer / this audience / agents breaking containment

> "the same way that 2025 was the year of coding agents, 2026 is coding agents breaking
> containment to do everything else."
>
> — **swyx (Shawn Wang)**, Latent Space × Unsupervised Learning crossover, "AIE Europe Debrief +
> Agent Labs Thesis," **April 23, 2026**. https://www.latent.space/p/unsupervised-learning-2026
- **Use:** The sharpest *current* swyx line and the most "this room, right now" framing. Great
  energy at the open or as a "where we are" beat. Note: it's from the podcast/post — verify the
  exact wording against the published transcript before putting it on a slide (paraphrase risk is
  low but this came via the episode summary, see confidence).
- **Confidence:** ⚠️ HIGH-CONFIDENCE PARAPHRASE → treat as near-verbatim. Wording is consistent
  across the episode summary and listing copy, but I did not read it inside the primary transcript
  quotation. **Pin against the transcript before stage use.**

> "This will likely be the highest-demand engineering job of the decade."
>
> — **swyx**, "The Rise of the AI Engineer," **June 30, 2023**. https://www.latent.space/p/ai-engineer
- **Use:** Defines/legitimizes the audience if we want to address "who you are." The essay
  Karpathy endorsed; coined the term. Background, not a reveal.
- **Confidence:** ✅ VERBATIM-CONFIRMED.

---

## THEME 8 — Nathan Lambert (Interconnects): open/local gap is small & structural

> "claims of recursive self improvement (RSI) giving the closed labs an unassailable advantage
> are overblown."
>
> — **Nathan Lambert**, "Open and closed models are on different exponentials," Interconnects,
> **June 1, 2026**. https://www.interconnects.ai/p/open-and-closed-models-are-on-different
- **Use:** Credible, current voice saying the closed frontier is NOT pulling permanently away —
  underwrites "the gap is small and structural; the copy lands on your desk." Pairs with Epoch's
  measured lag.
- **Confidence:** ✅ VERBATIM-CONFIRMED.

> "the open and closed model economies are operating on different exponentials"
>
> — **Nathan Lambert**, same post (Jun 1 2026). https://www.interconnects.ai/p/open-and-closed-models-are-on-different
- **Use:** The title thesis in one line. Useful if we frame "two trajectories, both real" (his
  lens is economics; ours adds memory + sovereignty).
- **Confidence:** ✅ VERBATIM-CONFIRMED.

> "The closed models hit incredible product-market fit with the current agents, starting their
> integrated exponential by monetizing the top end of the knowledge work … it … tracks the broader
> diffusion of AI into the entire economy and world."
>
> — **Nathan Lambert**, same post (Jun 1 2026). https://www.interconnects.ai/p/open-and-closed-models-are-on-different
- **Use:** Optional nuance for the economics beat. Lower priority.
- **Confidence:** ✅ VERBATIM-CONFIRMED (two adjacent quotes stitched; mark the ellipsis on slide).

---

## THEME 9 — Dylan Patel / SemiAnalysis: the cost-of-intelligence foil

> "As foundation labs and hyperscalers drive down the cost per unit of intelligence, more capital
> is needed to fund the monetization and product-led innovation required to make use of these tokens."
>
> — Attributed to **Dylan Patel / SemiAnalysis**, GSA EmTech webinar slide deck, **Nov 2025**.
> https://www.gsaglobal.org/events/wp-content/uploads/sites/10/2025/11/semianalysis_gsa-nov-2025-emtech-webinar.pdf
- **Use:** The "cost of intelligence is collapsing" foil — acknowledge it before the $200/mo math.
- **Confidence:** ⚠️ PARAPHRASE / UNVERIFIED VERBATIM. Surfaced from a slide-deck PDF I could not
  read in full; wording came via search summary. **Do NOT put on a slide as a Patel quote without
  reading the source PDF.** Safer: cite SemiAnalysis's *finding* (inference $/intelligence falling
  ~10x/yr) rather than a verbatim Patel sentence. He is a foil, not a thesis ally — a paraphrase of
  the finding is sufficient and lower-risk.

---

## THEME 10 — Simon Willison: "the lag" in vibes form (already in Stream F; included for completeness)

> "Meta's new Llama 3.3 70B is a genuinely GPT-4 class Large Language Model that runs on my laptop.
> … Just 20 months ago I was amazed to see something that felt GPT-3 class run on that same machine."
>
> — **Simon Willison**, "I can now run a GPT-4 class model on my laptop," **Dec 9, 2024**
> (64GB MacBook Pro M2, bought Jan 2023). https://simonwillison.net/2024/Dec/9/llama-33-70b/
- **Use:** THE lag thesis in vibes form, from a trusted empiricist: *same machine*, GPT-3 → GPT-4
  in 20 months. Strong setup line for the lag beat (but Epoch carries the rigor; this is the human
  version). Two adjacent sentences — mark the ellipsis on slide.
- **Confidence:** ✅ VERBATIM-CONFIRMED (primary post, read via reader).

---

## RANKED — single best quotes for the deck

1. **Karpathy, "You can't just tell them something and they'll remember it"** (Dwarkesh, Oct 2025) — ✅
2. **Chase, agent failures are context failures, not model failures** (Jun 2025) — ✅
3. **Karpathy "anterograde amnesia" coworker passage** (Software 3.0, Jun 2025) — ✅
4. **Karpathy LLM-OS spec: "Filesystem: Ada002"** (Nov 2023) — ✅ (proof embeddings = the disk)
5. **Silver & Sutton, "stream of experience … over a long time-scale"** (Apr 2025) — ✅
6. **Sutton, Bitter Lesson opening** (Mar 13 2019) — ✅ (align-then-nuance)
7. **swyx, "coding agents breaking containment"** (Apr 2026) — ⚠️ pin to transcript
8. **Lambert, RSI advantage "overblown" / "different exponentials"** (Jun 2026) — ✅
9. **Chase, "two reasons … especially as the models get better"** (Jun 2025) — ✅
10. **Karpathy, "Memento and 50 First Dates"** (Jun 2025) — ✅ (audience-friendly color)

---

## Sources (primary first)

**Karpathy**
- Software 3.0 talk transcript (singjupost) — https://singjupost.com/andrej-karpathy-software-is-changing-again/
- Software 3.0 writeup (latent.space, swyx) — https://www.latent.space/p/s3
- Software 3.0 video (YouTube) — https://www.youtube.com/watch?v=LCEmiRjPEtQ  *(timestamp for amnesia line not yet pinned)*
- Dwarkesh interview, "AGI is still a decade away" (Oct 2025) — https://www.dwarkesh.com/p/andrej-karpathy
- Simon Willison notes on Dwarkesh (Oct 18 2025) — https://simonwillison.net/2025/Oct/18/agi-is-still-a-decade-away/
- LLM-OS spec tweet (Nov 10 2023) — https://x.com/karpathy/status/1723140519554105733
- "kernel process of a new Operating System" tweet (Sep 28 2023) — https://x.com/karpathy/status/1707437820045062561

**Harrison Chase / LangChain**
- "The rise of context engineering" (Jun 23 2025) — https://blog.langchain.com/the-rise-of-context-engineering/
  (redirects to https://www.langchain.com/blog/the-rise-of-context-engineering)

**Sutton / Silver**
- "The Bitter Lesson" (Mar 13 2019) — http://www.incompleteideas.net/IncIdeas/BitterLesson.html
- "Welcome to the Era of Experience" (Apr 2025, DeepMind PDF) — https://storage.googleapis.com/deepmind-media/Era-of-Experience%20/The%20Era%20of%20Experience%20Paper.pdf
- Sutton tweet endorsing the Silver podcast — https://x.com/RichardSSutton/status/1910761446637719588
- Corroborating quote reproductions: https://www.johndcook.com/blog/2025/02/20/bitter-lesson/ · https://cognitivemedium.com/bitter-lesson · https://the-decoder.com/the-next-leap-in-ai-depends-on-agents-that-learn-by-doing-not-just-by-reading-what-humans-wrote/

**swyx / Latent Space**
- "The Rise of the AI Engineer" (Jun 30 2023) — https://www.latent.space/p/ai-engineer
- "Agent Engineering" (Mar 24 2025) — https://www.latent.space/p/agent
- "Breaking containment" crossover (Apr 23 2026) — https://www.latent.space/p/unsupervised-learning-2026

**Nathan Lambert / Interconnects**
- "Open and closed models are on different exponentials" (Jun 1 2026) — https://www.interconnects.ai/p/open-and-closed-models-are-on-different

**Dylan Patel / SemiAnalysis**
- GSA EmTech webinar deck (Nov 2025) — https://www.gsaglobal.org/events/wp-content/uploads/sites/10/2025/11/semianalysis_gsa-nov-2025-emtech-webinar.pdf  *(verbatim unverified — use the finding, not the sentence)*

**Simon Willison**
- "I can now run a GPT-4 class model on my laptop" (Dec 9 2024) — https://simonwillison.net/2024/Dec/9/llama-33-70b/
</content>
</invoke>
