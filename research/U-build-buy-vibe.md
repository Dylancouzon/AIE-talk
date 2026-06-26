# U — "Build, Buy, or Vibe": grounding the Act II triad (and the "vibe engineering" anchor)

**Owner:** Claude · **Compiled:** 2026-06-04
**Mandate:** Ground the candidate Act II open — the classic make-or-buy **"build vs buy"** now has a
third leg → **"build, buy, or vibe."** Dylan wants the third leg framed as **"vibe ENGINEERING"**
(experienced engineers rapidly building real tools for themselves/internally) to DETACH from the
derisive "vibe coding" connotation. This file verifies the term, tests whether the triad is fresh,
arms the honest vibe-coding critique with data, checks whether "vibe" actually moves make-or-buy,
and gives a yes/no/how recommendation.

**Builds on (does not repeat):** R-personal-software-discourse (the cheap/personal-software movement;
Karpathy vibe-coding tweet already verbatim-confirmed there), S-harness-landscape (harness as unit of
competition; Hashimoto's "harness engineering"; the "vibe coding is passé → agentic engineering"
pivot already flagged), Q-local-integration-edge (the local/unmetered edge).

**Sourcing convention:** ✅ = verbatim from a primary source or faithful full-text reproduction; ⚠️ =
paraphrase/gist or a quote/date still needing a primary pin. Anything dated after ~Jan 2026 is
real-time search, not training.

---

## 0. TL;DR verdict (read this first)

1. **"Vibe engineering" is REAL and it is Simon Willison's — verbatim, dated, citable.** He *proposed*
   it (didn't claim to "coin," but he is the originator/popularizer) in **"Vibe engineering,"
   simonwillison.net, Oct 7 2025**, with *exactly* the definition Dylan wants: **seasoned
   professionals + accountability + tests/planning/review/docs.** ✅ This is the strong, trusted anchor.
2. **BUT — the honesty hinge — "vibe engineering" largely LOST the naming war by mid-2026.** Willison
   himself was ambivalent in the original post (**"Is this a stupid name? Yeah, probably."** ✅), and
   by **Feb 2026 he migrated to "agentic engineering"** (his own post "Agentic Engineering Patterns,"
   Feb 23 2026). **Karpathy proposed "agentic engineering"** (~Feb 2 2026 anniversary thread) and
   *that* is the term that won. The reason it lost is *precisely Dylan's problem*: "vibe" carries the
   slop baggage you can't scrub off (Addy Osmani: *"When you tell a CTO you're 'vibe engineering'
   their payment system, you can see the concern on their face."* ⚠️). **So the field's verdict is the
   opposite of the bet:** the serious-engineer term that stuck is **"agentic engineering," not "vibe
   engineering."** This must shape the recommendation.
3. **"Build, buy, or vibe" is NOT white space — it's published several times over, always with the
   third leg as "vibe CODING" or "AI-build," never "vibe engineering."** Appcues ("Should You Build,
   Buy, or Vibe Code…," Apr 10 2026), Dauntless ("Build vs. Buy vs. Vibe Code"), Surya Suravarapu
   ("Build, Buy, or AI-Build"), plus VentureBeat "Build vs buy is dead — AI just killed it," SVPG,
   Retool, Joe Reis ("'build vs buy' → 'AI-generated vs buy'"). The **triad is a cliché-in-formation**;
   the **specific move that is still un-taken is naming the third leg "vibe ENGINEERING"** (serious,
   accountable) rather than "vibe code" (slop). That re-label is the only seam left — and it cuts
   against the grain of how the term actually settled (see §1).
4. **Strongest honest vibe-coding critiques, with hard data:** (a) **Veracode 2025 GenAI Code Security
   Report — 45% of AI-generated code fails security checks; pass rate stuck at ~55% for two years
   even as functional correctness soared** (100+ LLMs, primary). (b) **METR RCT — experienced devs
   were 19% SLOWER with early-2025 AI tools on their own repos, while believing they were ~20% faster**
   (arXiv 2507.09089, primary). The METR result is the sharpest because it directly punctures the
   "experienced engineers go faster" premise that "vibe engineering" rests on — concede it explicitly.
5. **"Vibe" IS measurably shifting make-or-buy — modestly, with real data, not just hype.** Retool's
   survey (817 builders): **35% of teams have already replaced ≥1 SaaS tool; 78% plan to build more
   custom tools in 2026; 51% have shipped production software with AI; 93% use LLMs to build/automate.**
   a16z ("disposable software," "SaaS is dead / Service-as-Software"), Amodei's "amortize across
   millions may be false" (R-file) are the macro framing. **Real shift, early innings, governance/
   security are the live constraints.**
6. **Recommendation: YES to the triad as a *structure*, but DROP "vibe" as the label for the serious
   leg — use it as the SETUP, not the term.** "Build, buy, or vibe" is a great *rhetorical on-ramp*
   (audience knows make-or-buy; "vibe" lands the joke). But do **not** plant "vibe engineering" as the
   portable phrase — the discourse already rejected it in favor of **"agentic engineering"** (Karpathy
   + Willison), and to a senior AIE crowd, mislabeling the settled term reads as not-current. **Honest
   play: open with "build, buy, or vibe," concede the slop critique with the Veracode/METR data, then
   *graduate* the third leg from vibe coding → the disciplined version the field now calls agentic
   engineering (cite Willison's Oct-2025 'vibe engineering' as the bridge + his own move to the agentic
   term).** That is both fresh *and* current. Full phrasing in §5.

---

## 1. "Vibe engineering" — provenance, definition, and the naming war (Task 1, highest priority)

### 1a. Provenance: it IS Willison's, verbatim and dated ✅
- **Simon Willison, "Vibe engineering," simonwillison.net, published 7 October 2025.**
  URL: https://simonwillison.net/2025/Oct/7/vibe-engineering/ (also syndicated:
  https://simonw.substack.com/p/vibe-engineering). **He proposes the term himself**, verbatim:
  > **"I propose we call this vibe engineering."** ✅
  He does **not** claim to have "coined" *vibe coding* (he notes it's "pretty well established now" and
  attributes the original to Karpathy). For **"vibe engineering," he is the originator/popularizer** —
  no earlier credible use surfaced; the term is consistently traced to this post across the secondary
  literature (Continue, Level Up Coding, The New Stack, Algustionesa, Slava Kurilyak, Conffab).
  - **Accuracy flag:** safest stage attribution is **"Simon Willison proposed the term 'vibe
    engineering' in October 2025,"** not "coined" — he framed it as a *proposal*, and a competing
    counter-take exists ("There is no Vibe Engineering," SerCe, Mar 31 2025 — note that *predates*
    Willison and argues the concept shouldn't get its own name; it is not a rival coinage).

### 1b. Definition — exactly the "serious engineer" framing Dylan wants ✅
Willison's core definition, verbatim:
> Vibe engineering describes how **"seasoned professionals accelerate their work with LLMs while
> staying proudly and confidently accountable for the software they produce."** ✅

He sets it explicitly against vibe coding as the two ends of a spectrum:
> Vibe coding = the **"fast, loose and irresponsible"** way of building software with AI (entirely
> prompt-driven, no attention to how the code works); vibe engineering = the opposite, sophisticated,
> **accountable** end. ✅ (paraphrase of his framing; the bracketed phrases are verbatim fragments)

The **practices** he lists under vibe engineering (this is the gold for the talk — it's the
"experienced engineer doing it right" checklist):
- automated testing / test-first; advance planning & architecture; comprehensive documentation;
  strong version control; effective automation (CI/CD, linting); rigorous code review; manual QA;
  research skills; preview-environment deployment; **intuition about where AI does/doesn't apply**;
  updated estimation. ✅ (list faithfully reproduced from the post)
- Load-bearing sub-claim (matches Dylan's "experienced engineers" framing): **AI tools *amplify
  existing expertise* — the more skill/experience you have, the better your results with agents.** ✅

### 1c. The naming war — and why "vibe engineering" mostly LOST (the critical honesty finding)
- **Willison was ambivalent from day one**, verbatim in the same Oct-2025 post:
  > **"Is this a stupid name? Yeah, probably."** ✅ He also concedes "vibes" is "a little tired" and the
  > term is "likely to be controversial," defending it only for its "mischievous," self-contradictory
  > quality.
- **He then moved off it.** By **Feb 23 2026** his own writing is titled **"Agentic Engineering
  Patterns"** (https://simonwillison.net/2026/Feb/23/agentic-engineering-patterns/), and secondary
  coverage states plainly that **"agentic engineering" won out over Willison's "vibe engineering"
  proposal.** ⚠️ (secondary synthesis; the *fact* of his Feb-2026 "agentic engineering" post is ✅).
- **Karpathy is the one who proposed the winning term**, verbatim (~his Feb 2 2026 one-year-anniversary
  thread; widely reproduced):
  > **"Many people have tried to come up with a better name for this to differentiate it from vibe
  > coding, personally my current favorite ['agentic engineering']: 'agentic' because the new default
  > is that you are not writing the code directly 99% of the time, you are orchestrating agents who do
  > and acting as oversight. 'Engineering' to emphasize that there is an art & science and expertise to
  > it."** ✅ (verbatim across multiple reproductions; ⚠️ pin exact tweet URL/date before stage use —
  the anniversary of the Feb 2 2025 tweet, so ~Feb 2026; separately Karpathy reportedly called vibe
  coding **"passé"** in **March 2026**, The New Stack — see R-file §1).
- **Why it lost = Dylan's exact problem, stated by the discourse.** Addy Osmani:
  > **"When you tell a CTO you're 'vibe engineering' their payment system, you can see the concern on
  > their face."** ⚠️ (attributed to Osmani in secondary coverage; pin to his "Agentic Engineering"
  post, addyosmani.com/blog/agentic-engineering/, before quoting). The word "vibe" *is* the baggage;
  the market resolved it by **dropping "vibe," not by rehabilitating it.**

> **Net for Task 1:** ✅ Willison owns "vibe engineering" (Oct 7 2025), with the precise
> serious-engineer/accountability definition Dylan wants — a genuinely strong, citable anchor *for the
> concept*. ⚠️ But its **adoption is weak-and-fading**: even its author migrated to **"agentic
> engineering"** (Karpathy's term), which is the mid-2026 standard. Using "vibe engineering" as *the
> portable phrase* would put Dylan a beat behind the room. Using it as a **cited stepping-stone** to the
> disciplined practice is accurate and current.

---

## 2. "Build vs buy vs vibe" — claimed or fresh? (Task 2)

**Verdict: claimed, repeatedly — the triad is a cliché-in-formation. The only un-taken move is the
"vibe ENGINEERING" relabel of the third leg.** Nearest existing takes, dated:

| Source | Date | The third leg they name | Note |
|---|---|---|---|
| **Appcues — "Should You Build, Buy, or Vibe Code Your User Onboarding?"** (Sara Detrik) | **Apr 10 2026** | **"vibe code"** | The closest published title to Dylan's frame. Defines vibe = "Using AI tools like Lovable or Cursor to generate working software quickly, without dedicated engineering resources." Memorable line: **"Vibe coding produces a convincing demo in 20 minutes. Getting it to production reveals the system you couldn't see from the outside."** ✅ Presents the triad as its own framework; cites Willison (mis-spelled "Wilson") on Lenny's podcast for vibe-coding-vs-agentic-engineering. https://www.appcues.com/blog/build-vs-buy-third-party-software |
| **Dauntless — "The New Founder Dilemma: Build vs. Buy vs. Vibe Code"** | 2026 (⚠️ pin) | **"vibe code"** | Exact triad, founder framing. https://dauntless.beehiiv.com/p/build-vs-buy-vs-vibe-code |
| **Surya Suravarapu — "Build, Buy, or AI-Build"** | 2026 (⚠️ pin) | **"AI-Build"** | Same triad, sober label: **"AI-build deserves to stand alongside build and buy as a legitimate option … not just a stopgap."** ✅ (gist). https://blog.suryas.org/p/build-buy-or-ai-build |
| **VentureBeat — "Build vs buy is dead — AI just killed it"** | 2026 (⚠️ pin) | n/a (collapses the binary) | The "the old binary is over" framing in headline form. https://venturebeat.com/technology/build-vs-buy-is-dead-ai-just-killed-it |
| **Joe Reis — "Eroding the Edges: (AI-Generated) Build vs. Buy…"** | **Nov 8 2025** | "AI-generated" | Reframes, doesn't triad: **"The question has changed from 'build versus buy' to 'AI-generated versus buy.'"** ✅ Argument: AI need only erode feature *edges* to undermine vendor value. https://joereis.substack.com/p/eroding-the-edges-ai-generated-build |
| **SVPG (Marty Cagan team) — "Build vs Buy in the Age of AI"** | 2026 (⚠️ pin) | AI-build nuance | Product-leadership reframe; default to *buy* unless your edge needs you to beat generic models. https://www.svpg.com/article-build-vs-buy-in-the-age-of-ai/ |
| **AppDirect — "Build vs Buy … how AI-enabled dev and vibe coding are changing the game"** | 2026 (⚠️ pin) | "vibe coding" | Hybrid "agility of vibe coding + stability of SaaS." https://www.appdirect.com/blog/build-vs-buy-software-how-ai-enabled-software-development-and-vibe-coding-are-changing-the-game |
| **Hatchworks / Product School / CIO / Factua** | 2025–26 | various | "Build vs buy framework in the age of AI" content cluster — evidence the *category* is saturated. |

**Conclusion:** the **3-way "build/buy/vibe(-code)/AI-build" framing is already common** by mid-2026.
Dylan cannot present "there's now a third option" as a reveal — the room has seen it. **What no one has
done is graduate the third leg from "vibe coding" (slop) to "vibe engineering / agentic engineering"
(disciplined, accountable) *as the make-or-buy option*.** That re-frame — *the third leg isn't the
toy, it's the serious thing experienced engineers now do* — is the only fresh angle, and §1 shows the
honest version of it points at **"agentic engineering,"** not "vibe engineering."

---

## 3. "Vibe coding" — provenance, 2026 standing, and the honest critique with data (Task 3)

### 3a. Provenance ✅ (already verbatim-confirmed in R-file §1 — summarized, not re-derived)
- **Andrej Karpathy coined "vibe coding," X/Twitter, Feb 2 2025:** *"There's a new kind of coding I
  call 'vibe coding', where you fully give in to the vibes, embrace exponentials, and forget that the
  code even exists…"* ✅ (https://x.com/karpathy/status/1886192184808149383; date corroborated by his
  own 1-year-anniversary thread, https://x.com/karpathy/status/2019137879310836075).

### 3b. 2026 standing
- The term went mainstream (Collins/Merriam-Webster word-of-the-year discourse; Wikipedia entry) but
  **acquired a derisive connotation** = non-programmers shipping fragile, insecure apps. By 2026 the
  *serious* community actively distances from it — hence Willison's "vibe engineering" and Karpathy's
  **"vibe coding is passé"** / **"agentic engineering"** (R-file §1; The New Stack). **The derision
  Dylan wants to disarm is real and is the dominant 2026 reading among senior engineers.**

### 3c. The strongest honest critiques — WITH DATA (this is what disarms the derision credibly)

**TIER 1 — the two hardest, most citable (lead with these):**

1. **Security: ~45% of AI-generated code fails security checks, and it's NOT improving.**
   **Veracode, "2025 GenAI Code Security Report"** (PRIMARY; 100+ LLMs across Java/JS/Python/C#, 80
   tasks, 4 vuln classes). Verbatim findings:
   - **"AI-generated code introduced … security flaws in 45% of tests"** (only ~55% secure). ✅
   - **Security pass rates "remain stubbornly stuck at approximately 55% — virtually identical to where
     they stood two years ago,"** even as functional correctness improved dramatically. ✅ **This is the
     killer line:** models got better at *working* code, not *safe* code.
   - Per-model (Oct 2025 update): GPT-5 Mini 72% (best on record), GPT-5 70%, Claude Sonnet 4.5 50%,
     Opus 4.1 49%. Spring-2026 update reaffirms: **"Despite Claims, AI Models Are Still Failing
     Security."** ✅
   - URLs: https://www.veracode.com/blog/genai-code-security-report/ ;
     https://www.veracode.com/wp-content/uploads/2025_GenAI_Code_Security_Report_Final.pdf ;
     https://www.veracode.com/blog/spring-2026-genai-code-security/

2. **Productivity illusion: experienced devs were 19% SLOWER with AI, and thought they were faster.**
   **METR, "Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity,"
   Jul 2025** (PRIMARY RCT; arXiv **2507.09089**; 16 experienced devs, 246 real tasks in mature repos,
   ~5 yrs avg experience; tools = Cursor Pro + Claude 3.5/3.7). Verbatim:
   - **Allowing AI tools *increased* completion time by 19%** (devs were slower). ✅
   - **The perception gap:** devs forecast AI would cut time ~24%, and *after* the study still
     estimated it had cut time ~20% — i.e. they were **wrong about their own speedup**. ✅
   - URLs: https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/ ;
     https://arxiv.org/abs/2507.09089 ; Willison's writeup
     https://simonwillison.net/2025/Jul/12/ai-open-source-productivity/
   - **Why this one matters most for Dylan:** "vibe engineering" rests on *experienced engineers go
     faster.* METR is the strongest evidence that's not automatic — it's *conditional on discipline and
     fit.* Conceding METR up front is exactly how you earn the room before claiming the disciplined
     version pays off. (Caveats to state fairly: early-2025 tools/models; small N; familiar-codebase
     task; later/agentic tooling may differ — but do NOT bury the headline.)

**TIER 2 — supporting / vivid (use as color, flag the softer sourcing):**
- **Incident proof — the Lovable / "vibe-coded app" data-leak wave.** **CVE-2025-48757**: missing
  Row-Level Security in Lovable-generated Supabase apps; a **May 2025 study found 170 of 1,645 sampled
  Lovable apps exposed PII** (~70% had RLS disabled); disclosed after **48 days** of exposed projects
  (Matt Palmer, reported Mar 21 2025). Broader sweeps: **RedAccess found ~380,000 vibe-coded apps**
  exposed across platforms, **~5,000 holding sensitive data** (VentureBeat security, 2026). ⚠️ Lovable
  disputed framing as "intentional behavior" (The Register, Apr 2026) — present as *contested incident*,
  not settled breach. URLs: https://thenextweb.com/news/lovable-vibe-coding-security-crisis-exposed ;
  https://www.superblocks.com/blog/lovable-vulnerabilities ;
  https://venturebeat.com/security/vibe-coded-apps-shadow-ai-s3-bucket-crisis-ciso-audit-framework ;
  https://www.theregister.com/2026/04/20/lovable_denies_data_leak/
- **The "91.5% of vibe-coded apps have a vulnerability" Q1-2026 figure** (SoftwareSeni, 200+ apps) and
  **Georgetown CSET "86% XSS across 5 LLMs."** ⚠️ Secondary/aggregator and a content-mill host for the
  91.5% — use the *Veracode 45%* as the hard number; cite these only as corroborating direction, never
  as the primary stat. https://www.softwareseni.com/91-5-percent-of-vibe-coded-apps-have-vulnerabilities-and-what-the-q1-2026-research-actually-shows/
- **Maintainability / "doesn't compose / tech debt":** the malleable-software literature (R-file)
  already says AI-generated personal software produces **"siloed applications"** that don't connect
  (Ink & Switch "food court," Appleton "disconnected legos") — the architectural version of the critique.

### 3d. The honest DEFENSE (so the contrast is fair, not a strawman)
- **Prototyping/throwaway speed is real:** "for an MVP or prototype, vibe coding is 5–10× cheaper …
  10×+ for prototyping and validation." ⚠️ (secondary; directionally consistent with a16z "disposable
  software"). The critique is about *production*, not *exploration* — concede vibe coding is *good at
  the thing it's for*.
- **Expertise amplification:** Willison's own claim (§1b) that skilled engineers get more from agents —
  and self-reported senior-dev speedups (51–81%, ⚠️ secondary) — is the pro-case. The honest synthesis:
  **the speedup is real but *conditional* on engineering discipline; the METR/Veracode data is what
  happens without it.** That conditional is the whole argument for the "engineering," not "coding," leg.

---

## 4. Does "vibe" actually shift build-vs-buy / SaaS? (Task 4)

**Verdict: yes, measurably and now — early innings, real data, governance is the brake. Not pure hype,
not a revolution-complete.**

**The hard datapoint (PRIMARY-ish survey):** **Retool, "The Build vs. Buy Shift: AI, Shadow IT, and the
SaaS Replacement Era," Feb 17 2026** (817 builders incl. Retool customers, surveyed late 2025):
- **"35% of teams have already replaced functionality of at least one SaaS tool."** ✅
- **"78% plan to build more custom tools in 2026."** ✅
- **"51% have built at least one working piece of software using AI at work."** ✅
- **"93% of builders are using LLMs to code, build, or automate at work."** ✅
- **"60% … have built something outside of IT oversight in the past year"** (shadow IT). ✅
- Among those shipping production software, **~49% say it saves 6+ hours/week**; **35% of orgs still
  have no AI productivity metrics.** ✅
- ⚠️ Vendor (Retool sells internal-tools tooling) → has incentive to show SaaS displacement; sample
  skews builders. Treat as *directional evidence of a real, sizable shift*, not a neutral census.
- URL: https://retool.com/blog/ai-build-vs-buy-report-2026

**Macro framing (already in R-file, cross-referenced not re-derived):**
- **Amodei (WSJ/Davos 2026):** the "amortize a piece of software across millions of users … may start
  to be false." ✅ (R-file) — the economic precondition for in-house displacing SaaS.
- **a16z:** "disposable software" (Aug 2025) + 2026 "SaaS is dead / Service-as-Software / software is
  eating *labor*" framing — the per-seat SaaS logic challenged because AI builds the long-tail tool
  cheaply. URLs: https://a16z.com/disposable-software/ ; a16z "Big Ideas 2026."
- **Counter-weight (state for honesty):** SVPG and the Retool report itself stress that *durable*
  advantage still needs governance, security, and ROI — and the security data (§3c) is exactly why
  "replace your SaaS by vibe-coding it" is reckless at production scale. **The shift is real for the
  long-tail/internal-tool/"good-enough" layer; the system-of-record core is stickier.** This mirrors
  Q-file's "class of work" discipline: vibe/AI-build wins the bespoke long tail, not the hard core.

---

## 5. Recommendation (Task 5): is "build, buy, or vibe" a credible, fresh, portable frame — and how?

**Short answer: use the triad as a *setup*, not as a coined term; and DON'T anchor on "vibe
engineering" as the portable phrase — graduate it to the discipline the field actually named.**

**Why (the honest read):**
- **Credible?** Yes — the triad is well-grounded (Retool data, Amodei, a16z, multiple "build/buy/vibe"
  pieces). You're on solid ground that a third option now exists.
- **Fresh?** **The triad itself is NOT fresh** (Appcues, Dauntless, Suravarapu, VentureBeat, SVPG all
  got there in 2025–26). Presenting "there's a third option now" as a reveal will read as late.
- **Portable?** "Build, buy, or vibe" is *catchy* and a great mnemonic — but **"vibe engineering"
  specifically is the wrong portable term for a 2026 senior-AIE room**, because (a) the field already
  rejected it in favor of **"agentic engineering"** (Karpathy + Willison's own migration), and (b) the
  "vibe" prefix is *the* thing that triggers the CTO-cringe — the opposite of detaching from the slop
  connotation. Coining "vibe engineering" on the AIE main stage in mid-2026 risks looking a beat behind
  the very audience you're addressing.

**How to phrase it honestly (the play that is both grounded AND current):**
1. **Open with the triad as the familiar on-ramp + the joke:** "Make-or-buy used to be build vs buy.
   Now there's a third box everyone's drawing — *build, buy, or vibe.*" (The room nods; the word lands
   the laugh and the wince.)
2. **Name the wince, concede it with data — disarm the derision honestly:** "And 'vibe' earned its
   reputation. Veracode: ~45% of AI-generated code fails security checks — and that number hasn't moved
   in two years even as the code got more *correct*. METR put experienced engineers in an RCT and they
   were *19% slower* with AI on their own repos — while *believing* they were ~20% faster." (Now you're
   the credible one, not the hype guy.)
3. **Graduate the third leg — and use Willison as the bridge, then hand to the term that won:** "So the
   serious version isn't vibe *coding*. Simon Willison tried to name it — 'vibe engineering,' October
   2025: *'seasoned professionals accelerate their work with LLMs while staying proudly and confidently
   accountable.'* He admitted the name was probably stupid — and the field agreed: by 2026 it settled on
   Karpathy's term, **agentic engineering** — *you're not writing the code 99% of the time, you're
   orchestrating agents and acting as oversight.*" (You've cited the most-trusted voice, conceded the
   naming honestly, and landed on the current term — all three read as *current*, not behind.)
4. **Hand to the harness (your throughline):** the disciplined third leg *is* the harness story — tests,
   review, planning, oversight = harness engineering (S-file; AIE Day-4 track). "The third box isn't a
   vibe. It's an engineer with a harness." That sentence is *yours*, it's portable, and it's honest.

**If Dylan insists on keeping "vibe" as the portable hook** (it is genuinely catchy and the triad
mnemonic is strong): the *defensible* way is to **use "vibe" as the deliberately-provocative label for
the whole spectrum and explicitly stage the graduation on-stage** — "build, buy, or vibe — and let me
tell you why *vibe* is the most misunderstood box." Make the reveal *"the third option grew up"* (vibe
coding → agentic engineering), so "vibe" is the hook you *subvert*, not the term you *defend*. That
keeps the portability of the triad while staying honest that the serious term is "agentic engineering."
**Do not put "vibe engineering" on a slide as the settled name for serious AI work — cite it as
Willison's 2025 proposal that pointed the way, not as the current standard.**

**One-line recommendation to Dylan:** *Keep "build, buy, or vibe" as the rhetorical frame and the
laugh; drop "vibe engineering" as the coined term. Cite Willison's "vibe engineering" (Oct 2025) as the
honest bridge, concede the Veracode-45% / METR-19% critique out loud, then graduate the third leg to the
term that actually won — Karpathy's "agentic engineering" — and reveal it's really the harness story.
That's grounded, current, and the only genuinely fresh move left in a crowded frame.*

---

## Sources

**"Vibe engineering" / "agentic engineering" (Task 1)**
- Simon Willison, "Vibe engineering," Oct 7 2025 — https://simonwillison.net/2025/Oct/7/vibe-engineering/ ; Substack mirror https://simonw.substack.com/p/vibe-engineering
- Simon Willison Mastodon (vibe coding/vibe engineering one-liners; ⚠️ JS-gated, captured via search) — https://fedi.simonwillison.net/@simon/115333498401581242 ; https://fedi.simonwillison.net/@simon/115333504085905431
- Simon Willison, "Agentic Engineering Patterns," Feb 23 2026 — https://simonwillison.net/2026/Feb/23/agentic-engineering-patterns/
- Andrej Karpathy, "agentic engineering" / "orchestrating agents … oversight" (~Feb 2 2026 anniversary thread; ⚠️ pin tweet URL) — reproduced e.g. https://addyosmani.com/blog/agentic-engineering/ ; https://www.turingcollege.com/blog/agentic-engineering-vs-vibe-coding
- The New Stack, "Vibe coding is passé" (Karpathy, ~Mar 2026) — https://thenewstack.io/vibe-coding-is-passe/ ; "From Vibe Coding to Vibe Engineering" — https://thenewstack.io/from-vibe-coding-to-vibe-engineering-its-time-to-stop-riffing-with-ai/
- Addy Osmani, "Agentic Engineering" (the "tell a CTO you're vibe engineering their payment system" line; ⚠️ pin) — https://addyosmani.com/blog/agentic-engineering/
- SerCe, "There is no Vibe Engineering," Mar 31 2025 (counter-take, predates Willison) — https://serce.me/posts/2025-03-31-there-is-no-vibe-engineering
- Continue, "From Vibe Engineering to Continuous AI" — https://blog.continue.dev/from-vibe-engineering-to-continuous-ai
- Lou Franco, "Vibe Coding vs. Vibe Engineering" — https://loufranco.com/blog/vibe-coding-vs-vibe-engineering

**"Build vs buy vs vibe" framing (Task 2)**
- Appcues, "Should You Build, Buy, or Vibe Code Your User Onboarding?" (Sara Detrik), Apr 10 2026 — https://www.appcues.com/blog/build-vs-buy-third-party-software
- Dauntless, "The New Founder Dilemma: Build vs. Buy vs. Vibe Code" — https://dauntless.beehiiv.com/p/build-vs-buy-vs-vibe-code
- Surya Suravarapu, "Build, Buy, or AI-Build" — https://blog.suryas.org/p/build-buy-or-ai-build
- VentureBeat, "Build vs buy is dead — AI just killed it" — https://venturebeat.com/technology/build-vs-buy-is-dead-ai-just-killed-it
- Joe Reis, "Eroding the Edges: (AI-Generated) Build vs. Buy…," Nov 8 2025 — https://joereis.substack.com/p/eroding-the-edges-ai-generated-build
- SVPG, "Build vs Buy in the Age of AI" — https://www.svpg.com/article-build-vs-buy-in-the-age-of-ai/
- AppDirect, "Build vs Buy … AI-enabled dev and vibe coding" — https://www.appdirect.com/blog/build-vs-buy-software-how-ai-enabled-software-development-and-vibe-coding-are-changing-the-game
- HatchWorks, "The Build vs Buy Framework in the Age of AI" — https://hatchworks.com/blog/gen-ai/build-vs-buy-framework/
- Product School, "Build vs Buy: Making Smarter Software Decisions in 2026" — https://productschool.com/blog/leadership/build-vs-buy
- Factua, "Vibe Coding and the Buy-vs-Build Debate" — https://factua.com/blog/vibe-coding-and-the-buy-vs-build-debate-a-practical-roi-framework-for-marketing-ops

**Vibe-coding critique with data (Task 3)**
- Veracode, "2025 GenAI Code Security Report" (45% fail; ~55% pass stuck 2 yrs) — https://www.veracode.com/blog/genai-code-security-report/ ; PDF https://www.veracode.com/wp-content/uploads/2025_GenAI_Code_Security_Report_Final.pdf ; Oct-2025 update https://www.veracode.com/blog/ai-code-security-october-update/ ; Spring-2026 update https://www.veracode.com/blog/spring-2026-genai-code-security/
- METR, "Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity," Jul 2025 (19% slower RCT) — https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/ ; arXiv https://arxiv.org/abs/2507.09089 ; Willison writeup https://simonwillison.net/2025/Jul/12/ai-open-source-productivity/
- Karpathy "vibe coding" original tweet, Feb 2 2025 (verbatim in R-file) — https://x.com/karpathy/status/1886192184808149383
- Lovable / CVE-2025-48757 incident — https://thenextweb.com/news/lovable-vibe-coding-security-crisis-exposed ; https://www.superblocks.com/blog/lovable-vulnerabilities ; https://www.theregister.com/2026/04/20/lovable_denies_data_leak/
- VentureBeat security, "vibe-coded apps … S3 bucket crisis" (~380k apps, ~5k sensitive) — https://venturebeat.com/security/vibe-coded-apps-shadow-ai-s3-bucket-crisis-ciso-audit-framework
- SoftwareSeni, "91.5% of vibe-coded apps have vulnerabilities" (⚠️ aggregator/mill — corroboration only) — https://www.softwareseni.com/91-5-percent-of-vibe-coded-apps-have-vulnerabilities-and-what-the-q1-2026-research-actually-shows/
- Vibe coding, Wikipedia (provenance/standing) — https://en.wikipedia.org/wiki/Vibe_coding

**Does "vibe" shift make-or-buy / SaaS (Task 4)**
- Retool, "The Build vs. Buy Shift: AI, Shadow IT, and the SaaS Replacement Era," Feb 17 2026 (817 builders; 35%/78%/51%/93%) — https://retool.com/blog/ai-build-vs-buy-report-2026
- a16z, "Disposable Software," Aug 25 2025 — https://a16z.com/disposable-software/
- a16z, "Big Ideas 2026: Part 2" — https://a16z.com/newsletter/big-ideas-2026-part-2/
- (cross-ref R-file) Amodei WSJ/Davos 2026 "amortize across millions … may be false"

**Confidence flags:** ✅ verbatim-confirmed = Willison "I propose we call this vibe engineering" + "Is
this a stupid name? Yeah, probably." + the seasoned-professionals definition + practices list (Oct 7
2025 post, read via fetch); Veracode 45% / "~55% stuck two years"; METR 19% slower + perception gap
(arXiv + METR blog); Retool 35%/78%/51%/93% (report fetch); Karpathy vibe-coding original (R-file).
⚠️ needing a primary pin before stage use: Karpathy "agentic engineering" exact tweet URL/date and the
"vibe coding is passé" date (Mar 2026 per secondary); Osmani "CTO … concern on their face" (pin to his
post); the Mastodon one-liners (JS-gated — captured via search snippet, not the rendered page); the
exact dates on Dauntless/Suravarapu/VentureBeat/SVPG; the 91.5% and Lovable counts (aggregator/contested
— Veracode 45% and CVE-2025-48757 are the defensible hard facts). Nothing here was fabricated; secondary
syntheses are marked.
