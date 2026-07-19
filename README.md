# Game

A 2D top-down action game built in Unity (2022.3 LTS), entirely from scratch — no tutorials or
templates, no AI-generated code. Still very much a work in progress, but the core systems are
playable: procedural level generation, a save system, a full settings menu, and a first pass at
combat with room-based enemies.

## What's actually implemented

- **Procedural level generation** (`Level/Generation/LevelGenerator.cs`) — a constraint-based
  layout generator, not a random walk. Rooms come in four footprints (1x1, 2x1 horizontal/vertical,
  2x2) with fixed door positions; the generator grows the level outward from a boss room by
  repeatedly picking a still-open door, weighting candidate room types/positions by configurable
  probabilities, and checking that a candidate room's doors actually line up with whatever's
  already placed next to it. If a layout gets stuck (a door with nowhere valid to go), it discards
  the attempt and regenerates from scratch rather than leaving a broken level. Once the room graph
  is built, spawn-room placement uses a distance-from-boss-room propagation so the player always
  starts a fixed minimum number of rooms away from the boss.
- **Minimap** that mirrors the generated room graph and reveals rooms as they're explored.
- **Save system** — up to 3 save slots, serialized to disk, with a menu for creating/selecting/
  deleting saves.
- **Settings menu** — separate Audio/Video/Controls/Gameplay submenus with rebindable controls,
  built on a shared `MenuItem`/`Selector`/`Slider`/`Toggle` widget set rather than one-off UI per
  screen.
- **Combat** — a `Behaviour` strategy pattern for enemy movement (`Charge` closes distance,
  `KeepDistance` kites within a min/max range), each enemy carrying an interchangeable `Attack`
  (`Rifle`/`Shotgun`/`Sniper`), plus a shared `Stats`/`StatusEffect`/`Entity` base for player and
  enemies alike.

## What's not finished yet

- Enemy pathfinding (`Pathfinding/Pathfinder.cs`) is a stub — enemies currently move directly
  toward/away from the player in a straight line rather than routing around obstacles.
- Only one boss room layout and a handful of room prefabs exist so far, so runs repeat content
  quickly.
- No animations for the main menu wired in.

## Running it

Open in Unity **2022.3.28f1** (or newer 2022.3 LTS), open the `Menu` scene, and press Play.

## Stack

Unity 2022.3 LTS, C#, 2D Tilemaps, custom procedural generation (no third-party level-gen asset).
