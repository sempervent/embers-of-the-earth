# Run the project

This page is the shortest path from a clone to the Godot project window.
It does not promise a complete farming session.

## Prerequisites

- Git
- Godot 4.x. `project.godot` records feature version `4.2`. The screenshots on this
  site were captured with Godot `4.7.2`.
- Optional: Python 3 and Pillow, if you want to run the sprite generator or balance simulator

## Open the project

```bash
git clone https://github.com/sempervent/embers-of-the-earth.git
cd embers-of-the-earth
```

Then either:

1. Launch Godot, choose Import or Open, and select `project.godot`.
2. Or, if `godot` is on your `PATH`:

```bash
godot --path .
```

The main scene is `res://scenes/ui/title_screen.tscn`.

## What to expect

On a local Godot 4.7.2 run of the current sources:

- The title screen and main menu draw.
- New Game opens the character-creation scene. That scene's script failed to parse
  because it uses `trait` as a loop variable, which is reserved in GDScript.
- The prologue scene opens with an empty letter panel. Its script assigns a JSON
  array to a Dictionary.
- The farm scene draws a HUD, but tile scripts fail to compile, so a farming loop
  is not available.

See [Observed build](observed-build.md) for screenshots and the matching log excerpts.

## Optional Python tools

These tools run outside Godot. They do not by themselves make the farm playable.

```bash
python3 -m pip install -r tools/requirements.txt
python3 tools/sprite_generator.py
python3 tools/sim/balance_simulator.py
```

`tools/sprite_generator.py` writes PNGs under `assets/generated/`. The farm scene
does not load those files. `tools/sim/balance_simulator.py` is a standalone
economy simulation and writes `reports/balance_report.csv`.

## Documentation preview

```bash
python3 -m pip install mkdocs mkdocs-material
mkdocs serve
```

The published site is meant to be served under `/embers-of-the-earth/`.
