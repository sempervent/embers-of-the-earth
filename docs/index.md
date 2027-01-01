# Embers of the Earth

Embers of the Earth is a Godot farming prototype set in a post-apocalyptic steampunk world.
The repository contains design notes for soil memory, biomechanical crops, settlement trade,
and generational play. The current build is an incomplete exhibit, not a finished game.

**Status:** concept-stage prototype, version `0.1.0` in `project.godot`.

**Source:** [github.com/sempervent/embers-of-the-earth](https://github.com/sempervent/embers-of-the-earth)

**Parent index:** [sempervent.github.io/projects](https://sempervent.github.io/projects/)

## What you can do here

1. Read the [observed build](observed-build.md) notes and screenshots from a local Godot run.
2. Follow [Run the project](getting-started.md) to open the repository in Godot.
3. Use [Controls](controls.md) for the input map that actually exists in `project.godot`.
4. Read [Design notes](design-notes.md) for intended systems that are not playable yet.

## Observed in a local run

A Godot 4.7.2 run of commit `ac6e311` loaded these scenes:

| Scene | What appeared |
| --- | --- |
| Title screen | Title and subtitle on a dark background |
| Main menu | New Game, Load Game, Settings, Quit, empty save-slot list |
| Character creation | Name fields and buttons; trait and origin lists stayed empty |
| Prologue | Empty letter panel with Continue and Skip |
| Farm | Gray viewport with date, name, empty inventory, and Advance Day |

Farming, travel, marriage, weather audio, and pixel-art presentation did not appear as a
playable loop in that run. Details and screenshots are on the [observed build](observed-build.md) page.

## Boundaries

- GitHub Pages for this project is a static exhibit. It does not run the Godot game.
- Design documents in the repository describe intended systems. They are not a play guide
  for the current build.
- Pixel-art sprites, tiles, UI art, and sound folders are present as empty placeholders
  (`assets/*/.gitkeep`). A Python sprite generator can write files, but those files are
  not wired into the farm scene.
- This site does not claim a published playable release.
