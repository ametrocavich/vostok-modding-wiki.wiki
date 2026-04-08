# Mod Structure & mod.txt Reference

This page covers everything about how a mod is organized, how `mod.txt` works, and how to package your mod correctly.

---

## File Layout

A mod archive (`.vmz` or `.zip`) must have `mod.txt` at its root. Everything else goes in a subfolder under `mods/` namespaced to your mod:

```
MyMod.vmz (or .zip)
├── mod.txt                          ← metadata, at archive root
├── mods/
│   └── MyMod/
│       ├── Main.gd                  ← autoload entry point
│       ├── SomeOverride.gd          ← script overrides
│       └── textures/
│           └── custom_icon.png      ← custom assets
└── .godot/
    └── exported/                    ← (only if you have custom scenes)
        └── .../
```

### Why namespace under `mods/YourModName/`?

When the archive is mounted, every file inside becomes part of `res://`. If two mods both include `Scripts/Main.gd`, they'll collide. Namespacing under `mods/YourModName/` prevents accidental conflicts with other mods and the base game.

**Exception:** If you're intentionally replacing a game file (like a texture), place it at the game's original path. See [Replacing Assets](Modding-Techniques.md#technique-1-replacing-assets).

---

## mod.txt Reference

`mod.txt` uses Godot's ConfigFile format (INI-style). It has three sections:

### [mod] — Required

```ini
[mod]
name="My Cool Mod"
id="my-cool-mod"
version="1.0.0"
priority=0
```

| Field | Required | Description |
|---|---|---|
| `name` | Yes | Human-readable name shown in the launcher UI |
| `id` | Yes | Unique identifier. Use only `a-z`, `-`, and `_`. Duplicate IDs are skipped |
| `version` | For updates | Semantic versioning string (e.g. `1.2.3`). Required for auto-update checking |
| `priority` | No | Load order weight. Higher = loads later = wins conflicts. Default: `0` |

### [autoload] — Optional

```ini
[autoload]
MyModMain="res://mods/MyMod/Main.gd"
```

Each entry creates a node with the given key name, running the specified script or scene. The value can be:
- A path to a `.gd` script (should `extend Node` — scripts that don't extend Node won't be added to the scene tree)
- A path to a `.tscn` PackedScene

Multiple autoloads are supported:
```ini
[autoload]
MyModMain="res://mods/MyMod/Main.gd"
MyModConfig="res://mods/MyMod/Config.gd"
```

### [updates] — Optional

```ini
[updates]
modworkshop=55672
```

The value is your mod's numeric ID on ModWorkshop (found in the URL when editing your mod). When auto-updates are enabled, the loader compares your `version` field against ModWorkshop's latest and downloads updates automatically.

---

## Packaging Rules

### The Golden Rule

**`mod.txt` must be at the root of the archive, not inside a subfolder.**

Correct:
```
Archive root/
├── mod.txt          ← HERE
└── mods/MyMod/...
```

Wrong:
```
Archive root/
└── MyMod/           ← extra folder nesting
    ├── mod.txt
    └── mods/MyMod/...
```

### Archive Formats

| Format | Extension | Notes |
|--------|-----------|-------|
| ZIP | `.zip` | Standard format. Must use **forward-slash** paths internally |
| VMZ | `.vmz` | Just a renamed `.zip`. Road to Vostok's native format |
| PCK | `.pck` | Mounted silently, no mod.txt parsing or autoloads |

### The Windows Backslash Bug

If you create a ZIP on Windows using .NET's `ZipFile.CreateFromDirectory()`, it writes backslash paths (`mods\MyMod\Main.gd`). Godot expects forward slashes (`mods/MyMod/Main.gd`) and **will silently fail to find the files**.

**Safe tools:**
- **7-Zip** — always writes forward slashes
- **PowerShell with manual entry creation** — you control the path separator
- **Godot's export** — always correct

**Unsafe:**
- .NET `ZipFile.CreateFromDirectory()` without path fixup
- Windows Explorer "Send to > Compressed folder" (usually fine, but verify)

### Including Exported Scenes

If your mod uses custom `.tscn` scenes, Godot needs the exported/imported versions. Include the `.godot/exported/` folder in your archive with only your custom scene files:

```
mod.txt
mods/MyMod/MyScene.tscn
.godot/exported/133200997/export-...-MyScene.scn
```

You can export these from the Godot editor by opening your mod as a project and using Project > Export > Export PCK/Zip.

---

## Mods Without mod.txt

Archives without `mod.txt` are still mounted as resource packs. Their files enter `res://` and can replace game assets. However:
- No autoload scripts will run
- The mod won't appear in the launcher UI with its name
- No update checking
- No priority control

This is fine for simple texture/audio replacements but limits what you can do.

---

## Accessing Other Mods' Data

The mod loader is available at `/root/ModLoader`. You can read other mods' configurations:

```gdscript
var loader = get_node("/root/ModLoader")
# The loader tracks loaded mods and their metadata
```

---

## Next Steps

- [Modding Techniques](Modding-Techniques) — the three patterns for building real mods
- [Compatibility Guide](Compatibility-Guide) — how to play nice with other mods
