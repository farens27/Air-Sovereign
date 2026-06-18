# Air Sovereignty — Tactical Intercept Lab

## Design Document

**Date:** 2026-06-18
**Status:** Approved (spike scope)
**Predecessor:** GeoOps (same monorepo pattern; new domain, Lua-first)
**Scope:** Lean spike — prove the live-editable Lua doctrine + tactical feel first; auth/CRUD/deploy deferred.

---

## Problem Statement

Wargames and air-defense simulators (Command: Modern Operations, DCS, Ace Combat's commander view) are expensive, closed, and require deep setup. They also hide the most interesting layer — **the decision logic that flies the intercept** — behind compiled AI.

This project makes that logic the *product*. You watch a radar sweep. An intruder crosses your airspace. The moment the sweep detects it, an interceptor launches — and **the intercept doctrine is a Lua function you can rewrite live, mid-flight, and watch the geometry change.**

The "meaning": air sovereignty / defensive interception education. You learn how pursuit laws (pure pursuit, proportional navigation, lead pursuit) actually behave — not by reading about them, but by feeling one line of math halve your intercept time.

---

## Design Goals

1. **Lua at the core** — the user-facing intercept doctrine is genuine Lua 5.4, edited and hot-reloaded live. This is the whole point.
2. **One coherent world** — points in normalized airspace + a distance check. No second engine (the trap that kills "combo" sims).
3. **Feel alive** — sweep-as-detector, synthesized tactical audio, stealth contacts with stale-track fading, missile flight with detonation. Almost all of this is frontend; it does not break "lean."
4. **Lean spike** — prove the risky/novel part (live Lua doctrine loop + tactical feel) before building auth/CRUD/deploy.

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

## Technology Stack & Rationale

| Layer | Technology | Why This Choice |
|-------|-----------|-----------------|
| Runtime | **Node.js 20** | Already installed on the dev machine. Single process, trivial WebSocket story. |
| HTTP + WS server | **Fastify + `ws`** | Minimal, fast, clean route + websocket coexistence. |
| **Lua engine (the core)** | **`wasmoon`** | Real **Lua 5.4 compiled to WebAssembly**. Runs genuine Lua, full `load` (the `loadstring` equivalent) for hot-reload. Keeps Lua central to the project without requiring an OpenResty install. |
| Frontend | **SolidStart (Solid.js)** | Reactive signals, no virtual DOM. Carried over from GeoOps. |
| Map | **Leaflet + OpenStreetMap** | Free, no API key. Reused from GeoOps. |
| Styling | **Plain CSS** (spike) → **Panda CSS** (expansion) | Keep the spike dependency-free; style system added when we expand. |
| Audio | **Web Audio API** | Synthesize ping/bleep/klaxon/boom live — zero asset files, zero deps. |
| Persistence | **None in spike** | Run state is in-memory. CockroachDB/PostgreSQL added in expansion for run history. |
| Dev tooling | **npm workspaces** | Monorepo (`api/`, `web/`). No Docker needed. |

> **Note on the stack pivot.** The original spike plan specified OpenResty + LuaJIT + Redis. That environment is not available on the Windows dev machine (no Docker, no Lua, no Redis). To keep **genuine Lua** at the project's core without an admin-level install, Lua now runs embedded via `wasmoon` (Lua 5.4 → WASM). Everything else is Node-native. The wow features (sweep detection, audio, stealth) are frontend and are unaffected.

---

## Coordinate System

**Normalized `x, y` in `[0, 1]`, projected to lat/lng only at render time.**

- Doctrine math is plain Cartesian: `atan2`, distance, vector math. No haversine, no spherical geometry.
- The map is a **fixed bounding box** (a small patch of ocean or desert). The backend works in `x, y`; the frontend maps `x → lng`, `y → lat` over that bbox.
- Keeps the Lua the user writes dead simple.

```
   y=1 ┌─────────────────────┐  (north)
       │                     │
       │        ◉ intruder   │
       │       /             │
       │   ⊕ radar           │
       │                     │
   y=0 └─────────────────────┘  (south)
       x=0                 x=1
```

---

## Detection Model — "The Sweep IS the Detector"

This is the single most evocative design choice. The rotating radar sweep line is **not decoration** — it *is* the detection mechanism, modeling a real rotating-antenna radar.

### How it works (per tick at 20 Hz)

1. **Sweep angle advances.** `sweep_angle = (sweep_angle + sweep_rate * dt) % 360`. Full rotation every ~4 seconds.
2. **Bearing to contact.** For each contact, compute `bearing = atan2(dx, dy)` from radar to contact.
3. **Sweep-crossing test.** A contact is *refreshed* on the tick where the sweep angle passes the contact's bearing (within the angular step this tick).
4. **On refresh (if within radar radius `R`):**
   - With probability `p_detect` per refresh → **DETECTED**. Update `last_known_pos`, set `last_seen_tick = now`, reset classification timer.
   - On the *first* ever detection of a contact → it transitions from **invisible → UNKNOWN**, then to **HOSTILE** after a short classification delay (~3 ticks).
5. **Between refreshes:** the blip **decays** (phosphor). Opacity = `f(ticks_since_last_seen)`. After `STALE_TICKS` with no re-detect → track marked **LOST** (dim ghost) or dropped.

### Why it feels alive

- The whole screen **pulses to one rhythm** — the sweep.
- A new contact *pops in* exactly when the line crosses it, not before. Pure suspense.
- Stealth is automatic: an intruder outside the sweep arc is genuinely invisible, even if inside the radius.

### Constants (tunable)

| Constant | Default | Meaning |
|---|---|---|
| `SWEEP_RATE` | 90°/s | One rotation ≈ 4s |
| `RADAR_RADIUS` | 0.30 | Detection radius (normalized) |
| `P_DETECT` | 0.85 | Per-refresh detection probability |
| `STALE_TICKS` | 40 | ~2s at 20Hz before track fades to LOST |
| `CLASSIFY_TICKS` | 3 | UNKNOWN → HOSTILE delay |

---

## The Lua Doctrine Contract (the heart of the project)

The user writes one function. It's called every tick for the interceptor, and it is **hot-reloadable** — edit it, hit Reload, and the new logic takes effect on the next tick without restarting the run.

### Signature

```lua
--- Called every tick for the interceptor.
--- @param self   table  { x, y, heading, speed }       interceptor state (normalized)
--- @param target table|nil  { x, y } or nil            last-known intruder pos; nil = not yet detected
--- @param ctx    table  { t, base, sweep }             tick count, interceptor base pos, current sweep angle
--- @return number  heading in degrees (0=N, 90=E, 180=S, 270=W)
function next_heading(self, target, ctx)
  if not target then
    return self.heading          -- blind: hold course
  end
  local dx = target.x - self.x
  local dy = target.y - self.y
  return (math.deg(math.atan2(dx, dy)) + 360) % 360   -- pure pursuit
end
```

### Sandbox

The doctrine runs in a **restricted Lua environment**:

- **Allowed:** `math`, `table`, `string`, plus a small **`geo` helper lib** (below). `print` redirected to a server log ring buffer.
- **Removed:** `io`, `os`, `loadfile`, `dofile`, `require`, `debug`, `package`.
- Errors during a tick are **caught** — the offending doctrine is flagged and the interceptor holds its last heading; the user sees the error in the editor banner.

### `geo` helper library (exposed to Lua)

```lua
geo.bearing(ax, ay, bx, by)   -- degrees 0..360 from a to b
geo.distance(ax, ay, bx, by)  -- normalized units
geo.normalize(deg)            -- wrap angle to 0..360
geo.predict(x, y, heading, speed, ticks)  -- future position assuming straight travel
```

### Ship 3 sample doctrines (dropdown)

1. **Pure Pursuit** — steer at the target's *current* last-known position. Simple; often too slow against a fast crossing target.
2. **Proportional Navigation** — keep the line-of-sight bearing constant (the real missile-guidance law). Elegant and effective.
3. **Lead Pursuit** — aim at the target's *predicted* future position. Fastest intercept; hardest to tune.

**The built-in "aha":** swap one line of math, watch intercept time halve.

---

## Run Lifecycle (state machine)

```
        Start           detection              capture/exit
IDLE ──────────▶ RUNNING ──────────▶ ENGAGING ──────────▶ ENDED
                   │                                            ▲
                   │              Reset                         │
                   └────────────────────────────────────────────┘
```

| State | Behavior |
|---|---|
| `IDLE` | No intruder. Radar sweeps idly. |
| `RUNNING` | Intruder flying; radar detecting on sweep; no intercept yet. |
| `ENGAGING` | Interceptor launched; doctrine flying it; missile visible in flight. |
| `ENDED` | Terminal: `INTERCEPTED` (dist < capture radius) or `ESCAPED` (intruder exits bbox). |

**Metrics shown at end:**
- `time_to_detect` (IDLE→first detection)
- `time_to_intercept` (detection→INTERCEPTED), or `ESCAPED`
- `misses` (LOST-track events)

---

## The "Wow" Layer (frontend, cheap)

| Feature | Mechanism |
|---|---|
| **Sweep = detector** | Backend sends `sweep_angle`; CSS rotates the line; detection events keyed to sweep crossing. |
| **Phosphor decay** | Blip opacity = `1 - (ticks_since_seen / STALE_TICKS)`. Pure CSS transition. |
| **Stealth** | Intruder layer hidden until first detection; classification UNKNOWN→HOSTILE via timed class swap. |
| **Tactical audio** | Web Audio: sonar ping on sweep rotation, bleep on new contact, klaxon on missile launch, low boom on intercept. All synthesized. |
| **Missile flight** | Interceptor position streamed tick-by-tick; trail = last N positions; predicted-intercept `X` marker from heading. |
| **Launch flash + shake** | White overlay flash (~150ms) + CSS shake (~200ms) on missile-away and on intercept. |
| **HUD readouts** | BRG (bearing), RNG (range), TTI (time to intercept), track number, classification. Sells "real system." |

---

## API Surface

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | `{ status: "ok" }` |
| GET | `/api/state` | Current run state snapshot |
| POST | `/api/control` | `{ action: "start" \| "pause" \| "reset" }` |
| GET | `/api/doctrine` | `{ source, samples, error }` |
| POST | `/api/doctrine` | `{ source }` → hot-reload; returns `{ ok, error }` |
| WS | `/ws` | Streams `{ type, ... }` frames: `state`, `sweep`, `detect`, `launch`, `end`, `log` |

---

## Folder Structure (lean)

```
air-sovereignty/
├── api/                              # Node.js backend
│   ├── src/
│   │   ├── server.ts                 # Fastify + ws bootstrap
│   │   ├── routes/
│   │   │   ├── health.ts
│   │   │   ├── control.ts            # POST /api/control
│   │   │   └── doctrine.ts           # GET/POST /api/doctrine
│   │   ├── sim/
│   │   │   ├── engine.ts             # tick loop + state machine
│   │   │   ├── geometry.ts           # normalized-space math
│   │   │   ├── detection.ts          # sweep-driven detection
│   │   │   └── constants.ts          # SWEEP_RATE, RADAR_RADIUS, ...
│   │   ├── doctrine/
│   │   │   ├── runtime.ts            # wasmoon loader + sandbox + reload
│   │   │   ├── geo-lib.ts            # geo helper lib → injected into Lua
│   │   │   └── samples.ts            # pure pursuit / prop nav / lead pursuit
│   │   ├── ws/
│   │   │   └── broadcast.ts          # ws fan-out helper
│   │   └── state/
│   │       └── run.ts                # in-memory run state (singleton)
│   ├── package.json
│   └── tsconfig.json
│
├── web/                              # SolidStart frontend
│   ├── src/
│   │   ├── app.tsx
│   │   ├── routes/play.tsx           # the single spike page
│   │   ├── components/
│   │   │   ├── tactical-map.tsx      # Leaflet: sweep, stealth blips, trails
│   │   │   ├── doctrine-editor.tsx   # textarea + Reload + sample dropdown + error
│   │   │   ├── run-controls.tsx      # Start/Pause/Reset + result + TTI/TTD
│   │   │   └── hud.tsx               # BRG/RNG/TTI/track overlays
│   │   ├── audio/
│   │   │   └── engine.ts             # Web Audio: ping/bleep/klaxon/boom
│   │   └── lib/
│   │       ├── websocket.ts
│   │       └── projection.ts         # normalized x,y → lat,lng over bbox
│   ├── app.config.ts                 # dev proxy → backend
│   └── package.json
│
├── package.json                      # npm workspaces root
└── README.md
```

---

## Performance Targets

| Metric | Target | How |
|---|---|---|
| Tick rate | 20 Hz | `setInterval(50ms)` |
| Tick cost | < 5ms | Pure JS math + one Lua call per tick |
| WS broadcast | < 16ms | JSON over ws; ~60 bytes/frame |
| Doctrine reload | < 50ms | wasmoon `load` (WASM) |
| Map render | 60fps | Solid signals update only changed layers |

---

## Security Considerations (spike-level)

1. **Lua sandbox** — doctrine runs without `io`/`os`/`require`/`loadfile`. Errors are caught, never crash the loop.
2. **No auth in spike** — single-user local tool. Explicitly noted; added in expansion.
3. **Input validation** — doctrine source size-capped; control actions validated against state machine.
4. **No SQL injection surface** — no DB in spike.

---

## Out of Scope (Expansion Path)

Auth/login · scenarios CRUD (radar placements, intruder profiles) · multi-unit rosters · multiple radars / salvo launches · terrain masking / line-of-sight · PostgreSQL run history · **intruder counter-doctrine (AI vs AI — the dream v2)** · deploy.

---

## Future Enhancements

- **AI vs AI:** the intruder also runs a Lua doctrine — evasion, jamming, terrain-hugging. Both sides editable live. This is where it becomes a genuine tactical sandbox.
- **Scenario library:** save/load radar + intruder configs; share doctrines.
- **Leaderboard:** doctrine win-rates, fastest intercepts (needs persistence).
- **Multiple intruders / waves:** ripple-fire interceptors; prioritization doctrine.
- **3D / altitude:** vertical separation; look-down/shoot-down geometry.
