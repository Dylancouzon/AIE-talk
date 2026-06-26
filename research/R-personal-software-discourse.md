# R — Personal/Bespoke Software & the Local-LLM Harness (Act II discourse)

**Owner:** Claude · **Compiled:** 2026-06-04
**Mandate:** Situate the NEW Act II framing — *building software is now cheap → developers (and
everyone) accumulate personal/bespoke software → a local LLM becomes the harness that wires it all
together* — inside the real 2025–26 discourse. Gather quotable lines (verbatim + dated), establish
the movement we're extending, and run the scoop check on our specific angle: **locality as the
integration advantage for the era of cheap personal software.**

**Reading note on dates:** Anything dated after ~Jan 2026 is from real-time search, not training,
and is flagged where it matters. Quotes marked ✅ are verbatim from a primary source or a faithful
reproduction; ⚠️ marks paraphrase/gist or a quote whose exact date still needs pinning. This file
*builds on* F-discourse, G-quotes, O-aie-talk-culture — it does not repeat the lag/memory/context-
engineering material already captured there. It covers the **cheap-software → personal-software →
harness** lineage specifically.

---

## TL;DR for the talk (the part that matters)

1. **The "cheap/disposable/personal software" movement is REAL, named, and cresting into the
   mainstream in exactly our window (2024 → mid-2026).** It has a clear lineage: Robin Sloan's
   "home-cooked app" (2020) → Geoffrey Litt / Ink & Switch "malleable software" + end-user
   programming (2022–25) → Maggie Appleton "home-cooked software & barefoot developers" (2024) →
   the 2025–26 "disposable software" wave (a16z, Benjie Holson) → a dedicated **"Personal Software"**
   essay movement and **Dario Amodei** saying software amortization "may start to be false" (2026).
   **We are extending this movement, not inventing it.** Cite it, stand on it, then make our turn.

2. **The integration problem is named — by the movement's own keystone voice — but left unsolved.**
   Maggie Appleton (2024): language models *"give you a bunch of disconnected lego pieces"* but
   *"don't tell you how to stick all these things together."* Ink & Switch (2025) frame the same gap:
   AI tools produce *"siloed applications"*; we're stuck at *"a food court"* and need *"a kitchen."*
   **The whole movement agrees the gluing-it-together step is the open problem.** Our Act II answer —
   *the harness that wires it together* — drops directly into that named gap. Strong citation + a real
   hook.

3. **The "local LLM as the harness/integration hub" angle is FRESH — but the runway is short and the
   pieces are visibly assembling.** Nobody has cleanly argued *locality is the integration advantage*
   for personal software. The dominant framings are: (a) local-LLM = **privacy/security/sovereignty**
   (Vitalik's "self-sovereign LLM," Apr 2026 — explicitly *defensive/sandboxed*, NOT integrationist);
   (b) harness/"Agent OS" = **cloud or model-agnostic** agent infra (swyx, LangChain, the whole 2026
   harness-engineering discourse); (c) personal-software essays that stay **app/agent-level** and
   don't make locality load-bearing. The synthesis — *because it runs on your machine, the local model
   is the one thing that can see and touch your whole accumulated stack, so locality is the integration
   advantage* — is the unclaimed move. **Verdict: fresh, but defensible only if we plant it now and
   make locality (not privacy) the load-bearing reason.** See §4 for the honest risk read.

---

## 1. "Software is getting cheap / everyone's a programmer"

### Karpathy — the load-bearing voice (again)

> "There's a new kind of coding I call 'vibe coding', where you fully give in to the vibes, embrace
> exponentials, and forget that the code even exists. It's possible because the LLMs (e.g. Cursor
> Composer w Sonnet) are getting too good. Also I just talk to Composer with SuperWhisper."
>
> — **Andrej Karpathy**, X/Twitter, **Feb 2, 2025**. https://x.com/karpathy/status/1886192184808149383
- ✅ VERBATIM-CONFIRMED (his tweet; full text reproduced across multiple sources; date confirmed by his
  own "1 year anniversary" retrospective tweet, https://x.com/karpathy/status/2019137879310836075).
- The follow-on line *"I just see stuff, say stuff, run stuff, and copy-paste stuff, and it mostly
  works"* is also from the same tweet thread (⚠️ pin the exact back-half wording to the primary tweet
  before stage use; the opening two sentences are safe).
- **Use:** the cultural on-ramp for "building software got cheap." Saturated by now — *state it as
  given, don't reveal it.* Good as a one-line audience touchstone.

> "Suddenly everyone is a programmer because everyone speaks natural language like English. … you need
> to spend five to ten years studying something to be able to do something in software."
>
> — **Andrej Karpathy**, "Software Is Changing (Again)" (Software 3.0), YC AI Startup School,
> **Jun 17, 2025**. Transcript: https://singjupost.com/andrej-karpathy-software-is-changing-again/
- ✅ VERBATIM-CONFIRMED (full transcript). The Software-3.0 framing ("Software 1.0/2.0/3.0," prompts as
  programs) is in G-quotes THEME 3 — don't duplicate; this is the *"everyone is a programmer"* line
  specifically.
- Precursor: **"The hottest new programming language is English"** — Karpathy, X, **Jan 24, 2023**,
  https://x.com/karpathy/status/1617979122625712128 (✅; his pinned tweet). Maggie Appleton uses this
  exact line as a load-bearing quote in her 2024 talk.
- **Use:** THE "everyone builds software now" line, from the most-trusted voice. Anchor candidate for
  the Act II open ("building software is now cheap").

> "Vibe coding is passé." → his newer framing is **"agentic engineering"**: programming via LLM agents
> as the default professional workflow, with more oversight/scrutiny; vibe coding *raises the floor*
> (everyone can build), agentic engineering *preserves the quality bar* while going faster.
> — **Karpathy**, reported by The New Stack, "Vibe coding is passé," 2026.
> https://thenewstack.io/vibe-coding-is-passe/
- ⚠️ PARAPHRASE/GIST (could not load the full article body; "vibe coding is passé" is the headline
  attribution, the floor/bar gloss is the outlet's). Useful as *context* — the term evolved — but do
  not put a long Karpathy quote here without the primary.

### Dario Amodei — the frontier-lab CEO endorsing the cheap-software premise

> "Software is going to become cheap, maybe essentially free. The premise that you need to amortize a
> piece of software you build across millions of users, that may start to be false."
>
> — **Dario Amodei** (Anthropic CEO), WSJ interview with Emma Tucker, World Economic Forum / Davos
> **2026**. Reproduced: https://officechai.com/ai/the-saas-model-of-amortizing-software-building-costs-across-millions-of-users-could-soon-be-false-anthropic-ceo-dario-amodei/
> · also https://x.com/rohanpaul_ai/status/2055841486714147177 · https://digg.com/ai/cyq1lblx
- ⚠️ VERBATIM wording CONFIRMED across 5+ independent reproductions; **exact date needs pinning** —
  Davos/WEF is January, but one aggregator labels the clip "May 2026" (likely re-clip date). Attribute
  as "WSJ at Davos 2026" and pin the day before stage use.
- **Use:** THIS is the strongest single anchor for "building software is now cheap" — a frontier-lab
  CEO saying the *amortize-across-millions-of-users* SaaS premise is breaking. It's the economic
  precondition for the entire personal-software thesis, in one sentence, from an authoritative mouth.
  **Top-2 anchor candidate for the Act II open.**

### The "disposable software" wave (2025) — the abundance framing

> "We can now build *disposable software*." · "You wouldn't write a thousand lines of code just to
> share photos with three people." · "Software creation used to be constrained by ROI. Now it's
> constrained only by imagination."
>
> — **Anish Acharya** (a16z), "Disposable Software," **Aug 25, 2025**. https://a16z.com/disposable-software/
- ✅ VERBATIM-CONFIRMED. Note: a16z's piece is pure *abundance/creation-ease*; **no mention of local,
  integration, or a harness** — it stops at "creation is cheap." That's the gap we extend.

> "As the cost of creating an application goes to zero, we won't need as many production level apps
> ready for millions of users." · "Apps become single-use disposable objects: specialized to the exact
> thing you are doing right now." · "The creation of simple apps is no longer the domain of the
> developer: it is a user activity."
>
> — **Benjie Holson**, "Single-Use Disposable Applications," **Jul 9, 2025**.
> https://generalrobots.substack.com/p/single-use-disposable-applications
- ✅ VERBATIM-CONFIRMED. "Magical instantaneous tool factory… the exact perfect hammer for each
  combination of nail and board" is his memorable image. Again: no locality/harness thesis — pure
  disposability.

**Saturation note:** "software is cheap / disposable / everyone's a programmer" is **saturated** by
mid-2026 (Karpathy, a16z, Amodei, Holson, dozens of essays). *Use it as the established premise (Act I
→ II bridge), cite the strongest mouth (Amodei), and do not present it as a reveal.* Our originality
budget belongs on the harness turn.

---

## 2. The "personal / malleable / bespoke software" movement (the lineage we extend)

This is a **coherent, traceable movement** — name it on stage and you read as part of a conversation,
not a lone vendor. The nodes, in order:

### Robin Sloan — "An app can be a home-cooked meal" (the origin, 2020)

> "An app can be a home-cooked meal." · "I am the programming equivalent of a home cook." · [the app
> is built so that] "no one else will ever use it." · "It won't change unless we want it to change.
> There will be no sudden redesign, no flood of ads, no pivot to chase a userbase inscrutable to us."
> · "What *is* this feeling? Independence? Security? Sovereignty? Is it simply … the feeling of being
> home?"
>
> — **Robin Sloan**, "An app can be a home-cooked meal," **Feb 2020**.
> https://www.robinsloan.com/notes/home-cooked-app/
- ✅ VERBATIM-CONFIRMED. **Note the word "Sovereignty"** — Sloan reaches for it in 2020, pre-LLM, about
  *personal software you control.* That is a gift: the movement's origin text already frames personal
  software as a sovereignty story, which is exactly the bridge from "home-cooked" to our local angle.
- **Use:** the emotional/origin anchor for "personal software made for a tiny audience." Pre-dates the
  AI hype, which makes it credible rather than bandwagon.

### Geoffrey Litt + Ink & Switch — malleable software & end-user programming (2022–2025)

> "LLMs will represent a step change in tool support for end-user programming: the ability of normal
> people to fully harness the general power of computers without resorting to the complexity of normal
> programming." · "Software doesn't always need to be mass-produced like restaurant food, it can be
> produced intimately at small scale."
>
> — **Geoffrey Litt**, "Building personal software with Claude" / on-the-fly tools with LLMs, **Jul
> 2023**. https://www.geoffreylitt.com/2023/07/25/building-personal-tools-on-the-fly-with-llms
- ✅ VERBATIM-CONFIRMED. Litt is the academic spine of the movement (PhD HCI/MIT; ex-Ink & Switch; now
  Notion). His 2023 tweet thread — *"what if … we are in fact underestimating the effect LLMs will have
  on … software distribution and end-user programming?"* — is the thesis seed
  (https://www.upcarta.com/resources/99960-...; ⚠️ that's a tweet, paraphrase-grade unless pinned).

> "tools that users can reshape with minimal friction to suit their unique needs." · [each step on the]
> "gentle slope from user to creator" [should require only a small increment of skill]. · "Apps are
> avocado slicers" [single-purpose]; the goal is general *tools, not apps.*
>
> — **Geoffrey Litt, Josh Horowitz, Peter van Hardenberg, Todd Matthews** (Ink & Switch), "Malleable
> Software," **Jun 2025**. https://www.inkandswitch.com/essay/malleable-software/
> (Simon Willison link-blogged it Jun 11 2025: https://simonwillison.net/2025/Jun/11/malleable-software/)
- ✅ VERBATIM-CONFIRMED (short fragments; whole-sentence versions in the essay).
- **THE integration-gap quotes (load-bearing for our hook):**
  > "AI code generation alone does not address all the barriers to malleability. … How can users tweak
  > the existing tools they've installed, rather than just making new siloed applications?"
  > "Bringing AI coding tools into today's software ecosystem is like bringing a talented sous chef to a
  > food court. … we need to move past the food court to something more like a kitchen."
  - ✅ VERBATIM-CONFIRMED. **This is the movement's most rigorous statement that AI-generated personal
    software doesn't compose — the siloing/integration problem is explicitly the unsolved part.** Our
    Act II ("a local harness that wires it together") is a direct answer to the Ink & Switch "food court
    → kitchen" framing. Cite this as the open problem we're addressing.

### Maggie Appleton — "Home-Cooked Software and Barefoot Developers" (the keystone synthesis, 2024)

> "[We're] on the verge of a golden age of local, home-cooked software and a new kind of developer –
> what I've called the barefoot developer." · [barefoot developers are] "people who are technically
> savvy and interested in solving problems for themselves and people around them, but don't want to
> become fully-fledged programmers."
>
> — **Maggie Appleton**, "Home-Cooked Software and Barefoot Developers," Local-First Conf (Berlin),
> **May 2024**; essay + talk. https://maggieappleton.com/home-cooked-software ·
> Willison writeup (Jul 6 2024): https://simonwillison.net/2024/Jul/6/home-cooked-software/
- ✅ VERBATIM-CONFIRMED (the "verge of a golden age of local, home-cooked software" sentence is quoted
  verbatim by Willison from her talk intro).
- **THE integration-gap quote (our single best hook into the movement):**
  > Language models "give you a bunch of disconnected lego pieces" but "don't tell you how to stick all
  > these things together."
  - ⚠️ HIGH-CONFIDENCE PARAPHRASE → near-verbatim (surfaced via the essay/talk summary, consistent
    across sources; **pin to her transcript/slides before quoting verbatim on a slide**). Even as gist,
    it is *the* articulation that the gluing-it-together step is the open problem — from the person who
    named the movement. This is the cleanest on-ramp: "Maggie Appleton named the gap in 2024 — the
    legos don't connect. Here's the connector."
- **Crucial for our angle:** Appleton's enabling infrastructure is **local-first *databases*** and
  local-first *principles* — she does **not** name a *local model* as the integrator. The integration
  layer is left open. That's our white space inside her own framing.

### The 2026 "Personal Software" formalization

- A dedicated **"Personal Software" essay movement** is live in 2026: **Fabien Girardin**, "Software
  Gets Personal" series (Próximo, Jan 2026 → "The Makers," Apr 2026)
  (https://medium.com/pr%C3%B3ximo-presents/software-gets-personal-an-introduction-1175c7f1edbd ;
  https://medium.com/personal-software/software-gets-personal-the-makers-0857cd4633af); **Sean Moran**,
  "The Coming Age of Personal Software" (Data Science Collective, May 2026)
  (https://medium.com/data-science-collective/the-coming-age-of-personal-software-e2fff0a9e3d2).
  ⚠️ Could not load the bodies (paywall/timeout) — provenance confirmed via search, theses unverified
  in full; treat as *evidence the movement is organizing*, not as quote sources.
- Vivid framing in the wild (⚠️ paraphrase, source TBD-pin): your software becomes *"a locally evolved
  ecosystem — inheriting someone's future software stack may feel like inheriting their shell dotfiles,
  Obsidian vault, browser history, Claude prompts, calendar habits, local scripts and private mental
  shorthand all at once."* This is the **accumulation** half of our thesis stated by the discourse —
  good color, but pin the source before use.

**Movement verdict:** "personal / malleable / home-cooked / bespoke software" is a **named, multi-year,
cresting movement** with identifiable keystones (Sloan → Litt/Ink & Switch → Appleton) and a 2026
formalization wave. **We extend it.** The move that is *ours*: the movement names the integration gap
(Appleton's legos, Ink & Switch's food court) but solves it with *better tools/databases/principles* —
**none of them make a *local model* the connective tissue.** That's the seam.

---

## 3. The harness / agent-tooling culture (state of play, 2026)

### "Harness engineering" is a named 2026 discipline — and it's AIE's Day-4 theme

- **swyx's macro frame:** *"the same way that 2025 was the year of coding agents, 2026 is coding agents
  breaking containment to do everything else."* — **swyx**, Latent Space × Unsupervised Learning,
  **Apr 23, 2026** (✅ in G-quotes THEME 7; ⚠️ pin to transcript). AIE WF 2026 Day-4 theme is literally
  **"Harness Engineering"** (per O-aie-talk-culture §6).
- **"Harness engineering"** has crystallized into a discipline in early-mid 2026: the practice of
  shaping the runtime *around* the model — instructions, tools, context, hooks, integrations, memory,
  permissions, sandboxing — to turn a raw model into a dependable agent. The recurring definition: *"the
  model provides intelligence; the harness provides hands, eyes, memory, and safety boundaries."*
  Multiple 2026 pieces explicitly call the harness **"the operating system for autonomous agents" / "the
  AI control plane."**
  - Sources: LangChain, "The Anatomy of an Agent Harness" (2026)
    https://www.langchain.com/blog/the-anatomy-of-an-agent-harness ; "Harness Engineering: Building the
    Operating System for Autonomous Agents" (Medium, 2026); awesome-harness-engineering list
    https://github.com/ai-boost/awesome-harness-engineering ; Software Mansion Agentic Engineering Guide
    https://agentic-engineering.swmansion.com/becoming-productive/harness-engineering/
  - ⚠️ The "hands, eyes, memory, safety boundaries" phrasing is the consensus gist across these pieces,
    not a single attributable quote — treat as paraphrase.

### How developers ALREADY glue their systems together with LLMs

1. **MCP is the connective-tissue standard, and it *won* in 2026.** Launched by Anthropic Nov 2024;
   adopted by **OpenAI (Mar 2025), Google DeepMind, Microsoft, AWS, Salesforce, Cloudflare, Block,
   Bloomberg**; donated to the **Agentic AI Foundation (Linux Foundation)** Dec 2025 (co-founded by
   Anthropic, Block, OpenAI). Scale: **~97M monthly SDK downloads by Mar 2026** (from ~100K at launch);
   **>10,000 public servers** at the LF donation; an independent Q1-2026 census (Nerq) indexed **17,468**.
   - Sources: Anthropic, "Donating MCP / Agentic AI Foundation"
     https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation ;
     The New Stack, "Why the Model Context Protocol Won" https://thenewstack.io/why-the-model-context-protocol-won/ ;
     WorkOS, "Everything your team needs to know about MCP in 2026" https://workos.com/blog/everything-your-team-needs-to-know-about-mcp-in-2026 ;
     en.wikipedia.org/wiki/Model_Context_Protocol
   - **For us:** MCP is *the substrate that makes "wire your tools together with an LLM" real and
     standard.* It's the plumbing under our Act II. It is **transport-agnostic about locality** — same
     protocol local or cloud — which is exactly why "do it locally" is an available, un-taken position.
2. **Coding-agent harnesses are the daily-driver glue:** Claude Code, Cursor, and the broader "agentic
   coding harness" field (Goose, OpenHandgenerics, etc.). Developers already use these to drive their
   filesystem, shell, git, and MCP tools in a loop. (O-aie-talk-culture catalogs the AIE-stage version.)
3. **Filesystem-as-context is a recognized harness pattern:** agents use `ls`/`glob`/`grep` over local
   files as an alternative to/complement of vector search; the local filesystem is increasingly the
   agent's working memory. — LangChain, "How agents can use filesystems for context engineering"
   https://www.langchain.com/blog/how-agents-can-use-filesystems-for-context-engineering (✅ source;
   framing is context-engineering, not locality-as-thesis). **This is technically adjacent to our claim
   but framed as a context trick, not a locality advantage.**

### Local/on-machine harnesses — the closest existing artifacts to our thesis

- **Goose (Block)** — explicitly a *"model-agnostic, on-machine, open-source agent"* harness, pitched as
  replacing paid harness subscriptions with *"something you control locally"* (BYO keys, data stays on
  your machine). Runs on MCP. (⚠️ phrasing via search summaries; pin before quoting.)
- **AnythingLLM, Jan.ai, Ollama, QwenPaw, OpenHarness ("Ohmo!")** — a fast-growing class of
  local-first, MCP-speaking personal-agent apps in 2026; "all data and memory stored locally."
  - Sources: https://anythingllm.com/ ; https://github.com/agentscope-ai/QwenPaw ;
    https://github.com/HKUDS/OpenHarness ; Vellum, "10 Best Private Personal AI Assistants in 2026"
    https://www.vellum.ai/blog/best-private-personal-ai-assistants
- **"Agent OS" framing** (SitePoint, 2026): the local personal agent as *"a layer above the [OS] that
  mediates between human intent and system capabilities,"* orchestrating *"tools, APIs, and local models
  on a user's behalf"*; ecosystem *"emphasizes local-first architectures, data sovereignty."*
  — https://www.sitepoint.com/the-rise-of-open-source-personal-ai-agents-a-new-os-paradigm/
  - ⚠️ Quotes via search summary (page 403'd to the fetcher; pin before stage use). **This is the
    NEAREST published take to our angle** — local agent as the orchestration layer above the OS. But see
    §4: even this frames *local* as a privacy/sovereignty default, not as the *integration* advantage; it
    says "orchestrates … local models," not "*because* it's local it can integrate everything."

**Trajectory:** the harness is becoming "the OS for agents," MCP is its standard bus, and a local-first
harness class is emerging — but the *narrative center of gravity* is **cloud/model-agnostic agent infra
+ local-for-privacy.** The "local *because it's the best integrator*" argument is not the one being made.

---

## 4. Differentiation / scoop check (the key deliverable)

**Question:** Has anyone framed a LOCAL LLM specifically as the *integration hub / the advantage* for
personal software — vs. the cloud/agent-infra framing that dominates? Is "locality as integration
advantage for the era of cheap personal software" white space, or taken?

### The nearest takes, and exactly how close each gets

| Source | Date | What it claims | Distance from our angle |
|---|---|---|---|
| **Vitalik Buterin — "My self-sovereign / local / private / secure LLM setup"** | Apr 2, 2026 | The most prominent "local LLM by default" argument of 2026. Frames it entirely as **defense**: *"what … AI setup would we build if we took privacy, security and self-sovereignty as non-negotiable?"*; *"All LLM inference local first. All files hosted locally. Sandbox everything."* | **Closest on *local-first*, opposite on *why*.** He wants **isolation/compartmentalization**; integration is the thing he's *guarding against* (jailbreaks, exfiltration). He does NOT argue local = better integrator — he argues local = safer. **Our angle is the inversion of his.** Cite as "even the strongest local advocate frames it defensively — the *integration* case is unmade." https://vitalik.eth.limo/general/2026/04/02/secure_llms.html |
| **SitePoint — "Open-Source Personal AI Agents: a new OS paradigm"** | 2026 | Local personal agent as orchestration layer *"above the OS,"* orchestrating *"tools, APIs, and local models."* "Local-first architectures, data sovereignty." | **Nearest published take.** Gets to "local agent orchestrates your stuff" — but locality is a *privacy/sovereignty default*, not the *reason it integrates well*. Doesn't say "*because* it's on your machine it can see/touch everything." The load-bearing claim is still unmade. ⚠️ pin quotes. |
| **Maggie Appleton — barefoot devs** | 2024 | Names the integration gap (legos don't connect); enabler = local-first **databases** + principles. | Names the gap, **doesn't make a local *model* the connector.** White space inside her framing. |
| **Ink & Switch — malleable software** | Jun 2025 | Names the gap sharply ("siloed apps," "food court → kitchen"); explores Patchwork/Ambsheets as the "kitchen." | The "kitchen" they reach for is **malleable-software infrastructure**, not a local LLM harness. Adjacent solution, different mechanism. Cite the gap, offer a different connector. |
| **Goose / AnythingLLM / "Agent OS" class** | 2025–26 | Local, model-agnostic, MCP-speaking personal-agent harnesses that DO wire local tools together. | **Closest *artifacts*.** They *implement* a local harness — but pitch on **control/privacy/"replace the subscription,"** not on *locality-as-integration-advantage.* The product exists; the *thesis* doesn't. |
| **LangChain — filesystem-as-context** | 2026 | Agents use local FS (`ls/glob/grep`) as working memory. | Technically adjacent (local files as the agent's substrate) but framed as a **context-engineering trick**, not a locality thesis. |
| **swyx — "breaking containment" / harness eng.** | 2026 | Agents leave the IDE to do everything; harness = OS for agents. | **Cloud/model-agnostic** by default. No locality claim. This is the *house frame* we extend, not a rival. |

### Honest verdict

- **The locality-as-integration-advantage thesis is genuinely FRESH** — *no source found makes our exact
  claim* that *because the model runs on your machine, it is uniquely able to see and wire together your
  whole accumulated personal-software stack, and that this is locality's killer advantage (not privacy).*
  The two dominant local framings are **privacy/sovereignty** (Vitalik, the local-LLM guides) and
  **control/cost** (Goose, "replace the subscription"). The integration *capability* shows up in
  products and in the "Agent OS" gloss, but **the integration *argument* — locality as the reason — is
  unclaimed.**
- **But it is crowded *around* the edges, and the runway is short.** Everything our thesis needs is
  visibly assembling in 2026: a named personal-software movement, a named harness discipline, MCP as the
  standard bus, a local-first personal-agent product class, and an "Agent OS" gloss that's one inch from
  our claim. **This is white space measured in months, not years.** The same dynamic as "the lag" in
  F-discourse: the *components* are everywhere; the *synthesis-as-thesis* is the open move — and it will
  not stay open long. The honest framing to Dylan: **fresh today, plant the flag now, expect company by
  late 2026.**
- **Scoop risk (specific):** the highest-probability "someone scoops us" vector is a **local-first /
  "Agent OS" essay** (the SitePoint-style framing maturing into a named thesis) or a **Goose/Block-side
  post** arguing "local because it sees everything." Neither has made the *integration-advantage* claim
  yet. A lower-probability but higher-impact vector: **swyx or a Latent Space guest** folding "local
  harness" into the 2026 harness-engineering narrative on the AIE stage itself (Day 4 is Harness
  Engineering). Monitor those two.

### How we differentiate (the clean move)

1. **Make *locality* the load-bearing reason, not privacy.** Everyone else says "local → private."
   We say "local → *the only model positioned to integrate your whole stack.*" Privacy is a bonus, not
   the thesis. That single inversion is the differentiation.
2. **Stand explicitly on the movement, then fill its named gap.** Open the beat on Appleton's
   "disconnected legos" / Ink & Switch's "food court → kitchen" — *the movement itself says the gluing
   step is unsolved* — then: "the connector is a model that lives where your software lives." This makes
   us look like we're completing a known argument, not reaching.
3. **Use MCP as the proof the plumbing is ready, then claim the locality position it left open.** MCP is
   transport-agnostic; the standard exists; "run the harness locally" is the un-taken seat at a table
   that's already set.
4. **Connect to the Act-I lag/memory spine (F-discourse, G-quotes):** the same machine that now runs a
   near-frontier model (the lag) and holds your memory (on-device retrieval) is the machine your personal
   software accumulates on — so the local model is *already standing in the middle of everything you
   own.* Locality-as-integration is the Act-II payoff of the Act-I lag thesis. **That through-line —
   lag → on-device memory → local-as-integrator — is the talk's unique synthesis.**

---

## Recommended Act II framing (one paragraph)

*Building software got cheap — Amodei says the "amortize across millions of users" premise "may start to
be false," Karpathy says "everyone is a programmer." So we're all accumulating home-cooked, disposable,
bespoke software (Sloan, Appleton, Ink & Switch, a16z). But the movement names its own wall: the pieces
don't connect — Appleton's "disconnected legos," Ink & Switch's "food court" you can't cook in. The 2026
answer everyone's building is the **harness** — "the OS for agents" — wired by MCP. The unclaimed move:
run that harness **locally**, because the model on your machine is the only one positioned to see and
touch your entire accumulated stack. Locality isn't (just) privacy — it's the integration advantage. The
same local machine already runs a near-frontier model and holds your memory; now it's also the thing that
wires your software together.* Cite the movement, fill its named gap, invert "local = private" to
"local = integrator," and land it on the Act-I lag/memory spine.

---

## Best Act-II anchor quotes (ranked, for fast reference)

1. **Dario Amodei**, "Software is going to become cheap, maybe essentially free. The premise that you
   need to amortize a piece of software you build across millions of users, that may start to be false."
   (WSJ/Davos 2026) — ⚠️ pin exact date. *The economic premise of Act II, from a frontier CEO.*
2. **Maggie Appleton**, LMs "give you a bunch of disconnected lego pieces" but "don't tell you how to
   stick all these things together." (Local-First Conf, 2024) — ⚠️ pin verbatim. *The named gap our
   harness fills — and our on-ramp into the movement.*
3. **Ink & Switch (Litt et al.)**, "Bringing AI coding tools into today's software ecosystem is like
   bringing a talented sous chef to a food court … we need to move past the food court to something more
   like a kitchen." (Jun 2025) — ✅. *The rigorous statement that AI personal software doesn't compose.*
4. **Karpathy**, "Suddenly everyone is a programmer because everyone speaks natural language like
   English." (Software 3.0, Jun 17 2025) — ✅. *The "everyone builds now" line; saturated — state as
   given.*
5. **Robin Sloan**, "An app can be a home-cooked meal" / "no one else will ever use it" / "Independence?
   Security? Sovereignty?" (2020) — ✅. *The origin + the latent sovereignty thread we pull on.*
6. **Vitalik Buterin** (foil/contrast), "All LLM inference local first. All files hosted locally.
   Sandbox everything." (Apr 2026) — ⚠️ pin. *The strongest local advocate — and proof the integration
   case is unmade (he's defensive, not integrationist).*

---

## Sources

**Cheap / disposable software & "everyone's a programmer"**
- Karpathy, "vibe coding" tweet, Feb 2 2025 — https://x.com/karpathy/status/1886192184808149383
- Karpathy, "1 year anniversary" retrospective tweet (dates the original) — https://x.com/karpathy/status/2019137879310836075
- Karpathy, "The hottest new programming language is English," Jan 24 2023 — https://x.com/karpathy/status/1617979122625712128
- Karpathy, Software 3.0 transcript (Jun 17 2025) — https://singjupost.com/andrej-karpathy-software-is-changing-again/
- The New Stack, "Vibe coding is passé" (agentic engineering) — https://thenewstack.io/vibe-coding-is-passe/
- Dario Amodei, WSJ/Davos 2026 (reproductions) — https://officechai.com/ai/the-saas-model-of-amortizing-software-building-costs-across-millions-of-users-could-soon-be-false-anthropic-ceo-dario-amodei/ · https://x.com/rohanpaul_ai/status/2055841486714147177 · https://digg.com/ai/cyq1lblx
- Anish Acharya (a16z), "Disposable Software," Aug 25 2025 — https://a16z.com/disposable-software/
- Benjie Holson, "Single-Use Disposable Applications," Jul 9 2025 — https://generalrobots.substack.com/p/single-use-disposable-applications

**Personal / malleable / home-cooked software movement**
- Robin Sloan, "An app can be a home-cooked meal," Feb 2020 — https://www.robinsloan.com/notes/home-cooked-app/
- Geoffrey Litt, "Building personal tools on the fly with LLMs," Jul 2023 — https://www.geoffreylitt.com/2023/07/25/building-personal-tools-on-the-fly-with-llms
- Geoffrey Litt, dynamic documents / LLMs + end-user programming, Nov 2022 — https://www.geoffreylitt.com/2022/11/23/dynamic-documents
- Litt tweet, "underestimating … software distribution and end-user programming" — https://www.upcarta.com/resources/99960-what-if-despite-all-the-hype-we-are-in-fact-underestimating-the-effect-llms-will-
- Ink & Switch (Litt, Horowitz, van Hardenberg, Matthews), "Malleable Software," Jun 2025 — https://www.inkandswitch.com/essay/malleable-software/
- Simon Willison on malleable software, Jun 11 2025 — https://simonwillison.net/2025/Jun/11/malleable-software/
- Maggie Appleton, "Home-Cooked Software and Barefoot Developers," May 2024 — https://maggieappleton.com/home-cooked-software
- Simon Willison on home-cooked software, Jul 6 2024 — https://simonwillison.net/2024/Jul/6/home-cooked-software/
- localfirst.fm #13, Maggie Appleton (barefoot developers, AI, end-user programming) — https://www.localfirst.fm/13/transcript
- Fabien Girardin, "Software Gets Personal" series, Jan/Apr 2026 — https://medium.com/pr%C3%B3ximo-presents/software-gets-personal-an-introduction-1175c7f1edbd · https://medium.com/personal-software/software-gets-personal-the-makers-0857cd4633af
- Sean Moran, "The Coming Age of Personal Software," May 2026 — https://medium.com/data-science-collective/the-coming-age-of-personal-software-e2fff0a9e3d2

**Harness / agent-tooling culture & MCP**
- swyx, "breaking containment" crossover, Apr 23 2026 — https://www.latent.space/p/unsupervised-learning-2026
- LangChain, "The Anatomy of an Agent Harness," 2026 — https://www.langchain.com/blog/the-anatomy-of-an-agent-harness
- LangChain, "How agents can use filesystems for context engineering," 2026 — https://www.langchain.com/blog/how-agents-can-use-filesystems-for-context-engineering
- awesome-harness-engineering — https://github.com/ai-boost/awesome-harness-engineering
- Software Mansion, Agentic Engineering Guide — https://agentic-engineering.swmansion.com/becoming-productive/harness-engineering/
- Anthropic, "Donating MCP / Agentic AI Foundation," Dec 2025 — https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation
- The New Stack, "Why the Model Context Protocol Won" — https://thenewstack.io/why-the-model-context-protocol-won/
- WorkOS, "Everything your team needs to know about MCP in 2026" — https://workos.com/blog/everything-your-team-needs-to-know-about-mcp-in-2026
- MCP, Wikipedia — https://en.wikipedia.org/wiki/Model_Context_Protocol

**Local-LLM-as-hub / scoop-check sources**
- Vitalik Buterin, "My self-sovereign / local / private / secure LLM setup," Apr 2 2026 — https://vitalik.eth.limo/general/2026/04/02/secure_llms.html
- SitePoint, "Open-Source Personal AI Agents: a new OS paradigm," 2026 — https://www.sitepoint.com/the-rise-of-open-source-personal-ai-agents-a-new-os-paradigm/
- Vellum, "10 Best Private Personal AI Assistants in 2026" — https://www.vellum.ai/blog/best-private-personal-ai-assistants
- AnythingLLM — https://anythingllm.com/ · QwenPaw — https://github.com/agentscope-ai/QwenPaw · OpenHarness — https://github.com/HKUDS/OpenHarness
- SitePoint, "Guide to Local LLMs in 2026" — https://www.sitepoint.com/definitive-guide-local-llms-2026-privacy-tools-hardware/

**Confidence flags:** ⚠️ items needing a verbatim/date pin before stage use: Amodei (exact Davos date),
Appleton "disconnected legos" (transcript), swyx "breaking containment" (transcript — also flagged in
G-quotes), Goose/SitePoint quotes (search-summary grade), the 2026 "Personal Software" essay theses
(bodies unread), Karpathy vibe-coding back-half ("see stuff, say stuff…"). Everything marked ✅ was read
in a primary source or faithful full-text reproduction.
