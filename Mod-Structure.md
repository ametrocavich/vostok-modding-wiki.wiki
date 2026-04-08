# Mod Structure & mod.txt

A mod is just a zip file with a config file and your scripts. That's really all there is to it. This page covers how to lay things out so the mod loader finds everything.

## File Layout

A mod archive (`.vmz` or `.zip`) needs `mod.txt` at its root. Your actual mod files go in a subfolder namespaced to your mod:

```
MyMod.vmz (or .zip)
├── mod.txt                          ← at archive root
├── mods/
│   └── MyMod/
│       ├── Main.gd                  ← autoload entry point
│       ├── SomeOverride.gd          ← script overrides
│       └── textures/
│           └── custom_icon.png      ← custom assets
└── .godot/
    └── exported/                    ← only needed for custom scenes
        └── .../
```

### Why namespace under `mods/YourModName/`?

When the archive is mounted, every file inside becomes part of `res://`. If two mods both ship `Scripts/Main.gd`, they collide. Putting your stuff under `mods/YourModName/` keeps it separate from the game and from other mods.

The exception: if you're intentionally replacing a game file (like a texture), put it at the game's original path. See [asset replacement](Modding-Techniques#technique-1-replacing-assets).

## mod.txt

Uses Godot's ConfigFile format (basically INI). Three sections:

### [mod]: Required

```ini
[mod]
name="My Cool Mod"
id="my-cool-mod"
version="1.0.0"
priority=0
```

| Field | Required | What it does |
|---|---|---|
| `name` | Yes | Display name in the launcher |
| `id` | Yes | Unique ID. Stick to `a-z`, `-`, `_`. Dupes get skipped |
| `version` | For updates | Semver string like `1.2.3`. Needed for auto-update checking |
| `priority` | No | Load order weight. Higher = loads later = wins conflicts. Default `0` |

### [autoload]: Optional

```ini
[autoload]
MyModMain="res://mods/MyMod/Main.gd"
MyModConfig="res://mods/MyMod/Config.gd"
```

Each entry creates a node with that key name, running the script or scene you point to. Scripts **must** extend `Node` (or a Node subclass) — if they don't, the mod loader logs a warning and skips the autoload. You can also point to a `.tscn` PackedScene.

### [updates]: Optional

```ini
[updates]
modworkshop=55672
```

Your mod's numeric ID on ModWorkshop (the number in the URL). This lets the mod loader check for updates and offer downloads.

## Packaging

### The one rule that bites everyone

`mod.txt` must be at the root of the archive, not inside a subfolder.

```
✅  Archive root → mod.txt, mods/, ...
❌  Archive root → MyMod/ → mod.txt, mods/, ...
```

If your mod doesn't show up in the launcher, this is almost always why.

### Archive formats

| Format | Notes |
|--------|-------|
| `.zip` | The standard. Just right-click your files and compress them. Must use forward-slash paths internally |
| `.vmz` | Literally just a `.zip` with a different extension. Community convention for Vostok mods |
| `.pck` | Godot's binary format. Shows in the launcher UI but with no mod.txt parsing, no autoloads, and no update checking. Rarely needed |

Most mods are tiny. A script-only mod zips down to a few KB. Even mods with scenes and assets are usually under a megabyte. You don't need any special export tools, just zip your files and go.

### The backslash bug

Some Windows tools write backslash paths into ZIPs (`mods\MyMod\Main.gd`). Godot expects forward slashes (`mods/MyMod/Main.gd`) and will silently fail to find the files. 7-Zip always uses forward slashes. If you're using PowerShell or .NET, double-check your paths.

### Custom scenes

If your mod has `.tscn` scene files, Godot needs the exported/imported versions too. Include the `.godot/exported/` folder in your archive. Easiest way: open your mod as a Godot project and use Project > Export > Export PCK/Zip.

## Mods Without mod.txt

Archives without `mod.txt` still get mounted as resource packs. Their files enter `res://` and can replace game assets. But there won't be any autoloads, no name in the UI, no update checking, and no priority control. Fine for simple texture swaps, limiting for anything else.

## Dev Workflow

Re-zipping after every code change gets old fast. During development, keep your source files in a working directory and only zip up for integration testing. Use the Godot editor with the decompiled project to test scripts in isolation.

For full testing: zip → drop in `mods/` → launch → check `modloader_conflicts.txt` and `logs/godot.log`. 7-Zip's CLI makes the zip step quick: `7z a -tzip MyMod.zip mod.txt mods/`

## What Next?

- [Modding Techniques](Modding-Techniques) - the four techniques for building mods
- [Compatibility Guide](Compatibility-Guide) - playing nice with other mods
