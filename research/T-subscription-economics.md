# T — Subscription Economics: the $200 flat rate is a temporary subsidy

Research for "The Frontier Is Coming Home" (Dylan Couzon, Qdrant, AIE World's Fair).

**The beat this supports:** A $200/month Claude Code / Claude Max plan lets power users
consume thousands of dollars of API-equivalent inference per month. That gap is a subsidy
on someone else's balance sheet. It is already correcting — weekly limits, silent
tightening, metered per-agent pricing, competitors moving to usage-based billing. When the
subsidy ends, the meter goes up for exactly the heavy users who would benefit most from
owning their compute (local, fixed cost). Owning compute is a hedge against the repricing.

**How to read this doc:** every figure is tagged by evidence strength:
- **[MEASURED]** — self-instrumented from local logs (ccusage / JSONL / network capture). Strongest.
- **[VENDOR]** — stated by the vendor (Anthropic / GitHub / Cursor) in a primary source.
- **[ESTIMATE]** — attributable third-party estimate (named firm/analyst), not measured user data.
- **[ANECDOTE]** — single user report, plausible but not independently verified.
- **[UNVERIFIED]** — widely repeated, no primary source located. Do not state as fact on stage.

---

## 1. Consumed vs. paid — the gap (the core table)

| Consumed (API-equivalent) | Paid | Multiple | Period | Source & evidence | Date |
|---|---|---|---|---|---|
| **$1,428.62** (proj. $1,538/mo), 755.7M tokens | $200 (Max 20x) | **~7x** | 1 month | ksred — self-built cost tracker reading `~/.claude` JSONL. **[MEASURED]** | Feb 27, 2026 |
| **$5,623** in one month | ~$200 (Max) | **~28x** | July 2025 (peak) | ksred — token-level data from local sessions DB. **[MEASURED]** | reported Feb 23, 2026 |
| **~$15,000+** over 8 mo (10B tokens) | ~$800 | **~19x / 93% subsidy** | Jun 2025–Feb 2026 | ksred — full token data Jun–Aug 2025, estimated after. **[MEASURED, partly estimated]** | Feb 23, 2026 |
| **$12,000–$15,000 / month** | $200 (Max) | **~60–75x** | monthly | "startupbros" (Threads) self-report, "API-credit-equivalent." **[ANECDOTE]** | ~Nov 2025 |
| **~$3,650 / month** at full Max 20x | $200 | **~18x** | monthly (projected) | Reddit r/ClaudeCode post `1nwua9x` via network-log capture; 13.2M cache-read tokens cited. Could not open original (Reddit blocked); cited 2nd-hand. **[ANECDOTE]** | ~Sep–Oct 2025 |
| **$600–$1,500 / month** | $200 | **3–7.5x** | monthly | Range a Max-20x user who hits session limits can consume; secondary roundup. **[ESTIMATE]** | 2026 |

**Cost breakdown of the ksred $1,428 month (why the meter runs so high):** cache read
$974.93 (63%), cache write $542.32 (34%), output $64.75 (4%), input $3.52 (~0%). By model:
Opus $1,278 / 74 sessions (90%), Haiku $139.78, Sonnet $2.39. Switching Opus→Sonnet would
have saved ~$1,022/mo. **[MEASURED]** (ksred, Feb 27, 2026). Takeaway: the spend is
dominated by **cache + Opus** on long agentic sessions — exactly the workload pattern that
scales worst under a flat fee.

**Reference API prices used (Opus):** $5 / 1M input, $25 / 1M output, $0.50 / 1M cache read,
$6.25 / 1M cache write. (ksred, Feb 2026.)

### The headline "cost to serve" figure — handle with care
- **[ESTIMATE]** **Cursor's internal analysis (reported by Forbes):** a $200/mo Claude Code
  subscription "could use up to **$2,000** in compute" last year, and "**~$5,000**" now
  (≈2.5x increase). Repeated across the-decoder, Forbes, multiple X/Threads posts (Nov 2025).
- **Critical caveat (intellectually honest, include it):** Martin Alderson's rebuttal
  ("No, it doesn't cost Anthropic $5k per Claude Code user," 2025) is correct that **$5,000
  is what it costs *Cursor***, which pays Anthropic's *retail API* price. Anthropic's *own*
  marginal cost to serve the same user is far lower (~$500, est.) because Anthropic runs the
  models. **So $5k is the *market / API-equivalent* price of that usage, not Anthropic's COGS.**
  - This does **not** weaken the talk — it sharpens it. The $5k is precisely **what the user
    would pay if they bought that inference from anyone who isn't subsidizing them.** That is
    the number that matters the moment the flat plan goes away or you switch tools. The whole
    point of owning compute is to never be exposed to that market price.
- **[UNVERIFIED] Do not assert on stage:** "Anthropic *disclosed* that one user consumed
  *tens of thousands* of dollars on a $200 plan." Many secondary blogs phrase the July 2025
  rate-limit news this way, but it is **not in TechCrunch's primary report and not on
  Anthropic's announcement** (page 404'd on fetch). The "up to $25,000 for heaviest users"
  number is an unattributed analyst ceiling. Treat both as folklore unless a primary turns up.

**Strongest defensible line for the talk:** *"Developers have instrumented their own Claude
Code logs and found they consumed well over $1,000 a month — one measured $5,623 in a single
month — against a $200 bill. That's a 7x-to-28x gap, paid for by someone else."* (All
**[MEASURED]**, single author, methodology disclosed.)

---

## 2. Evidence the flat rate is subsidized / unsustainable

- **[VENDOR] Anthropic adds weekly rate limits (Jul 28, 2025; effective Aug 28, 2025).**
  Two new weekly caps (overall + Opus-specific) on Pro/Max, on top of the existing 5-hour
  reset. Anthropic: limits "apply to **less than 5% of subscribers**." Cited drivers:
  Claude Code's "unprecedented growth," users running it "continuously in the background,
  24/7," plus account sharing/reselling. Max-$200 weekly allowance: 240–480 hrs Sonnet 4,
  **24–40 hrs Opus 4**. Overage billed "at standard API rates." (TechCrunch, Jul 28 2025;
  Anthropic via @AnthropicAI.) Anthropic separately said it is "very constrained" on compute.
- **[VENDOR] The Information — "Anthropic Lowers Gross Margin Projection as Revenue
  Skyrockets"** (Sri Muppidi). Headline confirms downward margin revision; body paywalled,
  specific old%→new% not captured. Companion piece flags Claude as "a budget buster." Use the
  *headline claim only*, attributed to The Information.
- **[ESTIMATE] Cursor ran negative gross margins on consumer plans.** Foundamental (investment
  firm) estimate: Cursor pays **~$650M/yr to Anthropic** against **~$500M revenue** ≈
  **-30% gross margin** (reflecting earlier-2025 economics). Every heavy user was a
  pass-through loss because Cursor pays retail API rates. (Multiple secondary reports citing
  Foundamental; mktclarity, wheresyoured.at, 2025–26.)
- **[ESTIMATE] "Token tax."** Inference reportedly consumes ~23% of revenue at scaling-stage
  AI companies, locking gross margins ~30 pts below SaaS norms. (TechTimes, Jun 1 2026 —
  secondary.)
- **[ANECDOTE/ESTIMATE] Priority-tier shock:** Cursor's AWS bill reportedly ~doubled
  ($6.2M→$12.6M in a month) around an Anthropic Priority Service Tier launch. (Secondary;
  treat as illustrative, not load-bearing.)
- **Logic of the subsidy:** flat fee, but the marginal cost of a power user's agentic session
  (whole-repo reads, long Opus loops, massive cache) is unbounded. ksred's own breakdown
  (63% cache read, 90% Opus) shows why a small % of users can dwarf the $200 they pay.

---

## 3. Price trajectory — the meter is going up (timeline)

| Date | Event | Source | Tag |
|---|---|---|---|
| **Jun 2025** | **GitHub Copilot** introduces premium-request limits: Pro capped ~300/mo, overage **$0.04/request**. First crack in "unlimited." | GitHub Docs / community #173899 | [VENDOR] |
| **Jun 16–Jul 4, 2025** | **Cursor** repriced: Pro's 500 fast requests → **"$20 of frontier-model usage at API pricing."** Backlash; public apology Jul 4; refunds for Jun 16–Jul 4. Cursor: "the hardest requests cost an **order of magnitude more**." | cursor.com/blog/june-2025-pricing | [VENDOR] |
| **Jun–Jul 2025** | Cursor overage anecdotes: HN user "$350 overage in ~a week" (~$1,400/mo equiv); a 5-person team "$4,600 in 6 weeks." | HN / Medium (Jimeng) | [ANECDOTE] |
| **Jul 28 / Aug 28, 2025** | **Anthropic** weekly rate limits on Pro/Max (above). | TechCrunch; Anthropic | [VENDOR] |
| **Oct/Nov 2025** | **Cursor ships Composer** (proprietary RL'd MoE coding model, ~4x faster) + routes to cheaper models (e.g. Kimi) → claws back to "slight gross-margin profitability." Owning the model is *Cursor's* hedge against API pass-through. | secondary roundups | [ESTIMATE] |
| **Nov 2025** | Hit **$1B ARR** (24 mo post-launch); $500M ARR by Jun 2025. Growth real, but on subsidized unit economics. | TechCrunch / Sacra | [ESTIMATE] |
| **Jan–Apr 2026** | **Silent tightening.** Recurring user reports Opus limits cut since ~Jan 2026; Max-20x hitting daily caps Apr 28–29 with *reduced* usage; #41788 "100% exhausted in ~70 min after reset"; v2.1.116 fixed "3 bugs causing **10–20x token inflation.**" Anthropic publishes **no concrete numeric limits** → users can't verify what they pay for. | GitHub issues #54714, #41788, #28848 | [ANECDOTE, multi-user] |
| **May 6–9, 2026** | **Relief — but it took a megadeal.** Anthropic **doubles** Claude Code's 5-hr limit (Pro/Max/Team/Enterprise), drops peak-hour throttling, +1500% Opus API input TPM — explicitly **enabled by a SpaceX compute deal** (Colossus 1: >300 MW, >220k NVIDIA GPUs). | anthropic.com/news/higher-limits-spacex | [VENDOR] |
| **Jun 1, 2026** | **GitHub Copilot → usage-based for all.** AI Credits (**1 credit = $0.01**), every token metered; included allowance now = subscription price (Pro $10, Pro+ $40, etc.), no longer a ceiling. **Opus removed from Copilot Pro** (Pro+ only, medium-thinking). Sign-ups paused. Vendor rationale: *"Rate limits that would be required to keep Opus sustainable on Pro would result in a worse overall experience than using a capable model without those limits."* | GitHub community #192948 / #192963 (Apr 17, 2026 ann.) | [VENDOR] |
| **Jun 15, 2026** | **🔄 PAUSED ON LAUNCH DAY — NOT LIVE.** The plan to split programmatic Claude usage (Agent SDK, `claude -p`, GitHub Actions, 3rd-party frameworks incl. OpenClaw) out of the chat subscription into a dedicated API-rate credit pool (Pro $20 / Max5x $100 / Max20x $200) — announced May 14, due Jun 15 — **did NOT take effect.** Anthropic paused it on the launch day, kept programmatic usage inside the normal subscription, said it is "reworking the plan" and will give advance notice before any retry. **Do not state the per-agent meter as a current fact.** (No first-party anthropic.com/news post located.) | InfoWorld May 14 2026 (announcement); The New Stack + Zed blog Jun 2026 (pause); subscriber email | [VENDOR] |

**Where this is heading (analyst view, [VENDOR]/[ESTIMATE]):** Sanchit Vir Gogia (Greyhound
Research): *"Over the next 12 to 24 months, enterprises should expect more vendors to create
separate consumption pools for agents, premium models, tool use, background tasks, and
third-party integrations."* Advait Patel (Broadcom): *"Heavy agentic users were consuming far
more compute than a $20 or $100 subscription could support."* Direction is unambiguous:
**flat all-you-can-eat → metered per-agent / per-token,** with the frontier model (Opus)
pulled behind the highest tier or a separate meter.

**Honest counter-current (don't hide it):** the May 2026 SpaceX deal shows the gap *can* be
closed by adding compute, not only by raising prices. And ksred/Aaron note inference unit
cost fell ~1,000x in 3 years (~$20→~$0.40 per 1M tokens, GPT-4-class). **Rebuttal for the
talk:** falling unit cost hasn't closed the gap — usage (agents, longer horizons, more cache)
grows at least as fast, which is *why* every vendor is metering anyway. And cheaper inference
makes *owning* it cheaper too. The hedge holds.

---

## 4. The punchline (data-backed)

> The $200 flat plan is a temporary subsidy on someone else's balance sheet. Developers who
> instrumented their own logs found they consumed **$1,000–$5,600+ a month** of
> API-equivalent inference for that $200 — a **7x to 28x** gap (measured), and on a
> competitor's books that same usage runs to **~$5,000/month** at market API rates (Cursor's
> internal estimate). All-you-can-eat is already ending: Anthropic added weekly caps
> (Aug 2025) and *tried* to split agents onto a separate meter (Jun 2026 — announced, then
> paused on launch day, "reworking the plan"); GitHub Copilot dropped unlimited for
> token billing and **pulled Opus off its Pro tier** (Jun 2026); Cursor's repricing handed
> some users ~20x bills (2025). When the subsidy corrects, **the meter goes up for exactly
> the heavy users who benefit most.** Owning your compute — local, fixed cost — is the hedge:
> you can't be repriced on inference you already own.

One-liner option: *"A $200 plan that lets you burn $5,000 of inference isn't a price — it's a
countdown. The people it ends worst for are the power users. Owning your compute stops the clock."*

---

## Sources

**Measured / instrumentation (strongest):**
- ksred, "I Built a Claude Code Cost Tracker — Was Max Worth It?" (Feb 27, 2026) — $1,428.62/mo, 755.7M tokens, ~7x, full cache/model breakdown. https://www.ksred.com/i-built-a-cost-tracker-for-claude-code-to-see-if-my-subscription-was-worth-it/
- ksred, "Claude Code Pricing Guide: Which Plan Actually Saves You Money" (Feb 23, 2026) — $5,623 in July 2025, ~$15k/8mo, 93% subsidy, methodology (local JSONL). https://www.ksred.com/claude-code-pricing-guide-which-plan-actually-saves-you-money/
- ryoppippi/ccusage (the tool used to read local usage). https://github.com/ryoppippi/ccusage
- startupbros, Threads — self-reported $12–15k/mo equiv on $200 plan. https://www.threads.com/@startupbros/post/DVouizrgcoC/
- Reddit r/ClaudeCode `1nwua9x` — ~$3,650/mo via network capture (could NOT open original; cited 2nd-hand via ssdnodes). https://www.reddit.com/r/ClaudeCode/comments/1nwua9x/

**Vendor (primary) — limits / repricing:**
- Anthropic weekly rate limits, via TechCrunch (Jul 28, 2025). https://techcrunch.com/2025/07/28/anthropic-unveils-new-rate-limits-to-curb-claude-code-power-users/ ; @AnthropicAI https://x.com/AnthropicAI/status/1949898502688903593
- Anthropic, "Higher usage limits for Claude and a compute deal with SpaceX" (May 6, 2026). https://www.anthropic.com/news/higher-limits-spacex
- Cursor, "Clarifying our pricing" (Jul 4, 2025) — $20 usage, apology, refund window, "order of magnitude more." https://cursor.com/blog/june-2025-pricing
- GitHub Copilot usage-based / AI Credits + Opus removed from Pro, community #192948 / #192963 (eff. Jun 1, 2026). https://github.com/orgs/community/discussions/192948 ; legacy premium-request $0.04 / #173899 https://github.com/orgs/community/discussions/173899
- InfoWorld, "Anthropic puts Claude agents on a meter across its subscriptions" (May 14, 2026) — Jun 15 2026 metered programmatic credits; Gogia & Patel quotes. https://www.infoworld.com/article/4171274/anthropic-puts-claude-agents-on-a-meter-across-its-subscriptions.html

**Vendor (primary) — margins:**
- The Information, "Anthropic Lowers Gross Margin Projection as Revenue Skyrockets" (Sri Muppidi) — headline only; body paywalled. https://www.theinformation.com/articles/anthropic-lowers-profit-margin-projection-revenue-skyrockets

**Estimate (attributable) — "cost to serve" / margins:**
- "$5,000 in compute" = Cursor internal analysis via Forbes; the-decoder summary (Nov 2025). https://the-decoder.com/anthropics-claude-code-subscription-may-consume-up-to-5000-in-compute-per-month-while-charging-the-user-just-200/
- Martin Alderson, "No, it doesn't cost Anthropic $5k per Claude Code user" — the $5k is Cursor's retail-API cost, not Anthropic's COGS (~$500). https://martinalderson.com/posts/no-it-doesnt-cost-anthropic-5k-per-claude-code-user/
- Aaron's Newsletter, "Anthropic is spending $5,000 to serve your $200 plan" (Apr 16, 2026) — aggregates the above + the 10B-token/$15k example + 1,000x cost-drop point. https://www.aaronsnewsletter.com/p/anthropic-is-spending-5000-to-serve
- Foundamental est. (Cursor ~$650M to Anthropic / ~$500M rev / -30%): mktclarity https://mktclarity.com/blogs/news/is-cursor-profitable ; wheresyoured.at https://www.wheresyoured.at/why-everybody-is-losing-money-on-ai/

**Anecdote / multi-user (limit tightening, Cursor bills):**
- GitHub issues: #54714 (Apr 29, 2026, silent tightening) https://github.com/anthropics/claude-code/issues/54714 ; referenced #41788, #28848.
- Jimeng (Medium), Cursor 20x+ price-raise / overage anecdotes. https://medium.com/@jimeng_57761/when-cursor-silently-raised-their-price-by-over-20-and-more-what-is-the-message-the-users-are-6af93385f362

**Secondary roundups (context, not load-bearing):**
- ssdnodes (2026) https://www.ssdnodes.com/blog/claude-code-pricing-in-2026-every-plan-explained-pro-max-api-teams/ ; TechTimes "token tax" (Jun 1 2026) https://www.techtimes.com/articles/317542/20260601/

---

### Quality flags / things NOT verified
1. **"Anthropic disclosed a user burned tens of thousands on a $200 plan"** — NO primary located (not in TechCrunch; Anthropic page 404'd). Likely a misattribution of Cursor's $5k estimate. **Do not state.**
2. **"$5,000 cost to serve"** is **Cursor's** API-equivalent cost (a competitor paying retail), not Anthropic's internal COGS. Frame as market/API-equivalent price, not "what Anthropic spends." (Per Alderson.)
3. **Reddit $3,650** post not opened directly (Reddit fetch blocked); cited 2nd-hand. Treat as anecdote.
4. **The Information margin %s** — only the headline (margin lowered) is confirmed; specific numbers behind paywall.
5. **GitHub Copilot $0.01/credit, "Opus removed from Pro"** — from GitHub community discussion summaries via fetch; high-confidence but confirm exact credit price against GitHub Docs before quoting a precise per-credit number on stage.
6. **"OpenClaw"** appears in InfoWorld as a real third-party agent framework — not a hallucination, but I did not independently profile it.
