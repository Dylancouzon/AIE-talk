# Talk Spine v1 — "The Frontier Is Coming Home"

**Status:** v1, for Dylan to shoot holes in. Reflects his steering (2026-06-02):
thought-leadership not a product pitch · **three acts** · memory = **cherry on top**,
not the hero · he likes the **escalation arc** (laptop → true edge) · register goes
**grounded/undeniable (present) → grandiose (future)**, always data-backed (AIE room).
The published abstract is the locked frame; this builds three acts inside it.

**Hero thesis:** *the frontier is coming home — on a shrinking lag — and it doesn't
stop at your laptop.* (Capability + economics + escalation.) Memory is the closing
turn that completes the picture; Qdrant Edge is a one-sentence landing inside the demo.

**Target: 18 minutes (confirmed 2026-06-02).** Tight — every beat earns its place; the demo eats ~75–90s, leaving ~16.5 min of content. **Register (per Dylan + conference data): serious and grounded, NOT hypey.** This room (senior, vendor-pitch-averse; 2026 "Engineers Who Ship / no promissory hoopla") punishes rhetorical hype and rewards understatement + specificity. So "grandiose" = *the scale of the implication, arrived at through restraint* — never inflated language. Keep the present (Act I) as the anchor; let the future (Act II) be a disciplined, data-pinned extension; save the one sweeping line for the close.
A 60–90s **live offline demo** closes it (per O: fits the winning Willison-2024
"idea + short meta-demo" hybrid; 2026's "Engineers Who Ship / no promissory hoopla"
framing argues for a real one).

---

## ACT I — "IT ALREADY HAPPENED" — the present, grounded & undeniable (~7 min)
*Register: data-drenched, present tense, unarguable. This is a receipt, not a forecast.*

1. **Cold open — the offline frame (optional device; Dylan's call).** "Pull wifi live" = visibly toggle the laptop into airplane mode / wifi-off *on screen* at the very start, and leave it off the whole talk. The projector runs over HDMI (not wifi), so slides are unaffected — but the room has now SEEN there's no network, so the Act-III demo is provably local with no mid-demo fuss. A credibility device, not a stunt. Alternative: disconnect at the demo moment instead. Recommend the early disconnect — it quietly frames all 18 minutes as "this happened with no internet."
2. **The stat.** Stanford AI Index: 142× fewer params for the same MMLU bar in two years → pre-empt the gotcha (Chinchilla → ~18×) → "the exponent isn't the point; the direction is."
3. **Name "the lag"** + the one chart (24 → 16 → 7 months). Cite **Epoch**: a <$2,500 GPU runs the frontier of **6–12 months ago**, and consumer models are improving *faster* than the frontier. **Densing Law** (capability density ×2 every ~3.3 mo) as the engine underneath.
4. **Make it physical.** Last year's frontier (GPT-4-class) runs on the laptop in your bag today, at interactive speed.
5. **The open-model surge (NEW — Dylan; data from P).** Capability is *democratizing*, not just shrinking: **open weights now trail the closed frontier by ~4 months — a year ago that gap was years** (Epoch ECI, May 2026). MoE is the engine: **DeepSeek-V4 is 1.6T params but fires only ~49B per token; Llama-4 Maverick is 400B total but only 17B active (128 experts) — which is why it fits on a ~$3,600 Mac.** ⚠️ The precise, honest line (Dylan predicted this): **"Open caught the frontier; *your hardware* caught *last year's* frontier — same sparse-MoE engine, just not the same sentence."** Don't claim open *passed* the frontier (the gap actually widened in 2026); don't say a DeepSeek-class model (multi-GPU) "runs on your laptop" (MoE cuts the compute bill, not the memory bill — all experts still load).
6. **The economics (still grounded).** $200/mo seats are real; **Anthropic's own** numbers put heavy coding at $150–250/dev/mo; a **$1,999 Mac pays for itself in ~10 months.** Honest hedge: cloud tokens keep getting cheaper, but subscriptions are sticky — the math holds today.
7. **Act-out / turn:** "So the frontier already moved into your house. That's not a prediction — it's done. The interesting question is where it goes *next*."

## ACT II — "IT DOESN'T STOP AT YOUR DESK" — the future, grandiose but data-anchored (~6 min)
*Register: sweeping and visionary — but every leap pinned to a shipping fact.*

1. **The escalation arc** (the part Dylan likes): laptop → phone → Jetson → robot → car. On-device-by-default is *already shipping* — Apple Foundation Models, Gemini Nano, Copilot+/Phi Silica. (Data anchors, not vibes.)
2. **The grandiose picture:** frontier-class intelligence becoming **ambient and local** — on every device, offline, by default. **Intelligence-per-Watt: locally-serviceable coverage 23% → 71% in two years (5.3×)** (Stanford+Together). The densing curve, extrapolated carefully.
3. **The honest visionary edge:** many of these devices **can't** lean on the cloud — latency, connectivity, autonomy, privacy. For them local isn't a preference, it's the only option. *The frontier isn't just coming home; it's going everywhere the cloud can't follow.*
4. **Frame vs the Bitter Lesson** (defuse the scale objection): not anti-scale. **"Compute wins — it never said the compute had to be rented."** The frontier still grows in the data center; the usable *copy* keeps arriving, on a lag, everywhere.

## ACT III — "THE PART EVERYONE'S MISSING" — the cherry + demo (~5 min)
*Register: lands the insight, then proves it live. Shortest act = memory is the cherry, not the sermon.*

1. **The turn to memory:** a model that reasons but can't remember is a stranger every session. Karpathy: *anterograde amnesia* / "you can't just tell them something and they'll remember it." Proof it's the real gap, not capability: **in spring 2025, three frontier labs bolted memory onto already-capable models within nine weeks — and none shipped a smarter base model that quarter.**
2. **The elegant inversion (the thought-leadership payoff):** the memory half was **local-ready before the models were** — HNSW (2016), FAISS (2017), MiniLM (2019) predate usable local LLMs. It's tiny (8–90 MB; a million memories in tens of MB). It's been on your device the whole time, waiting.
3. **The completion:** when reasoning *and* memory both live on the device, your context never leaves it — local by default. **[Qdrant = one sentence, feather-light:** "that's the problem we work on — on-device memory; ours is called Edge." No feature list. The talk earned it.**]**
4. **THE DEMO (60–90s, live, offline, hard-capped on a timer):** teach it something personal → kill the network / restart → it recalls, network provably off. The cherry that proves the whole talk. **Hard constraint (Dylan): his laptop drives the projector, so the demo output must appear on the laptop** — either it runs on the laptop, or a device mirrors to it (wired, so wifi-off is fine). **Options:** (a) **Laptop** — safe, turnkey baseline (`pip install qdrant-edge-py`), already on screen; build this first. (b) **Phone** — most relatable ("in your pocket"), mirror to the Mac via wired QuickTime; needs an internal Qdrant Edge mobile build (no public SDK — Dylan to confirm/source). (c) **Smart glasses** — biggest wow (Qdrant's own `qdrant/qdrant-edge-demo`: "remembers what it sees, finds your keys, no internet"); sourcing uncertain + must stream to the laptop; keep as a stretch. **Jetson is OUT** (Dylan has no access).
5. **Close (grandiose, earned):** "The frontier is coming home — to your laptop, your phone, the robot, the car. On a lag that keeps shrinking. With a memory of its own. For close to free. Not a bet against scale — a bet that the copy that lives with you, and remembers you, is the one that matters. Pull a model tonight. Twenty minutes. You'll see it." Step away — no recap.

---

## Open forks for the bounce
- **Economics placement:** end of Act I (as "the present, grounded") — current draft — or move it to open Act II as the bridge ("not just possible, it's economical → and it's spreading")?
- **Qdrant mention:** only inside the demo, or one sentence in III-3 *and* the demo? (Leaning: just the demo + III-3's single line.)
- **The "one chart":** the 24→16→7 lag chart is the spine visual (Act I). Confirm we build it as the centerpiece.
- **Portable phrase:** "The frontier is coming home — and when it arrives, you own it" vs. the Bitter-Lesson line. Pick the one we repeat.
- **CANDIDATE Act II reshape (Dylan, 2026-06-04) — possibly the stronger spine:** "the local model as the integration hub of your personal software." Building software is now cheap → people accumulate bespoke/personal software → a local LLM can wire it all together with direct, unmetered, offline, full-access integration a frontier model behind an API can't match. More developer-relevant than the pure hardware-escalation, and it sets up the memory cherry even better (an agent wired to all your tools needs to remember across them). **Must stay honest:** the local "edge" is *cost-of-unmetered-loops + full local-data access + offline + no ToS/rate-limit gating* for a growing CLASS of work, NOT raw capability; and integration depth is partly the *harness's* property (Claude Code / Cursor already give cloud models local tool access). Pending Dylan's decision + a grounding research pass.

## Pending
- ✅ N (Qdrant Edge corrected) landed → Edge facts now in claims C11; demo options updated above; Jetson/Pi/laptop turnkey, phone needs internal build, smart-glasses demo is the standout asset.
- Confirm slot length (drives whether we run the tight 18 or the 25 version).
- Dylan-internal confirms for any Qdrant Edge specifics we'd cite (mobile build, perf numbers, GA).
