# Air Sovereignty — Tactical Intercept Lab

## Task Breakdown Specification

---

## Overview

**Air Sovereignty** is a tactical intercept sandbox. A radar sweeps its coverage. An intruder crosses the airspace. When the sweep detects the intruder, an interceptor launches — and **the intercept doctrine is a Lua function the user edits live**, hot-reloaded mid-flight.

This project reuses the GeoOps monorepo pattern (and its SolidStart + Leaflet frontend) but pivots the **backend to Node.js** with **embedded Lua (wasmoon, Lua 5.4 → WASM)** as the doctrine runtime. No Docker, OpenResty, or Redis is required — the whole spike runs on what's already installed.

### What Makes This Unique

- **Lua at the core** — the user-facing intercept doctrine is genuine Lua 5.4, editable and hot-reloadable live.
- **The sweep IS the detector** — rotating radar line is the detection mechanism, not decoration (real rotating-antenna physics).
- **Tactical feel** — synthesized audio (sonar ping, bleep, klaxon, boom), stealth contacts with phosphor decay, missile flight + detonation.
- **One coherent world** — normalized `x,y` airspace; no second simulation engine.

### Lean Spike

The spike deliberately omits auth, scenario CRUD, persistence, multi-unit rosters, and deployment. It exists to prove the **live Lua doctrine loop + tactical feel** before expanding.

---

## Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Runtime | Node.js 20 | Already installed; single-process; trivial WS story |
| HTTP + WS server | Fastify + `ws` | Minimal server, clean route + websocket coexistence |
| Lua engine (core) | `wasmoon` | Lua 5.4 compiled to WebAssembly; genuine Lua + hot-reload |
| Frontend | SolidStart (Solid.js) | Reactive signals, no virtual DOM (carried from GeoOps) |
| Map | Leaflet + OpenStreetMap | Free, no API key (carried from GeoOps) |
| Audio | Web Audio API | Synthesized ping/bleep/klaxon/boom — zero asset files |
| Styling | Plain CSS (spike) | Keep spike dependency-free; Panda CSS added in expansion |
| Persistence | None (in-memory) | Run state in memory; PostgreSQL added in expansion |
| Monorepo | npm workspaces | `api/` + `web/` packages |

> **Stack note.** Original plan specified OpenResty + LuaJIT + Redis; that environment is unavailable on the Windows dev machine (no Docker/Lua/Redis). Lua stays central via `wasmoon`; the rest is Node-native. Wow features are frontend and are unaffected.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│              SolidStart Frontend (Browser)                   │
│                                                             │
│  ┌──────────────────┐ ┌──────────────┐ ┌────────────────┐  │
│  │  Tactical Map    │ │ Doctrine     │ │ Run Controls   │  │
│  │  (Leaflet)       │ │ Editor       │ │ Start/Pause/   │  │
│  │  • radar sweep   │ │ (textarea +  │ │ Reset + result │  │
│  │  • stealth blips │ │  Reload +    │ │ + TTI/TTD      │  │
│  │  • missile trail │ │  samples)    │ │                │  │
│  │  • launch flash  │ │              │ │                │  │
│  └────────┬─────────┘ └──────┬───────┘ └────────┬───────┘  │
│           │                  │                  │           │
│      WebSocket         REST (doctrine)     REST (control)   │
│      (state stream)    POST /doctrine      POST /control    │
└───────────┬─────────────────┴──────────────────┴───────────┘
            │
            ▼
┌─────────────────────────────────────────────────────────────┐
│              Node.js Backend (single process)                │
│                                                             │
│  ┌─────────────┐ ┌──────────────┐ ┌───────────────────────┐ │
│  │ HTTP + WS   │ │ Sim Engine   │ │ Doctrine Runtime      │ │
│  │ (Fastify +  │ │ (setInterval │ │ (wasmoon — Lua 5.4    │ │
│  │  ws)        │ │  @ 20Hz)     │ │  WASM, sandboxed)     │ │
│  │             │ │              │ │                       │ │
│  │ • /health   │ │ • advance    │ │ • load(source)        │ │
│  │ • /control  │ │   intruder   │ │ • reload(source)      │ │
│  │ • /doctrine │ │ • sweep det. │ │ • next_heading(...)   │ │
│  │ • /ws       │ │ • doctrine   │ │ • geo helper lib      │ │
│  │             │ │   → heading  │ │   exposed to Lua      │ │
│  │             │ │ • move       │ │                       │ │
│  │             │ │   intercept. │ │                       │ │
│  │             │ │ • end checks │ │                       │ │
│  │             │ │ • broadcast  │ │                       │ │
│  └─────┬───────┘ └──────┬───────┘ └───────────┬───────────┘ │
│        └────────────────┴─────────────────────┘             │
│                         │                                    │
│                         ▼                                    │
│                  in-memory run state                         │
│                  (no DB / no Redis in spike)                 │
└─────────────────────────────────────────────────────────────┘
```

---

## Data Model (in-memory)

All state lives in a single `RunState` object. No persistence in the spike.

```typescript
type Vec2        = { x: number; y: number };           // normalized [0,1]
type Entity      = { x: number; y: number; heading: number; speed: number };
type Classification = 'INVISIBLE' | 'UNKNOWN' | 'HOSTILE' | 'LOST';
type RunStatus   = 'IDLE' | 'RUNNING' | 'ENGAGING' | 'ENDED';
type EndReason   = 'INTERCEPTED' | 'ESCAPED' | null;

interface RunState {
  status: RunStatus;
  endReason: EndReason;
  t: number;                       // tick count
  sweepAngle: number;              // degrees 0..360

  radar:     { pos: Vec2; radius: number };
  intruder:  Entity & {
    visible: boolean;              // has ever been detected?
    classification: Classification;
    lastKnown: Vec2 | null;        // last radar-resolved position
    lastSeenTick: number;          // for phosphor decay
  };
  interceptor: Entity & { launched: boolean; trail: Vec2[] } | null;

  metrics: {
    timeToDetect: number | null;   // ticks from RUNNING start to first detection
    timeToIntercept: number | null;
    misses: number;                // LOST-track events
  };
}
```

---

## Detection Algorithm — "Sweep IS the Detector"

Per tick (20 Hz):

1. `sweepAngle = (sweepAngle + SWEEP_RATE * dt) % 360`
2. `bearing = atan2(dx, dy)` from radar to intruder
3. **Refresh condition:** `angleDelta(sweepAngle, bearing) < sweepStepThisTick` → the sweep crossed the contact's bearing this tick.
4. On refresh, if `distance < RADAR_RADIUS`:
   - `if rand() < P_DETECT` → **DETECTED**: set `visible = true`, `lastKnown = intruder.pos`, `lastSeenTick = t`, start classification timer.
   - First-ever detection → `INVISIBLE → UNKNOWN`; after `CLASSIFY_TICKS` → `HOSTILE`.
5. If `t - lastSeenTick > STALE_TICKS` → `classification = LOST` (dim ghost).
6. Outside sweep arc / radius → intruder remains invisible (no state change).

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/health` | `{ status: "ok" }` |
| GET | `/api/state` | Current run state snapshot |
| POST | `/api/control` | `{ action: "start" \| "pause" \| "reset" }` → state machine transition |
| GET | `/api/doctrine` | `{ source, samples, error, ok }` |
| POST | `/api/doctrine` | `{ source }` → hot-reload; returns `{ ok, error }` |
| WS | `/ws` | Streams `{ type, ... }` frames |

### WebSocket frame types

| `type` | Payload | When |
|--------|---------|------|
| `state` | full RunState | every tick (or on change) |
| `sweep` | `{ sweepAngle }` | every tick (drives the sweep animation) |
| `detect` | `{ intruder, classification }` | on each successful detection |
| `launch` | `{ interceptor }` | when interceptor spawns |
| `end` | `{ reason, metrics }` | run terminal |
| `log` | `{ line }` | doctrine `print()` output |

---

## The Lua Doctrine Contract

```lua
--- Called every tick for the interceptor.
--- @param self   table      { x, y, heading, speed }
--- @param target table|nil  { x, y } or nil (nil = not detected yet)
--- @param ctx    table      { t, base, sweep }
--- @return number  heading in degrees (0=N, 90=E, 180=S, 270=W)
function next_heading(self, target, ctx)
  if not target then return self.heading end
  return (math.deg(math.atan2(target.x - self.x, target.y - self.y)) + 360) % 360
end
```

### Sandbox

- **Allowed:** `math`, `table`, `string`, `geo` helper lib, `print` (→ log ring buffer).
- **Removed:** `io`, `os`, `loadfile`, `dofile`, `require`, `debug`, `package`.
- Errors caught per-tick → interceptor holds last heading; error surfaced in editor.

### `geo` helper library

```lua
geo.bearing(ax, ay, bx, by)
geo.distance(ax, ay, bx, by)
geo.normalize(deg)
geo.predict(x, y, heading, speed, ticks)
```

### Sample doctrines

1. **Pure Pursuit** (default) — steer at last-known position.
2. **Proportional Navigation** — constant line-of-sight bearing (real missile law).
3. **Lead Pursuit** — aim at predicted future position.

---

## Folder Structure

```
air-sovereignty/
├── api/
│   ├── src/
│   │   ├── server.ts
│   │   ├── routes/
│   │   │   ├── health.ts
│   │   │   ├── control.ts
│   │   │   └── doctrine.ts
│   │   ├── sim/
│   │   │   ├── engine.ts
│   │   │   ├── geometry.ts
│   │   │   ├── detection.ts
│   │   │   └── constants.ts
│   │   ├── doctrine/
│   │   │   ├── runtime.ts
│   │   │   ├── geo-lib.ts
│   │   │   └── samples.ts
│   │   ├── ws/
│   │   │   └── broadcast.ts
│   │   └── state/
│   │       └── run.ts
│   ├── package.json
│   └── tsconfig.json
│
├── web/
│   ├── src/
│   │   ├── app.tsx
│   │   ├── routes/play.tsx
│   │   ├── components/
│   │   │   ├── tactical-map.tsx
│   │   │   ├── doctrine-editor.tsx
│   │   │   ├── run-controls.tsx
│   │   │   └── hud.tsx
│   │   ├── audio/engine.ts
│   │   └── lib/
│   │       ├── websocket.ts
│   │       └── projection.ts
│   ├── app.config.ts
│   └── package.json
│
├── package.json
└── README.md
```

---

## Task Breakdown

---

# Module 0 — Scaffold

---

### Task 0.1: Initialize Monorepo + Backend Health

**Description:** Create npm-workspaces monorepo with `api/` and `web/` packages. Scaffold the Node + Fastify backend with a health endpoint.

**Acceptance Criteria:**
- [ ] Root `package.json` declares workspaces: `["api", "web"]`
- [ ] `api/` has `package.json` (type: module, deps: `fastify`, `@fastify/websocket`, `wasmoon`; dev: `typescript`, `tsx`, `@types/node`)
- [ ] `api/tsconfig.json` configured for ESM + Node 20
- [ ] `npm install` at root installs both workspaces
- [ ] `npm run dev -w api` starts Fastify on `:8080`
- [ ] `GET /api/health` returns `{ status: "ok" }`
- [ ] `.gitignore` covers `node_modules`, `dist`, `.env`

**Files to create:**
- `air-sovereignty/package.json`, `.gitignore`
- `air-sovereignty/api/package.json`, `api/tsconfig.json`
- `air-sovereignty/api/src/server.ts`, `api/src/routes/health.ts`

**Dependencies:** None

---

### Task 0.2: SolidStart Frontend Skeleton + Leaflet

**Description:** Initialize SolidStart in `web/`. Configure the dev proxy to forward `/api` and `/ws` to the backend. Render a fixed-bounding-box Leaflet map as the tactical display canvas.

**Acceptance Criteria:**
- [ ] `npm run dev -w web` starts SolidStart on `:3000`
- [ ] `/` renders the app title "Air Sovereignty"
- [ ] Dev proxy forwards `/api/*` and `/ws` → `http://localhost:8080`
- [ ] Leaflet renders a fixed-bbox OSM map filling the viewport
- [ ] `projection.ts` maps normalized `x,y ∈ [0,1]` → lat/lng over the bbox (round-trip verified)

**Files to create:**
- `web/package.json`, `web/tsconfig.json`, `web/app.config.ts`
- `web/src/app.tsx`, `web/src/routes/play.tsx`
- `web/src/lib/projection.ts`

**Dependencies:** Task 0.1

---

# Module 1 — Sim Engine

---

### Task 1.1: In-Memory Run State + Geometry

**Description:** Define the `RunState` type and a singleton store. Implement normalized-space geometry helpers (the same math the doctrine sandbox will see). Wire `GET /api/state` to return a snapshot.

**Acceptance Criteria:**
- [ ] `state/run.ts` exports `RunState` type matching the data model
- [ ] Singleton `runState` initialized to `IDLE` with radar at center, no intruder
- [ ] `geometry.ts` exports: `bearing(a,b)`, `distance(a,b)`, `normalize(deg)`, `predict(...)`, `angleDelta(a,b)`
- [ ] `GET /api/state` returns the current snapshot as JSON
- [ ] `control.ts` accepts `{ action: "reset" }` → re-initializes state to IDLE

**Files to create:**
- `api/src/state/run.ts`
- `api/src/sim/geometry.ts`
- `api/src/routes/control.ts`
- `api/src/routes/state.ts` (or fold into health module)

**Dependencies:** Task 0.1

---

### Task 1.2: Tick Loop + Intruder Motion + Sweep

**Description:** Implement the 20 Hz tick loop. Advance the sweep angle and move the intruder in a straight line. Publish state frames.

**Acceptance Criteria:**
- [ ] `sim/engine.ts` starts a `setInterval(50ms)` loop when status ≠ IDLE/ENDED
- [ ] Each tick: `sweepAngle += SWEEP_RATE * dt`, wrap `[0,360)`; `intruder.pos += velocity(heading, speed) * dt`
- [ ] Constants in `constants.ts`: `SWEEP_RATE=90°/s`, `TICK_MS=50`, `INTRUDER_SPEED`, `RADAR_RADIUS`, `P_DETECT`, `STALE_TICKS`, `CLASSIFY_TICKS`
- [ ] Broadcast `{ type: "state", state }` + `{ type: "sweep", sweepAngle }` each active tick
- [ ] `POST /api/control { action: "start" }` transitions IDLE→RUNNING, spawns intruder at edge with crossing heading, starts loop
- [ ] `POST /api/control { action: "pause" }` halts the loop without resetting state

**Files to create:**
- `api/src/sim/engine.ts`
- `api/src/sim/constants.ts`

**Files to modify:**
- `api/src/routes/control.ts` (start/pause/reset transitions)
- `api/src/state/run.ts` (intruder spawn helper)

**Dependencies:** Task 1.1

---

### Task 1.3: Sweep-Driven Detection

**Description:** Implement the detection algorithm. The sweep crossing the intruder's bearing is the trigger; radius + probability gate the result. Manage classification (INVISIBLE→UNKNOWN→HOSTILE→LOST) and phosphor decay.

**Acceptance Criteria:**
- [ ] `sim/detection.ts` exports `runDetection(state, dt)` called each tick
- [ ] Detection fires only when the sweep crossed the intruder bearing this tick (angular-step test)
- [ ] Within `RADAR_RADIUS`, `rand() < P_DETECT` → DETECTED: set `visible`, `lastKnown`, `lastSeenTick`
- [ ] First-ever detection → `classification = UNKNOWN`, record `metrics.timeToDetect`
- [ ] After `CLASSIFY_TICKS` since first detect → `classification = HOSTILE`
- [ ] If `t - lastSeenTick > STALE_TICKS` → `classification = LOST`, `metrics.misses++`
- [ ] Broadcast `{ type: "detect", ... }` on each successful detection
- [ ] Detection cannot fire while `classification === INVISIBLE` outside sweep arc

**Files to create:**
- `api/src/sim/detection.ts`

**Files to modify:**
- `api/src/sim/engine.ts` (call `runDetection` in the tick)

**Dependencies:** Task 1.2

---

### Task 1.4: WebSocket Fan-Out

**Description:** Attach `@fastify/websocket` and expose `/ws`. Maintain a set of connected clients. Provide a `broadcast(frame)` helper the engine calls.

**Acceptance Criteria:**
- [ ] `/ws` accepts connections; clients added to a `Set<WebSocket>`
- [ ] `ws/broadcast.ts` exports `broadcast(frame)` → JSON-serialized to all clients
- [ ] Disconnections cleaned up (remove from set)
- [ ] Engine uses `broadcast` for `state`, `sweep`, `detect`, `launch`, `end`, `log` frames
- [ ] Multiple browser tabs receive frames simultaneously

**Files to create:**
- `api/src/ws/broadcast.ts`

**Files to modify:**
- `api/src/server.ts` (register websocket plugin + `/ws` route)

**Dependencies:** Task 1.2

---

# Module 2 — Doctrine Layer (the wow)

---

### Task 2.1: Lua Doctrine Runtime (wasmoon) + Sandbox

**Description:** Embed Lua 5.4 via `wasmoon`. Build the doctrine loader: compile user source, run inside a sandboxed env exposing only `math/table/string/geo/print`. Cache the compiled `next_heading` function.

**Acceptance Criteria:**
- [ ] `doctrine/runtime.ts` creates a wasmoon `LuaFactory`/`LuaEngine` (single instance)
- [ ] `geo-lib.ts` injects the `geo` helper table into the Lua global env
- [ ] `load(source)` compiles user source, validates a global `next_heading` function exists, caches it
- [ ] Sandbox removes `io`, `os`, `loadfile`, `dofile`, `require`, `debug`, `package` from the env
- [ ] `print` redirected to a ring buffer (last N lines)
- [ ] `getDefault()` returns the pure-pursuit sample as initial source
- [ ] On load error, returns `{ ok: false, error: "line: msg" }` without crashing

**Files to create:**
- `api/src/doctrine/runtime.ts`
- `api/src/doctrine/geo-lib.ts`
- `api/src/doctrine/samples.ts` (pure pursuit only for now; prop nav + lead in T4.1)

**Dependencies:** Task 0.1 (wasmoon install)

---

### Task 2.2: Doctrine Endpoints + Live Reload

**Description:** Wire `GET/POST /api/doctrine`. POST compiles and atomically swaps the cached doctrine; the next tick uses the new code. Surface compile errors with line info.

**Acceptance Criteria:**
- [ ] `GET /api/doctrine` returns `{ source, samples, ok, error }`
- [ ] `POST /api/doctrine { source }` validates size, compiles, swaps cached function atomically
- [ ] Returns `{ ok: true }` on success or `{ ok: false, error }` on compile/syntax error
- [ ] Reload takes effect on the **next tick** — no sim restart required
- [ ] Source persisted in-memory (survives across requests, lost on reset)

**Files to create:**
- `api/src/routes/doctrine.ts`

**Files to modify:**
- `api/src/server.ts` (register doctrine routes)

**Dependencies:** Task 2.1

---

### Task 2.3: Interceptor Spawn + Doctrine-Driven Flight + End Checks

**Description:** On first detection, spawn the interceptor at its base. Each tick (while ENGAGING) call `doctrine.next_heading(self, target, ctx)` to get the new heading, advance it, and run end-of-run checks.

**Acceptance Criteria:**
- [ ] On transition to `HOSTILE` (first real classification) → state becomes `ENGAGING`, spawn `interceptor` at base, broadcast `{ type: "launch" }`
- [ ] Each ENGAGING tick: build `self`, `target` (lastKnown or nil), `ctx`; call cached `next_heading`
- [ ] Lua errors caught → interceptor holds last heading, error pushed to log buffer + editor banner
- [ ] Interceptor `pos += velocity(heading, speed) * dt`; push to `trail` (cap length)
- [ ] End checks: `distance(interceptor, intruder) < CAPTURE_RADIUS` → status `ENDED`, reason `INTERCEPTED`, record `timeToIntercept`
- [ ] End checks: intruder exits bbox → status `ENDED`, reason `ESCAPED`
- [ ] Broadcast `{ type: "end", reason, metrics }` on terminal
- [ ] Tick loop halts on `ENDED`

**Files to create/modify:**
- `api/src/sim/engine.ts` (engage + end logic)
- `api/src/sim/constants.ts` (`CAPTURE_RADIUS`, `INTERCEPTOR_SPEED`, `INTERCEPTOR_BASE`)

**Dependencies:** Task 1.3, Task 2.1

---

# Module 3 — Frontend

---

### Task 3.1: Tactical Map (radar, intruder, interceptor, sweep)

**Description:** Build the Leaflet tactical display. Render the radar circle, the rotating sweep line, the intruder (stealth-aware), the interceptor + trail, and predicted-intercept marker.

**Acceptance Criteria:**
- [ ] `components/tactical-map.tsx` renders radar circle (`RADAR_RADIUS`) at radar pos
- [ ] Sweep line rotates to `sweepAngle` (CSS transform or Leaflet polyline updated each frame)
- [ ] Intruder invisible until first `detect` frame; classification drives icon/color (UNKNOWN=yellow, HOSTILE=red, LOST=gray ghost)
- [ ] Phosphor decay: intruder opacity = `1 - (ticksSinceSeen / STALE_TICKS)`
- [ ] Interceptor marker + fading trail polyline once launched
- [ ] Predicted-intercept `✦` marker derived from interceptor heading
- [ ] All entities positioned via `projection.ts` (normalized → lat/lng)

**Files to create:**
- `web/src/components/tactical-map.tsx`

**Dependencies:** Task 0.2, Task 1.4 (WS frames)

---

### Task 3.2: Doctrine Editor (live reload)

**Description:** Build the doctrine editor: textarea, sample-doctrine dropdown, Reload button, and a live syntax-error banner.

**Acceptance Criteria:**
- [ ] `components/doctrine-editor.tsx` renders a `<textarea>` seeded from `GET /api/doctrine`
- [ ] Dropdown lists samples (Pure Pursuit / Proportional Nav / Lead Pursuit); selecting loads sample into textarea
- [ ] Reload button → `POST /api/doctrine { source }`; shows ✓ on success, ✗ + error on failure
- [ ] Syntax errors from the backend render in a red banner with line info
- [ ] `log` WS frames append to a small console pane below the editor
- [ ] Editor reflects current server-side source (no stale state after reload)

**Files to create:**
- `web/src/components/doctrine-editor.tsx`

**Dependencies:** Task 2.2, Task 3.1 (shared WS client)

---

### Task 3.3: Run Controls + HUD + Result

**Description:** Build the run controls (Start/Pause/Reset), the HUD readouts (BRG, RNG, TTI, classification, sweep indicator), and the terminal result banner.

**Acceptance Criteria:**
- [ ] `components/run-controls.tsx`: Start/Pause/Reset buttons → `POST /api/control`
- [ ] Buttons disabled/enabled per current status (e.g., Start disabled unless IDLE/ENDED)
- [ ] `components/hud.tsx`: BRG (radar→intruder), RNG, TTI (ticks to predicted intercept), track classification, run status
- [ ] On `{ type: "end" }` → full-width banner: "INTERCEPTED 🎯" (green) or "ESCAPED 💨" (red) + metrics (timeToDetect, timeToIntercept)
- [ ] Layout: map fills left, right rail stacks doctrine editor + controls + HUD

**Files to create:**
- `web/src/components/run-controls.tsx`
- `web/src/components/hud.tsx`

**Dependencies:** Task 3.1, Task 3.2

---

# Module 4 — Wow Layer + Polish

---

### Task 4.1: Tactical Audio (Web Audio)

**Description:** Synthesize the four sounds live — sonar ping on sweep, bleep on new contact, klaxon on missile launch, boom on intercept.

**Acceptance Criteria:**
- [ ] `audio/engine.ts` lazily creates an `AudioContext` (after first user gesture)
- [ ] `playPing()` — soft sine blip; triggered on each sweep revolution completion
- [ ] `playBleep()` — sharp higher sine; triggered on `detect` frame (debounced per track)
- [ ] `playKlaxon()` — two-tone square wave; triggered on `launch` frame
- [ ] `playBoom()` — noise burst + low sine decay; triggered on `end` INTERCEPTED
- [ ] Mute toggle in the UI
- [ ] No audio asset files

**Files to create:**
- `web/src/audio/engine.ts`

**Dependencies:** Task 3.3

---

### Task 4.2: Launch Flash + Screen Shake + Sample Doctrines

**Description:** Add the visual punch (flash + shake on launch/intercept) and ship the remaining sample doctrines (Proportional Navigation, Lead Pursuit).

**Acceptance Criteria:**
- [ ] White overlay flash (~150ms) on `launch` frame; stronger flash + ~200ms CSS shake on INTERCEPTED
- [ ] `samples.ts` includes **Proportional Navigation** (constant line-of-sight bearing) and **Lead Pursuit** (aim at predicted future position)
- [ ] Each sample documented with a one-line comment explaining the principle
- [ ] Switching samples via dropdown visibly changes intercept geometry

**Files to create/modify:**
- `web/src/components/tactical-map.tsx` (flash/shake effects)
- `api/src/doctrine/samples.ts` (add two doctrines)

**Dependencies:** Task 4.1

---

### Task 4.3: README

**Description:** Write the README: what the spike is, how to run it, how the doctrine contract works, how to extend.

**Acceptance Criteria:**
- [ ] README.md covers: overview, the wow (sweep/audio/stealth), tech stack + the pivot note, prerequisites (Node 20), setup (`npm install`, `npm run dev -w api`, `npm run dev -w web`), the Lua doctrine contract, the three sample doctrines, the expansion path
- [ ] All commands copy-paste ready

**Files to create:**
- `air-sovereignty/README.md`

**Dependencies:** All prior modules

---

## Summary

| Module | Tasks | Description |
|--------|-------|-------------|
| Module 0 — Scaffold | 0.1 to 0.2 | Monorepo, Node+Fastify backend, SolidStart + Leaflet frontend |
| Module 1 — Sim Engine | 1.1 to 1.4 | Run state, tick loop, sweep detection, WebSocket fan-out |
| Module 2 — Doctrine | 2.1 to 2.3 | wasmoon Lua runtime, sandbox, live reload, intercept logic |
| Module 3 — Frontend | 3.1 to 3.3 | Tactical map, doctrine editor, run controls + HUD |
| Module 4 — Wow + Polish | 4.1 to 4.3 | Audio, flash/shake, sample doctrines, README |
| **Total** | **15 tasks** | |

---

## Dependency Graph

```
Module 0 (Scaffold)
  ├── 0.1 (backend) ──┬── 1.1 (state) ── 1.2 (loop) ── 1.3 (detection) ── 1.4 (ws)
  │                    │                                                    │
  │                    └── 2.1 (lua runtime) ── 2.2 (endpoints)            │
  │                                              │                          │
  │                                              └──▶ 2.3 (intercept) ◀────┘
  │                                                       │
  └── 0.2 (frontend) ─── 3.1 (map) ──┬── 3.2 (editor) ───┤
                                      └── 3.3 (controls/hud)
                                                │
                                                └── 4.1 (audio) ── 4.2 (flash/doctrines) ── 4.3 (README)
```

**Recommended build order:**
1. Module 0 (sequential — foundation)
2. Module 1 (sequential — the sim must run before doctrine can fly it)
3. Module 2.1 → 2.2 (get Lua loading + reloading standalone)
4. Module 2.3 (wire doctrine into the sim)
5. Module 3 (frontend — now you can *see* it)
6. Module 4 (the wow — last, on a working base)

---

## Acceptance Criteria (Full Spike)

The spike succeeds when:

- [ ] `npm run dev -w api` + `npm run dev -w web` both start cleanly
- [ ] `GET /api/health` returns `{ status: "ok" }`
- [ ] Hitting **Start** → intruder flies straight across; radar sweep rotates visibly
- [ ] When the sweep crosses the intruder bearing (inside radius) → blip appears (UNKNOWN→HOSTILE)
- [ ] On HOSTILE classification → interceptor launches (klaxon) and pursues via the doctrine
- [ ] Editing the Lua doctrine + **Reload** changes interceptor heading on the next tick (no restart)
- [ ] Switching the sample-doctrine dropdown visibly changes intercept geometry
- [ ] Run ends with **INTERCEPTED** (flash + boom) or **ESCAPED** banner + metrics
- [ ] Audio (ping/bleep/klaxon/boom) plays; mute toggle works
- [ ] Undetected intruder is invisible; stale tracks fade to a ghost

---

## Comparison: GeoOps → Air Sovereignty

| GeoOps | Air Sovereignty |
|---|---|
| Lua backend (OpenResty/Lapis) | Lua doctrine runtime (wasmoon, Lua 5.4 WASM) |
| CockroachDB + Redis | In-memory run state (no DB in spike) |
| SolidStart + Leaflet | SolidStart + Leaflet (reused) |
| Live GPS tracking (WS) | Live tactical state (WS) |
| Geofence polygon drawing | Lua doctrine editor |
| Geofence breach detection | Sweep-driven radar detection |
| GPS simulator | Intruder + sweep-driven detection |
| REST CRUD (workers, geofences) | Run controls + doctrine reload (CRUD deferred) |
| PostGIS spatial queries | Normalized-space geometry |
| Alwaysdata deploy | Local dev only (deploy deferred) |

---

## Out of Scope (Expansion Path)

Auth/login · scenarios CRUD (radar placements, intruder profiles) · multi-unit rosters · multiple radars / salvo launches · terrain masking / line-of-sight · PostgreSQL run history + dashboard (intercept rate, doctrine win rates) · **intruder counter-doctrine (AI vs AI — the dream v2)** · deploy (Fly.io) · 3D / altitude.
