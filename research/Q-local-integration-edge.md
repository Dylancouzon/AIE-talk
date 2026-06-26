# Q — The Local Integration Edge: grounding the contrarian claim for a room that ships cloud agents

Research dossier for "The Frontier Is Coming Home" (Dylan Couzon, AIE World's Fair).
Supports the **candidate Act II reshape** (SPINE-v1 line 55): *as building software gets cheap,
developers accumulate bespoke/personal software and their own harnesses, and a LOCAL LLM becomes
the integration hub for it — with an "edge" over a frontier model behind an API.*

**Mandate:** ground the "edge" claim in data so it survives senior engineers who build cloud
agents. Be rigorous and honest. Separate the **durable local-specific edge** from what is just a
property of the **harness**. Every number is dated + sourced. Builds on D (economics),
C (hardware/speeds), I (memory) — does not repeat them.

> **Sourcing convention.** [PRIMARY] = lab/company post, official docs, arXiv. [SECONDARY] =
> press/analyst. Numbers that are vendor-illustrative (e.g. token-usage guides aggregating public
> rates) are flagged as such — use them for *order of magnitude*, not as hard single-source facts.

---

## 0. The honest verdict (read this first)

**Does local have an integration edge? Yes — but it is narrow, real, and almost entirely
*economic + access-based*, not capability-based.** The durable local edge is the conjunction of
four things that are true *because the weights run on hardware you own*: (1) **zero marginal cost**,
so you can let an agent churn — overnight loops, whole-repo sweeps, retry-heavy workflows — at a
volume that is rate-limited or expensive in the cloud; (2) **direct, no-egress access to private
data** (a private codebase, personal files, regulated data) with no copy leaving the machine;
(3) **offline + low-latency local tool calls** (no network round-trip per tool call); (4) **no ToS
/ rate-limit / policy gating** on what you're allowed to automate, and full freedom to fine-tune,
route, and modify. What is **NOT** a durable local edge: "direct integration with my tools." A
frontier cloud model already gets deep local tool/filesystem/computer access *through the harness*
(Claude Code, Cursor, MCP, computer-use) — Anthropic itself architecturally separates "the brain"
(the model) from "the hands" (the harness). So integration *depth* is a harness property; what
locality uniquely buys is **unmetered + private + ungated + offline**, for a *growing class* of
work, not raw capability. Frontier still wins one-shot hard reasoning, and cloud $/token keeps
falling. The defensible stage claim is therefore about **a class of work**, never "local beats
frontier."

---

## 1. Agentic token economics — how token-hungry the loops actually are

The point of this section for the talk: **the unit of consumption moved from "a prompt" to "a
task," and an agentic task burns 3–6 orders of magnitude more tokens than a chat turn. Metered,
that forces you to ration the agent. Unmetered (local), you don't.**

### 1a. The headline magnitudes (primary / peer-reviewed)

**"How Do AI Agents Spend Your Money? Analyzing and Predicting Token Consumption in Agentic Coding
Tasks"** — Bai, Huang, Wang, Sun, Mihalcea, **Erik Brynjolfsson, Alex Pentland**, Pei (notable-
author list incl. Rada Mihalcea; affiliations not on the abstract page — verify in PDF before
citing an institution), arXiv **2604.22750**, submitted **2026-04-24**. [PRIMARY]
- Verbatim: **"agentic tasks are uniquely expensive, consuming 1000× more tokens than code
  reasoning and code chat."**
- Verbatim: **"runs on the same task can differ by up to 30× in total tokens."** (Non-determinism /
  retry depth means the *same* task can cost 30× more on a bad run.)
- **Input tokens, not output tokens, dominate cost** — even with caching. (Agents re-read code,
  tool output, and history far more than they generate.)
- Model spread on identical tasks: **"Kimi-K2 and Claude-Sonnet-4.5, on average, consume over
  1.5 million more tokens than GPT-5."** So *which* model you run swings per-task token cost by
  >1.5M tokens.
- Frontier models **can't predict their own token usage** (correlation up to only 0.39) — i.e. you
  cannot reliably budget an agent in advance. That unpredictability is exactly what a metered
  ceiling punishes and an unmetered local rig absorbs.
- Scope: **eight frontier LLMs on SWE-bench Verified.**
- URL: https://arxiv.org/abs/2604.22750

**SWE-Effi** — Fan, Vasilevski, Lin, Chen, et al. (Centre for Software Excellence / Huawei +
King's College London), arXiv **2509.09853**, **2025-09-22**. [PRIMARY] Re-evaluates SWE agents
"under resource constraints," measuring token + time budgets, not just pass rate — establishing
that **token-efficiency varies widely across agent *scaffolds* on the same model** (the harness,
not just the model, determines burn). Repo: https://centre-for-software-excellence.github.io/SWE-Effi/
- URL: https://arxiv.org/abs/2509.09853

### 1b. Tokens-per-task ranges (aggregator; use for order-of-magnitude)

From iternal.ai's "AI Token Usage Statistics & Costs (2026)" guide [SECONDARY — aggregates public
rates; treat as illustrative bands, not a single hard source]:

| Workload class | Tokens/task | Multiplier vs single call |
|---|---|---|
| Simple tool-calling agent | 5,000–15,000 | — |
| Complex multi-agent orchestration | 200,000–1,000,000+ | 20–50× |
| **Agentic coding (SWE-bench class)** | **1,000,000–3,500,000 per task** (incl. retries/self-correction) | **100–500×** |
| Heavy dev "pair-programming mode" | 100–500 tasks/day → **2M–20M tokens/month** (~$400/mo on frontier at high end) | — |
| Enterprise agent fleet | 500 tasks/day × 100K tokens = **1.5B tokens/month** | — |

- URL: https://iternal.ai/token-usage-guide
- **Cross-check:** the 1–3.5M tokens/task figure matches the arXiv paper's "1000× a chat turn"
  (a chat turn being ~1–3K tokens), so the order of magnitude is corroborated by an independent
  primary source. Cite the arXiv "1000×" and "30× variance" as the hard facts; use the 1–3.5M band
  as the concrete illustration.

### 1c. "Deep research" agents — the other token-hungry loop

Gemini Deep Research / Deep Research Max token budgets, from TokenCost's per-task breakdown
[SECONDARY, vendor-rate aggregation; directionally consistent with Google's own Deep Research API
docs at ai.google.dev]:
- Standard task: **~80 search queries, ~250K input tokens, ~60K output tokens.**
- Deep Research **Max**: **~160 search queries, ~900K input tokens, ~80K output tokens.**
- Search grounding alone adds **$1.12–$2.24 per task** (Google Search at ~$14/1K queries).
- A typical research task: **500K–2M tokens total, ~$2–$15 per task** depending on complexity.
- URLs: https://tokencost.app/blog/gemini-deep-research-agent-cost ;
  https://ai.google.dev/gemini-api/docs/interactions/deep-research
- OpenAI o3 Deep Research API: **$10/M input, $40/M output** (pricepertoken, June 2026).
  URL: https://pricepertoken.com/pricing-page/model/openai-o3-deep-research

**Takeaway:** "research the question thoroughly" is a multi-hundred-K-to-multi-M-token operation
that costs single-digit to low-double-digit dollars *per question* in the cloud. Run it 50× a day
in a loop and you are paying real money for behavior that is free on owned hardware.

### 1d. What heavy metered agent use costs / is capped at (the rationing is real)

(D-economics has the subscription landscape; these are the *agent-specific* metering facts.)

- **Anthropic's own** Claude Code figure: **~$13/dev/active day, $150–250/dev/month**, <$30/day for
  90% of users (code.claude.com/docs/en/costs, June 2026). The agentic-subagent multiplier in
  Anthropic's docs is ~7×, pushing agent-team days toward ~$37/day (~$800/mo). [PRIMARY]
- **Claude Code rolling-window token allotments** (Faros / Claude Code docs, June 2026): Pro
  **~44K tokens / 5-hr window**, Max5 **~88K**, Max20 **~220K**. Plus, since **Aug 28 2025**,
  **weekly caps on top of the 5-hr windows** (one all-model cap + a separate Sonnet cap).
  URL: https://www.faros.ai/blog/claude-code-token-limits
- **The rate-limit episode is the single best evidence that unmetered loops are a real edge.**
  Anthropic introduced weekly limits **because power users were running Claude Code 24/7**:
  TechCrunch (2025-07-28): "Anthropic unveils new rate limits to curb Claude Code power users";
  Anthropic's own X post (2025-07-28) estimated the caps hit **"less than 5% of subscribers."**
  Stated allotments: $200 Max gets **240–480 hrs of Sonnet + 24–40 hrs of Opus per week.** In
  March–April 2026 a quota bug throttled users again (The Register 2026-03-31; VentureBeat
  "devs call foul"). **The cloud provider had to throttle exactly the overnight-loop / churn-heavy
  behavior that a local rig does for free.**
  URLs: https://techcrunch.com/2025/07/28/anthropic-unveils-new-rate-limits-to-curb-claude-code-power-users/ ;
  https://x.com/AnthropicAI/status/1949898502688903593 ;
  https://www.theregister.com/2026/03/31/anthropic_claude_code_limits/ ;
  https://venturebeat.com/ai/anthropic-throttles-claude-rate-limits-devs-call-foul
- **The 10B-tokens-in-8-months anecdote** (D-economics): >$15,000 on API vs ~$800 on a Max
  subscription. The subscription only "wins" *because it is rate-limited*; remove the cap (API
  metering) and heavy agentic use is ~$1,875/mo. Local removes the cap **and** the meter.

### 1e. The cost-of-loops cross-check: open harness + open weights ≈ 1/20th

Multiple 2026 SWE-bench write-ups converge on: **an open harness (OpenHands / Aider) on open
weights (Qwen3-Coder / DeepSeek V3.2) lands the same class of tasks at ~5% (≈1/20th) of Devin's
per-task cost** (CodeSOTA, codesota.com/tasks/swe-bench, verified Apr 2026; MarkTechPost 2026-05-15).
On owned hardware the per-task *marginal* cost is electricity only (D: ~$4–12/mo all-in). This is
the quantified version of "unmetered local changes how much you can let an agent churn."
- URL: https://www.codesota.com/tasks/swe-bench

> **Honesty flag for the room:** per-task *dollar* costs for a full SWE-bench Verified run are not
> cleanly published per-agent (CodeSOTA/Artificial Analysis publish the methodology — "mean API
> cost per task," "mean input/cache/output tokens per task" — but the live dashboards gate the
> exact numbers, and harness/retry/reasoning-effort flags move them a lot). **Cite the arXiv
> magnitudes (1000×, 30× variance, input-dominated) as the hard facts; present the 1–3.5M
> tokens/task and 1/20th-of-Devin as well-supported illustrations, not precise constants.** Don't
> put a fake single dollar figure on "a SWE-bench run" on a slide a senior engineer can check.

---

## 2. Where local genuinely wins for integration (evidence + real examples)

### (a) Zero marginal cost for high-volume / loopy workloads
The §1 economics *are* this argument. Once the hardware is bought (D: $1,999 Mac pays back ~10 mo
vs a $200/mo seat), an agent loop costs watts, not tokens. The arXiv 30×-variance + "can't predict
own usage" findings mean metered agents must be *rationed defensively*; an unmetered agent can be
left to retry, sweep, and self-correct. **This is the strongest, most quantified local edge.**

### (b) Full local data access, no egress (private code, personal data, regulated data)
- **`claude-code-local`** (github.com/nicedreamzapp/claude-code-local) — **concrete, dated proof
  point.** MLX-native Anthropic-API server running Claude Code 100% on-device on Apple Silicon.
  README verbatim: **"Your code never leaves your Mac. Not for a model call. Not for telemetry.
  Not for 'anonymous analytics'. Not ever."** Explicitly **"Built for NDA / legal / healthcare
  workflows,"** air-gap-verified with `lsof` traffic monitoring. **2.7k GitHub stars, 519 forks,
  v0.1.0 "verified-offline" 2026-05-08.** Runs Qwen 3.5 122B at **65 tok/s** (~75GB RAM), Llama 3.3
  70B at ~7 tok/s, DeepSeek V4 Flash ~32 tok/s @ 1M ctx. **Real-world Claude Code task: 17.6s local
  vs 133s with proxy-based approaches** — i.e. local round-trips can be *faster*, not just private.
  URL: https://github.com/nicedreamzapp/claude-code-local
- **Air-gapped / team self-hosted coding agents are a real 2026 category:** Tabby (turnkey
  self-hosted), Cline / Continue / Aider / OpenCode / Goose + Ollama or LM Studio "run entirely
  on-machine, no telemetry of prompt content, code never leaves the machine … works on air-gapped
  or locked-down networks." (Nimbalyst "Best Local-First AI Coding Tools 2026" — 14 tools compared;
  Codersera self-hosted-agent guide 2026; OpenCode+Ollama privacy guide.)
  URLs: https://nimbalyst.com/blog/best-local-first-ai-coding-tools-2026/ ;
  https://codersera.com/blog/self-hosted-ai-coding-agent-2026/ ; https://cline.bot/
- **The cloud's own answer concedes the point:** Anthropic's Managed Agents offers **self-hosted
  sandboxes** so "sensitive files, packages, and services" stay in *your* infrastructure while the
  agent loop stays on Anthropic's (anthropic.com/engineering/managed-agents, 2026-04-08; InfoQ
  2026-05). The fact that the frontier vendor builds a "keep your data on your side" mode is
  evidence the no-egress demand is real — but note it's a *partial* answer (the loop/model is still
  remote). Local collapses that split entirely.
- Apple frames the same thing at consumer scale: on-device models get **personal context
  (notifications, email, messages) that cloud models are explicitly denied** (J-competitive, WWDC25).

### (c) Offline + low-latency tool calls
- On-device-by-default is shipping (C, F): Apple Foundation Models (free, offline, on-device),
  Gemini Nano, Copilot+/Phi Silica. Many *targets* of the escalation arc (robot, car, field device)
  **cannot** depend on the cloud — latency/connectivity/autonomy. For them local isn't a
  preference, it's the only option (SPINE Act II-3).
- Latency: a local tool call has no network round-trip. The `claude-code-local` 17.6s-vs-133s
  number is one concrete instance; the general principle is that **loop latency compounds** — an
  agent doing 50 tool calls pays the round-trip 50×.
- I-memory §3d: on device, *every token costs watts and thermal headroom*, which is exactly why
  retrieval (read k chunks) beats re-reading a huge window — the energy argument is a local-specific
  efficiency edge for the integration loop, not just for memory.

### (d) No ToS / rate-limit / policy gating on what you may automate
- The Aug-2025 → 2026 Claude Code rate-limit saga (§1d) is the cleanest evidence: the cloud
  provider *can and did* throttle automation volume unilaterally, mid-workflow.
- ToS gating is real: cloud terms restrict scraping, certain automation, and high-frequency calls;
  a metered key can be revoked or re-priced (D: the 2025 Cursor pricing reversal, where effective
  prices jumped ~20× when usage-based pricing replaced fixed allotments). On owned weights, **no one
  can re-price, throttle, or forbid your automation.** This is a sovereignty argument, and it is
  durable because it follows from *ownership*, not from any capability.

### (e) Customization (fine-tune / route / modify)
- Local weights can be fine-tuned, quantized, swapped, and routed without API permission. The 2026
  consensus "hybrid" pattern — **local model for cheap routine work (autocomplete, small edits),
  route hard reasoning to a frontier cloud model** — is itself a *routing* decision the developer
  owns, supported by Cline/Continue/Goose/Nimbalyst (apidog, morphllm, nimbalyst 2026). Owning the
  local end of that router is what makes the routing free to operate.

---

## 3. The honest counter (state this precisely — it is the credibility hinge)

**Cloud frontier models already get deep LOCAL tool access through harnesses.** This must be said
plainly or the room dismisses the whole act.

- **Claude Code / Cursor / Cline run a cloud model against your local filesystem, shell, and tools.**
  The model is remote; the *hands* are local. The integration the audience feels every day is
  already "frontier model + local tools."
- **MCP (Model Context Protocol)** standardizes exactly this: local MCP servers (Filesystem, Git,
  Memory, Fetch, Sequential Thinking, Time, plus thousands of community servers) give a cloud model
  list/read/write/move/search over local files and arbitrary local tools
  (modelcontextprotocol.io; support.claude.com, 2026). "Direct integration with my stuff" is
  **MCP's** property, available to cloud models.
- **Computer-use** (Anthropic, **2024-10-22**) lets a model "use computers the way people do — by
  looking at a screen, moving a cursor, clicking buttons, and typing text" — but via an API/sandbox
  the harness drives; it is not "the model living locally."
- **Anthropic literally architects the separation.** "Scaling Managed Agents: Decoupling the brain
  from the hands" (anthropic.com/engineering/managed-agents, **2026-04-08**) defines a **session**
  ("the append-only log of everything that happened"), a **harness** ("the loop that calls Claude
  and routes Claude's tool calls to the relevant infrastructure"), and a **sandbox** ("an execution
  environment where Claude can run code and edit files"), and states **"Harnesses encode
  assumptions that go stale as models improve."** The integration layer is explicitly a *separate,
  model-agnostic* component. **So "direct integration" is a property of the harness, not of where
  the weights run.**

**Therefore the durable, local-specific edge — what survives once you grant the harness everything —
is NOT "integration depth." It is the four ownership properties:**

1. **Unmetered** — zero marginal cost ⇒ unrestricted loop volume, retries, overnight churn,
   whole-corpus sweeps. (The §1 token economics + the rate-limit saga.)
2. **No-egress** — the data and the inference both stay on the box; nothing is copied out, ever.
   (Stronger than the cloud's "self-hosted sandbox," which still ships the loop out.)
3. **Ungated** — no ToS, rate-limit, or pricing change can throttle or forbid your automation; you
   can fine-tune/route/modify at will.
4. **Offline / low-latency** — no network dependency; no per-tool-call round-trip; works where the
   cloud cannot reach.

Everything *else* the audience might attribute to "local integration" — file access, shell access,
tool calling, computer use — a cloud model also gets through the harness. **Claim the four; concede
the rest.** And concede the two genuine cloud advantages: **frontier still wins raw one-shot
capability**, and **cloud $/token keeps falling ~10×/yr capability-adjusted** (F/SemiAnalysis;
D §4). The local edge is not "smarter" — it's "yours, unmetered, private, and always on."

### 3a. The sharpest honest sub-point: local tool-calling reliability is still a gap
Be the one who says it first. **Local models are weaker at the *agentic tool loop* itself**, not
just at reasoning:
- Ollama/llama.cpp/LM Studio Anthropic adapters often emit **text that mimics tool calls rather
  than real structured tool calls**, which Claude Code can't execute — so a naïve local Claude Code
  setup breaks (infosecwriteups/Medium, Apr 2026; Unsloth docs). It works only with models
  RL-trained for tool use (Devstral, Qwen3-Coder, Gemma 4) and purpose-built servers
  (`claude-code-local`'s MLX server).
- 2026 consensus: **"Local tools aren't quite good enough to replace frontier models on the tasks
  where you most want help — though that gap is narrowing."** (totalum, insiderllm, nimbalyst 2026.)
- **Implication for the talk:** the local integration edge is real for the *unmetered/private/
  ungated/offline class* of work, but the agent *loop quality* on local weights still trails
  frontier — which is precisely why the honest framing is "a class of work," and why the hybrid
  (local routine + cloud hard) is the shipping reality, not "replace the cloud."

---

## 4. Capability vs. usefulness — where local wins, where it loses

The line: **local wins where the bottleneck is cost-of-volume, privacy, autonomy, or
gating — i.e. *usefulness in a context* — and loses where the bottleneck is raw per-shot
capability.**

### Where local genuinely wins (a model wired into your environment beats a smarter metered one)

| Class of work | Why local wins | Evidence anchor |
|---|---|---|
| **High-volume / loopy automation** (overnight builds, whole-repo sweeps, retry-heavy refactors, batch personal-data processing) | Zero marginal cost; no rate cap; 30× run-to-run variance is free not billed | arXiv 2604.22750 (1000×, 30×); Claude Code weekly caps (TechCrunch 2025-07-28); 1/20th-of-Devin (CodeSOTA) |
| **Private / regulated data** (private codebases, personal files, NDA/legal/healthcare/air-gapped) | No egress; nothing copied off-box; not even telemetry | claude-code-local (2.7k★, "not ever"); Tabby/Cline/Aider air-gap; Apple on-device personal context |
| **Offline / disconnected / autonomous targets** (field, robot, car, no/poor connectivity) | Cloud literally unreachable; latency/autonomy critical | Apple Foundation Models, Gemini Nano, Copilot+/Phi Silica (C, F); SPINE Act II |
| **Ungated automation** (high-frequency, ToS-gray, can't-risk-a-reprice workflows) | No one can throttle, revoke, or re-price your weights | Claude Code rate limits 2025–26; Cursor 2025 pricing reversal (D) |
| **Latency-sensitive tool loops** (many tool calls per task) | No per-call network round-trip | claude-code-local 17.6s vs 133s; I §3d energy/latency |
| **Personal, frequently-run bespoke tools** | The per-run economics + privacy + always-on compound; "good enough" capability clears the bar (IPW: local answers 88.7% of single-turn queries — F) | Stanford "Intelligence per Watt" (arXiv 2511.07885) |

### Where local clearly loses (use a smarter metered model)

| Class of work | Why cloud wins | Evidence anchor |
|---|---|---|
| **Hard one-shot reasoning** (novel problems, competition math, frontier coding, deep synthesis) | Frontier models materially smarter; local trails ~3–6 mo / by months on hard benchmarks | C §6; F (Lambert: closed "more robust"); Epoch lag |
| **Agentic tool-loop *reliability* on the hardest tasks** | Local tool-calling still inconsistent; frontier loops more robust | §3a (Ollama mimic-tool-calls; "not good enough on the tasks you most want help with") |
| **Very long context / global synthesis over huge inputs** | Cloud 1M–2M ctx with no client memory penalty; local KV-cache bounded | C §6; I §3 |
| **Massive parallel throughput / multi-user serving** | Single-user box vs datacenter batching; 5–6× bandwidth gap | C §6 |
| **Always-latest frontier capability** | Cloud ships the new frontier first; $/token keeps falling | F/SemiAnalysis; D §4 |

**The clean stage formulation:** *A local model wired into your environment beats a smarter metered
one wherever the job is defined by volume, privacy, autonomy, or freedom-to-automate — not by raw
intelligence. The moment the job is "be smarter than anything else for this one hard problem," the
frontier wins. The bet isn't that local is smarter. It's that for a growing class of developer
work — your bespoke tools, your private data, your high-frequency loops — "good enough, yours,
unmetered, and always on" beats "smarter, rented, metered, and gated."*

---

## 5. What NOT to claim (so the room can't tear it down)

1. **Don't claim "local integration is deeper than cloud."** It isn't — integration depth is a
   *harness* property (MCP, Claude Code, computer-use, Managed Agents). Claim *unmetered + private +
   ungated + offline*, not *deeper*.
2. **Don't claim "local beats frontier."** It loses on raw capability and on hard one-shot
   reasoning. Claim it wins on a **class of work**, and name the class.
3. **Don't put a fake single dollar figure on "a SWE-bench run."** Per-agent run costs aren't
   cleanly published; harness/retry/effort flags move them. Cite the arXiv **1000×** and **30×
   variance** (hard) and present 1–3.5M tokens/task and 1/20th-of-Devin as supported *illustrations*.
4. **Don't imply local agent loops are as reliable as frontier ones.** Tool-calling on local
   weights is still inconsistent (§3a). Say so first — it buys credibility.
5. **Don't ignore the cloud's no-egress answer.** Anthropic ships self-hosted sandboxes; acknowledge
   it, then note it still ships the loop/model out, whereas local keeps *both* on the box.
6. **Don't lean on "offline" as the headline** for the developer-integration case — most devs are
   online. Offline is decisive for the *escalation-arc* devices (robot/car/field), not for the
   laptop integration-hub story. Keep offline as one of four, not the lead.
7. **Don't claim cloud token prices make this moot, or that they don't.** Both are real: prices fall
   ~10×/yr (capability-adjusted) *and* subscriptions stay sticky + rate-limited. The edge is
   *unmetered + ownership*, which a price cut doesn't erase.

---

## 6. The 3–4 best citable stats (for the deck)

1. **"Agentic tasks consume 1000× more tokens than code chat / code reasoning"** and **"runs on the
   same task can differ by up to 30×,"** input-token-dominated — arXiv **2604.22750**, 2026-04-24
   (8 frontier LLMs on SWE-bench Verified). *The single best stat: the unit of consumption became a
   task, and a task is 1000× a chat turn.*
2. **Anthropic throttled Claude Code with weekly rate limits (Aug 28 2025) because power users ran
   it 24/7; the caps hit "less than 5% of subscribers."** TechCrunch 2025-07-28 + Anthropic X
   2025-07-28; re-throttled Mar–Apr 2026 (The Register / VentureBeat). *The cloud had to cap exactly
   the unmetered-loop behavior local makes free.*
3. **Agentic coding burns ~1–3.5M tokens/task (incl. retries); a "deep research" task ~500K–2M
   tokens, ~$2–15 each.** iternal.ai 2026 + TokenCost/Google Deep Research API. *Concrete picture of
   what "let the agent churn" costs when metered.*
4. **Open harness + open weights ≈ 1/20th (≈5%) of Devin's per-task cost; local marginal cost is
   electricity (~$4–12/mo, D).** CodeSOTA Apr 2026. *The cost-of-loops edge, quantified.*
5. (Architecture, not a number) **Anthropic itself separates "the brain" (model) from "the hands"
   (harness): "Harnesses encode assumptions that go stale as models improve."** anthropic.com/
   engineering/managed-agents, 2026-04-08. *Proof that integration is a harness property — disarms
   the "but cloud already integrates locally" objection by conceding it precisely.*

---

## Sources

**Agentic token economics**
- Bai et al., "How Do AI Agents Spend Your Money? … Token Consumption in Agentic Coding Tasks," arXiv 2604.22750, 2026-04-24 — https://arxiv.org/abs/2604.22750
- Fan et al., "SWE-Effi: Re-Evaluating Software AI Agent System Effectiveness Under Resource Constraints," arXiv 2509.09853, 2025-09-22 — https://arxiv.org/abs/2509.09853 ; https://centre-for-software-excellence.github.io/SWE-Effi/
- iternal.ai, "AI Token Usage Statistics & Costs (2026)" — https://iternal.ai/token-usage-guide
- TokenCost, "Gemini Deep Research pricing: cost per task 2026" — https://tokencost.app/blog/gemini-deep-research-agent-cost
- Google, Gemini Deep Research Agent API docs — https://ai.google.dev/gemini-api/docs/interactions/deep-research
- pricepertoken, o3 Deep Research API pricing 2026 — https://pricepertoken.com/pricing-page/model/openai-o3-deep-research
- Artificial Analysis, AI Coding Agent Benchmarks (methodology: mean API cost/task, mean tokens/task) — https://artificialanalysis.ai/agents/coding-agents
- CodeSOTA, "SWE-bench 2026: Compare Devin, Codex, Claude Code, Cursor, OpenHands, Aider" (verified Apr 2026) — https://www.codesota.com/tasks/swe-bench
- MarkTechPost, "Best AI Agents for Software Development Ranked," 2026-05-15 — https://www.marktechpost.com/2026/05/15/best-ai-agents-for-software-development-ranked-a-benchmark-driven-look-at-the-current-field/

**Claude Code costs / rate limits**
- Anthropic, Claude Code cost docs (June 2026) — https://code.claude.com/docs/en/costs
- Faros, "Claude Code Token Limits" (5-hr window allotments; Aug 2025 weekly caps) — https://www.faros.ai/blog/claude-code-token-limits
- TechCrunch, "Anthropic unveils new rate limits to curb Claude Code power users," 2025-07-28 — https://techcrunch.com/2025/07/28/anthropic-unveils-new-rate-limits-to-curb-claude-code-power-users/
- Anthropic (X), weekly rate-limit announcement, 2025-07-28 — https://x.com/AnthropicAI/status/1949898502688903593
- The Register, "Anthropic admits Claude Code quotas running out too fast," 2026-03-31 — https://www.theregister.com/2026/03/31/anthropic_claude_code_limits/
- VentureBeat, "Anthropic throttles Claude rate limits, devs call foul" — https://venturebeat.com/ai/anthropic-throttles-claude-rate-limits-devs-call-foul

**Honest counter: harness / MCP / computer-use / Managed Agents**
- Anthropic, "Scaling Managed Agents: Decoupling the brain from the hands," 2026-04-08 — https://www.anthropic.com/engineering/managed-agents
- Anthropic, "Introducing computer use, a new Claude 3.5 Sonnet, and Claude 3.5 Haiku," 2024-10-22 — https://www.anthropic.com/news/3-5-models-and-computer-use
- Anthropic, computer use tool docs — https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool
- Model Context Protocol, connect local MCP servers — https://modelcontextprotocol.io/docs/develop/connect-local-servers
- Claude Help, "Getting Started with Local MCP Servers on Claude Desktop" — https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop
- MCP reference servers (Filesystem, Git, Memory, …) — https://github.com/modelcontextprotocol/servers
- InfoQ, "Anthropic Launches Claude Platform on AWS" (self-hosted sandboxes), 2026-05 — https://www.infoq.com/news/2026/05/anthropic-claude-aws/

**Local-agent / private-data examples + tool-calling reality**
- nicedreamzapp/claude-code-local (Claude Code 100% on-device, MLX; NDA/legal/healthcare; 2.7k★; v0.1.0 2026-05-08) — https://github.com/nicedreamzapp/claude-code-local
- Vito Rallo, "Running Claude Code with local LLMs? all lies… until now!," Apr 2026 — https://infosecwriteups.com/running-claude-code-with-local-llms-all-lies-until-now-3e9a0084dfe1
- Unsloth, "Run Local LLMs with Claude Code" — https://unsloth.ai/docs/basics/claude-code
- Nimbalyst, "Best Local-First AI Coding Tools 2026: 14 Compared" — https://nimbalyst.com/blog/best-local-first-ai-coding-tools-2026/
- Codersera, "Self-Hosted AI Coding Agent: Ollama + Cline/Continue (2026)" — https://codersera.com/blog/self-hosted-ai-coding-agent-2026/
- Lushbinary, "OpenCode + Ollama: Private Local AI Coding Agent Setup" — https://lushbinary.com/blog/opencode-ollama-local-ai-coding-privacy-guide/
- Cline — https://cline.bot/
- Totalum, "Cline vs Claude Code in 2026: The Honest Verdict" — https://www.totalum.app/blog/cline-vs-claude-code
- InsiderLLM, "Best Local Alternatives to Claude Code in 2026" — https://insiderllm.com/guides/local-alternatives-claude-code-2026/
- Requesty, "Agentic Coding Tools Compared (2026)" — https://www.requesty.ai/blog/agentic-coding-tools-compared-2026-claude-code-cursor-codex-aider

**Cross-references (already in dossiers — not re-verified here)**
- D-economics.md (subscriptions, payback, Cursor 2025 pricing reversal, token-price decline)
- C-local-inference-2026.md (hardware, tok/s, context ceilings, where local loses)
- I-memory-landscape.md (retrieval, on-device energy/latency argument)
- F-discourse-thought-leaders.md (Epoch lag, Intelligence-per-Watt 88.7%/23→71%, Lambert "local agents = ignored market," SemiAnalysis 10×/yr)
