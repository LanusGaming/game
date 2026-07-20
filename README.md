# Game

A 2D top-down action game built in Unity (2022.3 LTS), from scratch. Work in progress: the
level generator, save system, settings menu, and a first pass at combat are playable.

## What it can do

- Generate a full level layout on entry: rooms, a boss room, a spawn room, and the connections
  between them, with a minimap that reveals rooms as they're explored.
- Save and load up to 3 save slots, with a menu for creating, selecting, and deleting them.
- Configure Audio/Video/Controls/Gameplay settings, including rebindable controls, through a
  shared menu widget system rather than one-off screens per category.
- Fight room-based enemies: each enemy picks a movement behaviour (close distance, or keep
  a set distance while kiting) and an attack (rifle/shotgun/sniper) from a weighted, cooldown-gated
  pool, with a shared health/damage/status-effect system for player and enemies alike.

## How it works

- Rooms come in four fixed footprints (1x1, 2x1 horizontal, 2x1 vertical, 2x2), each with fixed
  door positions on its prefab. `LevelGenerator.cs` builds a level by starting from a boss room
  and repeatedly extending outward through a still-open door: it picks a candidate room type and
  position (weighted by configurable probabilities), checks that the candidate's doors actually
  line up with whatever is already placed next to it, and only commits if it fits. If a layout
  reaches a door with no valid room left to place, the attempt is discarded and generation restarts
  from scratch rather than leaving a broken level.
- Once the room graph is complete, the spawn room is chosen by propagating a distance value
  outward from the boss room through room connections, and picking among rooms at least a
  configured minimum distance away.
- Enemy movement is a `Behaviour` strategy (`Charge` moves directly toward the player, `KeepDistance`
  moves away/stops within a min/max range) independent of which `Attack` the enemy uses, so
  movement and attack patterns can be mixed per enemy.
- Player and enemies share a `Stats` (base value x multiplier, for health/damage/defense/move speed)
  and `StatusEffect` system through a common `Entity` base class.

## What's planned / missing

- Enemy pathfinding (`Pathfinding/Pathfinder.cs`) is a stub — enemies move directly toward/away
  from the player in a straight line rather than routing around obstacles.
- Only one boss room layout and a handful of room prefabs exist so far, so runs repeat content
  quickly.
- No animations for the main menu wired in yet.

## Stack

Unity 2022.3 LTS, C#, 2D Tilemaps, custom procedural generation (no third-party level-gen asset).
