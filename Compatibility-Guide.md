# Compatibility Guide

Road to Vostok is in Early Access, and the modding community is growing fast. This page covers how to write mods that coexist with other mods and survive game updates.

---

## The Compatibility Report

Every time you launch the game, the mod loader writes a full analysis to:

```
%AppData%\Road to Vostok Demo\modloader_conflicts.txt
```

**Always check this file when testing.** It tells you exactly what's conflicting and why. Here's what each message means:

### CONFLICT
Two mods shipped the same file at the same `res://` path. The last-loaded mod wins. Fix: adjust priorities so the right mod wins, or rename your files.

### SCRIPT CONFLICT (Critical)
Two mods both call `take_over_path()` on the same game script. Only one version will be active — this is a **hard incompatibility**. The mods need to be coordinated by their authors.

### CHAIN OK
Multiple mods override the same script, and they all call `super()` correctly. The override chain is working — each mod's code runs in order. This is the ideal state.

### CHAIN BROKEN (Critical)
A mod in the override chain skips `super()` in a lifecycle method. Every mod earlier in the chain has its code silently dropped. The offending mod needs to add `super()` calls.

### DATABASE OVERRIDE (Critical)
A mod replaced `Database.gd`, which preloads every item and scene path. This can break other mods' scene overrides because `Database.gd` caches paths at parse time before other mods mount.

### OVERHAUL
A mod overrides 5+ core scripts. Expected for large content mods (like ImmersiveXP), but almost certainly incompatible with other overhaul mods.

### TOOLTIP WARNING
A mod overrides `UpdateTooltip()`, which only fires for **inventory UI** tooltips. World-item tooltips (when you look at an item on the ground) are set by `HUD._physics_process` reading `gameData.tooltip` — a completely different code path.

### NO SUPER
A mod overrides a lifecycle method (`_ready`, `_process`, `_physics_process`, etc.) without calling `super()`. This silently breaks any other mod in the chain.

### BAD ZIP (Critical)
The archive has Windows backslash paths. Godot can't resolve them. Re-pack with 7-Zip.

---

## Writing Compatible Mods

### Rule 1: Always call `super()`

This is the single most important rule. If you override any method, call `super()`:

```gdscript
func _ready():
    super()          # Let the chain continue
    # Your code here

func _process(delta):
    super(delta)     # Pass arguments through
    # Your code here

func SomeGameMethod():
    super()          # Even for game-specific methods
    # Your additions
```

Without `super()`, every mod earlier in the chain loses its overrides.

### Rule 2: Namespace everything

Put your files under `mods/YourModName/` to avoid collisions:

```
Good:  mods/MyMod/Helpers.gd
Bad:   Scripts/Helpers.gd          ← could collide with game or other mods
```

### Rule 3: Use `get_node_or_null()` defensively

The game world doesn't exist on every screen. Other mods might remove or rename nodes. Always handle missing nodes gracefully:

```gdscript
# Good
var ui = get_node_or_null("/root/Map/Core/UI")
if ui == null:
    return

# Bad — crashes if the node doesn't exist
var ui = get_node("/root/Map/Core/UI")
```

### Rule 4: Don't replace `Database.gd` unless you must

`Database.gd` is the most conflict-prone file in the game. It preloads every item and scene path. If you replace it:
- Every `preload()` path in your version must exist, or the script fails to parse
- Other mods' scene overrides may not take effect (the database caches paths before those mods mount)
- The mod loader flags this as `DATABASE OVERRIDE` in the compatibility report

If you only need to add items, consider hooking into the database at runtime instead of replacing the whole file.

### Rule 5: Avoid overriding commonly-overridden scripts

Some scripts are popular override targets. The more mods that touch the same script, the higher the chance of `CHAIN BROKEN` or `SCRIPT CONFLICT`. If possible, find alternative approaches:

| Instead of overriding... | Consider... |
|---|---|
| `Character.gd` | Hooking specific methods via an autoload |
| `HUD.gd` | Adding a CanvasLayer overlay |
| `Database.gd` | Runtime item injection |
| `Weapon.gd` | Extending only the specific weapon scripts you need |

### Rule 6: Set an appropriate priority

- `0` (default) — most mods
- `1-10` — mods that need to load after specific other mods
- `50-100` — overhaul mods that must be last in the chain

If your mod extends scripts that another mod also overrides, set your priority higher so your `take_over_path()` runs after theirs, making your script the end of the chain (and calling `super()` into theirs).

---

## Surviving Early Access Updates

Road to Vostok is actively developed. Game updates **will** break mods. Here's how to minimize the damage:

### What breaks mods

| Update type | Impact |
|---|---|
| Script renamed/moved | `extends "res://..."` path breaks — hard crash |
| Method signature changed | `super()` calls fail — hard crash |
| Method renamed | Override does nothing (no error, just silent) |
| New method added | No impact (your override inherits it) |
| Node tree restructured | `get_node()` paths break |
| New items added to Database.gd | Database replacements miss new items |

### Defensive coding practices

**1. Check before you access:**
```gdscript
# Defensive property access
if "someProperty" in target:
    var value = target.someProperty
```

**2. Use has_method() for optional calls:**
```gdscript
if obj.has_method("NewMethod"):
    obj.NewMethod()
```

**3. Cache node paths, but validate on use:**
```gdscript
var _ui_path := "/root/Map/Core/UI"

func get_ui():
    return get_node_or_null(_ui_path)
```

**4. Override as few scripts as possible.** Each override is a point of breakage. A mod that overrides 2 scripts is more resilient than one that overrides 20.

**5. Document which game version you tested against** in your mod description on ModWorkshop.

### When your mod breaks after an update

1. Check `modloader_conflicts.txt` for new errors
2. Decompile the updated game (see [Decompiling](Decompiling-the-Game))
3. Diff the scripts you override against the new versions
4. Update your overrides to match the new signatures/paths
5. Bump your version in `mod.txt` and push an update

---

## Compatibility Matrix Example

Here's how the three example mods interact:

| | ImmersiveXP | ToDOnClock | ItemSpawner |
|---|---|---|---|
| **ImmersiveXP** | — | Compatible (chain) | Compatible (no overlap) |
| **ToDOnClock** | Compatible | — | Compatible (no overlap) |
| **ItemSpawner** | Compatible | Compatible | — |

- **ImmersiveXP + ToDOnClock:** Both override `HUD.gd`. ImmersiveXP loads first (priority 0), ToDOnClock loads second (priority 1). ToDOnClock's `HUD.gd` extends whatever is at `res://Scripts/HUD.gd` at load time — which is ImmersiveXP's version. Chain: ToDOnClock → ImmersiveXP → Vanilla. Both call `super()`, so `CHAIN OK`.
- **ItemSpawner:** Uses a scene-based autoload (CanvasLayer). Doesn't override any game scripts. Compatible with everything.

---

## Next Steps

- [Walkthrough: ToDOnClock](Walkthrough-ToDOnClock) — see override chaining in practice
- [Troubleshooting](Troubleshooting) — when things go wrong
