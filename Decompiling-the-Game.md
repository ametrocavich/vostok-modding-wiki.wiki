# Decompiling the Game

To write script mods, you need to see the game's source code. That means cracking open the `.pck` file and decompiling the GDScript bytecode back into readable scripts.

You don't strictly need this for texture/sound swaps, but for anything involving code, this is step one.

## Tools

### GDRE Tools (gdsdecomp)

This is what most people use. It's a GUI app that handles extraction and decompilation in one shot.

- **Download:** [github.com/GDRETools/gdsdecomp](https://github.com/GDRETools/gdsdecomp)
- Supports Godot 2.x through 4.x
- Two modes: **Extract only** (raw files, fast) or **Full Recovery** (decompiles everything into a working Godot project)

### GodotPckTool

CLI alternative if you want to script things or just prefer the terminal.

- **Download:** [github.com/hhyyrylainen/GodotPckTool](https://github.com/hhyyrylainen/GodotPckTool)
- `godotpcktool "C:\path\to\Road to Vostok Demo.pck" --action extract --output "C:\path\to\output"`
- Extracts files but doesn't decompile GDScript bytecode; you'll get `.gdc` files. Use GDRE Tools to convert those.

## Walkthrough: Full Recovery

1. Download and run GDRE Tools
2. Go to **RE Tools > Recover project...**
3. Point it at the game's `.pck`:
   ```
   C:\Program Files (x86)\Steam\steamapps\common\Road to Vostok Demo\Road to Vostok Demo.pck
   ```
4. Pick **Full Recovery**
5. Choose an output folder and let it run

### Opening It in the Editor

1. Grab the Godot version that matches the game's engine (GDRE Tools tells you which one, currently Godot 4.6.1 as of early 2026)
2. Open Godot, click Import, find your decompiled folder, open `project.godot`
3. First open takes a while. The editor re-imports all the textures and mip-maps

You can poke around the scene trees, read scripts, and inspect resources. You can also try running the game from the editor — it generally works, though games with GDExtension dependencies (like Steam integration) may throw errors or crash if those native plugins aren't set up for the editor. Think of it primarily as a research tool.

## Files Worth Looking At

| File | Why you care |
|---|---|
| `Scripts/Database.gd` | Every item, scene path, and preload in the game. Look here first for item mods |
| `Scripts/Character.gd` | Player movement, stamina, health |
| `Scripts/Weapon.gd` | Firing, reloading, recoil |
| `Scripts/HUD.gd` | Tooltip display, UI state. Probably the most-modded file |
| `Scripts/Pickup.gd` | Item interactions, inventory tooltips |
| `Scripts/Interface.gd` | Inventory grid, item creation, context menus |
| `Scripts/AI.gd` | Enemy behavior |
| `Scripts/Transition.gd` | Level transitions, weather, time-of-day |

## Diffing After Updates

When a game update breaks your mod:

1. Rename your old decompiled folder (stick the build date on it)
2. Decompile the new version into a fresh folder
3. Diff the scripts you were overriding

Look for changed method signatures (breaks your `super()` calls), renamed or moved files (breaks your `extends` paths), new properties or methods (opportunities!), and restructured node trees (breaks `get_node()` paths).

## Tips

Keep the decompiled project around, you'll reference it all the time. Don't edit those files directly, they're just for reading. Use your editor's search-in-files when you need to trace how something works. And always check `Database.gd` first if you're doing anything with items.

## What Next?

- [Core Concepts](Core-Concepts) - how the decompiled code connects to modding
- [Modding Techniques](Modding-Techniques) - put what you've learned into practice
