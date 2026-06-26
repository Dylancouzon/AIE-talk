# D: The Economics — "The Frontier Is Coming Home"

> Research for AI Engineer World's Fair main stage talk by Dylan Couzon (Qdrant).  
> Thesis: at ~$200/month per seat, a local rig pays for itself in under two years.  
> All prices carry a date; verified figures are distinguished from estimates.

---

## 1. The ~$200/Month Tier Landscape (June 2026)

### Flagship "heavy user" subscriptions

| Product | Price/month | What you get | Higher tier? |
|---|---|---|---|
| **ChatGPT Pro** | $200 | "Near-unlimited" GPT-4o, o3, o4-mini-high (300/day), o1 Pro mode; 20x Plus limits; priority GPU | No consumer tier above $200. Enterprise is custom. |
| **Claude Max 20x** | $200 | 20× Pro usage quota, Claude Code included, priority access at peak | No. Max 5x at $100 is the step below. |
| **Claude Max 5x** | $100 | 5× Pro usage quota, Claude Code | Yes — Max 20x at $200 |
| **Cursor Ultra** | $200 | ~$400 in API agent credits (20× Pro's $20 pool), unlimited Tab completions, priority features | Custom Enterprise |
| **GitHub Copilot Max** | $100/user | $200 monthly model credits, Pro+ models including Opus, audit logs, priority access | Enterprise (custom) |
| **Google AI Ultra** | $100–$200 | At $100: 20× limits, Gemini 3.1 Pro daily allotment, Spark agent, 20 TB storage, YouTube Premium. At $200: same with higher caps. | No consumer tier above $200. |
| **Perplexity Max** | $200 | 10,000 Computer credits/mo, Model Council (GPT-5.4 + Claude Opus 4.8 + Gemini 3.1 Pro in parallel), Comet browser, 15 Sora 2 Pro video gens | No |
| **Devin (Team)** | $500 | 250 ACUs (~62.5 hours of autonomous work) at $2/ACU; Core plan is $20 + $2.25/ACU PAYG | Enterprise (custom) |
| **GitHub Copilot Pro** | $10 | Unlimited completions, $15 model credits/month | Pro+ at $39, Max at $100 |
| **GitHub Copilot Pro+** | $39 | Everything in Pro + premium models (Opus), audit logs, $70 credits | Max at $100 |
| **Cursor Pro** | $20 | $20 in API agent usage/month, unlimited Tab completions | Pro+ at $60, Ultra at $200 |
| **Claude Pro** | $20 ($17 annual) | 5× Free usage, Claude Code access, multiple models, Research access | Max 5x at $100 |

**Sources:**
- Claude pricing (official): https://claude.com/pricing (fetched June 2026)
- ChatGPT Pro: https://help.openai.com/en/articles/9793128-what-is-chatgpt-pro (fetched June 2026); https://fastgptplus.com/en/posts/chatgpt-pro-limits
- Cursor pricing: https://www.vantage.sh/blog/cursor-pricing-explained (June 2026)
- GitHub Copilot plans: https://github.com/features/copilot/plans (fetched June 2026)
- Google AI Ultra: https://www.engadget.com/2176060/the-google-ai-ultra-plan-now-starts-at-100-a-month/ ; https://blog.google/products-and-platforms/products/google-one/google-ai-subscriptions/
- Perplexity Max: https://suprmind.ai/hub/perplexity/pricing/ (June 2026)
- Devin: https://venturebeat.com/programming-development/devin-2-0-is-here-cognition-slashes-price-of-ai-software-engineer-to-20-per-month-from-500 ; https://costbench.com/software/ai-coding-assistants/devin-ai/ (June 2026)

**Notes on what you're NOT getting at $200/month:**
- Frontier API access at scale: Claude Max 20x is a rate-limited subscription, not an API key. You can't use it for background pipelines or non-Claude-Code interfaces.
- Devin at $500 is a different category (autonomous agent, billed by ACU); $200 buys you roughly 88 hours of autonomous work at $2.25/ACU.
- ChatGPT Pro has "near-unlimited" framing but still has message caps on specific models (o3: 200-400/week on Pro vs 50/week on Plus).

---

## 2. Published Usage/Cost Data for Heavy Coding

### Anthropic's own published figures (canonical source)

From the official Claude Code documentation at https://code.claude.com/docs/en/costs (fetched June 2026):

> "Across enterprise deployments, the average cost is around **$13 per developer per active day** and **$150–250 per developer per month**, with costs remaining below **$30 per active day for 90% of users**."

A second Anthropic-sourced figure (cited differently across third-party guides) gives: ~$6/developer/day with 90% of users under $12/day. The $13/day figure appears in the official docs; the $6 figure may be an older anchor or Sonnet-only estimate. **Use $13/day/$150-250/month as the official figure.**

Derived arithmetic (verified):
- $13/day × 22 working days = **$286/month** (active workdays only)
- $13/day × 30 days = **$390/month** (if using daily, including nights/weekends — unrealistic)
- 90th percentile at $30/day × 22 days = **$660/month**

**This means $200/month covers the majority of users (median is $150-250), but the 10% of heaviest users exceed it on API billing by 3x or more.**

### What heavy coding actually costs on API

Current Claude API rates (June 2026, from https://platform.claude.com/docs/en/about-claude/pricing):

| Model | Input $/M tokens | Output $/M tokens | Cache read $/M |
|---|---|---|---|
| Claude Opus 4.7 | $5.00 | $25.00 | $0.50 |
| Claude Sonnet 4.6 | $3.00 | $15.00 | $0.30 |
| Claude Haiku 4.5 | $1.00 | $5.00 | $0.10 |

Scenario math (Sonnet 4.6, verified arithmetic):
- A heavy session: 100K input + 50K output tokens = $0.30 + $0.75 = **$1.05/session**
- 5 sessions/day (8-hour work day): ~$5.25/day → ~$115/month (22 working days)
- With Opus 4.7 at same volume: $0.50 + $1.25 = $1.75/session → $8.75/day → ~$192/month
- Agentic workflows with subagents multiply by ~7× (per Claude Code docs): $5.25 × 7 = ~$36.75/day → **$808/month** for agent teams

### Real-world case study (cited in multiple third-party guides)

One developer used "10 billion tokens over 8 months":
- API cost: estimated **>$15,000** ($15,000 / 8 months = $1,875/month)
- Max subscription cost for same period: ~$800 total ($100/month)
- Savings ratio: ~94% with subscription

Source: https://www.verdent.ai/guides/claude-code-pricing-2026 and https://www.ssdnodes.com/blog/claude-code-pricing-in-2026-every-plan-explained-pro-max-api-teams/ (June 2026)

### Cursor's token economics (the 2025 controversy)

In June 2025, Cursor switched from fixed "fast request" allotments to usage-based credit pools:
- **Pre-June 2025**: Pro ($20/month) included ~500 fast model requests/month at a fixed rate
- **Post-June 2025**: Pro includes "$20 of AI usage at current API rates"
- A heavy user who'd been burning complex Sonnet/Opus requests could see effective prices jump **20× or more** (per the Cursor pricing controversy coverage)
- One reported case: a "$7,000 annual subscription" depleted in a single day of normal usage (anecdotal, from community reports)
- Cursor issued a public apology July 4, 2025 and offered refunds for unexpected charges

Source: https://www.wearefounders.uk/cursors-pricing-disaster-the-full-timeline-of-how-an-ai-coding-darling-burned-its-most-loyal-users/ ; https://www.vantage.sh/blog/cursor-pricing-explained (June 2026)

**The Cursor controversy is the single best evidence that real-world heavy coding does hit the $200/month ceiling.** Cursor was absorbing costs that, when passed through to users, shocked people. Their Ultra tier at $200/month (~$400 in API credits) is the market's revealed answer to what heavy coders need.

---

## 3. The Payback Math

### Assumptions (stated explicitly)

| Assumption | Value | Source/rationale |
|---|---|---|
| Cloud subscription cost | $200/month | Claude Max 20x or Cursor Ultra — the price of "full access" |
| Contract horizon | 24 months | Thesis claim |
| Total cloud spend at horizon | $200 × 24 = **$4,800** | Arithmetic |
| US residential electricity rate | $0.18/kWh | EIA, March 2026: 18.05¢/kWh (https://www.electricchoice.com/electricity-prices-by-state/) |
| Usage pattern | 8 hrs/day heavy, 16 hrs idle | Aggressive daily developer use |
| Subscription includes everything | Yes | Assumes single-tool workflow |

### Local hardware options

| Device | Purchase price | Memory | Idle wattage | Load wattage | Best for |
|---|---|---|---|---|---|
| **Mac Studio M4 Max** | $1,999 | 36–128 GB unified | ~8–12W | ~100W (est.) | Fast inference, all-day quiet use |
| **Mac Studio M3 Ultra** | $3,999 | 96–192 GB unified | ~8–10W | ~77W (measured) | Large models, 70B+ |
| **NVIDIA DGX Spark** | $3,999 (US MSRP) → $4,699 by Feb 2026 | 128 GB unified | ~50W | ~170W | CUDA workflows, training |

**Sources:**
- Mac Studio M4 Max $1,999, M3 Ultra $3,999: https://www.apple.com/lae/mac-studio/specs/ (2025 release, confirmed by multiple sources June 2026)
- M3 Ultra power: 77.3W under HandBrake load — https://biggo.com/news/202503160952_Mac_Studio_Performance_Power (March 2025)
- DGX Spark $3,999 US MSRP, $4,699 by Feb 2026: https://www.glukhov.org/hardware/ai/nvidia-dgx-spark-prices/ ; https://toolhalla.ai/blog/nvidia-dgx-spark-complete-guide-2026
- DGX Spark power: ~170W typical under AI load — https://toolhalla.ai/blog/nvidia-dgx-spark-complete-guide-2026

### Electricity cost calculation

**Mac Studio M3 Ultra (the best local coding rig)**:
- Load: 77W for 8 hr/day = 0.616 kWh/day
- Idle: 9W for 16 hr/day = 0.144 kWh/day
- Daily total: 0.76 kWh/day
- Monthly (30 days): 22.8 kWh × $0.18 = **$4.10/month**
- Annual: **$49.20/year**
- 24-month electricity: **$98.40**

**Mac Studio M4 Max (entry, $1,999)**:
- Estimated load ~100W for 8 hr/day = 0.80 kWh/day
- Idle ~10W for 16 hr/day = 0.16 kWh/day
- Daily total: 0.96 kWh/day
- Monthly: 28.8 kWh × $0.18 = **$5.18/month**
- 24-month electricity: **$124.32**

**DGX Spark**:
- Load: 170W for 8 hr/day = 1.36 kWh/day
- Idle: ~50W for 16 hr/day = 0.80 kWh/day
- Daily total: 2.16 kWh/day
- Monthly: 64.8 kWh × $0.18 = **$11.66/month**
- 24-month electricity: **$279.84**

### Total Cost of Ownership (24 months)

| Device | Hardware | 24-mo electricity | 24-mo TCO | Cloud cost at $200/mo × 24 | Savings vs cloud |
|---|---|---|---|---|---|
| Mac Studio M4 Max | $1,999 | $124 | **$2,123** | $4,800 | **$2,677 saved** |
| Mac Studio M3 Ultra | $3,999 | $98 | **$4,097** | $4,800 | **$703 saved** |
| DGX Spark | $3,999 | $280 | **$4,279** | $4,800 | **$521 saved** |
| DGX Spark (current $4,699) | $4,699 | $280 | **$4,979** | $4,800 | **$179 over** |

**Breakeven calculation (Mac Studio M4 Max at $1,999)**:
- Monthly cloud cost: $200
- Monthly local cost: $5.18 (electricity) + amortized hardware ($1,999 ÷ N months)
- Breakeven: $1,999 ÷ ($200 − $5.18) = $1,999 ÷ $194.82 = **10.3 months**

**Breakeven calculation (Mac Studio M3 Ultra at $3,999)**:
- Breakeven: $3,999 ÷ ($200 − $4.10) = $3,999 ÷ $195.90 = **20.4 months**

**Breakeven calculation (DGX Spark at $3,999 MSRP)**:
- Breakeven: $3,999 ÷ ($200 − $11.66) = $3,999 ÷ $188.34 = **21.2 months**

**Breakeven calculation (DGX Spark at current $4,699)**:
- Breakeven: $4,699 ÷ $188.34 = **24.9 months** — just past the 24-month window

### Verdict on the "pays for itself in under 2 years" claim

- **Mac Studio M4 Max ($1,999)**: Breaks even in ~10 months. Claim is strongly defensible; 24-month savings ~$2,700.
- **Mac Studio M3 Ultra ($3,999)**: Breaks even in ~20 months. Claim is defensible (under 24 months).
- **DGX Spark at launch MSRP ($3,999)**: Breaks even ~21 months. Defensible.
- **DGX Spark at current market price ($4,699)**: Breaks even ~25 months. **Claim fails** at this price point. Margin is thin even at MSRP.

**The slide-safe version of the claim**: "A capable local rig — starting at $2,000 — pays for itself against a $200/month subscription in under 10–21 months, depending on hardware choice."

---

## 4. The Counter-Argument: Token Price Collapse

### Historical $/million token data (OpenAI, verified)

| Model | Date | Input $/M | Output $/M | Notes |
|---|---|---|---|---|
| GPT-4 (8K) | Mar 2023 | $30.00 | $60.00 | Launch pricing |
| GPT-4 (32K) | Mar 2023 | $60.00 | $120.00 | Extended context |
| GPT-4 Turbo | Nov 2023 | $10.00 | $30.00 | −67% input vs GPT-4 |
| GPT-4o | May 2024 | $5.00 | $15.00 | −83% vs GPT-4 output |
| GPT-4o (reduced) | Aug 2024 | $2.50 | $10.00 | Halved again |
| GPT-4o-mini | Jul 2024 | $0.15 | $0.60 | 100x cheaper than GPT-4 |
| GPT-4.5 | Feb 2025 | $75.00 | $150.00 | Premium reasoning tier |
| GPT-5 | Jul 2025 | $5.00 | $20.00 | Flagship, lower than GPT-4 launch |
| GPT-5.4 | Mar 2026 | $2.50 | $15.00 | Current flagship |
| GPT-5.4 Nano | Mar 2026 | $0.10 | $0.40 | Commodity tier |

Source: https://tokenmix.ai/blog/ai-pricing-trends-history (fetched June 2026); https://pricepertoken.com/pricing-page/model/openai-gpt-4o

### Anthropic Claude pricing history (selected)

| Model | Date | Input $/M | Output $/M |
|---|---|---|---|
| Claude 3 Opus | Mar 2024 | $15.00 | $75.00 |
| Claude 3.5 Sonnet | Jun 2024 | $3.00 | $15.00 |
| Claude Opus 4 | Jun 2025 | $15.00 | $75.00 |
| Claude Sonnet 4.6 | Mar 2026 | $3.00 | $15.00 |

Source: https://tokenmix.ai/blog/ai-pricing-trends-history

### Rate of decline: the math

**GPT-4 output pricing trajectory:**
- Mar 2023: $60/M output tokens
- Mar 2026: $15/M (GPT-5.4, current frontier)
- **36-month decline: 75% (4x)** — not the "10x/year" sometimes claimed

**More accurate framing per DeepLearning.AI analysis:**
- GPT-4 (2023) to GPT-4o (Aug 2024): ~79% drop in 17 months for "comparable capability"
- That's approximately **79% per ~1.5 years, or ~55% per year**
- The DeepLearning.AI Batch noted: "about a 79% drop in price per year" for GPT-4o vs original GPT-4

Source: https://www.deeplearning.ai/the-batch/falling-llm-token-prices-and-what-they-mean-for-ai-companies

**Critical nuance**: Frontier output tokens have NOT fallen at the same rate. GPT-4 Turbo ($30 output, Nov 2023) → GPT-5.4 ($15 output, Mar 2026): only **50% drop over 28 months**. The "10x/year" claim applies to mid-tier models when you factor in capability equivalence (i.e., the model that was $60/M in 2023 is roughly matched by a model at $0.40/M today). But if you always want the *current frontier*, you're paying ~$15/M output today vs $60/M in 2023 — a 4x drop in 3 years.

### Does the price collapse undermine the hardware argument?

**Where the counter-argument is strong:**
1. If cloud inference prices continue falling 50-75%/year on capability-adjusted basis, a $200/month subscription bill today could be $50/month in 2 years — making the payback calculation look worse in hindsight.
2. The frontier quality gap is real: local models top out at ~70B parameters, while cloud frontier (GPT-5.4, Claude Opus 4.7, Gemini 3.1) are substantially larger and more capable for complex reasoning.
3. Subscription prices don't necessarily track API token costs: Claude Max 20x has been $200 since at least 2025, even as API token costs dropped.

**Where the counter-argument is weak:**
1. Cloud *subscription* prices are not falling — they're rising in coverage. ChatGPT Pro has been $200/month since launch (Dec 2023). Claude Max 20x at $200 is new in 2025-2026, not cheaper.
2. Even at 50% annual decline, the "capability you need for heavy coding" is still priced at ~$100-200/month in subscriptions in 2026.
3. Privacy, offline use, and latency are non-price arguments that don't disappear with cost reductions.
4. If you already bought the hardware, your cost is sunk and electricity is $5-12/month — you beat any subscription regardless of how cheap cloud gets.

**The honest slide framing**: The "$200/month" subscription floor has been *sticky* even as API costs fall, because labs capture value at the subscription tier. The real risk is that in 2028, capable local inference reaches a quality level that closes the gap, but by then the subscription tiers may be $400/month for frontier access. The hardware investment is a bet on cost trajectory of *subscriptions*, not *API tokens*.

---

## 5. Where Local Loses Economically

### Quality gap (factual)

Local hardware (DGX Spark, Mac Studio) can run:
- 7B–20B models: good quality for routine coding tasks
- 70B models: respectable, but at 2.7-8 tok/s on DGX Spark, too slow for interactive use (DGX Spark: 2.7 tok/s for Llama 70B; Mac Studio M3 Ultra: 8-12 tok/s)
- 405B models at Q2-Q3 quantization: heavily degraded quality

GPT-5.4, Claude Opus 4.7, and Gemini 3.1 Pro are not locally runnable at any acceptable quality/speed on sub-$5K hardware. The frontier model gap is real and widening.

Source: https://toolhalla.ai/blog/nvidia-dgx-spark-complete-guide-2026

### Depreciation / obsolescence

Consumer GPU hardware follows roughly a 2-4 year useful life for "current-generation AI work":
- RTX 4090 lost ~30% of value within 4 months of RTX 5090 announcement (late 2025)
- Hyperscalers use 6-year depreciation for data center GPUs; consumer hardware is faster
- AI hardware specifically: model size requirements are growing faster than hardware scaling, so a 128GB device that runs frontier-equivalent today may be insufficient in 2028

Source: https://levelupblogs.com/news/rtx-4090-price-still-worth-it/ ; https://www.littlesiouxcornprocessors.com/news/story/36576793/how-fast-does-an-ai-chip-depreciate-and-why-does-it-matter-for-nvidia-stock

**Depreciation cost (Mac Studio M3 Ultra, $3,999)**:
- Assume 3-year useful life → $1,333/year depreciation
- Or 4-year → $1,000/year
- 24-month book value loss: $2,000–$2,667
- This is already included in the TCO table above if you assume hardware is fully consumed at resale=0

**If you can resell at 50% after 2 years**:
- Mac Studio M3 Ultra resale ~$2,000 → effective hardware cost = $1,999
- 24-month TCO: $1,999 + $98 electricity = $2,097
- Savings vs cloud: $4,800 − $2,097 = **$2,703**

### Maintenance and time

- Setup, model management, updates, debugging inference issues: estimated 2-4 hours/month for a developer
- At $150/hr developer cost (conservative DevRel/SE rate): $300–$600/month in time cost
- **This is the most dangerous hidden cost.** If time cost is real, local hardware is **never** economical versus a subscription.
- However: for a technically proficient developer who enjoys this work, the time cost approaches zero (hobby overlap).

### Throughput ceiling

- DGX Spark at Llama 70B: 2.7 tok/s (batch 1). That's 162 tokens/minute — a few paragraphs.
- Mac Studio M3 Ultra: 8-12 tok/s for 70B = ~480-720 tok/min
- Cloud frontier: 100-500+ tok/s, with burst capacity
- For agentic workflows with multiple parallel agents, local hardware is a throughput bottleneck that time-multiplies the labor cost

Source: https://toolhalla.ai/blog/nvidia-dgx-spark-complete-guide-2026 ; https://www.glukhov.org/hardware/ai/nvidia-dgx-spark-prices/

---

## Synthesis: Is the Claim Defensible?

| Scenario | Hardware | Breakeven | 24-month net | Defensible? |
|---|---|---|---|---|
| Best case | Mac Studio M4 Max ($1,999) | 10.3 months | +$2,677 saved | **Yes, strongly** |
| Mid case | Mac Studio M3 Ultra ($3,999) | 20.4 months | +$703 saved | Yes (barely under 24 mo) |
| Near-case | DGX Spark at MSRP ($3,999) | 21.2 months | +$521 saved | Yes (barely) |
| Current market | DGX Spark ($4,699) | 24.9 months | −$179 vs cloud | **No** at $200/mo ceiling |

**Strongest assumption to defend**: The comparison is $200/month subscription vs. hardware. If you use two tools (Cursor + Claude Max = $400/month), breakeven for even expensive hardware halves.

**Weakest assumption**: The $200/month subscription price is permanent. If Google/Anthropic/OpenAI cut subscription prices, the payback window lengthens.

---

## Sources

- Claude official pricing: https://claude.com/pricing (June 2026)
- Claude Code cost documentation: https://code.claude.com/docs/en/costs (June 2026)
- Claude Code pricing (CloudZero): https://www.cloudzero.com/blog/claude-code-pricing/
- Claude Code pricing (Verdent): https://www.verdent.ai/guides/claude-code-pricing-2026
- Claude Code pricing (SSD Nodes): https://www.ssdnodes.com/blog/claude-code-pricing-in-2026-every-plan-explained-pro-max-api-teams/
- Claude Max plan (IntuitionLabs): https://intuitionlabs.ai/articles/claude-max-plan-pricing-usage-limits
- ChatGPT Pro OpenAI help: https://help.openai.com/en/articles/9793128-what-is-chatgpt-pro
- ChatGPT Pro limits: https://fastgptplus.com/en/posts/chatgpt-pro-limits
- GitHub Copilot plans: https://github.com/features/copilot/plans (June 2026)
- Cursor pricing (Vantage): https://www.vantage.sh/blog/cursor-pricing-explained (June 2026)
- Cursor pricing disaster timeline: https://www.wearefounders.uk/cursors-pricing-disaster-the-full-timeline-of-how-an-ai-coding-darling-burned-its-most-loyal-users/
- Cursor pricing controversy (Medium): https://medium.com/@jimeng_57761/when-cursor-silently-raised-their-price-by-over-20-and-more-what-is-the-message-the-users-are-6af93385f362
- Google AI Ultra ($100): https://www.engadget.com/2176060/the-google-ai-ultra-plan-now-starts-at-100-a-month/
- Google AI subscriptions I/O 2026: https://blog.google/products-and-platforms/products/google-one/google-ai-subscriptions/
- Perplexity Max pricing: https://suprmind.ai/hub/perplexity/pricing/ (June 2026)
- Devin 2.0 price drop: https://venturebeat.com/programming-development/devin-2-0-is-here-cognition-slashes-price-of-ai-software-engineer-to-20-per-month-from-500
- Devin pricing 2026: https://costbench.com/software/ai-coding-assistants/devin-ai/ (June 2026)
- AI API pricing history (TokenMix): https://tokenmix.ai/blog/ai-pricing-trends-history (June 2026)
- GPT-4o pricing per M tokens: https://pricepertoken.com/pricing-page/model/openai-gpt-4o
- Falling LLM token prices (DeepLearning.AI): https://www.deeplearning.ai/the-batch/falling-llm-token-prices-and-what-they-mean-for-ai-companies
- DGX Spark guide (ToolHalla): https://toolhalla.ai/blog/nvidia-dgx-spark-complete-guide-2026
- DGX Spark prices (Glukhov): https://www.glukhov.org/hardware/ai/nvidia-dgx-spark-prices/
- DGX Spark vs Mac Studio: https://jamesm.blog/ai/dgx-spark-vs-mac-studio/
- Mac Studio specs (Apple): https://www.apple.com/lae/mac-studio/specs/
- Mac Studio power (BigGo): https://biggo.com/news/202503160952_Mac_Studio_Performance_Power (March 2025)
- Mac Studio M4 Max vs M3 Ultra: https://www.compute-market.com/blog/nvidia-dgx-spark-vs-mac-studio-m4-max-local-ai-2026
- US electricity price (June 2026): https://www.electricchoice.com/electricity-prices-by-state/
- EIA electricity data: https://www.eia.gov/electricity/monthly/update/end-use.php
- RTX 4090 depreciation: https://levelupblogs.com/news/rtx-4090-price-still-worth-it/
- AI chip depreciation: https://www.littlesiouxcornprocessors.com/news/story/36576793/how-fast-does-an-ai-chip-depreciate-and-why-does-it-matter-for-nvidia-stock
- AI coding costs 2026: https://www.morphllm.com/ai-coding-costs
- Cursor usage limits: https://www.verdent.ai/guides/cursor-usage-limits-explained
