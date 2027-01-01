# Observed build

These notes come from opening this repository in Godot and reading the matching
source. They describe what the current tree actually did.

## Run facts

- Repository commit: `ac6e3119b8e7fa713357b4ed65f4348f748f10e9`
- Engine used for capture: Godot `4.7.2.stable.official`
- Project feature tag: `4.2` in `project.godot`
- Viewport: 1024 x 768
- Capture method: Godot loaded each scene and saved the viewport PNG

The project still contains compile errors on this engine. A different Godot 4.x
build may print different messages. The screenshots below are from that run.

## Title screen

![Title screen showing EMBERS OF THE EARTH and the subtitle The earth remembers. The bloodline
continues.](assets/screenshots/01-title-screen.png)

`scenes/ui/title_screen.tscn` draws the title and subtitle. After input, the
script changes to the main menu.

## Main menu

![Main menu with New Game, Load Game, Settings, Quit, and Version 0.1.0 - Alpha
Build](assets/screenshots/02-main-menu.png)

The menu scene draws four buttons, a Save Slots label, and the version line.
New Game changes to character creation. Quit exits the tree. Settings only emits
a signal; no settings scene is opened. Load Game looks for `user://save_N.json`
files. The GameManager save helper writes `user://savegame.json`.

## Character creation

![Character creation form with name fields, empty dropdowns, Begin Your Legacy, and
Cancel](assets/screenshots/03-character-creation.png)

The scene file loads, but `scripts/ui/CharacterCreation.gd` failed to parse:

```text
Parse Error: Expected loop variable name after "for".
at: GDScript::reload (res://scripts/ui/CharacterCreation.gd:63)
```

Line 63 is `for trait in available_traits:`. `trait` is a reserved word in
GDScript, so the dropdowns were not filled.

## Prologue

![Prologue letter panel with empty text area, Continue, and Skip](assets/screenshots/04-prologue.png)

The prologue scene draws the letter panel and buttons. The script failed to parse:

```text
Parse Error: Value of type "Array" cannot be assigned to a variable of type "Dictionary".
at: GDScript::reload (res://scripts/ui/PrologueSequence.gd:40)
```

`DataLoader.load_json_file()` returns an Array. The letter text from
`data/prologue/first_winter_letter.json` did not appear.

## Farm scene

![Farm scene with a flat gray field and a HUD showing Year 1, Day 1, Elias Coalroot - Age 43, empty inventory, and
Advance Day](assets/screenshots/05-farm-scene.png)

The farm scene loads a 10 x 10 grid of tile nodes and a HUD. In the same run:

- `WeatherSystem.gd` and `VisualEffects.gd` failed to parse (`ParticlesMaterial`
  is not a Godot 4 type; the Godot 4 name is `ParticleProcessMaterial`).
- `Tile.gd` then failed to compile because it depends on `AtmosphereManager`.
- `GameUI.gd` called `player.has("character_name")`. Godot 4 nodes do not provide
  the Godot 3 `has()` helper, so the HUD kept the scene default `Age 43` even
  though GameManager had set the player age to 68.
- Tile and player sprites have no texture assigned. The farm view stayed a flat gray field.

Farming actions such as till, plant, grow, and harvest are written in
`Tile.gd`, `FarmGrid.gd`, and `PlayerController.gd`. They were not observed as a
working loop in this run.

## Source that exists, but is not a playable loop

The repository also contains GDScript and JSON for NPCs, travel, settlements,
marriage, production, entropy, weather, journal text, and save schemas. Most of
those scripts are not instanced by the title, menu, prologue, or farm scenes.
JSON files such as `data/crops.json` and `data/factions.json` are data, not proof
that the matching player systems run.

## What this exhibit does not show

- Pixel-art farming
- Settlement travel or trade
- Marriage or heir selection UI
- Weather particles, procedural music playback, or journal UI
- A packaged desktop export (`export_presets.cfg` is gitignored and was not in the tree)
