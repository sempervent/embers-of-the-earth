# Design notes

This page separates intended design from the current build.
The repository stores longer design, lore, and player-guide drafts under `docs/`.
Those drafts describe a larger game than the observed Godot run.

## Intended game

Design files describe a farming sim with:

- Soil that records crop history
- Biomechanical crops such as Ironwheat, Steamroot, Cogbean, and Rustmoss
- A 10 x 10 farm grid
- Generational succession after a farmer ages
- Travel to settlements for trade and marriage
- Faction reputation
- Weather, journal text, and a machine-versus-nature entropy path

Crop and soil names above do exist in `data/crops.json` and `data/soil_types.json`.
Faction names exist in `data/factions.json`. Data files are not a playable loop.

## Present in source, not verified as playable

| Area | What the tree contains | Observed status |
| --- | --- | --- |
| Farming | Tile, grid, controller, crop JSON | Tile scripts failed to compile |
| Calendar and aging | `GameManager.gd`, `Player.gd` | HUD date appeared; age label stayed default |
| Menus | Title, menu, creation, prologue scenes | Title and menu drew; later scripts failed |
| Atmosphere | Weather, FX, music, journal scripts | Weather and FX scripts failed to parse |
| Travel and related systems | Additional scripts and JSON | Not instanced by the current scene flow |
| Pixel art | Empty asset folders plus a sprite generator | Farm and player nodes have no textures |

## How to read the older drafts

Files such as `docs/GAME_DESIGN.md`, `docs/PLAYER_GUIDE/`, and `docs/SYSTEMS/`
are design or implementation notes. Several of them are written as if later
systems already ship. Use [Observed build](observed-build.md) when you need the
current runtime picture.

Longer drafts remain in the repository for history. This published site keeps
them out of the MkDocs build so the public pages stay limited to corroborated
behavior.
