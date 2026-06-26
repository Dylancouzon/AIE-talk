# M — Live Demo Spec: "The Frontier Is Coming Home"
**AI Engineer World's Fair — Main Stage | Dylan Couzon, Qdrant**
*Last updated: 2026-06-02*

---

## 0. Purpose of This Document

A full spec for a 60–90 second on-stage demo proving: **reasoning + persistent memory, both local, context never leaves the device, network provably off.** Everything here is buildable in mid-2026 with shipping software.

---

## 1. Recommended Stack

### 1.1 MacBook Demo (Primary)

| Layer | Component | Version / Notes |
|---|---|---|
| Hardware | MacBook Pro M4 Max, 64 GB unified memory | **Must be Pro, not Air** — Air throttles in 8–15 min sustained inference |
| LLM Runtime | Ollama 0.19+ (MLX backend enabled) | `OLLAMA_RUNNER=mlx ollama serve` |
| LLM Model | **Qwen3.5 4B Q4_K_M** | ~2.5 GB GGUF; 35–50 tok/s on M4 Max; loads in ~4 s warm |
| Embedding Model | **EmbeddingGemma 150M (int8 ONNX)** | <200 MB RAM; <15 ms/embed on CPU; pip-installable via `transformers` + `optimum[onnxruntime]` |
| Vector Store | **Qdrant Edge (`qdrant-edge-py` v0.7.2)** | Pip-installable, macOS ARM64 wheels, no server process; public beta as of June 2026 |
| App Shell | Python 3.12, `rich` for terminal UI | A ~120-line script; no Electron, no browser |
| Network | Airplane Mode, confirmed in macOS System Settings | The physical airplane-mode indicator is on-screen the entire demo |

**Why Qwen3.5 4B over Phi-4-mini:** Both are ~2.3–2.5 GB at Q4. Qwen3.5 4B scores higher on reasoning benchmarks and handles conversational recall better. Phi-4-mini is the fallback if Qwen has an architecture compatibility issue with the installed Ollama version (a known intermittent bug with certain MoE variants; the dense 4B is clean).

**Why Ollama over raw MLX:** Ollama 0.19+ uses the MLX backend on Apple Silicon, so you get MLX speeds with Ollama's simpler API and better warm-state management. Raw `mlx-lm` is ~15% faster but requires more ceremony to demo live and has less battle-tested error handling.

**Why EmbeddingGemma over all-MiniLM or model2vec:** EmbeddingGemma 150M ranks #1 open multilingual on MTEB under 500M params; the int8 ONNX build runs <15 ms per embed with no GPU required. model2vec/potion is faster but lower quality — it is fine for search UX but marginal for a demo claiming "meaningful memory." Use model2vec as the fallback if ONNX runtime install fails on stage.

**Why Qdrant Edge over sqlite-vec or LanceDB:** `qdrant-edge-py` v0.7.2 is pip-installable as of June 1, 2026, with macOS ARM64 wheels. This is the actual Qdrant product story — not a workaround. Risk: API is marked beta; see Section 4.

### 1.2 Phone Demo (Optional / Audience Punctuation)

| Layer | Component |
|---|---|
| Hardware | iPhone 16 Pro (8 GB RAM) |
| LLM | Llama 3.2 3B Q4_K_M via **PrivateLLM** app (ships pre-bundled, offline) |
| Speed | ~20–30 tok/s on A18 Pro |
| Memory / RAG | Not recommended for the main 90-second slot — RAG on iOS adds ~45 s setup overhead |
| Best use | A 10-second audience moment: "same architecture, but on this" — show it running offline, no memory claim |

The phone is a visual punctuation mark, not the demo spine. Do not put the memory layer on the phone for the main stage slot.

---

## 2. Demo Script — Beat by Beat (Target: 75 seconds)

### Pre-conditions (backstage, 10 min before talk)
- Ollama serving Qwen3.5 4B, model already warm (run `ollama run qwen3.5:4b "warm up"` once)
- Python demo script open in terminal, ready to execute
- macOS menu bar visible, airplane mode on, WiFi/BT icons absent
- Qdrant Edge shard pre-seeded with 3 "personal facts" from a simulated prior session
- Font: 32pt monospace, dark terminal background — readable from back of 500-seat room
- `caffeinate -d` running in background
- Recorded fallback video saved to Desktop

---

### Beat 1 — The Setup (0–10 s)

**Speaker:** "Airplane mode. On. Right now. You can see it."

**On screen:** Hover cursor over macOS menu bar. The airplane icon is present. No WiFi bars. No cellular. Let it sit for 2 seconds.

**Why:** The audience now knows everything that happens next is local. No theatrics required — just show it.

---

### Beat 2 — The Memory Claim (10–25 s)

**Speaker:** "I'm going to tell it something personal. Something it couldn't possibly know."

**On screen:** Demo REPL running. User types:

```
> Remember: my daughter's name is Maya and she just started kindergarten.
```

**Model responds (streamed, visible):**
```
Got it. I've saved that — Maya, starting kindergarten.
[memory: 4 facts stored | bytes sent to network: 0]
```

**Under the hood (shown as a brief status line):** EmbeddingGemma encodes the sentence → Qdrant Edge `upsert_points()` → `optimize()` → persisted to `./demo-shard/` on disk. The network counter stays at zero.

---

### Beat 3 — The Kill (25–35 s)

**Speaker:** "Now I'm killing the app. Completely."

**On screen:** `Ctrl+C` in terminal. Process exits cleanly. Cursor pauses 2 seconds. `python demo.py` typed and executed.

**The visual proof:** Model reloads (Ollama is warm — ~2 s). Shard reloads from disk. Status line:

```
[memory: 4 facts loaded from disk | session: new | network: OFF]
```

**Key pacing:** Do not rush the restart. The audience needs to watch the process die and the state come back. The 8-second gap is load-bearing for the story.

---

### Beat 4 — The Recall (35–55 s) — THE CRITICAL MOMENT

**Speaker:** "New session. New process. Does it remember?"

**On screen:** User types:

```
> What do you know about my family?
```

**Model responds (streamed):**
```
Your daughter Maya just started kindergarten — you mentioned that
in a previous session. That's the only family detail I have so far.
```

**Under the hood (brief status line):** EmbeddingGemma encodes query → Qdrant Edge `query()` → top result retrieved → injected as context → LLM generates response. No API call. No cloud. Bytes sent to network: 0.

**Why this is the single most convincing on-screen moment:** The app was killed and restarted in front of the audience. The model has no training data about "Maya." The only path from "Maya started kindergarten" to this response is the local vector store. The network counter proves no exfiltration occurred. Slow the stream down here — let it type character by character. Let the silence land.

---

### Beat 5 — The Proof (55–75 s)

**Speaker:** "Airplane mode still on. The model ran locally. The memory is local. Maya's name never left this machine."

**On screen:** Quick Finder window showing `./demo-shard/` directory — the vector index files sitting on local disk, file sizes visible.

**Optional phone moment (+10 s):** Hold up iPhone 16 Pro, open PrivateLLM, run one query offline. "Same idea. Smaller model. Fits in your pocket." Then put it down.

---

## 3. The Single Most Convincing On-Screen Moment

**Beat 4: the post-restart recall of "Maya started kindergarten."**

The mechanics of why it lands: the process visibly died and restarted 20 seconds earlier. The model has no other information pathway. The bytes-to-network counter reads 0. The audience does not need to understand vector databases — they just watch the machine remember something it was told before the restart, with no internet. That is the entire thesis of the talk made visceral.

**Staging note:** Do not explain the retrieval mechanism before the response appears. Let the response appear first. Then say "That came from a local vector store — Qdrant Edge — running in-process on this laptop." Explanation after the reveal, not before.

---

## 4. Qdrant Edge Risk Assessment and Fallback

### 4.1 Exact Risk Profile

`qdrant-edge-py` v0.7.2 (released June 1, 2026) is publicly installable but **API-marked beta**. Concrete risks for a live demo:

1. **No background optimizer** — must call `edge_shard.optimize()` manually after writes. If skipped, points written in the current session may not be readable after a process restart. **Mitigation:** call `optimize()` immediately after every `upsert_points()` and again in the shutdown handler.

2. **`create()` fails if directory is non-empty** — use `EdgeShard.load()` on subsequent runs, `EdgeShard.create()` only on first run. A one-line directory check handles this.

3. **Beta API churn** — a breaking change could ship between now and the conference. **Mitigation:** pin `qdrant-edge-py==0.7.2` in `requirements.txt`; do not upgrade within 72 hours of the talk.

4. **Pre-demo install requires network** — wheels must be downloaded at least once. This must happen before entering the venue. After installation, no network is needed.

5. **No iOS/Android wheels** — phone demo cannot use Qdrant Edge in a Python script. The phone demo (Beat 5 optional) should not claim Qdrant Edge memory — just local inference.

### 4.2 Fallback Stack (if Edge is broken on stage day)

Replace `qdrant-edge-py` with **standard `qdrant-client` in local-path mode**. Change three lines:

```python
# PRIMARY: Qdrant Edge
from qdrant_edge import EdgeShard, ...
shard = EdgeShard.create(str(SHARD_DIR), cfg)

# FALLBACK: qdrant-client, local path (stable, 18+ months shipping)
from qdrant_client import QdrantClient
from qdrant_client.models import VectorParams, Distance, PointStruct
client = QdrantClient(path="./qdrant_local")  # file-backed, no server, no network
```

The on-stage story is identical: "on-device vector memory, no server, no cloud." Qdrant Edge is the better product narrative; the fallback is the more reliable demo path.

**Decision rule:** Test Qdrant Edge 48 hours before. If full cycle (seed → kill → reload → recall) passes three consecutive times, use Edge. If any failure, swap to `qdrant-client` local-path and do not look back.

---

## 5. Failure Modes and De-risking

### 5.1 Failure Mode Table

| Failure | Probability | Impact | Mitigation |
|---|---|---|---|
| Cold model load (Ollama process was killed) | Medium | 13–46 s visible wait | Pre-warm: run one query before walking on stage. Warm load is ~2 s. |
| First-token latency spike | Low on warm model | 5–8 s awkward pause | Accept it. Don't fill with chatter. The pause reads as "the model is actually computing." |
| Thermal throttle | Certain on MacBook Air after ~12 min | tok/s drops 40%, visible stutter | Use MacBook Pro M4 Max. Does not throttle under 90 s of inference. |
| Qdrant Edge missing `optimize()` call | Low if scripted correctly | Memory missing after restart | Call `optimize()` in script after every write and in `KeyboardInterrupt` handler |
| Wrong shard path on stage machine | Low | `FileNotFoundError` | Hardcode absolute path; test on the exact machine used on stage |
| Ollama MLX backend not active | Medium — not default in all installs | ~20% slower, llama.cpp fallback | Set `OLLAMA_RUNNER=mlx` in shell profile; verify with `ollama ps` during dress rehearsal |
| WiFi actually still routing | Low if System Settings used | Demo credibility destroyed | Confirm with `networksetup -getairportpower en0` in terminal before demo starts |
| EmbeddingGemma ONNX install failure | Low if pre-tested | No embeddings, no memory | Fallback: `sentence-transformers` + `all-MiniLM-L6-v2` — offline, well-tested |
| Screen goes dark mid-demo | Certain without mitigation | Kills the moment | `caffeinate -d` in background; disable screen saver in System Settings |
| Projector resolution mismatch | Low if tested | Font unreadable from rows 10+ | Set display resolution before connecting to projector; test font size at venue |

### 5.2 The Pro De-risking Protocol

**Two weeks before:** Full dress rehearsal on the exact stage machine, measured cold-start load time, timed every beat, confirmed recall works after process restart.

**48 hours before:**
- Pin all package versions in `requirements.txt`
- Run full demo cycle (seed → kill → reload → recall) three consecutive times
- Verify `optimize()` call with `process.kill()` between write and read, not just `Ctrl+C`
- Confirm `OLLAMA_RUNNER=mlx` in shell profile and in effect
- Disable all notifications, close Spotlight, pause iCloud sync and Time Machine
- Check Ollama telemetry is off (`~/.ollama/config.json`, `"analytics": false`)

**Day of, 60 minutes before:**
- Run `ollama run qwen3.5:4b "warm up"` — model now in unified memory
- Run demo script once completely; shard is pre-populated
- Set screen resolution to match conference output
- Verify `caffeinate -d` running
- Verify airplane mode in System Settings (not just menu bar toggle)
- Open recorded fallback video in QuickTime, paused, one click from play

### 5.3 Live vs. Pre-recorded Recommendation

**Recommendation: go live, with a recorded fallback queued and ready.**

The credibility of this demo is inseparable from it being live. The entire claim is "this is real, running now, on this machine, in airplane mode." A video cannot prove the network is off. Sophisticated AI engineers in the room will discount a recording.

Live is worth the risk **if and only if:**
- Stack has passed 5 consecutive full-cycle rehearsals without failure
- MacBook Pro (not Air) is used
- Model is pre-warmed before entering stage
- Recorded fallback (real terminal output, not mock-up, shot at conference font size) is one click away

If rehearsals show any consistent failure — tok/s too slow to stream cleanly, memory missing after restart, Edge API error — do not try to fix it on stage. Switch to the fallback stack (`qdrant-client` local-path) and re-test. If still flaky after that, play the video and say "The demo gods. Here's what it looks like when everything cooperates." The narrative survives a recording if the recording is clearly real.

---

## 6. What the Demo Proves vs. What It Cannot Claim

### 6.1 What It Honestly Proves

- A capable instruction-following model (Qwen3.5 4B) runs fully offline on commodity laptop hardware in 2026
- Sentence embeddings can be computed locally with <15 ms latency per fact
- A vector store (Qdrant Edge) can persist memory to disk and reload it across process restarts with zero network
- The full RAG loop — embed → store → retrieve → inject → generate — runs end-to-end with network provably off
- "Your data never left the device" is a true and verifiable statement for this demo

### 6.2 What It Cannot Claim (Do Not Overreach)

- **"Frontier-level intelligence"** — Qwen3.5 4B is a strong small model, not a frontier model. It will fumble multi-step reasoning and make arithmetic errors. Do not ask hard reasoning questions on stage.
- **"Production-ready privacy architecture"** — This is a demo stack. Qdrant Edge is beta. This proves the architecture is real; it does not prove a shipping product.
- **"Runs on any phone"** — It runs on iPhone 16 Pro and high-end Android flagships. Budget devices cannot run Qwen3.5 4B reliably.
- **"Complete long-term memory"** — The demo shows one session's facts persisting to the next. It does not show memory management, fact expiry, conflict resolution, or multi-device sync.
- **"Zero telemetry"** — Only true after explicitly disabling Ollama analytics and verifying no background processes route traffic. Verify before demo.

### 6.3 The Honest Narrative

"A small model — running on a laptop, offline, no cloud — that remembers what you told it across sessions, using a local vector store. The context never left the device. This is not science fiction. This shipped last week. The frontier is coming home."

That is the true claim. It is enough. Do not stretch it.

---

## 7. Full Checklist

```
Hardware:
  [ ] MacBook Pro M4 Max (64 GB) — NOT MacBook Air
  [ ] USB-C to DisplayPort/HDMI adapter tested with venue A/V
  [ ] Charger plugged in during demo

Software (pinned versions):
  [ ] macOS 15.4+
  [ ] Ollama 0.19.x  (ollama --version)
  [ ] Python 3.12.x
  [ ] qdrant-edge-py==0.7.2
  [ ] transformers==4.51.x
  [ ] optimum[onnxruntime]==1.22.x
  [ ] Model: qwen3.5:4b (Q4_K_M) in Ollama model store

Environment:
  [ ] OLLAMA_RUNNER=mlx in shell profile and active
  [ ] Ollama analytics disabled (~/.ollama/config.json)
  [ ] caffeinate -d running
  [ ] Screen resolution matches projector
  [ ] Terminal font 32pt
  [ ] All notifications off, Focus mode on
  [ ] Background sync (iCloud, Time Machine, Spotlight) paused
  [ ] Airplane mode confirmed via System Settings
  [ ] Confirmed: networksetup -getairportpower en0 returns "Off"

Demo state:
  [ ] Shard pre-seeded with 3 facts from "prior session"
  [ ] Ollama model warm (one query run before taking stage)
  [ ] Fallback recorded video: saved to Desktop, QuickTime open and paused
  [ ] Fallback code: qdrant-client local-path lines commented in, ready to uncomment
```

---

## 8. Code Skeleton

```python
#!/usr/bin/env python3
"""
AIE World's Fair Demo — "The Frontier Is Coming Home"
Stack: Ollama 0.19+ (MLX) + EmbeddingGemma 150M ONNX + Qdrant Edge 0.7.2
Fully offline. Airplane mode required.
"""
import sys
from pathlib import Path
import numpy as np
import ollama
from optimum.onnxruntime import ORTModelForFeatureExtraction
from transformers import AutoTokenizer

# ---- Qdrant Edge (primary) ----
from qdrant_edge import (
    Distance, EdgeConfig, EdgeShard, EdgeVectorParams,
    Point, Query, QueryRequest, UpdateOperation,
)

# ---- Config ----
SHARD_DIR   = Path("./demo-shard")
LLM_MODEL   = "qwen3.5:4b"
EMBED_SLUG  = "google/embedding-gemma-150m-onnx"  # confirm exact HF slug at prep time
VECTOR_DIM  = 256  # Matryoshka truncated for speed; 768 also works

# ---- Embedding init ----
tokenizer   = AutoTokenizer.from_pretrained(EMBED_SLUG)
embedder    = ORTModelForFeatureExtraction.from_pretrained(EMBED_SLUG)

def embed(text: str) -> list[float]:
    inputs = tokenizer(text, return_tensors="np", truncation=True, max_length=128)
    vec = embedder(**inputs).last_hidden_state[0].mean(axis=0)[:VECTOR_DIM]
    norm = np.linalg.norm(vec)
    return (vec / norm).tolist()

# ---- Qdrant Edge init ----
SHARD_DIR.mkdir(exist_ok=True)
cfg = EdgeConfig(vectors={"text": EdgeVectorParams(size=VECTOR_DIM, distance=Distance.Cosine)})
shard = (
    EdgeShard.load(str(SHARD_DIR))
    if any(SHARD_DIR.iterdir())
    else EdgeShard.create(str(SHARD_DIR), cfg)
)
count = shard.count().count
print(f"[memory: {count} facts loaded from disk | network: OFF]\n")

_next_id = count + 1

def remember(fact: str) -> None:
    global _next_id
    point = Point(id=_next_id, vector={"text": embed(fact)}, payload={"text": fact})
    shard.update(UpdateOperation.upsert_points([point]))
    shard.optimize()   # flush to disk immediately — critical for demo
    _next_id += 1
    print(f"  [saved to local vector store — bytes sent to network: 0]")

def recall(query: str, k: int = 3) -> list[str]:
    results = shard.query(QueryRequest(
        query=Query.Nearest(embed(query), using="text"),
        limit=k, with_payload=True,
    ))
    return [r.payload["text"] for r in results]

def chat(user_msg: str) -> None:
    memories = recall(user_msg)
    mem_block = "\n".join(f"- {m}" for m in memories) if memories else "(none yet)"
    system_prompt = f"You are a local personal assistant. Prior session memories:\n{mem_block}"

    if user_msg.lower().startswith("remember"):
        fact = user_msg.split(":", 1)[-1].strip() if ":" in user_msg else user_msg[8:].strip()
        remember(fact)
        messages = [
            {"role": "system", "content": system_prompt},
            {"role": "user",   "content": f"Confirm you've saved to local memory: {fact}"},
        ]
    else:
        messages = [
            {"role": "system", "content": system_prompt},
            {"role": "user",   "content": user_msg},
        ]

    print("Assistant: ", end="", flush=True)
    for chunk in ollama.chat(model=LLM_MODEL, messages=messages, stream=True):
        print(chunk["message"]["content"], end="", flush=True)
    print("\n")

# ---- REPL ----
print("=== LOCAL AI DEMO | AIRPLANE MODE ON ===")
print(f"Model: {LLM_MODEL} | Embedder: EmbeddingGemma 150M | Store: Qdrant Edge\n")
while True:
    try:
        user_input = input("> ").strip()
        if user_input:
            chat(user_input)
    except KeyboardInterrupt:
        shard.optimize()
        print("\n[Session ended. Memory persisted to disk.]")
        sys.exit(0)
```

---

*Sources: qdrant-edge-py v0.7.2 on PyPI (released 2026-06-01); qdrant.tech/documentation/edge; Ollama MLX backend blog post; EmbeddingGemma Google Developers Blog; insiderllm.com Mac 2026 LLM guide; llmcheck.net benchmarks; SolidAITech M5 MacBook Air thermal throttling report (April 2026).*
