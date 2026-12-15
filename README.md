# BetterHitboxes

Hitbox detection for Roblox combat games. Handles the annoying part, figuring out if an attack actually connected, accounting for lag, so you're not reinventing that every time you build a fighting game.

Made by k1xc_1.

## What it does

- Box, sphere, capsule, and cone hitboxes (cone is good for sword swings / melee arcs)
- Lag compensation, so hits register fairly even with ping
- Optional client-side prediction hints for snappier feel
- Team filtering (won't hit your own team by default)
- Pierce-through or limit how many targets one swing can hit
- Damage falloff by distance if you want explosions etc. to do less damage at the edges
- Signals (OnHit / OnCast) so other scripts can react without you wiring everything by hand
- Debug mode that draws the actual hitboxes in-game so you can see what's going on

## Install

Grab the latest `.rbxm` from the [Releases](../../releases) page, then drag it into Studio, either straight into the Explorer (e.g. under `ReplicatedStorage` or `Workspace`), or via File > Import if your version of Studio doesn't support drag-and-drop for model files.

## Structure

```
BetterHitboxes
├── Config
├── Core/        geometry math, pose history, signals, actor tracking
├── Shapes/       Box, Sphere, Capsule, Cone, plus a registry
├── Sessions/     the actual hit-detection loop
└── Debug/        visualizer
```

## Example

```lua
local Hitbox = require(path.to.BetterHitboxes)

Hitbox.Start() -- call once on the server

local move = {
	Shape = "Box",
	Windup = 0.2,
	Active = 0.15,
	Size = Vector3.new(5, 5, 6),
	Offset = CFrame.new(0, 0, -3.5),
}

Hitbox.Cast(character, move, workspace:GetServerTimeNow(),
	function(target, sourcePose, targetPose, blocking, falloffScale)
		print(target.Name, "took", 10 * falloffScale)
		return false -- true stops here, don't hit anything else this swing
	end,
	function()
		return false -- true cancels the whole swing early
	end
)
```

## API

`Hitbox.Start(remote?)` call once. Pass a RemoteEvent if you want server debug boxes replicated to clients, otherwise leave it out.

`Hitbox.Cast(character, move, stamp, onHit, cancelled)` fires a hitbox. `onHit` gets called per target hit, return true to stop early. `cancelled` gets checked every tick so you can abort mid-swing.

`Hitbox.Pose(actor, stamp, useHints)` get an actor's interpolated pose at a point in time.

`Hitbox.AcceptPose(player, stamp, pose, velocity)` feed in a client-reported position hint (validated before it's used).

`Hitbox.GetActor(character)` grab the internal actor record if you need it.

`Hitbox.Draw(...)` / `Hitbox.Preview(...)` debug drawing.

`Hitbox.OnHit` / `Hitbox.OnCast` signals, connect like normal:

```lua
Hitbox.OnHit:Connect(function(target, sourcePose, targetPose, blocking, falloffScale, attacker)
	-- hit effects etc
end)
```

## Move table

| Field          | Shape           | What                                                   |
| -------------- | --------------- | ------------------------------------------------------ |
| Shape          | all             | "Box" / "Sphere" / "Capsule" / "Cone", defaults to Box |
| Windup, Active | all             | seconds                                                |
| Offset         | all             | depends on shape, check the shape's module             |
| Size           | Box             | Vector3                                                |
| Radius         | Sphere, Capsule |                                                        |
| Length         | Capsule         |                                                        |
| Range, Angle   | Cone            | Angle is the full arc in degrees                       |
| HitRagdolls    | all             | default false                                          |
| CheckWalls     | all             | default comes from Config                              |
| MaxTargets     | all             | leave unset to pierce through everything               |
| FriendlyFire   | all             | default false                                          |
| Filter         | all             | function(attackerActor, targetActor) returns a bool     |
| Falloff        | all             | {Inner, Outer, MinScale}                               |

## Config

Tuning (rewind window, velocity caps, sample density, debug colors, etc.) lives in the `Config` module.
