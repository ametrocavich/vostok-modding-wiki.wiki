# Compatibility Guide

This page will save you (and your users) a lot of headaches. Since the game is in Early Access and the mod scene keeps growing, it's worth knowing how to write mods that play nice with others and don't break every time the game updates.

## The Conflict Report

Every time you launch, the mod loader writes a full analysis to:

```
%AppData%\Road to Vostok Demo\modloader_conflicts.txt
```

Always check this when testing. Here's what the messages mean:

**CONFLICT** (file-level): Two mods have the same file at the same `res://` path. Last-loaded wins. Fix it by adjusting priorities or renaming your files.

**CONFLICT: take_over_path** (critical): Two mods both call `take_over_path()` on the same script. Only one can win. The mod authors need to coordinate. (In the log, both file and script conflicts use the `CONFLICT` tag — script ones include `take_over_path` in the message.)

**CHAIN OK**: Multiple mods override the same script and they all call `super()` properly. The chain is working. This is the good one.

**CHAIN BROKEN** (warning): Someone in the chain skipped `super()` in a lifecycle method, silently killing every mod below them. The offending mod needs to add `super()` calls.

**DATABASE OVERRIDE** (critical): A mod replaced `Database.gd`. This preloads every item and scene path, so it can break other mods' scene overrides because paths get cached before those mods mount.

**OVERHAUL**: A mod overrides 5+ core scripts. Expected for big content mods like ImmersiveXP, but probably incompatible with other overhaul mods.

**TOOLTIP**: A mod overrides `UpdateTooltip()`, which only fires for inventory tooltips. World-item tooltips (looking at things on the ground) go through a totally different code path in `HUD._physics_process`.

**NO SUPER**: A lifecycle method override (`_ready`, `_process`, `_physics_process`, etc.) without `super()`. Silently breaks other mods in the chain.

**BAD ZIP** (critical): Archive has Windows backslash paths. Godot can't read them. Re-pack with 7-Zip.

## Writing Compatible Mods

### Call `super()`. Always.

This is the number one rule. If you override any method, call `super()`:

```gdscript
func _ready():
    super()
    # your stuff

func _process(delta):
    super(delta)
    # your stuff

func SomeGameMethod():
    super()
    # your additions
```

Without it, every mod earlier in the chain loses its overrides.

### Namespace your files

Put everything under `mods/YourModName/`:

```
Good:  mods/MyMod/Helpers.gd
Bad:   Scripts/Helpers.gd          ← could collide with the game or other mods
```

### Use `get_node_or_null()` everywhere

The game world doesn't exist on every screen. Other mods might change the node tree. Don't let a missing node crash your mod:

```gdscript
var ui = get_node_or_null("/root/Map/Core/UI")
if ui == null:
    return
```

### Be careful with Database.gd

`Database.gd` is the most conflict-prone file in the game. It preloads everything. If you replace it, every `preload()` path in your version must exist or the script won't parse, and other mods' scene overrides might not take effect. If you just need to add items, try hooking into the database at runtime instead of replacing the whole file.

### Think about what you're overriding

Popular override targets mean more chances for chain breaks or conflicts. Sometimes there's an alternative:

| Instead of overriding... | Try... |
|---|---|
| `Character.gd` | Hooking specific methods from an autoload |
| `HUD.gd` | Adding a CanvasLayer overlay |
| `Database.gd` | Runtime item injection |
| `Weapon.gd` | Extending only the specific weapon scripts you need |

### Set a reasonable priority

- `0` (default): most mods, including overhaul mods that other mods should build on top of
- `1-10`: mods that need to load after others (small mods that layer on top of overhauls)
- Higher values: only when you specifically need to be last in the chain

Remember: higher priority = loads **later** = wins conflicts = sits at the **top** of the override chain. If your mod is a base that others build on, keep priority low. If your mod adds a small tweak on top of an overhaul, set priority higher so you chain after it.

## Surviving EA Updates

Game updates will break mods. It's not a question of if, it's when. Here's what usually goes wrong and what you can do about it:

| What changed | What happens to your mod |
|---|---|
| Script renamed/moved | `extends` path breaks. Hard crash |
| Method signature changed | `super()` calls fail. Hard crash |
| Method renamed | Your override silently does nothing |
| New method added | No impact (you inherit it) |
| Node tree changed | `get_node()` paths break |
| New items in Database.gd | Database replacements miss them |

### Defensive coding

```gdscript
# Check before you access
if "someProperty" in target:
    var value = target.someProperty

# Check before you call
if obj.has_method("NewMethod"):
    obj.NewMethod()

# Never hard-code node paths without a null check
func get_ui():
    return get_node_or_null("/root/Map/Core/UI")
```

The fewer scripts you override, the more resilient your mod is. A mod that touches 2 scripts survives updates way better than one that touches 20.

Document which game version you tested against in your ModWorkshop description. Your users will thank you.

### When it breaks

1. Check `modloader_conflicts.txt` for new errors
2. [Decompile](Decompiling-the-Game) the updated game
3. Diff the scripts you override against the new versions
4. Fix your overrides, bump your version, push an update

## Real-World Compatibility Example

Here's how three community mods interact:

| | ImmersiveXP | ToDOnClock | ItemSpawner |
|---|---|---|---|
| **ImmersiveXP** | - | Chain works | No overlap |
| **ToDOnClock** | Chain works | - | No overlap |
| **ItemSpawner** | No overlap | No overlap | - |

ImmersiveXP and ToDOnClock both override `HUD.gd`. ImmersiveXP loads first (priority 0), ToDOnClock loads second (priority 1). ToDOnClock's `HUD.gd` extends whatever is at `res://Scripts/HUD.gd` at that point, which is ImmersiveXP's version. Both call `super()`, so the chain is unbroken and the loader reports `CHAIN OK`.

ItemSpawner uses a scene-based autoload and doesn't override any game scripts, so it's compatible with everything.

## What Next?

- [Walkthrough: ToDOnClock](Walkthrough-ToDOnClock) - override chaining in practice
- [Troubleshooting](Troubleshooting) - when things go sideways
