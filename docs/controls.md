# Controls

These bindings come from `project.godot` and the current menu and farm scenes.
Keys listed only in older press-kit notes are omitted unless the project input
map or a scene actually uses them.

## Title screen

| Input | Observed or scripted result |
| --- | --- |
| Any pressed key or mouse button | Title script continues to the main menu |

## Menus

Menus are mouse-driven Godot buttons and text fields.

| Control | Scene | Scripted result |
| --- | --- | --- |
| New Game | Main menu | Opens character creation |
| Load Game | Main menu | Attempts to load a selected save slot |
| Settings | Main menu | Emits a signal; no settings screen is opened |
| Quit | Main menu | Quits the game |
| Begin Your Legacy | Character creation | Confirm form; script did not parse in the observed run |
| Cancel | Character creation | Emits a cancel signal |
| Continue / Skip | Prologue | Present on the scene; the prologue script did not parse in the observed run |

## Farm

| Input | Binding in `project.godot` | Scripted use |
| --- | --- | --- |
| Arrow keys or WASD | `ui_up`, `ui_down`, `ui_left`, `ui_right` | `PlayerController.gd` movement |
| E | `interact` | Till, plant, or harvest on the tile under the player, if tile scripts load |
| Advance Day button | HUD button | Calls `GameManager.advance_day()` |

The farm HUD in the observed run showed the Advance Day button. Tile interaction
was not verified as working, because `Tile.gd` failed to compile.

## Not in the current input map

`project.godot` does not bind map, journal, inventory toggle, family tree,
quicksave, or debug overlay keys. Treat those as unimplemented unless a later
commit adds them.
