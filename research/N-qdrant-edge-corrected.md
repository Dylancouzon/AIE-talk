# N — Qdrant Edge: CORRECTED platform breadth + capabilities (supersedes K on platforms)

> **CORRECTION of prior K-file conclusion.** `K-qdrant-edge.md` concluded Qdrant Edge is
> effectively **"desktop/server only — no public mobile SDK,"** and listed "iOS/Android SDK
> matrix" and "runs on iPhone/Android today" as landmines, inferring platform support from the
> **absence of iOS/Android PyPI wheels.** That inference was wrong and is retracted here.
>
> **What's actually true (this file):** Qdrant Edge is a **pure-Rust, in-process library with no
> service/daemon and no OS-specific runtime dependency**, built from the *same* core Qdrant Rust
> crates (`segment`, `shard`, `sparse`, `wal`, `bm25`). It therefore runs on the **true edge**:
> - **ARM Linux — NVIDIA Jetson and Raspberry Pi** are covered **today** by the published
>   `aarch64` Linux wheels, and Qdrant **ships a Jetson tutorial that installs Edge with
>   `pip install qdrant-edge-py`.** This is publicly documented and is the single hardest proof
>   that the K-file's "desktop/server only" reading of those wheels was wrong.
> - **Embedded / robotics / wearables** — Qdrant's own **smart-glasses POC** (`qdrant/qdrant-edge-demo`)
>   runs Edge on-device, fully offline.
> - **Mobile (iOS / Android)** and **automotive** — supported *as targets of the Rust core*
>   (cross-compile the `qdrant-edge` crate / embed it natively), and named by Qdrant as intended
>   devices ("mobile phones," "mobile agents"). **But Qdrant does NOT publicly ship a prebuilt
>   iOS/Android binary, a Swift/Kotlin/Flutter SDK, or a sample mobile app as of 2026-06-02.**
>   Insider (Dylan) confirms real mobile + automotive builds exist; treat the *mechanism* as
>   "Rust core cross-compiles" (true) and the *specific phone/car artifacts* as
>   **internal-to-confirm, not yet public.**
>
> **Rule going forward:** never read "unsupported" off a missing PyPI wheel. The wheel matrix
> tells you which *prebuilt Python binaries* exist, not which *Rust targets* the engine compiles to.

Research date: **2026-06-02.** Primary sources = Qdrant blog/docs/landing, the `qdrant/qdrant`
monorepo source (`lib/edge/`), the `qdrant/qdrant-edge-demo` repo, PyPI/crates.io APIs,
BusinessWire. Everything is split into **PUBLICLY CONFIRMED** (source + date) vs **INTERNAL /
UNCONFIRMED — Dylan to confirm.** What K got right on *capabilities/status/competitive* still
holds; this file corrects **platforms** and adds **demos, Gridstore, quantization.**

---

## 1. Platform / hardware matrix — CORRECTED

**How it runs (the mechanism — this is the crux):** Edge is an **in-process library, not a
service** ("Think of it as SQLite, but for vector search" — Qdrant docs). The published
`qdrant-edge` Rust crate is an **amalgamated, self-contained workspace** built from Qdrant's own
core libs; the Python package (`qdrant-edge-py`) is a **PyO3/maturin** binding over that crate.
There is **no separate "mobile SDK," no C/FFI/Swift/Kotlin layer in the repo** — mobile/embedded
support comes from **cross-compiling the Rust crate to the target** (or embedding it natively and
exposing your own FFI). Source: `lib/edge/Cargo.toml`, `lib/edge/publish/`, `lib/edge/python/`
(monorepo `dev` branch, read 2026-06-02).

| Target | Status | Proof / how | Source |
|---|---|---|---|
| **Linux x86_64** (laptop/server/industrial PC) | ✅ Public, prebuilt | `manylinux_2_17` + `manylinux_2_28` + `musllinux_1_2` wheels; Rust crate | PyPI `qdrant-edge-py` 0.7.2; crates.io |
| **Linux aarch64 / ARM64** — **covers NVIDIA Jetson + Raspberry Pi (64-bit OS)** | ✅ Public, prebuilt | `manylinux_2_28_aarch64` + `musllinux_1_2_aarch64` wheels. **Jetson runs Ubuntu aarch64 → these wheels install directly.** | PyPI `qdrant-edge-py` 0.7.2 (read 2026-06-02) |
| **NVIDIA Jetson (specifically)** | ✅ Public, documented + demoed | Qdrant **tutorial installs Edge via `pip install qdrant-edge-py` on Jetson**; two-shard EdgeShard; GTC 2026 talk | Docs `video-anomaly-edge-part-1/-2`; blog 2026-03-15; GTC 2026 video |
| **Raspberry Pi** | ✅ Edge-capable (aarch64 wheel) + named by Qdrant | aarch64 wheel runs on Pi OS 64-bit. *Caveat:* the popular Pi+Qdrant community posts use **server Qdrant via Docker**, not Edge — cite those as "Qdrant on Pi," not "Edge on Pi." | PyPI aarch64; Qdrant lists "edge devices … Raspberry Pi" framing |
| **macOS arm64 (Apple Silicon) + x86_64** | ✅ Public, prebuilt | `macosx_11_0_arm64`, `macosx_10_12_x86_64` wheels | PyPI 0.7.2 |
| **Windows AMD64** | ✅ Public, prebuilt | `win_amd64` wheel | PyPI 0.7.2 |
| **Embedded / robotics / wearables (smart glasses)** | ✅ Demoed by Qdrant | `qdrant/qdrant-edge-demo` runs Edge on-device, offline (smart glasses POC) | github.com/qdrant/qdrant-edge-demo |
| **iOS / Android (mobile)** | ⚠️ Engine supports the target; **no public prebuilt mobile artifact** | Rust crate cross-compiles to `aarch64-apple-ios` / `aarch64-linux-android` (standard Rust target add). **No iOS/Android wheels, no Swift/Kotlin/Flutter SDK, no sample mobile app published.** Qdrant *names* "mobile phones / mobile agents" as targets. | crates.io (Rust); BusinessWire 2025-07-29 ("mobile phones"); **Dylan to confirm internal mobile build** |
| **Automotive / in-car** | ⚠️ Insider-confirmed; **not in Qdrant primary sources** | "In-car voice assistant / automotive" framing appears only in **third-party** copy (Lystr), NOT on any Qdrant page. Dylan confirms car/automotive builds exist. | **Internal-to-confirm** |

**One honest-mechanism sentence for stage:** *"Edge is a pure-Rust, in-process library with no
background service, so it compiles to the same ARM targets your robot, Jetson, or phone already
runs — and on Jetson and Raspberry Pi you literally `pip install` it."*

**Linux-leaning crates — a real nuance to know (don't overclaim turnkey iOS).** The published
`qdrant-edge` dependency tree includes Linux-oriented crates (`io-uring`, `cgroups-rs`, `nix`,
`memmap2`). ARM **Linux** (Jetson/Pi/most robots) is squarely in scope. Bare-metal **iOS**
cross-compiles in principle (Rust supports the target) but is **not demonstrated publicly**, and
those crates are the kind of thing that needs feature-gating/fallbacks on iOS. **Safe claim:**
"runs on ARM Linux edge hardware today (Jetson/Pi); the Rust core targets mobile, with the
specific iOS/Android build to confirm internally." Source: crates.io `qdrant-edge/0.7.2/dependencies`.

---

## 2. Best citable edge demos / talks (use these on stage)

1. **Smart glasses, fully offline — `qdrant/qdrant-edge-demo`** (Qdrant-owned; created 2025-12-23,
   last pushed 2026-05-19; Python; homepage → qdrant.tech/edge/). *"A proof-of-concept for smart
   glasses that remember what they see and help you find your keys even without an internet
   connection."* On-device **CLIP ViT-B-32** (vision+text) → vectors; **two-shard EdgeShard**
   (mutable unindexed shard for instant local writes + immutable HNSW shard synced from server);
   redundant-frame skipping; **SQLite-backed offline queue** that syncs when the network returns;
   **MMR query** across both shards. This is the cleanest "frontier coming home → on a wearable,
   offline" artifact. **Source:** github.com/qdrant/qdrant-edge-demo (README, read 2026-06-02).

2. **NVIDIA Jetson — Video Anomaly Detection, Edge→Cloud.** Qdrant blog
   *"Video Anomaly Detection From Edge to Cloud With Qdrant,"* **Thierry Damiba, 2026-03-15**,
   plus the 2-part docs tutorial (`video-anomaly-edge-part-1` / `-part-2`). **Edge installed on
   Jetson via `pip install qdrant-edge-py`.** Two-shard EdgeShard on the Jetson: immutable
   HNSW baseline synced from cloud + mutable shard for live writes; **"sub-millisecond kNN
   lookups with no network dependency and full offline resilience"**; lightweight on-device
   triage gives **~6× reduction in cloud processing volume while catching ~95% of true
   anomalies.** Pairs with **NVIDIA Metropolis VSS** on Jetson and **Twelve Labs Marengo 3.0** in
   the cloud. **Conference proof:** **NVIDIA GTC 2026** talk *"GTC 2026 – Qdrant: Real-time
   GPU-Accelerated Edge-to-Cloud Video Anomaly Detection"* (on **Vultr's** YouTube channel;
   Qdrant×Vultr×NVIDIA). **Sources:** qdrant.tech/blog/video-anomaly-detection-edge-to-cloud/
   (2026-03-15); docs tutorials; youtube.com/watch?v=MwqaQKUWCDc (oEmbed-confirmed title/author).

3. **On-Device Embeddings (the "memory + local embedder" pair).** Qdrant docs page
   *"On-Device Embeddings"* shows **FastEmbed generating embeddings fully offline**
   (`local_files_only=True`, models provisioned ahead of time) feeding **Qdrant Edge** —
   `pip install fastembed qdrant-edge-py`, CLIP ViT-B-32, 512-dim, cosine. Lets you show the
   *entire* retrieval stack (embed + index + search) on-device with no network.
   **Source:** qdrant.tech/documentation/edge/edge-fastembed-embeddings/.

*(Numeric Jetson detail you can cite from the tutorial, conservatively: a worked example sizes a
mutable shard at ~8,640 points = 24h of 10-second clips and notes "on a Jetson with 8GB RAM, this
is still manageable for brute-force scan," with an immutable shard reduced to ~500 k-means
centroids. This is an illustrative tutorial sizing, NOT a published RAM-footprint benchmark — see §4.)*

---

## 3. Capabilities + status (mid-2026) — CONFIRMED, with two K-items now RESOLVED

**Status: still BETA, no GA** (unchanged from K, re-verified). Docs: *"Qdrant Edge is in beta. The
API and functionality may change in future releases."* Landing: *"Qdrant Edge (Beta)."* Packages
are **public on PyPI + crates.io, Apache-2.0.** `qdrant-edge-py` first release **0.1.0 on
2025-12-16**; latest **0.7.2** (~2026-06-01), ~weekly cadence. Launched **private beta 2025-07-29**
(BusinessWire). **No GA / "production-ready" claim anywhere — do not assert one.**

**Engine = same core as server (now well-supported, state carefully).** `lib/edge/Cargo.toml`
depends on Qdrant's own `segment`, `shard`, `sparse`, `wal`, `bm25` crates. BusinessWire
(2025-07-29, verbatim): Edge *"shares architectural principles with Qdrant OSS and Qdrant Cloud"*
and uses *"the same core capabilities that power Qdrant in cloud-native deployments."* **Safe
claim:** "same core engine / same query model as Qdrant server." Still avoid "identical API"
(local surface is `EdgeShard`, not the remote `QdrantClient` points API).

**Confirmed capabilities** (✅ verified in the public Python type stub `qdrant_edge.pyi` and/or
blog/docs, read 2026-06-02):

- In-process **library, not a service**; **no background threads/optimizers**; all ops synchronous,
  app-controlled. (Blog 2025-07-29; docs)
- **Custom filterable HNSW.** (Blog 2025-07-29)
- **Hybrid sparse + dense** with **fusion: RRF and DBSF** (`Fusion` enum). (`.pyi`; blog)
- **BM25** sparse embeddings on-device (`Bm25`, `Bm25Config`). (`.pyi`)
- **Multivector** (`MultiVectorConfig`) + **named vectors**. (`.pyi`)
- **Multimodal** (text/image/audio; multivector). (Blog; landing)
- **MMR** result diversification (`Mmr`). (`.pyi`; used in the glasses demo)
- **FormulaQuery / custom ranking** (`Formula`, `Expression`). (`.pyi`)
- **Multitenancy** ("built for edge scale"). (Landing; blog)
- **Snapshots / partial snapshots** (`snapshot_manifest`, `unpack_snapshot`,
  `update_from_snapshot`/`recover_partial_snapshot`) + a `download_partial.py` tool. (Docs; `.pyi`; repo)
- **WAL** (depends on Qdrant's `wal` crate → write-ahead durability). (`Cargo.toml`)
- **Optional Qdrant Cloud sync** ("local-first, cloud-connected when needed"); purpose: offload
  HNSW indexing to the server, back up/restore, aggregate from many devices. (Docs; landing)
- **In-memory, disk-backed, and hybrid** deployment modes. (Landing)
- **EdgeShard** API: `new`/`create`, `load`, `update`, `query`, `facet`, `scroll`, `count`,
  `retrieve`, `flush`, `close`, `optimize`, `info`, + snapshot methods. (Docs; `.pyi`)

**RESOLVED #1 — Quantization IS in Edge.** ✅ The public `qdrant_edge.pyi` exposes
**`ScalarQuantizationConfig`, `BinaryQuantizationConfig`, `ProductQuantizationConfig`,
`TurboQuantQuantizationConfig`.** (K listed this "unconfirmed.") **This is a strong stage point:**
**binary quantization shrinks the index ~32× → a 1M-vector index drops to tens of MB → fits a
phone.** Source: `lib/edge/python/qdrant_edge.pyi` (read 2026-06-02).

**RESOLVED #2 — Gridstore: YES, Edge uses it (transitively).** ✅ `edge` → `segment`, and
`lib/segment/Cargo.toml` declares **`gridstore = { path = "../gridstore" }`.** So Edge's payload/
KV storage is Qdrant's **Gridstore** (the custom KV store shipped in server 1.13, Jan 2025), via
the shared `segment` crate. (K marked this "publicly unverified"; it's now verifiable in source —
though note it's an *implementation-internals* claim, not a marketed Edge feature, so phrase as
"built on Qdrant's own storage engine, including Gridstore" if you use it.) Source:
`lib/segment/Cargo.toml` (read 2026-06-02).

---

## 4. Footprint / performance on constrained devices — what's PUBLIC vs CONFIRM

**No published RAM-footprint or latency benchmark for Edge exists.** What's public:
- Qualitative only: "minimal memory footprint," "small memory footprint," "deterministic
  performance," "sub-millisecond kNN lookups" (no ms/QPS number attached). (Landing; blog;
  Jetson blog 2026-03-15)
- **Illustrative tutorial sizing (NOT a benchmark):** "on a Jetson with **8GB RAM**" a brute-force
  scan over ~8,640 points is "manageable"; immutable shard reduced to ~500 centroids. Use only as
  "here's a realistic on-device working set," not "Edge uses X MB." (Docs `video-anomaly-edge-part-2`)
- **Index-size math you CAN cite (general, not Qdrant-specific):** 1M × 384-dim float32 HNSW ≈
  ~1.8–2 GB; **binary-quantized ≈ 32× smaller → ~tens of MB** (and Edge has binary quant, §3).
  (Carry over from `00-claims-ledger` C6.)

➡️ **Dylan to confirm internally:** actual Edge **RAM footprint (MB)**, **binary size**, **on-device
latency/QPS**, and **max vectors/dims** on a Pi/Jetson/phone. **Do NOT invent numbers on stage.**

---

## 5. Honest differentiation (embedded / edge AI)

Carried from K (still accurate) + sharpened by what we newly confirmed. As of 2026-06:

| System | On-device reach | Hybrid (dense+sparse) | Multimodal/multivector | Quantization | Mobile SDK story | License |
|---|---|---|---|---|---|---|
| **Qdrant Edge** | In-process; **ARM-Linux today (Jetson/Pi)**; Rust core targets mobile; offline; optional cloud-sync | **Yes — RRF/DBSF + BM25** ✅ | **Yes — multivector + multimodal** ✅ | **Scalar/Binary/Product/TurboQuant** ✅ | **No prebuilt iOS/Android binary / no Swift-Kotlin SDK (yet)** ⚠️ | Apache-2.0 |
| **ObjectBox** | **Strongest mobile** (real iOS/Android/Flutter SDKs); ~3 MB binary | Hybrid was "close to finished" at launch | object DB + vectors | — | **Yes (native mobile SDKs)** | open core |
| **LanceDB** | Embedded, disk-first; local or cloud | vector + FTS + SQL | text/image/video/point clouds | IVF_PQ | Python/TS/Rust (no native mobile SDK) | Apache-2.0 |
| **sqlite-vec** | Runs anywhere SQLite does (incl. mobile/WASM) | **No native hybrid** (DIY FTS5+vec) | vectors only | brute-force KNN (no ANN in stable) | via any SQLite driver | Apache/MIT |
| **FAISS** | Embeddable C++ lib (not a DB) | **No filter/hybrid** | vectors only | many (IVF/PQ/HNSW) | C++/Python | MIT |
| **Milvus Lite** | Local dev only; **not for prod/mobile**; Linux/macOS only | BM25 + vector | limited | FAISS indexes | **Python only** | Apache-2.0 |

**Truthfully distinctive about Qdrant Edge (each survives scrutiny):**
1. **It's the embedded build of a production server vector-search engine** — *same core Rust crates*
   (`segment`/`shard`/`sparse`/`wal`), so you get **server-class hybrid (RRF/DBSF), multivector,
   multimodal, multitenancy, filterable HNSW, AND quantization (incl. binary)** in-process,
   **then optionally sync to the same Qdrant in the cloud.** Most rivals are either lighter/
   less-capable (sqlite-vec, FAISS) or a different lineage (ObjectBox, LanceDB).
2. **Full hybrid + multivector + quantization in one embedded library** is a genuinely strong combo
   for edge: sqlite-vec/FAISS have no native hybrid; ObjectBox's hybrid lagged; binary quant lets
   the index fit on a phone.
3. **Device→cloud continuity of the query model** (prototype on Edge, scale to Qdrant server,
   two-way sync) — demonstrated end-to-end in the **Jetson edge-to-cloud** and **glasses** demos.

**Where we are honestly weaker (say it if pushed):** **ObjectBox still wins on the
ready-made-mobile-SDK axis** (native iOS/Android/Flutter + a published tiny binary size). Qdrant
Edge's mobile story today is "the Rust core targets mobile," not "here's our App Store SDK." Don't
claim a turnkey iPhone SDK.

**Drop "first."** Qdrant's press headline ("The First Vector Search Engine for Embedded AI") is
contestable — **ObjectBox shipped "the first on-device vector database" 2024-05-16**, and
FAISS/sqlite-vec predate the idea. Reputationally risky on a main stage. (Unchanged from K.)

---

## 6. Stage description + edge use-cases ("frontier coming home" beyond laptops)

**Accurate 1–2 sentence stage description (brand-correct: no em dashes; "vector search engine"
not "database"; no invented numbers):**

> "Qdrant Edge is the in-process, embedded build of the Qdrant search engine: the same hybrid
> (sparse plus dense), multimodal, multitenant vector search, with quantization, running entirely
> on the device, offline, with no server and no background threads, and able to sync back to
> Qdrant in the cloud when connectivity returns. It's a pure-Rust library, in open beta and
> Apache-2.0, that runs on ARM-Linux edge hardware like NVIDIA Jetson and Raspberry Pi today, and
> compiles to the same targets your phone or robot already runs on."

Shorter: *"Think SQLite, but for vector search: Qdrant's full hybrid and multimodal engine,
running in your app's process, offline, on the device — from a Jetson to a pair of smart glasses."*
("SQLite, but for vector search" is Qdrant's own docs wording.)

**Strongest real edge use-cases (devices that often CAN'T phone home → local memory is mandatory):**
- **Smart glasses / wearables** that recall what you've seen, offline (Qdrant's own demo).
- **Robots / drones / autonomous navigation** matching live camera/LiDAR/radar against an on-board
  vector map with no round-trip (Qdrant's stated use case; Jetson is the platform).
- **Jetson edge cameras** doing on-device anomaly triage, escalating only the interesting ~5% to
  cloud (Qdrant's Jetson demo → ~6× less cloud).
- **In-car assistants** working through tunnels/dead zones (insider-confirmed; public framing is
  third-party only — confirm before naming a car partner on stage).
- **Privacy-first phone "second brain"** assistants whose history/photos/chats never leave the
  device (Qdrant names "mobile phones / mobile agents"; the on-device-embeddings + Edge stack makes
  it real — though no shipped mobile SDK yet).

---

## 7. "Dylan to confirm internally" (explicit list)

1. **Mobile artifacts:** is there an internal **iOS/Android build, Swift/Kotlin/Flutter SDK, or
   sample app**? (Public = none; Rust core targets mobile, but no prebuilt mobile binary/SDK is
   published.) — **biggest gap vs the "phones" framing.**
2. **Automotive/in-car builds:** who/what? Not in any Qdrant primary source (only third-party Lystr
   copy). Need a citable Qdrant artifact before naming on stage.
3. **Footprint/perf numbers:** Edge **RAM (MB)**, **binary size**, **latency/QPS**, **max
   vectors/dims** on Pi/Jetson/phone. None public. (Don't invent.)
4. **GA timeline / production-readiness / support guarantees.** None public; docs warn the API may change.
5. **Pricing / commercial terms** for Edge. None public.
6. **Series B (2026-03-12) Edge specifics** — couldn't fully fetch the release (timeouts);
   confirm whether it contains an Edge status line before quoting it for Edge.
7. **Exact storage-format/API parity** with server beyond "same core crates + Gridstore via
   `segment`." Safe public claim is "same core engine / same query model," not "identical API."

---

## 8. Sources (with dates)

**Qdrant primary:**
- Blog: qdrant.tech/blog/qdrant-edge/ — **2025-07-29** (in-process library, no background threads,
  custom filterable HNSW, hybrid sparse+dense, multivector/multimodal, "robots, kiosks, home
  assistants, and mobile phones," private beta).
- Blog: qdrant.tech/blog/video-anomaly-detection-edge-to-cloud/ — **Thierry Damiba, 2026-03-15**
  (Edge on Jetson; two-shard; sub-ms kNN; ~6× cloud reduction; ~95% anomaly catch; Metropolis VSS;
  Twelve Labs Marengo 3.0).
- Docs tutorials: qdrant.tech/documentation/tutorials-build-essentials/video-anomaly-edge-part-1/
  and **-part-2/** (**`pip install qdrant-edge-py` on Jetson**; "Jetson with 8GB RAM"; shard sizing).
- Docs: qdrant.tech/documentation/edge/ — "SQLite, but for vector search"; EdgeShard methods; cloud
  sync; "in beta."
- Docs: qdrant.tech/documentation/edge/edge-fastembed-embeddings/ — **On-Device Embeddings**
  (FastEmbed offline, `local_files_only=True`, CLIP ViT-B-32, 512-dim).
- Landing: qdrant.tech/edge/ — "Qdrant Edge (Beta)"; in-memory/disk/hybrid; multitenancy;
  multimodal; optional Cloud sync; "mobile devices, IoT gateways, industrial PCs, drones … smart
  speakers, wearables."
- **Repo `qdrant/qdrant-edge-demo`** — **smart-glasses POC** (Qdrant-owned; created 2025-12-23,
  pushed 2026-05-19; Python; CLIP ViT-B-32; two-shard; offline SQLite sync queue; MMR). README +
  GitHub API, read 2026-06-02.
- **Monorepo `qdrant/qdrant` `lib/edge/`** (dev branch, read 2026-06-02): `Cargo.toml` (deps on
  `segment`/`shard`/`sparse`/`wal`/`bm25`), `python/qdrant_edge.pyi` (quantization classes incl.
  TurboQuant; Fusion RRF/DBSF; Mmr; Formula; Bm25; MultiVectorConfig; snapshots; facets),
  `python/README.md`, `Justfile`, `publish/` (amalgamated crate, examples). `lib/segment/Cargo.toml`
  → **`gridstore = { path = "../gridstore" }`** (confirms Edge uses Gridstore transitively).
- **GTC 2026 talk:** youtube.com/watch?v=MwqaQKUWCDc — *"GTC 2026 – Qdrant: Real-time
  GPU-Accelerated Edge-to-Cloud Video Anomaly Detection"* (channel: **Vultr**; oEmbed-confirmed,
  2026-06-02).
- 2025 Recap: qdrant.tech/blog/2025-recap/ — **2025-12-17** ("Qdrant Edge (Beta)…").

**Registries (read 2026-06-02):**
- PyPI `qdrant-edge-py` — **0.7.2**; first **0.1.0 2025-12-16**; Apache-2.0; wheels:
  macOS x86_64/arm64, **Linux x86_64 + aarch64 (manylinux 2.17/2.28 + musllinux 1.2)**, win_amd64.
  **No iOS/Android wheels** (but that does NOT mean unsupported — see §1 correction).
- crates.io `qdrant-edge` — 0.7.2; Apache-2.0; self-contained amalgamated workspace; dep tree
  includes Linux-leaning `io-uring`/`cgroups-rs`/`nix`/`memmap2`.

**Press:**
- BusinessWire 2025-07-29 — "The First Vector Search Engine for Embedded AI" (André Zayarni quotes;
  "robots, point of sales, home assistants, and mobile phones"; "same core capabilities that power
  Qdrant in cloud-native deployments"; private beta). *Treat "first" as contestable — drop it.*
- BusinessWire 2026-03-12 — $50M Series B (Edge specifics unconfirmed; couldn't fully fetch).

**Third-party (use with care — NOT Qdrant's voice):**
- lystr.tech/platform/qdrant-edge/ — source of the **automotive/in-car** framing (extrapolation,
  not a Qdrant claim).
- Community Pi+Qdrant posts (gopubby/gopenai) — use **server Qdrant via Docker** on Pi, not Edge.
