# The Frontier Is Coming Home — Talk + Research

**Talk:** "The Frontier Is Coming Home," Main Stage, AI Engineer World's Fair (San Francisco)
**Speaker:** Dylan Couzon (DevRel / researcher, Qdrant)

The final spoken script is **`TALK-FULL-draft.md`**. The one-breath thesis lives in **`outline.md`**.
This repo holds the research behind the talk: every claim with its sources (under `research/`), and
the decisions that shaped the final cut.

---

## The thesis in one breath

Frontier capability arrives on hardware you own on a lag, and the lag is shrinking to months. A model
that reasons but can't remember is a stranger every time, so the other half of local AI is **memory**,
and on-device retrieval has been local-ready longer than the models have. When reasoning and memory
both live on your machine, your context never leaves the device, and the meter that holds heavy users
back disappears. None of this bets against scale: the frontier still grows in the data center; a usable
copy just keeps landing on your desk for roughly free. Qdrant Edge is the memory.

---

## What's here

- **`TALK-FULL-draft.md`**: final assembled narration (~17 min, three acts). The canonical spoken script.
- **`outline.md`**: the thesis and spine.
- **`research/00-claims-ledger.md`**: every factual claim with verification status. The fact-check backbone; this audience checks live.
- **`research/`**: the full research corpus (streams A through W, plus synthesis). Indexed below.

---

## Key decisions (and why)

The shape of the talk, and the reasoning that got us there:

- **Three acts, thought-leadership not pitch.** Act I: capability comes home (the lag). Act II: own the stack (the harness, the economics, revocation). Act III: memory, then the close. Qdrant Edge is the answer, never the subject.
- **Open proof-first** on the hardware leap: "a data center to your pocket, in two years" (PaLM 540B in 2022, a 3.8B model on a phone in 2024). The hardware framing beats a density multiplier because it survives the Chinchilla rebuttal and shows before it tells.
- **"Open caught the frontier; your hardware caught last year's frontier."** Two different sentences, bridged by mixture-of-experts. Lead the open beat with GLM 5.2 (freshest, MIT-licensed) for evergreen shareability; keep DeepSeek for the efficiency-shock beat.
- **The harness is the unit of competition** ("Codex vs Claude Code"), and you can own it (OpenClaw, Hermes). The Cherny "my job is to write loops" quote anchors the economics beat, not the competition beat: loops run continuously, tokens burn, the meter compounds.
- **Two halves of ownership.** The metered subsidy is ending (real overspend numbers, Anthropic caps, Copilot dropping unlimited), so own the compute. Models get retired or revoked (Fable 5, deprecations), so own the weights.
- **Memory is retrieval, and it belongs on-device.** Qdrant Edge lands on the on-device move, not "best agent memory." The agent-memory category is crowded with good cloud products; the honest, on-thesis edge is keeping memory on your own machine. "SQLite for vector search."
- **Not anti-scaling.** The frontier still grows in the data center (the Bitter Lesson); a usable copy just keeps arriving on your desk. The close lands on "and when it arrives, you own it."

## Considered and dropped

- **A live offline demo** (kill the wifi, the model recalls a fact). Execution risk on the main stage outweighed the payoff; a second-person "here's what you get" carries the climax instead.
- **An airplane-mode frame** (open with wifi off, pay it off at the close). Dropped with the demo: no proof moment without it. The offline thesis is carried by the content.
- **A "142x density" headline stat.** Invites the param-count rebuttal; the hardware framing is sturdier.
- **"Build / buy / vibe" and "vibe engineering."** The term lost (the field moved to "agentic engineering") and reads as cliché-in-formation.
- **Coining "loop engineering" or "harness engineering" as terms.** A third "X-engineering" coinage is clutter; "harness" stays the noun, "loops" stays inside the quote.

---

## Research index

Day-1 fan-out (A through F), Day-2 deep-dives (G through M), and follow-on streams (N through W). Paths are relative to the repo root.

| ID | Stream | File |
|----|--------|------|
| A | Conference and audience: AIE format, what makes a viral main-stage talk | `research/A-conference-audience.md` |
| B | Capability density and "the lag" over time | `research/B-capability-density-lag.md` |
| C | Local inference reality 2026 (Apple Silicon, MLX, llama.cpp, Ollama) | `research/C-local-inference-2026.md` |
| D | Economics: $200/mo tiers, heavy-coding token usage, hardware payback | `research/D-economics.md` |
| E | Memory and on-device retrieval | `research/E-memory-ondevice.md` |
| F | Discourse and thought leaders; Bitter Lesson; fresh vs saturated | `research/F-discourse-thought-leaders.md` |
| G | Thought-leader quotes, with exact attributions and dates | `research/G-quotes.md` |
| H | "The lag" chart: primary data plus a build spec for the visual | `research/H-lag-chart.md` |
| I | Memory landscape and the "labs bolted memory on" timeline | `research/I-memory-landscape.md` |
| J | Competitive and scoop read | `research/J-competitive.md` |
| K | Qdrant Edge and the embedded-vector landscape | `research/K-qdrant-edge.md` |
| L | Talk craft: anatomy of the best AIE keynotes | `research/L-talk-craft.md` |
| M | Offline demo feasibility (demo since cut) | `research/M-demo.md` |
| N | Qdrant Edge, corrected: true edge (Jetson, Raspberry Pi, mobile) | `research/N-qdrant-edge-corrected.md` |
| O | AIE talk culture: idea-led keynotes vs demos | `research/O-aie-talk-culture.md` |
| P | Open models, DeepSeek, and mixture-of-experts | `research/P-open-models-moe.md` |
| Q | Local integration edge and agentic token economics | `research/Q-local-integration-edge.md` |
| R | Personal-software discourse (home-cooked, barefoot, malleable) | `research/R-personal-software-discourse.md` |
| S | Harness landscape (OpenClaw, Hermes, HumanLayer) | `research/S-harness-landscape.md` |
| T | Subscription economics: the $200 subsidy | `research/T-subscription-economics.md` |
| U | Build / buy / vibe (framing since dropped) | `research/U-build-buy-vibe.md` |
| V | NVIDIA and ARM: RTX Spark, plus the Nadella/Huang validation quotes | `research/V-nvidia-arm.md` |
| W | Open-ecosystem efficiency techniques (MLA, GRPO) | `research/W-open-efficiency-techniques.md` |

**Synthesis and spine:** `research/SYNTHESIS-day1.md`, `research/SYNTHESIS-day2.md`, and `research/SPINE-v1.md` (the early three-act spine, superseded by `TALK-FULL-draft.md`).

---

## Working principles

- **Freshness first.** Prioritize 2025 to 2026 sources. The frontier moves monthly; a stat that was true in 2024 may be stale on stage in mid-2026.
- **Every claim is guilty until cited.** URL, date, primary source. Distinguish a verified fact from a plausible claim from narrative framing.
- **Thought leadership, not product pitch.** The talk earns the Qdrant landing by being right about where the field is going. Qdrant Edge is the answer, not the subject.
- **One memorable chart.** Main-stage AIE talks live or die on one indelible visual. "The lag, shrinking" is the candidate; make it bulletproof.
