# L — Talk Craft Playbook: "The Frontier Is Coming Home"
### AI Engineer World's Fair · Dylan Couzon · ~18–25 min main stage

---

## 1. Talk Dissections: Celebrated AIE & Adjacent Talks

### 1.1 Simon Willison — "Open Challenges for AI Engineering" (AIE 2024)
**Source:** https://simonwillison.net/2024/Jun/27/ai-worlds-fair/
**Reception:** One of the most-discussed keynotes of the conference; closing call-to-action quoted across post-conference writeups.

**Opening (first 60 sec):** Self-deprecating context-setting — "OpenAI pulled out of their slot and I was invited to put together a 20-minute talk with just under 24 hours notice." This disarms the audience, lowers the stakes, and ironically makes the talk feel more authentic. He immediately frames it as a sequel to his prior year's talk, giving returning attendees continuity.

**Structural arc (7 beats):**
1. Breaking the GPT-4 barrier / competitive landscape
2. Evaluating by vibes, not benchmarks
3. Free access paradox (power is free, usability lags)
4. The PDF problem (concrete failure)
5. Trust crises
6. Prompt injection / security
7. Responsibility → call to action

**Slides:** Mostly images and scatter plots with minimal text. Key visual: performance-vs-cost chart with three model clusters. Animations show evolution from March to present, making the pace of change viscerally felt.

**Demo:** Live recreation of a visualization using Claude 3.5 Sonnet in real-time. Meta-demo: the tool he's discussing *is* the tool he uses onstage. Powerful credibility move.

**One idea:** "Models are now competitive, free, and dangerous — and you, the engineer, are accountable for what ships."

**Close:** "It's on us to establish patterns for how to use this stuff responsibly, and help everyone else get on board." — Direct, engineer-to-engineer, no hedging.

**Craft patterns to steal:**
- Open with a constraint or confession, not a credential
- Use a scatter plot with time-evolution to show pace of change
- The "meta-demo" (use your subject as your tool) proves the thesis viscerally
- Close with a responsibility call that positions the audience as protagonists, not spectators

---

### 1.2 Simon Willison — "The Last Six Months in LLMs, Illustrated by Pelicans on Bicycles" (AIE 2025)
**Sources:** https://simonwillison.net/2025/Jun/6/six-months-in-llms/ · https://www.latent.space/p/aiewf-2025-keynotes
**Reception:** Won the inaugural Best Speaker award at AIE 2025. Called "best-of-conference" by multiple independent reviewers.

**Opening (first 60 sec):** "I originally pitched this as 'the last year in LLMs.' That was foolish." — Two sentences that signal both intellectual honesty and the pace of the field. He immediately establishes the scope problem as a feature, not a bug. Then: "I counted over 30 significant models in just six months."

**Structural arc:**
1. The evaluation problem (benchmarks don't help me)
2. Introducing the benchmark ("started as a joke")
3. Chronological review: December 2024 → May 2025, model by model
4. 560 head-to-head Elo comparisons — the data payload
5. Shift to risks: bugs, sycophancy, the "Lethal Trifecta"
6. Closing loop: the benchmark itself is now at risk of contamination

**Slides:** Creative infographics — pelican-on-bicycle images as visual progress markers. Humor anchors. No dense text. Visuals carry emotional beats; Willison carries information verbally.

**Demo approach:** None live. The "demo" is the pelican benchmark itself — a repeatable, visual, absurdist evaluation that he ran before the talk and presents results. Reproducible by anyone. This is safer than live demos and arguably more credible: "here's what I found, here's how to do it yourself."

**One idea:** "Build your own evals. Leaderboards don't capture your use case. I ran mine on a MacBook for 18 cents."

**Pelican as rhetorical device:**
- Unreasonably difficult (geometric + anatomical complexity) → tests reasoning, not recall
- Produces SVG (visual output = immediate audience comprehension, no reading required)
- Absurdist premise → humor disarms; engineers laugh, then realize it's scientifically sound
- Scalable, cheap, reproducible → democratizes the methodology
- Visual progress over time → the series of pelican images *is* the chart

**Close:** "They're on to me. I'm going to have to switch to something else." — Self-aware, funny, and signals that the methodology matters more than the specific test. Then: tool links for the audience to replicate. Ends with empowerment, not awe.

**Craft patterns to steal:**
- Use an absurdist but rigorous proxy metric to evaluate your central claim
- Show the series, not just the result — time-evolution of the visual makes progress undeniable
- "That was foolish" — admitting a prior wrong in your opening earns trust faster than a credential
- End with tools/links that empower replication, not admiration
- The audience-as-protagonist close ("you can do this too") outperforms the oracle close ("here's what I know")

---

### 1.3 Andrej Karpathy — "Software Is Changing (Again)" (YC AI Startup School, 2025; widely referenced at AIE)
**Sources:** https://singjupost.com/andrej-karpathy-software-is-changing-again/ · https://news.ycombinator.com/item?id=44311509
**Reception:** Marked as "favorite talk" by multiple HN commenters and AIE attendees; also received significant criticism for meandering structure — a useful negative case.

**Opening (first 60 sec):** Casual warmth — "Wow, a lot of people here. Hello." Then immediate relevance hook: "You're entering the industry at an extremely unique and interesting time." Thesis in sentence three: "Software is changing again." No throat-clearing, no "I'm honored to be here."

**Structural arc:**
1. Three software paradigms (1.0, 2.0, 3.0) — framework establishment
2. LLMs as operating systems, not utilities
3. Psychology of LLM capabilities and deficits
4. Partial autonomy products (the "autonomy slider")
5. Future: agent infrastructure

**Slides:** Minimal and conceptual — GitHub map visualization, OS diagrams. Slides as visual anchors, not information vehicles. Karpathy carries the content verbally.

**Demo:** No live demos. Personal anecdotes instead: MenuGen app, vibe coding experiments, the 2013 Waymo ride. Describes outputs rather than showing live execution. Transportable and narrative-driven.

**One idea:** "Everyone is now a programmer." Natural language as the new programming interface.

**Rhetorical moves:**
- "Iron Man suit" analogy for AI assistance — concrete metaphor for abstract capability
- "It's the decade of agents" (then immediately correcting hype) — positions speaker as calibrated, not captured by marketing
- "This is software. Let's be serious here." — signals anti-hype credibility

**Close:** Returns to Iron Man analogy: "We're going to take the slider from left to right, and it's going to be very interesting to see what that looks like." Collaborative optimism, invitation to build together.

**Critical failures (per HN commenters):**
- "A lot of meandering and mundane analogies that don't work very well or explain much"
- Unclear throughline: reviewers couldn't agree on the central argument
- Missing the solid connective thread between sections

**Lesson:** Even the most credible speaker in the room loses an AI engineer audience if the thesis isn't stated clearly and the through-line breaks down. The "Software 3.0" frame is memorable; the connecting argument was not. For our talk: state the spine in sentence 5, and every beat should answer "yes, and here's why that's true."

---

### 1.4 OpenAI GPT-4o Demo Keynote (AIE 2024 Closing)
**Source:** https://medium.com/99p-labs/reflections-on-the-2024-ai-engineering-worlds-fair-d93eee7239f5
**Reception:** Generated most buzz of the conference; most-shared clips from the event.

**Opening:** No slides. The demo *is* the opening.

**Structure:** Pure demo arc — two live interactions, no framework slides. Each demo escalates capability: (1) infer conference location from a hand-drawn Golden Gate Bridge sketch, (2) read and summarize a random book page.

**Slide use:** None. The screen is the demo environment.

**One idea:** Multimodal reasoning is here, and it's real-time.

**Close:** The demos speak for themselves. No summary slide.

**Craft patterns to steal:**
- If your demo is strong enough, it *is* the argument — don't over-explain it
- Escalating demo complexity (inference → reading) creates a sense of deepening capability
- "Show, then explain" beats "explain, then show" for technical audiences
- **Warning:** This structure only works if the demo is genuinely impressive. If it struggles, there's no narrative safety net.

---

## 2. Structural Lessons from Outside AIE

### 2.1 The Jobs Reveal Structure
**Sources:** https://www.inc.com/bill-murphy-jr/how-emotionally-intelligent-minds-like-steve-jobs-use-rule-of-3-to-become-exceptionally-persuasive.html · https://zurb.com/blog/how-steve-jobs-harnessed-the-rule-of-thir

**Core moves:**
1. **Name the enemy first.** Before any product, Jobs named the problem — what existing solutions got wrong. "The most advanced phones out there are not so smart." This makes the solution feel inevitable.
2. **Rule of three as false simplicity.** The iPhone reveal: "An iPod, a phone, and an internet communicator." — then reveals they're all one device. Three items makes the list feel complete; the collapse into one makes it feel transformative.
3. **One More Thing.** A planted surprise that rewards attention. Works because the audience expects it — builds a participation ritual. For a single-talk format, the equivalent is a "but there's a twist" beat after the main argument lands.
4. **The emotional arc:** problem (need) → technology (hope) → revelation (satisfaction). Each section ends with a completion before the next begins.

**Applicability for 18-min talk:** Use the enemy-first open. Name the wrong assumption that currently governs the field. Then demolish it with your data. The "One More Thing" equivalent for our talk: after the main argument (frontier is coming home), reveal the implication most haven't connected yet.

---

### 2.2 Jensen Huang / GTC Keynote Structure
**Source:** https://cardboard-spaceship.com/blog/nvidia-gtc-2026-keynote/

**Key moves:**
- Opens with demand proof, not product: "$1 trillion in purchase orders through 2027" — before revealing anything. Stakes established before the argument.
- Three-audience layering in one talk (developers, enterprise, investors) — each announcement carries multiple meanings simultaneously.
- No teleprompter, no script. Conversational credibility over polish.
- "Portable phrases": coins terms designed to travel — "tokens are the new commodity." These become the journalist's lede and the Twitter quote. For us: the talk needs one coinable phrase.
- Closes with multi-generation roadmap, not Q1 results. Ends at the largest possible time horizon.

**Lesson:** The most memorable part of a Huang keynote is the phrase that survives the next 48 hours on social media. Design one sentence that works as a standalone tweet.

---

### 2.3 Hans Rosling / TED Single-Visual Structure
**Sources:** https://sixminutes.dlugan.com/six-simple-techniques-for-presenting-data-hans-rosling-ted-2006/ · https://www.ted.com/talks/hans_rosling_the_best_stats_you_ve_ever_seen

**What makes a single chart anchor a talk:**
1. **Explain the axes before the data.** Audience needs to know how to read the chart before you reveal the point. Don't explain and point simultaneously.
2. **Reveal, then animate.** Static chart first → audience absorbs structure. Then animate / reveal the surprise. The "before" state makes the "after" state legible.
3. **Physicalize.** Rosling literally walked toward the chart, pointed, moved his body. For our "lag chart": stand to the side of it, reference it throughout, let it stay on screen longer than feels comfortable. The chart is a character, not a slide.
4. **The chart makes the argument the speaker can't make alone.** Saying "there's a lag" is abstract. Showing a chart where the capability line goes up-and-right while the tooling/deployment line flatlines is visceral. The gap becomes a visual object.
5. **Return to it.** Rosling's chart appeared at multiple moments in the talk. Repetition transforms a slide into a landmark.

**For "The Lag" chart:** Put it up at minute 4–5. Name every axis out loud. Let silence happen while the audience reads it. Return to it at the turn (minute 10–12) to show what the gap means for tooling. Reference it in the close as the thing that's now closing.

---

## 3. The "One Chart / One Number" Pattern

**The mechanics of a visual anchor:**

A chart works as a full-talk anchor when it satisfies all four conditions:
1. **Falsifiable:** The audience can dispute it — which means they engage with it rather than absorb it passively.
2. **Surprising:** It should show something the audience didn't expect or hadn't seen named. If they already know it, it's a recap, not an argument.
3. **Returning:** Referenced at the open, the middle turn, and the close. Three touchpoints make it a structure, not a slide.
4. **Self-explanatory at distance:** It must be legible from the back of a 500-person room. If it requires reading, it fails.

**The "lag" chart for this talk:**

The gap between model capability improvement curves (steep) and local deployment / tooling readiness (flat-then-rising) is the visual thesis of the talk. It should:
- Open with the capability line alone (slide 3–4): "This is what happened."
- Introduce the tooling line (slide 5): "This is what hasn't."
- Return at beat 3 (hardware reality): "The hardware curve just crossed over."
- Return at close: "The gap is closing. Here's what that means for you."

The chart doesn't need to be beautiful — it needs to be *right*. Willison's pelican images worked because they were obviously, objectively comparable. Our lag chart works if the data is real and the axes are honest.

---

## 4. Opener and Closer Bank

### 4.1 Opening Devices (for vendor-pitch-averse senior AI engineers)

**Device 1: The Anomaly**
Show something that shouldn't be possible according to conventional wisdom — then let the silence do the work before explaining. *Example: Show a screenshot of llama.cpp running on a MacBook Air with quantized Llama 3 inference at 30 tok/sec. "This is six months ago. This is now." Then go to the lag chart.*
- Works because engineers trust empirical evidence over claims.

**Device 2: The Confession**
Admit something that most vendors won't say. *Example: "I spent the last year helping customers do RAG on frontier models. Some of those customers are now telling me they're moving workloads local. Not all of them — but the ones I'd have bet against."*
- Works because it's the opposite of a pitch. Immediately signals you're not here to sell.

**Device 3: The Contrarian Number**
Lead with a stat that disrupts the dominant narrative. *Example: "In Q1 2025, the number of ollama pulls grew faster than Hugging Face model downloads. Nobody covered it."*
- Works because engineers distrust the consensus; a counter-datum is more interesting than confirmation.

**Device 4: The Specific Prediction That Didn't Come True**
Open by referencing a named claim from 12-18 months ago that was wrong in a revealing direction. *Example: "In 2023, the consensus was that local models would always be 2 years behind frontier. Here's what actually happened."*
- Works because it names the frame you're about to break without setting up a strawman.

**Device 5: The Technical Anomaly in the Room**
Reference something specific to this conference or this audience. *Example: "I ran this talk's demo on my laptop on the flight here. Offline. No API. I want to show you what that looks like."*
- Works because it makes the claim immediate and verifiable — not "someday," but right now, in front of them.

**Recommended for this talk:** Device 5 (Technical Anomaly, conference-specific) combined with Device 3 (Contrarian Number). Open with the live/offline demo or a screenshot of it, then immediately anchor to the lag chart. Total opening sequence: ~90 seconds.

---

### 4.2 Closing Devices

**Device 1: The Protagonist Handoff**
Reframe the audience as the agents of the thesis. *Willison: "It's on us to establish patterns."* For our talk: "The frontier moving home doesn't just change what's possible. It changes whose job it is to build it. That's you."
- Works because it ends with energy directed outward, not inward.

**Device 2: The Specific Prediction**
State one concrete, falsifiable prediction with a timeframe. *Example: "By AIE 2026, half the people in this room will have a model running locally in at least one production system. The other half will be explaining why they didn't."*
- Works because engineers respect precision. A hedged vision statement is forgettable; a bet is memorable.

**Device 3: The Callback Close**
Return to the opening image/phrase/chart and show how it looks now that the argument has been made. *Example: Return to the lag chart — "This is where we started. Here's the gap. And here's the line that just crossed it."*
- Works because it gives the audience a sense of arrival — they've traveled somewhere.

**Device 4: The Small Concrete Action**
End with one thing they can do this week. Not a vision — a command. *Example: "Pull Qwen3-8B tonight. Run it on your machine. Take 20 minutes. You'll never think about latency the same way."*
- Works for engineers because it converts inspiration into motion immediately.

**Device 5: The Honest Admission**
Close by acknowledging what you don't know. *Example: "I don't know which local model wins. I don't know if this replaces cloud for most workloads. What I do know is that the question has changed — and that's what matters."*
- Works because it closes the credibility loop opened by a confessional opening.

**Recommended for this talk:** Device 3 (Callback Close, return to lag chart) + Device 4 (Small Concrete Action). Sequence: return to the chart → show the gap closing → give them one command to verify it themselves tonight.

---

## 5. Demo Craft

### 5.1 Live vs Pre-Recorded: The Framework

**Live demo advantages:**
- Creates authentic trust: audience knows it's real, flaws and all
- Memorable moments when it works: the OpenAI GPT-4o Golden Gate Bridge demo was the most-shared clip from AIE 2024
- Signals genuine confidence in the product/capability

**Pre-recorded demo advantages:**
- Never fails
- Allows narrative editing — cut the 40-second wait, keep the reveal
- Reproducible across any venue, wifi, or hardware
- Documented: can be released as YouTube/artifact after the talk

**The professional hybrid ("Cooking Show" approach):**
- Pre-record the "setup" phase (pulling model, loading memory context, showing the stack)
- Go live for the output / interaction phase
- This eliminates the boring parts (typing commands, waiting for downloads) while preserving the authenticity of the result

**The "backup recorded" rule:** Always have a polished 60-second screen recording of the exact demo flow. If anything breaks, switch to it without apology. The switch should be scripted: "Let me show you this with a recording I did last night — same stack, same model." Rehearse the pivot, not just the demo.

---

### 5.2 De-Risking Checklist for the Local Model Demo

**The demo scenario:** 60-second "local model + on-device memory" demo — Qwen3/Llama-3 via ollama + a memory layer running fully offline.

**Pre-talk (72 hours before):**
- [ ] Lock the demo environment — no OS updates, no package updates, no Xcode prompts
- [ ] Run the demo 10 times end-to-end on the exact laptop you'll use onstage
- [ ] Measure cold-start time; if >15 seconds, pre-warm the model before walking out
- [ ] Record a clean 90-second screen recording of the full demo flow as backup
- [ ] Test at the venue's display resolution — font sizes that work on your screen may be illegible on stage
- [ ] Disable all notifications (Focus mode, Slack, email, calendar)

**Pre-talk (day of):**
- [ ] Pre-warm: model should already be loaded in memory when you take the stage
- [ ] Have a second identical demo prompt ready if the first response is bad
- [ ] Disable wifi — this is a local demo; being offline is a *feature*, not a risk. Announce it.
- [ ] Font size: terminal/IDE at minimum 20pt for a main stage display
- [ ] Have the screen recording on a USB stick and loaded in a separate browser tab

**Onstage:**
- [ ] Announce the context explicitly: "I'm going to disconnect from wifi right now." (audience watches you do it — that's the demo premise)
- [ ] Name the model and hardware: "Qwen3-8B, quantized, running on my M4 Pro, no API call"
- [ ] Narrate what you're typing and why — don't go silent during input
- [ ] If a response is bad, name it: "That one wasn't great — let me try a better prompt" (engineers respect iteration, not magic)
- [ ] If it catastrophically fails, pivot to recording: "Let me show you the version I ran this morning." No apology. Just move.

**For this specific demo — strong recommendation: pre-recorded with live pivot option.** The *premise* of the demo (offline, local, on-device) is the argument, not the real-time output quality. A polished recording that shows exactly what you claim — inference on-device, no network call, with memory retrieval — proves the point more cleanly than a live run that might produce a mediocre response or a 45-second first-token latency. **The exception:** if you can guarantee sub-3-second first token and consistently good output on the exact model you'll demo — go live. That moment of authenticity pays off. If you can't guarantee it, pre-record it and announce it proudly: "I recorded this yesterday on this laptop on a plane, no wifi."

---

## 6. Pacing Budget for ~18 Minutes

### 6.1 Words and Slides

| Format | Rate | Total |
|--------|------|-------|
| Conversational technical pace | 120–130 wpm | ~2,160–2,340 words for 18 min |
| With pauses, demo, chart silences | effective ~100 wpm | ~1,800 words for 18 min |
| Slide count | 1–2 min/slide | 12–18 slides for 18 min |

**Recommended:** ~1,900 words in script, 15 slides, with 3–4 minutes of non-slide time (demo, chart silences, pauses for audience reaction).

### 6.2 Energy Beat Map (18 minutes)

```
0:00–0:90  HOOK          Device 5 or Device 3 opener. High energy. Fast.
           (1–2 slides)  Name the anomaly or contrarian number. No credentials.

1:30–4:00  CONTEXT       The lag chart introduced. Slow down. Let them read it.
           (2–3 slides)  "Here's what happened. Here's what didn't."
                         Energy: steady, credible, not urgent.

4:00–7:00  BEAT 1        Hardware reality: the capability curve just crossed the
           (3 slides)    tooling curve. Specific evidence. Numbers. No hedging.
                         Energy: building.

7:00–10:00 BEAT 2        What "local" actually means now. Not 2021 local.
           (2–3 slides)  Show the stack. Name the models. Be specific.
                         Energy: informational, but pace quickens.

10:00–12:30 BEAT 3       Demo (live or recorded). Silence OK here — let it breathe.
            (1 slide or  Name every component. Disconnect from wifi live.
            screencast)  Energy: peak attention. Don't narrate over the output.

12:30–15:00 BEAT 4       Implications: privacy, latency, cost, control. The 3
            (2–3 slides) things this changes for how they build.
                         Energy: decisive. This is the "so what."

15:00–16:30 TURN         Return to the lag chart. "Here's where the line crossed."
            (1 slide)    The visual callback. Let it sit for 3 seconds.
                         Energy: quiet, conclusive.

16:30–18:00 CLOSE        Protagonist handoff + single concrete action.
            (1 slide)    "Pull X tonight. 20 minutes. You'll see it."
                         Energy: direct, forward-facing, no summary.
```

### 6.3 Where Most Talks Lose the Room

- **Minutes 6–9:** The "information dump" zone. This is where Karpathy's critics lost the thread. Every sentence in this window should connect back to the thesis.
- **After the demo:** Dead air while navigating back to slides. Pre-plan the transition. Have the next slide ready before the demo ends.
- **The close:** Too many talks add a summary slide. Don't. The audience already heard the talk. End on the protagonist handoff or the concrete action — not "in summary."

---

## 7. Pattern Library: Repeatable Craft Rules

### From AIE talks specifically:

**Pattern: The Calibration Signal**
The best-received AIE talks open by naming something they got wrong, or narrowing scope because reality moved faster. Willison: "That was foolish" (2025). This earns trust with an audience that runs its own evals and knows when speakers are inflating claims.
*Apply: open by narrowing — "I'm not going to tell you local AI will replace cloud. I'm going to show you one specific thing that changed."*

**Pattern: The Reproducible Benchmark**
The pelican test worked because anyone could run it. AIE audiences are builders — they distrust demos they can't replicate and trust demos that come with methodology.
*Apply: show the specific command, model name, hardware. Don't abstract the demo — make it copyable.*

**Pattern: Humor as Credibility Proxy**
Across all celebrated AIE talks, humor correlated with credibility, not casualness. Willison, Brockman, Guo — all were funny. The crowd's laughter signaled they trusted the speaker enough to relax.
*Apply: one deliberate humor beat per major section. Not a joke — an absurd-but-true observation. "The model hallucinated my own blog post. At least it cited a real URL."*

**Pattern: The Thesis in Sentence 5**
Karpathy's most-criticized flaw: the thesis was diffuse. Willison's strength: the problem is stated in the first 90 seconds. For a vendor-pitch-averse audience, knowing where you're going signals you're not going to waste their time.
*Apply: by minute 2, the audience should be able to state your thesis back to you in one sentence.*

**Pattern: Specificity as Anti-Hype Signal**
"Local AI is ready" is marketing. "Qwen3-8B at Q4_K_M quantization on an M4 Pro hits 45 tokens/second cold" is a talk. AIE audiences filter on specificity.
*Apply: every claim needs a number, a model name, or a specific scenario. No unanchored adjectives ("fast," "capable," "impressive").*

**Pattern: The Portable Phrase**
Huang's "tokens are the new commodity." Karpathy's "everyone is now a programmer." These phrases leave the room and circulate for weeks. The talk is forgotten; the phrase survives.
*Apply: design one sentence that works standalone as a tweet. Candidate for ours: "The frontier is coming home — and when it arrives, you own it."*

---

## 8. Source Index

| Source | URL |
|--------|-----|
| Willison AIE 2024 talk writeup | https://simonwillison.net/2024/Jun/27/ai-worlds-fair/ |
| Willison AIE 2025 annotated transcript | https://simonwillison.net/2025/Jun/6/six-months-in-llms/ |
| Latent Space AIE 2025 keynote recap | https://www.latent.space/p/aiewf-2025-keynotes |
| 99P Labs AIE 2024 reflection | https://medium.com/99p-labs/reflections-on-the-2024-ai-engineering-worlds-fair-d93eee7239f5 |
| cto4.ai AIE 2025 day 1 highlights | https://cto4.ai/p/aiewf2025-my-day-1-highlights/ |
| Best AI Events AIE 2025 summary | https://www.bestaievents.com/blog/ai-engineer-worlds-fair-2025-a-comprehensive-summary |
| EvoAI Labs AIE 2025 keynotes | https://evoailabs.medium.com/ai-engineer-worlds-fair-2025-key-notes-857984b9f71d |
| Karpathy "Software Is Changing" transcript | https://singjupost.com/andrej-karpathy-software-is-changing-again/ |
| Karpathy HN discussion | https://news.ycombinator.com/item?id=44311509 |
| NVIDIA GTC 2026 keynote production analysis | https://cardboard-spaceship.com/blog/nvidia-gtc-2026-keynote/ |
| HN: Pre-record your demos thread | https://news.ycombinator.com/item?id=45435720 |
| DEV.to: Live vs recorded demos | https://dev.to/techielass/recorded-or-live-demos-during-presentations-1501 |
| Worktank: Demo Gods | https://worktankglobal.com/blog-post/may-the-demo-gods-be-with-you/ |
| Carmine Gallo / Jobs Rule of Three (Inc) | https://www.inc.com/bill-murphy-jr/how-emotionally-intelligent-minds-like-steve-jobs-use-rule-of-3-to-become-exceptionally-persuasive.html |
| ZURB: Jobs Rule of Thirds | https://zurb.com/blog/how-steve-jobs-harnessed-the-rule-of-thir |
| Hans Rosling / TED data presentation | https://sixminutes.dlugan.com/six-simple-techniques-for-presenting-data-hans-rosling-ted-2006/ |
| VirtualSpeech: words per minute | https://virtualspeech.com/blog/average-speaking-rate-words-per-minute |
| Phoenix Outcomes AIE 2024 day 2 | https://www.phoenixoutcomes.com/news-and-insights/reflections-from-day-2-at-the-ai-engineer-worlds-fair |
