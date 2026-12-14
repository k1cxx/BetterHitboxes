# BetterHitboxes

**A modular, server-authoritative hitbox detection system for Roblox, with lag compensation and client-side prediction.**

BetterHitboxes handles the hard part of melee/ranged combat — accurately detecting when an attack connects, even with network latency — so you can focus on building your combat system on top of it. It supports multiple hitbox shapes, team filtering, damage falloff, and a signal-based API for hooking in your own effects and logic.

Created by **k1xc_1**.

---

## Features

- **4 hitbox shapes** — Box, Sphere, Capsule, and Cone (melee arc), each pluggable via a simple shape registry
- **Lag compensation** — rewinds target positions using pose history so hits register fairly regardless of ping
- **Client-side hint prediction** — optional client-reported position hints, validated and smoothed server-side, for responsive-feeling combat
- **Team-aware filtering** — automatic same-team skip, plus a custom `Filter(attacker, target)` hook for anything more specific
- **Multi-target control** — cap hits per swing (`MaxTargets`) or leave it unlimited for a piercing attack
- **Distance-based damage falloff** — built-in `Falloff` scaling (inner/outer radius + minimum scale)
- **Signals** — `OnHit` and `OnCast` let other systems (VFX, analytics, achievements) listen in without touching your combat code
- **Debug visualization** — draws any hitbox shape live, both server-authoritative and client-predicted previews
- **Wall/obstruction checks** — optional raycast gate so hits can't pass through geometry

---

## Installation

BetterHitboxes is published as a Roblox Package. Insert it into your place (e.g. under `ReplicatedStorage` or `Workspace`) via the Toolbox, or drag it in from your Package library in Studio.

---

## Package Structure

```
BetterHitboxes (ModuleScript — public API)
├── Config                  — tunable parameters, Debug settings, Version
├── Core/
│   ├── Geometry             — pure shape-overlap math
│   ├── History              — pose history + lag-compensated sampling
│   ├── Signal               — lightweight event system
│   └── Actors               — character discovery/registry, team tracking
├── Shapes/
│   ├── Box, Sphere, Capsule, Cone
│   └── Registry             — move.Shape name → implementation lookup
├── Sessions/
│   ├── Session              — one active hitbox sweep
│   └── Manager              — owns + steps all active sessions
└── Debug/
    └── Draw                 — visualizes hitboxes (server + client preview)
```

---

## Quick Start

```lua
-- Server script
local Hitbox = require(path.to.BetterHitboxes)

-- Call once, anywhere on the server. Pass a RemoteEvent if you want
-- server-side debug hitboxes replicated to clients (optional).
Hitbox.Start()

-- Somewhere in your attack-handling code:
local character = player.Character
local stamp = workspace:GetServerTimeNow()

local move = {
	Shape = "Box",
	Windup = 0.2,   -- seconds before the hitbox becomes active
	Active = 0.15,  -- seconds the hitbox stays active
	Size = Vector3.new(5, 5, 6),
	Offset = CFrame.new(0, 0, -3.5), -- relative to the attacker's root pose
}

Hitbox.Cast(character, move, stamp,
	function(targetModel, sourcePose, targetPose, blocking, falloffScale)
		-- apply damage here
		print(targetModel.Name, "hit for", 10 * falloffScale)
		return false -- return true to stop the swing early (non-piercing)
	end,
	function()
		return false -- return true to cancel the swing mid-flight
	end
)
```

---

## API Reference

### `Hitbox.Start(remote?)`
Initializes actor discovery and the shared per-frame update loop. `remote` is an optional `RemoteEvent` used to replicate debug hitboxes to clients. Safe to call once without a remote.

### `Hitbox.Cast(character, move, stamp, onHit, cancelled) -> session | nil`
Starts a hitbox sweep for `character`.
- `onHit(targetModel, sourcePose, targetPose, blocking, falloffScale) -> boolean` — return `true` to stop the session early (e.g. a non-piercing hit).
- `cancelled() -> boolean` — lets you abort the swing mid-flight (e.g. the attacker got stunned).

### `Hitbox.Pose(actor, stamp, useHints) -> CFrame, blocking`
Returns an actor's interpolated/predicted pose at a given server timestamp.

### `Hitbox.AcceptPose(player, stamp, pose, velocity) -> boolean`
Feeds a validated client-reported position hint into that player's prediction history. Returns whether it was accepted.

### `Hitbox.GetActor(character) -> actor | nil`
Looks up the internal actor record for a character, if registered.

### `Hitbox.Draw(poses, size, color)` / `Hitbox.Preview(character, move, stamp, cancelled)`
Debug visualization helpers — draw hitbox shapes directly, or auto-preview a move as it animates.

### `Hitbox.OnHit` / `Hitbox.OnCast` (Signals)
```lua
Hitbox.OnHit:Connect(function(targetModel, sourcePose, targetPose, blocking, falloffScale, attackerCharacter)
	-- e.g. play a hit effect
end)

Hitbox.OnCast:Connect(function(attackerCharacter, move, session)
	-- e.g. play a swing sound
end)
```

---

## Move Table Reference

| Field | Type | Applies To | Notes |
|---|---|---|---|
| `Shape` | string | all | `"Box"` \| `"Sphere"` \| `"Capsule"` \| `"Cone"` (default `"Box"`) |
| `Windup` / `Active` | number | all | Seconds |
| `Offset` | CFrame | all | Meaning depends on shape — see `Shapes/*.lua` |
| `Size` | Vector3 | Box | Full size |
| `Radius` | number | Sphere, Capsule | |
| `Length` | number | Capsule | |
| `Range` | number | Cone | |
| `Angle` | number | Cone | Full arc angle, in degrees |
| `HitRagdolls` | boolean? | all | Default `false` |
| `CheckWalls` | boolean? | all | Default from `Config.Hitbox.CheckWalls` |
| `MaxTargets` | number? | all | Default unlimited (pierce-through) |
| `FriendlyFire` | boolean? | all | Default `false` (same-team targets skipped) |
| `Filter` | function? | all | `(attackerActor, targetActor) -> boolean` |
| `Falloff` | table? | all | `{Inner, Outer, MinScale}` |

---

## Configuration

Tunables live in `Config.Hitbox` — prediction/rewind windows, velocity caps, sampling density, and `Debug` settings (`Enabled`, `LocalPreview`, `ServerPreview`, colors, etc.). See the `Config` module for the full list and defaults.

---

## Requirements

- Luau / Roblox Studio
- No external dependencies
