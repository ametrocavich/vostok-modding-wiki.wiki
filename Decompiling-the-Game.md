# Decompiling the Game

To mod Road to Vostok, you need to understand what the game's scripts and resources look like. This means extracting and decompiling the game's `.pck` file.

---

## Why Decompile?

- **Read game scripts** to understand the code you're overriding
- **Find the right `res://` paths** for asset replacement
- **Understand method signatures** so your `super()` calls work
- **Discover game systems** (signals, node tree, data structures) for your mod to interact with
- **Diff after updates** to see what changed when your mod breaks

You don't need to decompile for asset-only mods (texture/sound swaps), but you **must** decompile to write any script-based mod.

---

## Tools

### Godot RE Tools (GDRE / gdsdecomp)

**Recommended for most users.** GUI-based tool that handles both extraction and decompilation.

- **Download:** [github.com/GDRETools/gdsdecomp](https://github.com/GDRETools/gdsdecomp)
- Supports Godot 2.x, 3.x, and 4.x
- Two modes:
  - **Extract only** — pulls raw files without converting
  - **Full Recovery** — decompiles GDScript bytecode and converts engine-native formats back to editor-friendly formats

### GodotPckTool

**CLI alternative** for scripting or automation.

- **Download:** [github.com/hhyyrylainen/GodotPckTool](https://github.com/hhyyrylainen/GodotPckTool)
- Usage:
  ```
  godotpcktool "C:\path\to\Road to Vostok Demo.pck" --action extract --output "C:\path\to\output"
  ```
- Extracts raw files but does **not** decompile GDScript bytecode (you'll get `.gdc` files). Use GDRE Tools to decompile those individually.

---

## Step-by-Step: Full Recovery with GDRE Tools

1. Download and run GDRE Tools
2. Go to **RE Tools > Recover project...**
3. Select the game's `.pck` file:
   ```
   C:\Program Files (x86)\Steam\steamapps\common\Road to Vostok Demo\Road to Vostok Demo.pck
   ```
4. Select **Full Recovery** to get a working Godot project
5. Choose an output directory and wait for extraction

### Opening in the Godot Editor

1. Download **Godot 4.6.1** (match the game's engine version)
2. Open Godot and click **Import**
3. Navigate to the decompiled project folder and select `project.godot`
4. The editor will re-import textures and mip-maps — this takes time on first open

> **Tip:** You can't run the full game from the editor (it will crash), but you can inspect everything — scene trees, scripts, resources. This is purely a research tool.

---

## Key Files to Study

| File | What it tells you |
|---|---|
| `Scripts/Database.gd` | Every item, scene, and preload path in the game |
| `Scripts/Character.gd` | Player movement, stamina, health systems |
| `Scripts/Weapon.gd` | Weapon behavior, fire modes, reload |
| `Scripts/HUD.gd` | Tooltip display, UI state management |
| `Scripts/Pickup.gd` | Item interaction, inventory tooltips |
| `Scripts/Interface.gd` | Inventory grid, item creation, context menus |
| `Scripts/AI.gd` | Enemy behavior and combat |
| `Scripts/Transition.gd` | Level transitions, weather, time-of-day |

---

## Diffing After Game Updates

When a game update breaks your mod:

1. Keep your old decompiled project (rename the folder with the build date)
2. Decompile the updated game into a new folder
3. Use a diff tool to compare the scripts you override

Focus on:
- **Changed method signatures** — will break your `super()` calls
- **Renamed/moved files** — will break your `extends` paths
- **New properties or methods** — opportunities for your mod
- **Changed node tree** — will break `get_node()` paths

---

## Tips

- **Keep the decompiled project around.** You'll reference it constantly while modding.
- **Don't modify the decompiled files directly.** They're for reading. Your mod files go in a separate folder.
- **Search is your friend.** Use your editor's search-in-files to find where functions are called or variables are used.
- **Check `Database.gd` first** if you're doing anything with items — it's the central data store.

---

## Next Steps

- [Core Concepts](Core-Concepts) — understand how the decompiled code connects to modding
- [Modding Techniques](Modding-Techniques) — put what you've learned into practice
