# Troubleshooting & FAQ

Something not working? Don't panic, most mod issues come down to a handful of common causes. Start here.

## Common Problems

### Mod doesn't show up in the launcher

Open your `.vmz`/`.zip` in 7-Zip. Is `mod.txt` the first thing you see, or is it inside a folder? It needs to be at the root.

```
Right:  mod.txt, mods/, ...
Wrong:  MyMod/mod.txt, MyMod/mods/, ...
```

### Game crashes on startup with mods

Check the log: `%AppData%\Road to Vostok Demo\logs\godot.log`

Usual suspects:
- Backslash paths in the ZIP; Godot silently fails. Re-pack with 7-Zip
- Script extends a path that doesn't exist anymore; the game updated and something moved
- You replaced `Database.gd` and a `preload()` path doesn't resolve
- Two mods overriding the same `class_name` script; [engine bug #83542](https://github.com/godotengine/godot/issues/83542)

### Script override does nothing

1. Does `mod.txt` have an `[autoload]` section? The override won't register itself
2. Is `take_over_path()` actually getting called? Throw a `print()` before it:
   ```gdscript
   print("Taking over: ", parentScript.resource_path)
   script.take_over_path(parentScript.resource_path)
   ```
3. Is your `extends` path right? Must be the full `res://` path:
   ```gdscript
   extends "res://Scripts/Weapon.gd"    # right
   extends Weapon                         # wrong; class_name
   ```
4. Is another mod winning the conflict? Check `modloader_conflicts.txt`

### Override works but other mods broke

You're probably not calling `super()`. Add it to every method you override:

```gdscript
func _ready():
    super()
    # your code

func _process(delta):
    super(delta)
    # your code
```

### Tooltip works in inventory but not when looking at items

RTV has two tooltip systems; `Pickup.UpdateTooltip()` for inventory, `HUD._physics_process()` for looking at world items. You need to override both. The [ToDOnClock walkthrough](Walkthrough-ToDOnClock) has a working example.

### Game updated and mod broke

1. Check `modloader_conflicts.txt` for new errors
2. [Decompile](Decompiling-the-Game) the updated game
3. Diff the scripts you override against the new versions
4. Fix `extends` paths if files moved, update method signatures if they changed
5. Bump version, push update

### Works alone but crashes with other mods

Check `modloader_conflicts.txt` for `SCRIPT CONFLICT` (two mods claiming the same path; hard conflict), `CHAIN BROKEN` (someone's not calling `super()`), or `DATABASE OVERRIDE` (preload timing issue). `CHAIN BROKEN` means someone needs to add `super()` calls. `SCRIPT CONFLICT` means the mods are fundamentally incompatible unless one gets redesigned.

### ZIP has backslash paths

Windows tools sometimes write `mods\MyMod\Main.gd` instead of `mods/MyMod/Main.gd`. Godot needs forward slashes. Re-pack with 7-Zip.

## FAQ

### Do I need to make a PCK file? Won't that be huge?

Nope! You don't need PCK at all. Just use a regular `.zip` file (or rename it to `.vmz`). That's what almost every Vostok mod uses. A typical script mod is a few KB zipped. Even mods with custom scenes are usually well under a megabyte. No special tools needed, just right-click and compress.

PCK is Godot's native binary format and it *works*, but it's uncompressed (so actually bigger than zip) and requires Godot's export tools to create. There's really no reason to use it for most mods.

### Can I use class_name in my scripts?

In your own mod scripts, yes; but know that `class_name` scripts can only be overridden once in Godot 4 ([bug #83542](https://github.com/godotengine/godot/issues/83542)). If you give your scripts a `class_name`, other mods can't override them.

### Can I add new scenes or resources?

Yep. Put them under `mods/YourMod/` and they're accessible at `res://mods/YourMod/whatever.tscn` once the archive is mounted. For scenes with custom nodes, include the `.godot/exported/` directory.

### Can I unload a mod at runtime?

No. Once a resource pack is mounted, it's there until the game restarts. Toggle mods through the launcher before you launch.

### Is there a sandbox?

No. Mods run with the same privileges as the game. GDScript has `FileAccess` and can read/write files. Only install mods you trust.

### Linux / Steam Deck?

The mod loader targets Windows. The core Godot techniques (PCK mounting, script overrides) are cross-platform, but file paths and the launcher UI would need adaptation.

### Where are mod settings saved?

`%AppData%\Road to Vostok Demo\mod_config.cfg`; stores which mods are enabled and their priorities.

### Can I use C#?

RTV uses the standard (non-.NET) Godot 4 build. GDScript only.

## Debug Tricks

**Print debugging**: `print()` output goes to `%AppData%\Road to Vostok Demo\logs\godot.log`

**Dump the scene tree:**
```gdscript
func _ready():
    print_tree_pretty()
```

**Check if an override is active:**
```gdscript
# Use load(), NOT preload(); preload is compile-time
var weapon = load("res://Scripts/Weapon.gd")
print(weapon.resource_path)
```

**The conflict report** at `%AppData%\Road to Vostok Demo\modloader_conflicts.txt` is the single most useful debugging tool. Load order, file conflicts, chain analysis, warnings; it's all in there.

## What Next?

- [Tools & Resources](Tools-and-Resources) - downloads and links
- [Decompiling the Game](Decompiling-the-Game) - dig into game code
