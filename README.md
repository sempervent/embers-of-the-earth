# Embers of the Earth

Concept-stage Godot prototype for a post-apocalyptic steampunk farming sim.
The repository includes design notes for soil memory, biomechanical crops,
settlement trade, and generational play. The current tree is an incomplete
exhibit, not a finished game.

Public exhibit: [<https://sempervent.github.io/embers-of-the-earth/>](https://sempervent.github.io/embers-of-the-earth/)

Parent index: [<https://sempervent.github.io/projects/>](https://sempervent.github.io/projects/)

## Current build

A local Godot 4.7.2 run of this repository drew the title screen and main menu.
Character creation and prologue scenes opened, but their scripts failed to parse.
The farm scene drew a HUD on a gray field. Farming, travel, marriage, and
pixel-art presentation were not observed as a playable loop.

See [docs/observed-build.md](docs/observed-build.md) for screenshots and log excerpts.

## Requirements

- Godot 4.x (`project.godot` records `4.2`; capture used `4.7.2`)
- Optional: Python 3 and Pillow for `tools/`

## Run

```bash
git clone https://github.com/sempervent/embers-of-the-earth.git
cd embers-of-the-earth
godot --path .
```

Or open `project.godot` in the Godot editor and run the project.
The main scene is `scenes/ui/title_screen.tscn`.

## Controls

- Title screen: any key or mouse button continues to the main menu
- Menus: mouse
- Farm movement: arrow keys or WASD
- Farm interact: E
- Farm HUD: Advance Day button

Details: [docs/controls.md](docs/controls.md)

## Design notes versus implemented behavior

`docs/GAME_DESIGN.md` and the older player-guide drafts describe intended systems.
They are not a play guide for the current build.
[docs/design-notes.md](docs/design-notes.md) keeps that split explicit.

## Optional tools

```bash
python3 -m pip install -r tools/requirements.txt
python3 tools/sprite_generator.py
python3 tools/sim/balance_simulator.py
```

The sprite generator can write PNGs. Those files are not wired into the farm scene.
The balance simulator is a standalone Python model, not the Godot runtime.

## License

MIT. See [LICENSE](LICENSE).
