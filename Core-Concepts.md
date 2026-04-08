# Core Concepts

Before diving into mod creation, understanding how Godot's internals make modding possible will save you hours of confusion. This page explains the five key concepts behind Vostok modding.

---

## 1. The `res://` Virtual Filesystem

Every Godot game packages its assets into a virtual filesystem rooted at `res://`. When the game calls `load("res://Scripts/Weapon.gd")`, Godot looks up that path in its internal file table.

**Why this matters for modding:** When you load a mod archive (PCK or ZIP), its files are injected into this same virtual filesystem. If your mod contains a file at `res://Scripts/Weapon.gd`, it **replaces** the game's original version. This is the foundation of all Godot modding.

```
Game's res://                     Mod's res://
├── Scripts/                      ├── Scripts/
│   ├── Weapon.gd                 │   └── Weapon.gd  ← REPLACES original
│   ├── Character.gd              └── mods/
│   └── Database.gd                   └── MyMod/
├── Scenes/                               └── Main.gd  ← NEW file
└── ...
```

---

## 2. PCK and ZIP Resource Packs

Godot supports two archive formats for resource packs:

| Format | Compression | Speed | Tooling |
|--------|------------|-------|---------|
| `.pck` | None | Fast I/O | Requires Godot tools to create/inspect |
| `.zip` / `.vmz` | Compressed | Slightly slower | Standard tools (7-Zip, etc.) |

The mod loader uses `ProjectSettings.load_resource_pack(path)` to mount archives. Once mounted, their contents become part of `res://`.

**Key limitations:**
- Resource packs **cannot be unloaded** at runtime — removing a mod requires restarting the game
- There is **no error** if loading fails — the call silently returns `false`
- PCK files from Godot 3 are **not compatible** with Godot 4 (and vice versa)
- `.vmz` files are just renamed `.zip` files — Road to Vostok's native mod format

---

## 3. `take_over_path()` — Script Replacement

While resource pack mounting handles file-level replacement, scripts need special treatment because Godot may have already loaded them. The `take_over_path()` method tells the engine: "from now on, when anyone asks for the script at this path, give them *this* script instead."

```gdscript
# Load my override script
var script: Script = load("res://MyMod/WeaponOverride.gd")
script.reload()

# Get the original script it extends
var parent = script.get_base_script()

# Take over the original's path
script.take_over_path(parent.resource_path)
```

After this call, every node in the game that uses `res://Scripts/Weapon.gd` will now run your override script instead.

**The pattern in full:**

1. Your override script `extends "res://Scripts/Weapon.gd"` (the original)
2. Your Main.gd autoload loads the override, calls `reload()`, gets the base, and calls `take_over_path()`
3. The game runs your version, which can call `super()` to invoke original behavior

**Critical limitation:** In Godot 4, scripts with `class_name` can only be overridden **once** due to a [known engine bug](https://github.com/godotengine/godot/issues/83542). If two mods both try to `take_over_path()` on the same `class_name` script, only the last one wins and the first is silently dropped.

---

## 4. Autoloads — Your Mod's Entry Point

Autoloads are singleton nodes that Godot adds to `/root/` before any scene loads. They're your mod's entry point — the place where you set up script overrides, register new functionality, or inject UI.

In `mod.txt`:
```ini
[autoload]
MyMod="res://mods/MyMod/Main.gd"
```

This creates a node named `MyMod` that runs your `Main.gd` script. The node is added as a child of the mod loader's own node in the scene tree. From `_ready()`, you can:

- Override game scripts with `take_over_path()`
- Add child nodes (UI overlays, timers, etc.)
- Connect to game signals
- Access other game singletons

**Autoload ordering matters.** The mod loader processes mods by priority (then alphabetically), and autoloads run in that order. If your mod depends on another mod's overrides being in place, set your priority higher so you load after it.

**VostokMods-only feature:** The original VostokMods loader supports prefixing the path with `!` to load an autoload *before* the base game's autoloads. This feature is **not available** in the Metro Mod Loader.

---

## 5. The `preload()` Timing Problem

`preload()` loads resources at **compile time** — before any mod packs are mounted. This means:

- If the game uses `preload("res://Scripts/Weapon.gd")`, your mod's replacement for that file **will not take effect** on code that preloaded it
- `load()` (runtime) and `take_over_path()` are the modder's friends — they respect mounted packs
- `Database.gd` is the most critical example: it preloads every item and scene path in the game. Replacing it requires your version to have every single preload path valid, or the entire script fails to parse

This is why `take_over_path()` exists as a separate mechanism — it patches the engine's script cache *after* loading, working around the preload limitation.

---

## How It All Fits Together

Here's the timeline of what happens when you launch the game with mods:

```
1. Godot starts
2. override.cfg tells Godot to autoload modloader.gd
3. Mod loader UI appears (Mods / Compatibility / Updates tabs)
4. User clicks "Launch Game"
5. For each enabled mod (by priority, then alphabetically):
   a. Mount the archive → files enter res://
   b. Parse mod.txt
   c. Instantiate autoload scripts as children of /root/
6. Autoload _ready() functions run
   - Script overrides (take_over_path) are applied here
   - UI elements are created here
   - Signal connections are made here
7. Current scene is reloaded (reload_current_scene())
   - This forces all nodes to pick up overridden scripts
8. Game runs with all mod overrides active
```

---

## Next Steps

- [Mod Structure](Mod-Structure) — the complete `mod.txt` format and packaging rules
- [Modding Techniques](Modding-Techniques) — put these concepts into practice
