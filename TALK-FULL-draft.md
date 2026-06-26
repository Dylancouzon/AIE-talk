# The Frontier Is Coming Home — full assembled script (~17 min)

**Main-stage talk, AI Engineer World's Fair.** Canonical spoken narration for the ~18-minute slot.
Register: grounded, understated, specific, not hypey. `[brackets]` = stage action. Every claim
traces to `research/00-claims-ledger.md`. Decision history and the research index live in `README.md`.

---

## ACT I — "It already happened" (~6 min)

"In 2022, passing 60% on MMLU, a broad college-level test, meant a model that ran in a data center. The famous one was PaLM: five hundred and forty billion parameters."

"Two years later, a model small enough to run on your phone passed the same bar, with three point eight billion. Same capability. A data center to your pocket, in two years."

"That's the frontier coming home. I work at Qdrant, a vector search engine."

"Here's the direction. Every capability shows up first at the frontier, in a data center someone spent nine figures on. Then, on a delay, it shows up in something you can download and run yourself. That gap is the whole story of this talk. I call it the lag.

In 2022 the lag was about two years. By 2024 it was about seven months. And Epoch measured the hardware end of it: a graphics card that costs under twenty-five hundred dollars now runs the frontier of six-to-twelve months ago."

"What does that feel like in practice? Last year's frontier runs on a maxed-out MacBook, right now. The thing that needed a cluster to train now lives on a machine you already own, and it outputs tokens faster than you can read them"

[Gesture at the laptop.] "On this one."

"And it's not only that the models got smaller. The open ecosystem caught up to the closed labs."

"Epoch tracks the gap between the best closed models and the best open-weight ones. A year ago that gap was measured in years. Today it's about four months. The best open-weight model in the world has a different name every few months. Right now it's GLM 5.2. It shipped this month, it's MIT licensed, and you can download it for free."

"And it happened fast, and it happened cheap. Eighteen months ago a lab called DeepSeek trained a GPT-4-class model for about six million dollars in compute, a fraction of what the big labs spent, and gave the weights away. Then they followed it with a reasoning model that went toe to toe with OpenAI's best. When the market did the math, Nvidia lost six hundred billion dollars in a single day. The largest one-day loss in the history of the stock market.

And the part that outlasts the market panic: they published how. OpenAI hid how o1 reasons, so no one could learn from it. DeepSeek gave the whole recipe away. That's the pattern with open models: the frontier's best ideas don't stay locked in a lab. They get out, they get reproduced, and they get small enough to come home."

"I want to be careful, because there are two sentences here and people blur them. 'Open models caught the frontier': true. 'They run on your laptop': not true. GLM 5.2 is seven hundred and forty-four billion parameters. That's a server, not a backpack."

"What connects the two is mixture-of-experts. Llama 4 Maverick is four hundred billion parameters total, but it only fires seventeen billion of them for any given word. That's the trick that lets a four-hundred-billion-parameter model fit on a thirty-six-hundred-dollar Mac.

So: open caught the frontier. Your hardware caught last year's frontier. Same sparse-MoE engine. Not the same sentence."

"So here's where we actually are. This isn't a forecast. It's a receipt. The frontier already moved into your house. It runs on a machine you own, in real time.

The interesting question isn't whether this is happening. It's where it goes next. And it's going somewhere most people aren't looking."

---

## ACT II — "It doesn't stop at running" (~6 min)

"I told you it was going somewhere most people aren't looking. Here it is."

"Dario Amodei keeps coming back to one idea: software is about to get cheap, maybe essentially free. The premise that you build it once and amortize it across millions of users may stop being true. So you stop reaching for the app built for a million people, and you build the one built for exactly you. Robin Sloan calls it home-cooked software. It's a real movement, and cheap models just put it in reach of everyone in this room."

"But there's a catch the movement is honest about. These models hand you a pile of parts and no idea how to connect them. Everyone can suddenly make a piece; nobody can wire them together. That wiring has a name now. It's a harness."

"And the surprising part: the harness is where the competition actually is now. Not the model. A team at HumanLayer ran the exact same model, Opus 4.6, through two different harnesses. In one it ranked thirty-third. In the other, fifth. Same brain. Different hands. The fight you actually feel as a developer isn't GPT-5.5 versus Opus 4.8. It's Codex versus Claude Code."

"There's one problem, and it compounds. People don't really prompt these agents anymore. The engineer who built Claude Code at Anthropic doesn't. His words: 'My job is to write loops.' You set a loop running and the agent goes on its own for hours, reading, editing, testing, retrying, burning tokens the whole time. A single agentic task already burns about a thousand times the tokens of a chat message. So the meter runs hot. One developer instrumented his own Claude Code usage. He was consuming fourteen hundred dollars of inference in a month. His worst month, over five thousand. On a two-hundred-dollar plan. And Cursor's own numbers put their heaviest users in the same range."

"That gap is a subsidy. Someone else is eating the difference, and they've started to stop. Anthropic put weekly limits on Claude Code. GitHub Copilot just dropped its unlimited tier and pulled its most expensive model off the cheaper plan, because, in their words, the limits required to keep it sustainable would make it worse to use. The all-you-can-eat era is closing. And a subsidy always ends for the heaviest users first. The exact people who'd gain the most from what comes next."

"Before I tell you to move it onto your own machine, let me be precise, because this room will check me. Local isn't smarter. At the frontier it's not, and its tool-calling is still less reliable. It's also not the only way to reach your private tools; a cloud model in the same harness can. So the edge isn't 'better.' It's the loop: when the work is constant, and private, and yours, the meter is the thing holding you back."

"So put the model on your own machine. The meter disappears. The marginal cost of that loop drops to your electricity bill. Now you can let it run: all night, every retry, across every tool you own, including the ones you'd never pipe to someone else's API."

"And the harness is something you can own too. OpenClaw beat React's ten-year star record on GitHub in two months. It's a run-it-yourself assistant that lives on your machine. It points at any model you give it, including a local one. A harness you own, on a model you own, with no meter."

"And it isn't only the price you don't control. It's whether you have the model at all.

When you build on a cloud model, you're renting access to something that can change or disappear on someone else's schedule. That's not a worst case. It's in the documentation. Anthropic's own deprecation page says it in six words: requests to retired models will fail. Opus 4, the model some of you shipped products on, was retired this year. OpenAI retired GPT-4o the same way. You migrate on their calendar, not yours.

And sometimes it isn't even the company's call. Recently, Anthropic released its most capable model yet, Fable 5, and put it in front of all its users. Three days later the U.S. government ordered it switched off. For everyone. Anthropic didn't want to. That didn't matter. A model people were building on through Tuesday was gone by Friday, and nobody in this room had a vote.

And then the interesting part. Within days, people had rebuilt much of what made that model useful. Not by getting it back, but by pointing a harness they owned at open models nobody can pull. The model was a part they swapped. The harness was the part they kept. You can switch off a model. You can't switch off everyone who's already learned to rebuild it.

So set that next to the meter. You can't be repriced on compute you own. And no one can retire a model you've already downloaded. No one can switch off the weights on your disk. That's the other half of ownership."

"So look at what that one machine is now. It runs a model that was the frontier a year ago. It sits in the middle of everything you own, wiring your software together, for free, all the time, and yours to keep. It's the most capable thing on your desk. And there's still one thing it can't do on its own."

---

## ACT III — "The part everyone's missing" + the close (~5 min)

"It can't remember."

"Every time you close it, it forgets you. Karpathy put it best: these models have anterograde amnesia. You can't just tell one something and have it remember. A reasoner with no memory is a brilliant stranger you re-introduce yourself to, every single morning."

"And the labs know it. Look at what they actually shipped last year. ChatGPT got memory. Claude got memory. Gemini, Grok, all of them, within months of each other. Not one of them shipped a dramatically smarter base model that same quarter. They bolted on memory. Because the bottleneck stopped being how well the model reasons, and became what you can put in front of it."

"And the part nobody says out loud: that memory half was ready before the models were. Because memory isn't something the model has. It's something the system does: it keeps what matters and pulls it back when it's needed. The pieces that do that, vector search and embeddings, have run on a laptop since 2016, years before you could run a decent model locally at all. And it's tiny. The model is gigabytes. The memory is megabytes."

"But there's a catch, and it's where most memory today falls down. You've felt it. You say once that you're vegetarian, and weeks later it's surfacing that in a thread about your Kubernetes config. Right fact. Completely wrong moment. That's the memory problem. Not recall. Timing. The lazy way to do it is to cram everything you've ever told it back into the prompt. That bloats the context, it costs you on every call, and it buries the model in noise. Real memory does the opposite: it keeps everything outside the model and pulls back only what's relevant, exactly when it's relevant."

"Good memory needs judgment. Old memories should fade unless they keep coming up. That's not a smarter model. That's retrieval: scoring, filtering, recency, relevance. It's exactly what a vector search engine is built to do."

"Now, plenty of people do this well. Agent memory is a real product category now, and some of those companies are very good. But almost all of it lives in their cloud. You hand your history to someone else's server. The rarer move, and the one that fits everything I've said today, is to keep it on your own device. That's the piece I work on: an open-source vector search engine small enough to run in the same process as the model, right on the machine in front of you. We call it Qdrant Edge. Think SQLite, but for vector search."

"Here's what that gets you. You tell it something. You close the laptop. You come back the next day, and it pulls back what's relevant to what you're doing right now: recent, in-context, not everything you've ever said. The right memory at the right moment. And none of it ever touched a cloud. It lived in a file on your disk. Your history stays yours."

"That's the whole stack, and all of it is local: it reasons, it wires your tools together, and now it remembers. And to be clear, this isn't a bet against the big labs. The frontier still grows in the data center. The Bitter Lesson says compute wins. It just never said the compute had to be rented."

"This is my laptop. But a model that reasons, and a memory that's yours, are coming to your phone, the car, the robot, the field, the places that were never going to phone home anyway. Recently, the two biggest companies in computing said it out loud. Jensen Huang called it the personal AI computer. Satya Nadella called it unmetered intelligence: a computer in every home that can run a trillion-parameter model locally. That's not my prediction. It's their roadmap."

"So pull a model down tonight. Give it a memory. Twenty minutes. You'll see it."

[beat]

"The frontier is coming home. On a lag that keeps shrinking. With a memory of its own. No one can meter it, retire it, or switch it off. And when it arrives, you own it."

[step away from the podium]

---

## Notes

Production notes for delivering the talk. Decision history and the full research index live in `README.md`; every claim traces to `research/00-claims-ledger.md`.

### Timing
~17 min on paper, comfortable for the 18-minute slot. If it runs long, the first trim is the OpenClaw line, then (last resort) the HumanLayer "#33 vs #5" beat.

### Verify on talk day
Re-pull anything time-sensitive the morning of:
- **GLM 5.2 as #1 open-weight:** true on the AA Intelligence Index and LMArena text, not on Epoch's general ECI (don't conflate the boards). Swap "this month" to "this year" if delivering after June.
- **OpenClaw / Hermes:** OpenClaw beat React's ~10-year GitHub-star record in ~2 months (~337K stars); keep Hermes qualitative ("a lot of engineers run it now"), since star counts vary by source. Both are model-agnostic and local-capable.
- **Named quotes, verify verbatim:** Amodei (Davos); Boris Cherny "My job is to write loops"; Nadella (Jun 12 Hard Fork) "trillion-parameter model locally"; Huang "personal AI computer"; HumanLayer #33/#5 (Opus 4.6); the o1 hidden-reasoning rationale (Willison, Sep 2024) plus the ~4-month o1-to-R1 gap.

### Q&A prep
- **Fable 5 suspension:** say "launched Tuesday, gone by Friday, three days"; don't name a statute; "recently" keeps it date-robust. If pushed on the contested safety dispute: concede, then turn: a government switched it off over the maker's objection in 72 hours.

### If the lag becomes a slide
Draw it as a multi-year arc (2022 to 2024), not a monotonic monthly staircase (ledger C4); endpoints trace to `research/H-lag-chart.md`.

### Open items for Dylan
- Two external confirms: slot length and day, and Qdrant Edge GA status (keep no unpublished numbers on stage).
- **Price reconcile (unresolved):** "maxed-out MacBook" (Act I) and "$3,600 Mac" (MoE beat) read as two different machines. Either own the laptop at ~$5k, or move "$3,600" onto the Mac Studio and keep "MacBook" out of the price.
