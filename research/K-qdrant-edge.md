# K — Qdrant Edge: Deep Research

Talk: "The Frontier Is Coming Home" (Dylan Couzon, Qdrant). Lands on **Qdrant Edge as "the memory" that lives on-device.**

Research date: 2026-06-02. Bias: conservative. Everything below is split into **PUBLICLY CONFIRMED** (with source + date) vs **NOT STATED / UNCERTAIN — confirm internally**.

> **Note on `E-memory-ondevice.md`:** I was unable to read the existing file (`EPERM` — macOS denied the read on the pre-existing file; new-file writes in this dir succeed, reads of the quarantined original do not). This report is therefore self-contained. **Dylan: reconcile any overlap with `E-memory-ondevice.md` manually.**

---

## 1. What Qdrant Edge IS — publicly confirmed, with exact wording

Qdrant uses slightly different phrasing in different places. Capture the source per claim.

**Canonical one-liner (PyPI/crates.io package description + /edge/ landing + GitHub README, identical wording):**
> "Qdrant Edge is a lightweight, in-process vector search engine designed for embedded devices, autonomous systems, and mobile agents. It enables on-device retrieval with minimal memory footprint, no background services, and optional synchronization with Qdrant Cloud."
> — github.com/qdrant/qdrant `lib/edge/python/README.md`; PyPI `qdrant-edge-py`; qdrant.tech/edge/

**Blog definition (qdrant.tech/blog/qdrant-edge/, 2025-07-29):**
> "Qdrant Edge is a lightweight, embedded vector search engine designed to run on local hardware with limited persistent background threads, network access, or centralized coordination."
> "Qdrant Edge runs as a library, not a service. There are no background optimizers or update threads. All operations — including search and indexing — are synchronous and under the control of the application."

**Docs definition (qdrant.tech/documentation/edge/):**
> "Qdrant Edge is a lightweight, embedded vector search engine for in-process retrieval with a minimal memory footprint and no background services."
> "Think of it as SQLite, but for vector search." (the docs explicitly make the SQLite analogy)

**CEO quote (André Zayarni, BusinessWire press release, 2025-07-29):**
> "Qdrant Edge is a clean-slate vector search engine designed for Embedded AI. It brings local search, deterministic performance, and multimodal support into a minimal runtime footprint."
> "AI is moving beyond the cloud. Developers need infrastructure that runs where many decisions are made — on the device itself."

### Architecture / capability claims — CONFIRMED (source per claim)

| Claim | Confirmed? | Source |
|---|---|---|
| In-process **library, not a service** (SQLite analogy) | ✅ | Blog 2025-07-29; Docs |
| **No background threads / optimizers**; all ops synchronous, app-controlled | ✅ | Blog 2025-07-29 |
| Built in **Rust** (core Qdrant is Rust) | ✅ (core); Edge crate is Rust | crates.io `qdrant-edge`; Qdrant is Rust |
| **Custom, filterable HNSW** | ✅ | Blog 2025-07-29 ("custom, filterable HNSW implementation") |
| **Hybrid search — sparse + dense** | ✅ | Blog 2025-07-29; /edge/ landing |
| **Multivector** compatibility | ✅ | Blog 2025-07-29 ("multivector compatibility and multimodal indexing") |
| **Multimodal** (text, images, audio; LiDAR/radar framed as use-case) | ✅ | Blog 2025-07-29; /edge/ landing |
| **Multitenancy-aware** | ✅ | Blog 2025-07-29; /edge/ landing |
| **Optional cloud sync** with Qdrant server | ✅ | Docs ("APIs to synchronize data with a Qdrant server"); /edge/ landing |
| **Snapshots** (backup/restore) | ✅ | Docs (`snapshot_manifest`, `unpack_snapshot`, `recover_partial_snapshot`) |
| **In-memory, disk-backed, and hybrid** deployment modes | ✅ | /edge/ landing |
| **Real-time ingestion** | ✅ | Blog 2025-07-29 |
| **Minimal / small footprint** (qualitative) | ✅ (qualitative only) | All sources — **no MB number anywhere** |

**API surface — the `EdgeShard` unit (Docs):** "a self-contained storage unit that can operate independently. Each Edge Shard manages its own data, including vector and payload storage, and can perform local search and retrieval." Methods: `new`/`create`, `load`, `update`, `query`, `facet`, `scroll`, `count`, `retrieve`, `flush`, `close`, `optimize`, `info`, `snapshot_manifest`, `unpack_snapshot`, `recover_partial_snapshot`/`update_from_snapshot`.

**Cloud-sync purpose (Docs, verbatim):** synchronize to "offload heavy computations such as indexing to more powerful server instances, back up and restore data, and centrally aggregate data from multiple edge devices."

**"Gridstore" KV** — ⚠️ **Caveat.** Gridstore is the custom KV store shipped in **Qdrant server 1.13 (Jan 2025)** for sequential integer keys. It is **NOT named in any public Qdrant Edge page.** Do **not** state on stage that "Edge uses Gridstore" — it is plausible (shared internals) but **publicly unverified**. Flag to confirm internally.

**"Same API/internals as Qdrant server"** — ⚠️ **Mixed.** A secondary source (search snippet) says Edge "shares the same internals, storage format, and points API as the server version." The **Qdrant docs page does NOT explicitly claim this** (it only says the architecture differs: in-process vs client-server). The Python README says use `qdrant-client` for remote, implying a *different* local API surface (`EdgeShard`, not the `QdrantClient` points API). **Safe stage claim:** "same core search capabilities / same query model as Qdrant server." **Unsafe without internal confirmation:** "identical API" or "drop-in same client." Confirm internally.

---

## 2. Distribution, platforms, license — CONFIRMED (authoritative: package registries)

These resolve several previously-uncertain items. Sources = PyPI JSON API + crates.io API (authoritative), fetched 2026-06-02.

**Code location:** Qdrant Edge lives **inside the `qdrant/qdrant` monorepo** at `lib/edge/` (NOT a separate public repo). Rust package autogenerated by `amalgamate.py` into `publish/`; Python package built with `maturin`. README confirms.

**License: Apache-2.0** ✅ (both `qdrant-edge` crate and `qdrant-edge-py` declare `Apache-2.0`). This is **publicly confirmed** via both registries. (Earlier "uncertain — license" item is now RESOLVED: Apache-2.0.)

**Python — `qdrant-edge-py` (PyPI):**
- Latest: **v0.7.2**. First release **v0.1.0 on 2025-12-16**. Active cadence: 0.2.0 (2026-01-13) → 0.5.0 (2026-01-19) → 0.6.x (Mar) → **0.7.0/0.7.1 (2026-05-27/28), 0.7.2 (~2026-06-01)**.
- Author: "Qdrant Team <info@qdrant.tech>".
- **Wheels (platform support, authoritative):** CPython 3.10+ (abi3) and PyPy 3.11, for:
  - macOS x86_64 (10.12+) and **macOS ARM64 (11.0+)**
  - **Linux x86_64 and ARM64 (aarch64)** — manylinux 2.17/2.28 + musllinux 1.2
  - Windows AMD64
- **NO iOS or Android wheels.** (See landmine in §6.)

**Rust — `qdrant-edge` (crates.io):**
- Latest: **v0.7.2 (2026-06-01)**. First published 2026-03-03. License Apache-2.0. Repo = github.com/qdrant/qdrant.
- **Total downloads: ~826** (small — early-stage; do not cite adoption numbers as large).

**Install (from GitHub README — for dev/build from source):** Python via `maturin develop`; examples at `github.com/qdrant/qdrant/tree/dev/lib/edge/python/examples`. Public `pip install qdrant-edge-py` and `cargo add qdrant-edge` both resolve (packages are public on the registries).

---

## 3. Current status as of mid-2026 — the most important question

**Verdict: STILL BETA as of mid-2026. No GA.** Status wording has *shifted from "private beta" → "public/open beta,"* and the packages are now publicly on PyPI/crates.io under Apache-2.0.

Timeline of Qdrant's own status wording:
- **2025-07-29** (blog + press): "Qdrant Edge is now available through a **private beta**." "we will be selecting a **limited number of partners**." → *invite-gated.*
- **2025-12-16:** first public PyPI release `qdrant-edge-py` 0.1.0 (Apache-2.0). → *packages go public.*
- **2025-12-17** (Qdrant 2025 Recap blog): listed as **"Qdrant Edge (Beta)"**. Verbatim: *"Qdrant Edge (Beta) extended retrieval directly onto devices, enabling low-latency, deterministic search without a server dependency."* **Not mentioned in their 2026 roadmap section** of that post.
- **Docs (current):** "Qdrant Edge is **in beta**. The API and functionality may change in future releases."
- **/edge/ landing (current):** labeled **"Qdrant Edge (Beta)"** throughout; CTA "Read Quick Start Docs" + "Contact Us"; invites "apply to join the beta."
- **2026-06-01:** crate + PyPI at v0.7.2, ongoing weekly-ish releases.

**⚠️ "Public beta" wording — caution.** A third-party analysis (efficientlyconnected.com, ~Mar 2026, re: Series B) describes Qdrant "shipping a **public beta** of Qdrant on Edge … as open-source" with "a thousand organic downloads per day." I could **NOT confirm the exact phrase "public beta" on a canonical Qdrant page** — Qdrant's own pages say "(Beta)" / "in beta." **Safe stage claim: "in public beta — the packages are open-source on PyPI and crates.io under Apache-2.0."** That is defensible (packages are demonstrably public + Apache-2.0). Avoid quoting "1,000 downloads/day" as a Qdrant figure — it's an analyst's claim, and the crate itself shows only ~826 total Rust downloads.

**Series B context (BusinessWire, 2026-03-12):** Qdrant raised $50M Series B "to Define Composable Vector Search as Core Infrastructure for Production AI." Per the `qdrant-messaging` skill's company facts, the round was **led by AVP, with Bosch Ventures, Unusual Ventures, Spark Capital, and 42CAP** (use these names, not the third-party analyst's "ABP/Forty Two Cap" spellings). I was unable to fully fetch the release (timeouts), so **I cannot confirm whether it contains a specific Edge status update.** Treat as: Series B happened Mar 2026; Edge status from the release is **unconfirmed; verify before citing.**

**No GA announcement found anywhere as of 2026-06-02.** Do NOT say "GA" or "generally available." Do NOT say "production-ready" for Edge specifically.

---

## 4. NOT publicly stated — "Dylan must confirm internally"

Hard list of items with **no public number/statement** (do not assert on stage):

1. **Memory footprint in MB / RAM ceiling.** Only qualitative "minimal footprint." (Contrast: ObjectBox publishes ~3 MB binary / ~1 MB compressed — Qdrant has not.)
2. **Latency / throughput numbers.** "Deterministic performance," "low-latency" — no ms/QPS figures.
3. **Index/dataset size limits on-device** (max vectors, dimensions on constrained hardware).
4. **iOS / Android SDK matrix.** Marketing says "mobile phones / mobile agents," but **no iOS/Android wheels or mobile bindings are public.** No published Swift/Kotlin/Flutter Edge SDK. (Python+Rust only, desktop/server OSes.) → biggest gap vs the "mobile" framing.
5. **Whether Edge truly uses Gridstore** and the **exact degree of storage-format/API parity** with Qdrant server (see §1 caveats).
6. **Quantization support in Edge** (binary/scalar/PQ). Server supports it; Edge docs/blog do not explicitly list it. Unconfirmed.
7. **Pricing / commercial terms.** None public (open-source beta; no Edge pricing page). Series B analyst notes "early conversations with hardware manufacturers," "no aggressive commercialization" — treat as analyst color, confirm internally.
8. **GA timeline.** No public date.
9. **Production-readiness / support guarantees** for Edge. None stated; docs warn "API and functionality may change."

---

## 5. Competitive landscape — embedded / on-device vector search

Comparison as of 2026-06. "On-device" = runs in-process on the end device, offline.

| System | What it is | On-device story | ANN index | Hybrid (dense+sparse/FTS) | Multimodal | Footprint | Languages / SDKs | License |
|---|---|---|---|---|---|---|---|---|
| **Qdrant Edge** | Purpose-built embedded vector **search engine**, in-process library (SQLite-analogy) | In-process, offline, optional cloud-sync; desktop/server OSes (no public mobile SDK) | **Custom filterable HNSW** ✅ | **Yes — sparse + dense** ✅ | **Yes** (text/image/audio; multivector) ✅ | "Minimal" (no public MB) | Python (`qdrant-edge-py`), Rust (`qdrant-edge`) | Apache-2.0 |
| **LanceDB** | Embedded multimodal retrieval library / "AI-native lakehouse"; on Lance columnar format | Embedded, disk-first, local or cloud; runs in-process | IVF_PQ (disk-first ANN) | **Yes** — vector + full-text + SQL filter in one table | **Yes** (text/image/video/point clouds) | Low RAM, disk-first (scales to billions on disk) | Python, TypeScript, Rust | Apache-2.0 |
| **ObjectBox (vector)** | On-device **object database** + vector search; "open core" | **Strongest mobile story** — built for phones/IoT | **HNSW** ✅ (deeply integrated, no need to hold all vectors in RAM) | Hybrid "close to finished" (limited at launch) | Stores any object + vectors | **~3 MB binary, ~1 MB compressed**; ms search on commodity HW | Java/Kotlin (Android/JVM), **Dart/Flutter (iOS+Android+desktop)**, C/C++, Swift, Python (alpha) | Open core (core not fully OSS as of 4.0; planned) |
| **sqlite-vec** | SQLite extension for vector search | Runs anywhere SQLite runs (incl. mobile, WASM) | **No ANN — brute-force KNN only** (HNSW/IVF "before v1", not in stable) | No native hybrid (you build FTS5 + vec yourself) | Vectors only (float32/int8/bit) | Tiny, dependency-free | Any language with a SQLite driver | Apache-2.0 / MIT |
| **Chroma (embedded)** | Dev-friendly vector DB; embedded persistent mode | Embedded persistent via **SQLite** (DuckDB backend removed in 0.4.0); not aimed at mobile HW | HNSW (hnswlib) | Limited (metadata filter; FTS not first-class) | Vectors + metadata | Light; Python-centric | Python, JS/TS | Apache-2.0 |
| **DuckDB + VSS** | Analytics DB + vector similarity extension | Embedded, in-process | **HNSW** — but **persistence is experimental** (must opt-in; WAL recovery incomplete) | Via SQL + FTS extension (DIY hybrid) | Columnar data + vectors | Light, analytics-first | Python, many bindings (C/JVM/etc.) | MIT |
| **Milvus Lite** | Lightweight, **pure-Python** local Milvus | Local dev / small-scale only; **not for production or mobile** | FAISS segment-level indexes | BM25 FTS + vector | text (BM25); limited types | Python process | **Python only**; **Linux + macOS only (no Windows)** | Apache-2.0 |
| **FAISS (on-device)** | Similarity-search **library**, not a DB | Embeddable C++ lib; powers many others | Many ANN (IVF/PQ/HNSW) ✅ | **No** — no payload filter / hybrid as first-class | Vectors only | Light–heavy by index | C++, Python (GPU optional) | MIT |
| **Apple on-device** | Foundation Models + Core ML + Natural Language embeddings | On-device models/embeddings, **but NO built-in vector DB** | — | — | embeddings only | — | Swift | proprietary |
| **Android on-device** | AICore + Gemini Nano + ML Kit GenAI APIs | On-device inference/embeddings, **no built-in vector store** | — | — | embeddings only | — | Kotlin/Java | proprietary |

**Reading of the table:**
- **Apple & Android give you the model and embeddings but NOT the vector store** — "you'll need a separate database to store vectors and implement nearest-neighbor search" (Apple Developer Forums, WWDC25). This is the honest, powerful framing: **the on-device memory layer is the missing piece, and that is exactly the slot Qdrant Edge / ObjectBox / sqlite-vec fill.**
- **Closest direct competitor = LanceDB** (embedded, multimodal, hybrid, Python/TS/Rust, Apache-2.0, disk-first). Differentiate carefully here.
- **Strongest mobile competitor = ObjectBox** (real iOS/Android/Flutter SDKs, published tiny footprint). This is where Qdrant Edge is currently *weaker* on public evidence (no mobile SDK).
- **sqlite-vec is lighter but materially less capable** (brute-force, no native hybrid) — good contrast point.

---

## 6. Honest differentiation + messaging landmines

### Pressure-testing "the first vector search engine for embedded AI"
This is Qdrant's own press headline (BusinessWire/blog, 2025-07-29). **It is contestable and I'd avoid stating it as fact on a Main Stage:**
- **ObjectBox announced "The first On-Device Vector Database: ObjectBox 4.0" on 2024-05-16** — 14 months earlier. Verbatim claim on their site.
- **FAISS (2017)** and **sqlite-vec (stable 2024)** already do on-device vector search.
- The defensibility hinges on a narrow reading: "vector search **engine**" (vs library or object-DB-with-vectors) "for embedded AI." That's a fine print distinction an audience won't grant, and a competitor/press could call it out. **Reputationally risky for an employer-rep talk.** Recommend NOT using "first."

### What we CAN truthfully say is distinctive
Defensible, accurate angles (each survives scrutiny):
1. **"The embedded build of a production-grade server vector DB."** Qdrant Edge is the same engine family that runs Qdrant Cloud, re-architected to run in-process — so you get **server-grade hybrid (dense+sparse), multivector, multimodal, multitenancy, and filterable HNSW on-device**, then optionally **sync to the same Qdrant in the cloud.** Most embedded options are either lighter/less-capable (sqlite-vec, FAISS) or a different product lineage (ObjectBox, LanceDB).
2. **Hybrid sparse+dense + multivector + multitenancy in an embedded library** is a genuinely strong combination — sqlite-vec/FAISS don't do native hybrid; ObjectBox's hybrid was "close to finished"; LanceDB does hybrid but is a different stack.
3. **Continuity of API/query model from device → cloud** (state as "same query model," not "identical API" — see §1 caveat) is a real story: prototype on Edge, scale to Qdrant server, sync between them.

### The defensible one-liner (recommended)
> **"Qdrant Edge is the in-process, embedded build of the Qdrant search engine: the same composable hybrid (sparse plus dense), multimodal, multitenant vector search, running entirely on-device, offline, with no background threads, and able to sync to Qdrant in the cloud when you want it to."**

Shorter stage variant:
> **"Think SQLite, but for vector search: it runs in your app's process, offline, on the device, with Qdrant's full hybrid and multimodal engine inside it."** (The "SQLite, but for vector search" analogy is Qdrant's own wording in the docs, so it's safe to use.)

**Brand-mechanics notes (from `qdrant-messaging` skill):**
- **No em dashes** — Qdrant style bans them; use colons/commas/parentheses. (Both lines above are em-dash-free; my earlier drafts in this file may still contain them — strip before use.)
- **Avoid "server-grade"** and other adjective-fluff ("powerful," "seamless," "world-class"). State the concrete capability or say "the same engine as Qdrant server."
- **Say "vector search engine," not "vector database,"** for Qdrant — the house line is "a high-performance, composable vector search engine built in Rust." ("Vector database" invites commodity comparisons.) Note: Qdrant's *own* Edge pages do call Edge a "vector search engine," so this aligns.
- **"Composable" retrieval primitives** (dense, sparse, filters, multivector) is the house framing — leans into the brand and is accurate for Edge.
- Reconfirmed: **drop "first"** (see landmine #1).

### Landmines to avoid (hard list)
1. ❌ **"First vector search engine for embedded AI"** — ObjectBox (2024), FAISS, sqlite-vec predate the on-device-vector-search idea. Drop "first," or it invites a public correction.
2. ❌ **Any memory footprint MB or latency number** — none are public. Don't invent "~X MB" or "sub-millisecond." If asked, say "minimal footprint, numbers not yet public."
3. ❌ **"Runs on iPhone/Android today"** — **no public mobile SDK or wheels.** Marketing says "mobile agents/phones," but the shipped artifacts are Python+Rust on macOS/Linux/Windows (x86_64 + ARM64). Say "designed for on-device / edge hardware" and confirm the mobile SDK status internally before claiming a phone demo.
4. ❌ **"GA / generally available / production-ready"** — it's **in beta**; docs warn the API may change. Say "in public beta, open-source, Apache-2.0."
5. ❌ **"Uses Gridstore"** / **"identical API to Qdrant server"** — not publicly confirmed; say "same core engine / same query model."
6. ❌ Citing **"1,000 downloads/day"** as a Qdrant stat — that's an analyst's number; the crate shows ~826 total. Don't overstate adoption.
7. ⚠️ Be precise that **Apple/Android provide embeddings, not a vector store** — that's the gap, and it's accurate; don't imply Apple/Android "have no on-device AI."

---

## 7. Strongest accurate ~2-sentence stage description + demo

**Stage description (≤2 sentences, every clause backed above; em-dash-free per brand style):**
> "Qdrant Edge is the in-process, embedded build of the Qdrant search engine: it runs the same composable hybrid (sparse plus dense), multimodal, multitenant vector search inside your application's own process, with no server and no background threads, fully offline, so the model's long-term memory lives on the device itself. It's in open beta today, Apache-2.0 on PyPI and crates.io, and it can sync back to Qdrant in the cloud when connectivity returns."

**The demo we can truthfully show (and is defensible):**
- A **small local model** (e.g., a local LLM/embedding model running on the laptop) + **Qdrant Edge as persistent memory**, fully **offline** (airplane-mode the machine on stage).
- Show **memory persisting across sessions**: write facts/notes in session 1 → `flush` to disk → quit → relaunch → `load` the `EdgeShard` → the agent recalls prior context. This maps directly to confirmed Edge methods (`update`, `flush`, `load`, `query`).
- Optionally show **hybrid retrieval** (keyword + semantic) on the device to differentiate from sqlite-vec/FAISS.
- **Platform for the demo: a laptop (macOS ARM64 or Linux/Win x86_64)** — these are the platforms with public wheels. **Do NOT promise a phone demo** unless the mobile SDK is internally confirmed.
- Optional flourish: hit "reconnect" and show `synchronize`-to-Qdrant-server (cloud sync) — but only if you can demo it reliably; it's documented but unverified by me hands-on.

---

## 8. Source list (with dates)

**Canonical Qdrant:**
- Blog: qdrant.tech/blog/qdrant-edge/ — 2025-07-29 (primary technical description; "private beta," custom filterable HNSW, no background threads, synchronous)
- Landing: qdrant.tech/edge/ — current ("Qdrant Edge (Beta)", in-memory/disk/hybrid, multitenancy, multimodal, optional Cloud sync)
- Docs: qdrant.tech/documentation/edge/ — current ("SQLite, but for vector search"; EdgeShard methods; cloud-sync; "in beta")
- 2025 Recap: qdrant.tech/blog/2025-recap/ — 2025-12-17 ("Qdrant Edge (Beta) extended retrieval directly onto devices…"; Edge not in 2026 roadmap section)
- GitHub: github.com/qdrant/qdrant `lib/edge/` (README, monorepo, maturin build, Apache-2.0 repo)
- PyPI: pypi.org/project/qdrant-edge-py/ — v0.7.2; first release 0.1.0 2025-12-16; Apache-2.0; wheels macOS/Linux(x86_64+aarch64)/Windows; CPython 3.10+/PyPy 3.11 (no iOS/Android)
- crates.io: crates.io/crates/qdrant-edge — v0.7.2 (2026-06-01); Apache-2.0; ~826 downloads; first 2026-03-03

**Press / news:**
- BusinessWire: "Qdrant Announces Qdrant Edge: The First Vector Search Engine for Embedded AI" — 2025-07-29 (CEO quotes; "private beta")
- BusinessWire: "Qdrant Raises $50 Million Series B…" — 2026-03-12 (could not fully fetch; Edge status from release UNCONFIRMED)
- theaiinsider.tech — 2025-07-30 (private beta recap)
- blocksandfiles.com — 2025-07-29; embeddedcomputing.com — 2025 (secondary)
- efficientlyconnected.com (Series B analysis, ~Mar 2026) — third-party claim of "public beta," "open-source," "~1,000 downloads/day," "early conversations with hardware manufacturers." **Analyst, not Qdrant — treat as uncertain.**

**Competitors:**
- LanceDB: lancedb.com, github.com/lancedb/lancedb, docs.lancedb.com (Apache-2.0; embedded; hybrid; multimodal; IVF_PQ; Python/TS/Rust)
- ObjectBox: objectbox.io/the-first-on-device-vector-database-objectbox-4-0/ — 2024-05-16 ("first on-device vector database"; ~3 MB binary; HNSW; Java/Kotlin/Dart/C/Swift; open core); docs.objectbox.io/on-device-vector-search
- sqlite-vec: github.com/asg017/sqlite-vec; issue #25 (ANN tracking — brute-force only in stable); alexgarcia.xyz/sqlite-vec (KNN brute-force; float32/int8/bit)
- Milvus Lite: github.com/milvus-io/milvus-lite (pure-Python; Linux/macOS only; local dev; no Windows; no PQ/RBAC)
- Chroma: persistent SQLite-backed embedded mode (DuckDB backend removed 0.4.0)
- DuckDB VSS: duckdb.org/docs/.../vss (HNSW; experimental persistence)
- FAISS: library not DB; no native filtering/hybrid; MIT
- Apple: developer.apple.com forums WWDC25; machinelearning.apple.com/research/apple-foundation-models-2025-updates ("no built-in embedding model"; "need a separate database to store vectors")
- Android: developer.android.com/ai/gemini-nano; ML Kit GenAI APIs (on-device inference; no built-in vector store)
