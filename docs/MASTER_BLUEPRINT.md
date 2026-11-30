# Master Blueprint: NitroXR Runtime Engine

This document defines the architecture for the NitroXR Runtime, a cloud-native XR engine designed to separate game logic (The Brain) from visual assets (The Body).

## 1. System Architecture: The "Thin-Client" Model

The NitroXR Engine is not a traditional game engine; it is a **Spatial Orchestrator**. It allows developers to write high-level logic that controls a high-fidelity environment streamed from the cloud.

### A. The Brain (The Client Runtime)
The Brain is a lightweight JavaScript library that runs on the user's device.
- **Scene Graph**: A virtual representation of the world.
- **The Heartbeat**: A deterministic 60Hz loop that ensures input $\to$ physics $\to$ render happens without jitter.
- **Asset Resolver**: A system that converts IDs (e.g., `nitro_concrete`) into actual 3D meshes and materials.

### B. The Body (The Cloud Resource Registry)
The Body is a distributed set of services that provide the sensory experience.
- **Resource Registry**: A database of PBR materials and GLB models.
- **Asset Streaming**: A system that delivers only the assets currently required by the Brain.
- **Global State**: Persistence for leaderboards, ghost paths, and UGC.

---

## 2. Technical Stack Specification

### Frontend (The Client)
- **Rendering Engine**: Three.js (as the primary WebGL/WebGPU abstraction).
- **XR Interface**: WebXR Device API (to support Oculus, Vive, Index, etc.).
- **State Management**: Event-driven, singleton-based architecture.
- **Logic Language**: JavaScript/TypeScript.

### Backend (The Cloud)
- **API Layer**: Cloudflare Workers (deployed at `https://cloud.nitroxr.com`).
- **Database**:
  - **Cloudflare KV**: For the asset registry, ghosts, and UGC maze layouts.
    *As implemented.* The original blueprint proposed MongoDB/PostgreSQL; KV was
    chosen because every current payload (asset entries, ghost paths, layout cell
    lists) is read by key and written whole, so no query layer is needed yet.
  - **Redis**: Deferred — the leaderboard currently reads through to KV.
- **Storage**: Cloudflare R2 (`.glb` models, served via
  `https://games-assets.nitroxr.com`). Model textures are **embedded in the GLB**
  as `baseColorTexture`; there are no separate texture objects to host.

---

## 3. Core Component Interaction Map

`Input (XR Controller)` $\to$ `NitroXR.onUpdate()` $\to$ `User Logic` $\to$ `NitroXR.Scene.update()` $\to$ `Renderer` $\to$ `GPU`.

**Cloud Interaction Flow:**
`Request Asset ID` $\to$ `NitroXR Cloud Registry` $\to$ `R2 Stream` $\to$ `GPU Texture/Mesh`.

---

## 4. Performance & Motion-Sickness Guardrails

To ensure a professional XR experience, the engine must enforce these "Golden Rules":

1. **The 16.6ms Rule**: The total time from input to render must never exceed 16.6ms (60fps). Any logic exceeding this must be offloaded to a Web Worker.
2. **Zero-Clipping Physics**: Collision must be absolute. No "soft" boundaries that allow the player to slide through walls.
3. **Async everything**: No synchronous network calls. All `NitroXR.Cloud` calls must use `async/await` to avoid blocking the render thread.
4. **Asset Throttling**: Load assets in priority order (Floor $\to$ Walls $\to$ Hazards $\to$ Decor).

---

## 5. Roadmap to "Gold Master" (The Laps)

The engine is built in three phases:
1. **The Skeleton (Laps 1-4)**: Scene Graph $\to$ Asset Resolver $\to$ Physics $\to$ XR Input.
2. **The Nervous System (Laps 5-7)**: Cloud API $\to$ Ghosting $\to$ UGC Persistence.
3. **The Skin (Laps 8-10)**: Culling/Optimization $\to$ DevTools $\to$ SDK Release.

| Lap | Scope | Status |
|-----|-------|--------|
| 1 | Scene graph | Done |
| 2 | Asset resolver | Done |
| 3 | Physics | Done |
| 4 | XR input | **Unverified** — code complete, no headset has run it |
| 5 | Cloud API | Done |
| 6 | Ghosting | Done |
| 7 | UGC persistence | Done — `/layouts` in KV, cloud-first with a local cache |
| 8 | Culling / optimization | Measured, asset normals fixed, wall GLB replaced with a low-poly textured box (28,605→12 tris). Remaining scene cost is avatar/goal/player models. |
| 9 | DevTools | Partial — HUD toggle (`H`), runtime health pill, and a perf overlay (`P`, `renderer.info`: draw calls/triangles/geoms/textures/fps) ship; the rest of the tooling does not |
| 10 | SDK release | Partial — published to npm, docs lag the API |

**Lap 4 is the only open blocker in phases 1-2.** A code review found and fixed
head-relative locomotion (`Scene.getViewYaw()`), but that is not a substitute for
a hardware pass. Until a headset is driven, Lap 4 stays unverified.

**Layouts are unauthenticated.** Every Worker write path — ghosts, assets,
layouts — is open. That is acceptable while layouts are self-authored, and
becomes a griefing vector the moment layouts are shared between players.

**Lap 8 measured before it changed anything.** The maze draws 97–162 meshes
per frame and 2.8M–4.6M triangles: one 28,605-triangle wall model instanced
95–159 times, from a 1.9 MB GLB. Per-frame game logic is under 0.01 ms, so the
cost is triangles, not JavaScript. Three.js culls per mesh, and where the
camera sits changes the picture completely: first-person (the XR pose) sees
4 walls / ~114k triangles, while chase sees 87–92 % and top-down/orbit see
100 %. **The triangle problem is a desktop-camera problem, not an XR problem.**
The measurement lives in `maze/tools/perf/` so it can be re-run.

**Every registry model shipped without normals.** The wall, floor, goal,
avatar and ghost GLBs carry `POSITION` + `TEXCOORD_0` and no `NORMAL`. three.js
declares `attribute vec3 normal` for `MeshStandardMaterial`, and an unbound
attribute reads as `(0,0,0)`, so `normalize(vNormal)` is `0/0` and every
surface shaded from an undefined normal. Runtime `0.3.4` computes normals at
load, only where the attribute is missing.

**Load-time decimation of the wall was rejected; a low-poly replacement shipped instead.** Offline renders and error-bounded simplification both smeared the chunky-concrete silhouette; the mesh is irregular (17,768 unique U / 17,788 unique V), so it cannot be resampled onto a coarser grid. The live `maze_wall_concrete.glb` was replaced with a simple textured box (24 verts / 12 tris) carrying the original concrete texture, uploaded to R2; the original is preserved as `maze_wall_concrete_original.glb`. The triangle budget dropped from 2.8M–4.6M to ~63k–64k per frame (the scene is now dominated by avatar/goal, not walls). Binaries go to R2 out of band; `POST /assets` stores metadata only.

**The status pill must probe, not assert.** The game header used to carry a
hardcoded `LIVE RUNTIME` label that never queried anything, so it said LIVE
while the Worker was down. It now probes `GET /health` through
`NitroXR.Cloud.checkHealth()` and renders CHECKING / LIVE / OFFLINE. A bare
2xx is not treated as healthy — the Worker must answer `{ ok: true }` — and the
static markup ships in the CHECKING state, because "not checked yet" and
"verified alive" are different facts.

**Only a completed run is ranked.** The board sorts ascending on elapsed time,
so a run that ended in eight seconds because a sentinel caught the player
three times would otherwise sit at the top of it. The game has a lose
condition — three lives per run, a catch costs one — and a defeated run is
never submitted and never ghosted. Every submission goes through one object
(`EndRun`) so the rule has a single place to live; the game asserts it has
exactly one submission call site, because a second one is how the rule gets
broken later.
