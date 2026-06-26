# S — The Harness Landscape: Is the harness the unit of competition?

Research for "The Frontier Is Coming Home" (Dylan Couzon, Qdrant, AIE World's Fair 2026).
Act II thesis under test: *"It's not only the model, it's the harness. It's Codex vs Claude Code
more than GPT-5.5 vs Opus 4.8. And more and more people build their own harness."*

All GitHub star/date figures verified via the authenticated GitHub API on **2026-06-04** (ground
truth, not SEO pages — see method note at bottom). Verbatim quotes are flagged `[VERBATIM]`.

---

## 0. TL;DR verdict

- **"Harness > model as the unit of competition" is defensible and well-grounded** — there is a
  named discipline ("harness engineering," coined Feb 2026 by Mitchell Hashimoto), benchmark data
  showing the *same model* swings wildly across harnesses, an AIE 2026 keynote track literally
  called "Harness Engineering," and a real DIY/open-harness movement.
- **The hard version — "Codex vs Claude Code matters more than GPT-5.5 vs Opus 4.8" — is directionally
  true but should be stated as "as much as," not a settled fact.** The cleanest proof is that the
  *same* model ranks very differently in different harnesses; the precise magnitude is contested.
- **Both DIY examples Dylan named from memory are REAL and verified:** "Openclaw" = `openclaw/openclaw`
  (376.8k stars); "Hermes" = `NousResearch/hermes-agent` (180.8k stars). Spellings: **OpenClaw**
  (one word, camelCase) and **Hermes Agent**.
- **Model-portability is real and central:** the leading open harnesses explicitly swap the model with
  one command and support local/unmetered backends (Ollama, vLLM, llama.cpp). DIY harness + local
  model = an agent you own and run for ~free. This is the bridge to Act II's local thesis.

---

## 1. The harness is (becoming) the unit of competition

### 1a. The discourse is named and has a credible origin
- **Mitchell Hashimoto** (co-founder HashiCorp, creator of Terraform/Vagrant) is the most-cited
  origin of the *term* "harness engineering," in "My AI Adoption Journey," **mitchellh.com,
  2026-02-05**. His actual definition `[VERBATIM]`: *"It is the idea that anytime you find an agent
  makes a mistake, you take the time to engineer a solution such that the agent never makes that
  mistake again."*
  - **ACCURACY FLAG:** Many secondary/SEO articles attribute the slogan **"Agent = Model + Harness"**
    to Hashimoto. The primary post does **NOT** contain that formula. Do **not** put that equation in
    his mouth on stage. The equation is a community coinage; attribute it generically ("the field's
    shorthand") or not at all.
- **HumanLayer** ("Skill Issue: Harness Engineering for Coding Agents," by Kyle / @0xblacklight,
  **2026-03-12**) is a strong primary-ish source from a team that builds harness tooling.
- The term hardened into a discipline across Feb–Apr 2026 (Hashimoto, an OpenAI field report days
  later, HumanLayer, Birgitta Böckeler on martinfowler.com). Beyond that, most "harness > model"
  results are AI-generated SEO content farms (mindstudio.ai, aimagicx, prodfeat, etc.) — usable as
  evidence the *discourse exists*, NOT as factual sources. Cite Hashimoto / HumanLayer / the
  benchmark, not the farms.

### 1b. AIE 2026 itself has a "Harness Engineering" keynote track — strong room-specific hook
- Per the official `ai.engineer/worldsfair/2026/llms.md`: the event runs **June 28–July 2, 2026**;
  **Day 4 = Thursday, July 2** opens with a **keynote track literally titled "Harness
  Engineering."** Listed description `[VERBATIM]`: *"Structured output, guardrails, retry logic,
  fallback chains for trustworthy AI."* (No public speaker names at time of research.)
  - Day 2 also has a **"Claws & Personal Agents"** track and **"Coding Agents & Software Factories"**
    — i.e. the conference itself is treating personal agents and harnesses as first-class. This is a
    gift for the talk: *the room is already convening on exactly this.*
  - VERIFY the speaker list closer to the date; "Day 4 is literally a Harness Engineering track" is
    confirmed and safe to say.

### 1c. The killer evidence: the SAME model performs very differently across harnesses
This is the empirically strongest leg and the one that most directly supports Dylan's "Codex vs
Claude Code more than GPT-5.5 vs Opus" framing. Source: **Terminal-Bench 2.0** leaderboard
(`tbench.ai`, `epoch.ai/benchmarks/terminal-bench`) and HumanLayer, as of ~April–May 2026.

- **Same exact model, different harness, different rank — best single data point:**
  HumanLayer `[VERBATIM]`: *"Opus 4.6 in Claude Code comes in position #33, but when placed in a
  different harness that wasn't seen during post-training, it comes in at #5 (+/- about 4 positions
  in either direction)."* (Kyle, HumanLayer, 2026-03-12.)
- **Factory's "Droid" harness beats OpenAI's own "Simple Codex" agent by ~2.2 points using the same
  GPT-5.3-Codex model.** Same brain, different harness, OpenAI's own harness loses. (Terminal-Bench
  2.0, per Morph leaderboard recap.)
- **Same Opus 4.6, two community harnesses:** KRAFTON's Terminus-KIRA 74.7% vs Bigai's TongAgents
  71.9%. Harness alone moves the number.
- Multiple recaps converge on "scaffolding/harness contributes ~2–6 points on top of raw model
  capability" on Terminal-Bench. Treat "2–6 points" as a benchmark-specific figure, not a universal law.
- **Codex-vs-Claude-Code as a harness contest (Dylan's exact example):** Codex CLI + GPT-5.5 ≈ 82.0%
  (#1, ~Apr 23 2026) vs Anthropic self-reported Claude Code + Opus 4.7 = 69.4% on Terminal-Bench 2.0.
  Conversely, third-party tests show Claude Code finishing a front-end dashboard ~4x faster with ~6x
  fewer tokens. **Net:** which tool "wins" flips by task, and the harness (terminal-native vs
  UI/MCP-rich, async-cloud vs interactive) is doing much of the work — not just the base model.
  - **CAUTION:** these absolute percentages are version-sensitive (Opus 4.6/4.7, GPT-5.3/5.5) and
    sourced partly from leaderboard recaps. Safe stage claim: *"On Terminal-Bench, the same model can
    swing dozens of leaderboard positions just by changing the harness"* + the Droid-beats-Codex line.
    Don't over-commit to a specific decimal.

### 1d. Practitioner proof that teams iterate the harness, not the model
From Aakash Gupta's widely-shared "2025 Was Agents. 2026 Is Agent Harnesses" (Medium) — a popular
essay, NOT a primary research source, so use as *narrative color* / illustrative claims to re-verify:
Manus reportedly "rewrote their harness five times in six months" on the same models; Vercel "removed
80% of their agent's tools and got better results"; LangChain "re-architected Deep Research four times
in one year" without model changes. Directionally consistent with the benchmark data; flag as
secondhand if quoted.

---

## 2. The harness landscape (verified)

Stars/dates = GitHub API, 2026-06-04. "Open?" = source-available/OSS license. "Portable?" =
explicitly supports swapping the underlying model/provider. "Local?" = can run a local/self-hosted
model (Ollama/vLLM/llama.cpp/OpenAI-compatible endpoint).

### Coding-agent harnesses (the "Codex vs Claude Code" axis)

| Harness | Who | Stars | Open? | Model-portable? | Local model? | Notes |
|---|---|---|---|---|---|---|
| **Claude Code** | Anthropic | 130.1k | No (proprietary) | Mostly Anthropic-tuned | No | `anthropics/claude-code`. Terminal-native; rich MCP/skills. Tuned around Claude. |
| **OpenAI Codex (CLI)** | OpenAI | 88.6k | Yes (`openai/codex`) | OpenAI-centric | Limited | "Lightweight coding agent that runs in your terminal." Async/cloud strength. |
| **opencode** | Anomaly Innovations (ex-SST) | **169.9k** | Yes (MIT) | **Yes** — Claude/OpenAI/Google/**local** | **Yes** | repo `anomalyco/opencode` (renamed from `sst/opencode`). Terminal TUI; explicitly provider-agnostic. Fastest-growing of the OSS coding agents. |
| **Cline** | Cline | 62.8k | Yes | **Yes** (any provider) | **Yes** | "Autonomous coding agent as an SDK, IDE extension, or CLI." |
| **Aider** | Aider-AI | 45.8k | Yes (Apache-2.0) | **Yes** (most providers + local) | **Yes** | "AI pair programming in your terminal." The OG portable CLI harness. |
| **OpenHands** (ex-OpenDevin) | OpenHands / All-Hands-AI | 75.8k | Yes (MIT) | **Yes** — "Claude, GPT, or any other LLM" | **Yes** | Strong SWE-bench performer; cloud + local runtimes. |
| **Goose** | Block → Agentic AI Foundation (Linux Foundation) | 46.5k | Yes (Apache-2.0) | **Yes** — 25+ providers incl. local | **Yes** | repo now `aaif-goose/goose`. "Goes beyond code suggestions… with any LLM." MCP-native. |

(Cursor and Windsurf are the closed IDE harnesses on this axis — not open, but central to the
"choose-on-harness" point. No GitHub stars; they're products.)

### Personal-agent harnesses (the "Claws & Personal Agents" / DIY axis — closest to Act II)

| Harness | Who | Stars | Open? | Model-portable? | Local model? | Notes |
|---|---|---|---|---|---|---|
| **OpenClaw** (← Dylan's "Openclaw") | openclaw community | **376.8k** | Yes (MIT) | **Yes** — "Use any model you want" | **Yes** (Ollama/vLLM/llama.cpp; "Local only" mode) | repo `openclaw/openclaw`, created 2025-11-24, latest `v2026.6.1`. Self-run personal assistant across 20+ chat channels (WhatsApp/Telegram/Slack/iMessage/…); voice + live Canvas. Sponsors incl. OpenAI, GitHub, NVIDIA, Vercel. Among the most-starred repos on GitHub. **The flagship "own your agent" story.** |
| **Hermes Agent** (← Dylan's "Hermes") | Nous Research | **180.8k** | Yes (MIT) | **Yes** — `hermes model`, "no code changes, no lock-in," 300+ models | **Yes** (any OpenAI-compatible/local endpoint) | repo `NousResearch/hermes-agent`, created 2025-07-22. "The agent that grows with you" — self-improving learning loop, persistent memory, runs on a "$5 VPS." Has a `hermes claw migrate` command (direct OpenClaw competitor/successor framing). **Best model-portability quote.** |
| **OpenHarness (Ohmo)** | HKUDS | 13.5k | Yes | **Yes** | **Yes** | repo `HKUDS/OpenHarness`, created 2026-04-01. Explicitly frames itself as "Open Agent Harness… the model as the agent, the code as the harness." Useful as a *definition* citation. |

> **Naming caution for stage use:** "OpenClaw" and "Hermes Agent" are correct. There is a confusing
> adjacent: **`goldmar/openclaw-code-agent`** (only 36 stars) is a *third-party plugin* that runs
> Claude Code/Codex from OpenClaw — NOT the main project. Don't conflate. Also note "Hermes" is also
> Nous Research's well-known *model* family; here the referent is the **agent/harness** of the same
> name, which is the right one for "build your own harness."

---

## 3. The "build your own harness" movement — and why it ties to LOCAL/unmetered

**Who & why.** The movement spans two camps: (a) frontier labs shipping their own harness as the
product (Claude Code, Codex) — proof the harness, not just the API, is now the thing they compete on;
and (b) a large OSS/DIY wave (OpenClaw 377k, opencode 170k, Hermes 181k, OpenHands 76k, Cline 63k,
Goose 47k, Aider 46k). Stated motivations across these projects: **control** (own the loop, tools,
guardrails), **customization** (AGENTS.md-style per-repo rules, skills), **model-portability /
no lock-in**, and **cost/privacy** (run locally, keep data on-device).

**Harnesses are model-portable — the model is a swappable engine.** This is explicit, not inferred:
- Hermes Agent `[VERBATIM]`: *"Use any model you want … Switch with `hermes model` — no code
  changes, no lock-in."* (300+ models incl. your own endpoint.)
- OpenClaw: *"Use any model you want"*; official docs ship **Ollama**, **local-models**, vLLM,
  llama.cpp, MLX, and an OpenAI-compatible **"Local only"** mode (community framing: "zero API cost").
- opencode / Cline / Aider / OpenHands / Goose: all advertise provider-agnostic + local-model use.

**The synthesis that follows (and the bridge to Act II):** if the harness is the durable, valuable
layer **and** harnesses are model-portable **and** they run local/unmetered models, then a DIY (or
OSS) harness + a local model = **an agent you fully own and run at near-zero marginal cost.** The
frontier capability you used to rent per-token comes home: it runs on your hardware, inside your
harness, against your data. OpenClaw's 377k-star "personal assistant you run on your own devices,
any model, local mode" is the existence proof that this is already mainstream, not theoretical.

---

## 4. Synthesis for the talk + where it can be challenged

**The framing ("the harness is the unit, and you can own it — local, unmetered") is defensible and
fresh enough for this room,** especially given AIE Day 4 is a Harness Engineering track. Cleanest
arc:
1. The base model is commoditizing (multiple flagships within points of each other on the same benches).
2. So differentiation moves *up* the stack — to the **harness** (and to **memory**, the other Day 3
   track). Evidence: same model swings dozens of leaderboard spots by harness; labs now ship harnesses
   as products; teams iterate the harness, not the model.
3. Harnesses are **model-portable** → the model is a swappable engine.
4. Therefore you can **own the whole thing**: DIY/OSS harness + local unmetered model = your agent,
   your data, ~free. The frontier comes home.

**Where a sharp audience will push back (pre-empt these):**
- **"Harness AND model — not instead of."** The benchmark data shows the *interaction*: the best
  results pair a strong harness with a strong model, and harnesses are often *post-trained against a
  specific model* (HumanLayer's own point: Opus ranks high *in harnesses it was tuned for*). The
  honest claim is "the harness is *a* unit of competition, co-equal with the model," not "the model
  doesn't matter." Don't overclaim "more than."
- **Portability is leaky.** "Swap the model with one command" is real, but quality is not uniform —
  a harness tuned for Opus/GPT may underperform on a local 8–30B model. Owning it ≠ matching frontier
  quality *today*. Frame it as a trajectory (gap closing) not parity.
- **"Own it / unmetered / free" hides real costs.** Local inference needs capable hardware and energy;
  serverless "scale-to-zero" (Hermes via Modal/Daytona) still bills. "Free" → say "no per-token
  metering / no lock-in," which is accurate.
- **Star counts ≠ durable moats.** OpenClaw's 377k stars are real but recent (repo created Nov 2025);
  hype can deflate. Lead with the *capability* (you can run this today) over the leaderboard of stars.
- **Definition drift.** "Harness" spans coding-agent scaffolds (Terminal-Bench sense) and
  personal-agent runtimes (OpenClaw sense). Be explicit which you mean; the talk's payoff is the
  *personal-agent* sense, but the *proof* (same-model/different-rank) comes from the coding-agent sense.

---

## Sources (accessed 2026-06-04)

Canonical / primary (trust these):
- GitHub API repo data (stars, created/pushed dates, descriptions) — `api.github.com/repos/{owner}/{repo}`
  for: openclaw/openclaw, NousResearch/hermes-agent, HKUDS/OpenHarness, goldmar/openclaw-code-agent,
  anomalyco/opencode, cline/cline, Aider-AI/aider, OpenHands/OpenHands, aaif-goose/goose, openai/codex,
  anthropics/claude-code.
- OpenClaw README — https://raw.githubusercontent.com/openclaw/openclaw/main/README.md
- OpenClaw local-model docs — https://docs.openclaw.ai/providers/ollama ; https://docs.openclaw.ai/gateway/local-models
- Hermes Agent README — https://raw.githubusercontent.com/NousResearch/hermes-agent/main/README.md
- Mitchell Hashimoto, "My AI Adoption Journey," 2026-02-05 — https://mitchellh.com/writing/my-ai-adoption-journey
- HumanLayer, "Skill Issue: Harness Engineering for Coding Agents," Kyle (@0xblacklight), 2026-03-12
  — https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents
- AIE World's Fair 2026 program — https://www.ai.engineer/worldsfair/2026/llms.md ; https://www.ai.engineer/worldsfair/2026
- Terminal-Bench 2.0 leaderboard — https://www.tbench.ai/leaderboard/terminal-bench/2.0 ; https://epoch.ai/benchmarks/terminal-bench

Secondary / illustrative (re-verify before quoting on stage):
- Aakash Gupta, "2025 Was Agents. 2026 Is Agent Harnesses" — https://aakashgupta.medium.com/2025-was-agents-2026-is-agent-harnesses-heres-why-that-changes-everything-073e9877655e
- Morph, Terminal-Bench 2.0 recap — https://www.morphllm.com/terminal-bench-2 ; Codex vs Claude Code — https://www.morphllm.com/comparisons/codex-vs-claude-code
- Goose (Block) launch — https://block.xyz/inside/block-open-source-introduces-codename-goose
- OpenHands — https://www.openhands.dev/

Flagged as low-trust SEO/AI-generated (evidence the discourse exists; NOT factual sources):
mindstudio.ai, aimagicx.com, prodfeat.ai, openclawlaunch.com, openclawplaybook.ai, knightli.com,
skywork.ai, clawbot.blog, and similar. Several falsely attribute "Agent = Model + Harness" to
Hashimoto and report inflated/unverifiable star counts — do not cite.
