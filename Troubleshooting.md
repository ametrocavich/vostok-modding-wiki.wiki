# Troubleshooting & FAQ

---

## Common Problems

### My mod doesn't show up in the launcher

**Check:** Is `mod.txt` at the **root** of the archive?

Open your `.vmz`/`.zip` in 7-Zip. The first thing you should see is `mod.txt`, not a folder containing `mod.txt`.

```
Good:   mod.txt, mods/, ...
Bad:    MyMod/mod.txt, MyMod/mods/, ...
```

### Game crashes on startup with mods enabled

**Check the log:** `%AppData%\Road to Vostok Demo\logs\godot.log`

Common causes:
- **Backslash paths in ZIP** — Godot silently fails. Re-pack with 7-Zip
- **Script extends a path that doesn't exist** — the game updated and the script moved
- **Missing preload path** — if you replaced `Database.gd`, every `preload()` must resolve
- **Two mods overriding the same `class_name` script** — Godot bug [#83542](https://github.com/godotengine/godot/issues/83542)

### My script override does nothing

1. **Is the autoload registered?** Check `mod.txt` has an `[autoload]` section
2. **Is `take_over_path()` actually called?** Add a `print()` before it:
   ```gdscript
   print("Taking over: ", parentScript.resource_path)
   script.take_over_path(parentScript.resource_path)
   ```
3. **Is the extends path correct?** Must be the full `res://` path:
   ```gdscript
   extends "res://Scripts/Weapon.gd"    # Correct
   extends Weapon                         # Wrong — uses class_name
   ```
4. **Is another mod winning?** Check `modloader_conflicts.txt` for `SCRIPT CONFLICT`

### My override works but other mods' overrides stopped working

You're not calling `super()`. Add it to every overridden method:

```gdscript
func _ready():
    super()          # ← This is mandatory
    # Your code

func _process(delta):
    super(delta)     # ← Pass arguments through
    # Your code
```

### Tooltip override only works in inventory, not when looking at items

Road to Vostok has two tooltip systems:
- **Inventory:** `Pickup.UpdateTooltip()` — override this for inventory hover
- **World items:** `HUD._physics_process()` — override this for looking at items on the ground

You need to override both. See the [ToDOnClock walkthrough](Walkthrough-ToDOnClock) for a working example.

### Game updated and my mod broke

1. Check `modloader_conflicts.txt` for new errors
2. [Decompile](Decompiling-the-Game) the updated game
3. Diff the scripts you override against the new versions
4. Update your `extends` paths if files moved
5. Update method overrides if signatures changed
6. Bump `version` in `mod.txt` and push an update

### Mod works alone but crashes with other mods

Check `modloader_conflicts.txt` for:
- `SCRIPT CONFLICT` — two mods take over the same path (hard conflict)
- `CHAIN BROKEN` — a mod doesn't call `super()` (break in the chain)
- `DATABASE OVERRIDE` — a mod replaced Database.gd (preload timing issue)

If you see `CHAIN BROKEN`, find which mod skips `super()` and ask the author to fix it. If you see `SCRIPT CONFLICT`, the two mods are fundamentally incompatible unless one is redesigned.

### My ZIP has backslash paths

Windows tools sometimes write `mods\MyMod\Main.gd` instead of `mods/MyMod/Main.gd`. Godot requires forward slashes.

**Fix:** Re-pack with 7-Zip, or use PowerShell with explicit forward-slash entry names:

```powershell
# PowerShell approach with correct paths
Add-Type -AssemblyName System.IO.Compression.FileSystem
$zip = [System.IO.Compression.ZipFile]::Open("MyMod.zip", "Create")
# Use forward slashes when adding entries
$entry = $zip.CreateEntry("mods/MyMod/Main.gd")
# ... write content ...
$zip.Dispose()
```

---

## Frequently Asked Questions

### Can I use class_name in my mod scripts?

**Your own mod scripts:** Yes, but be aware that class_name scripts can only be overridden once in Godot 4 ([bug #83542](https://github.com/godotengine/godot/issues/83542)). If you give your scripts a `class_name`, other mods won't be able to override them.

**Game scripts with class_name:** You cannot override them multiple times. If two mods try, only the last one wins.

### Can I add new scenes or resources?

Yes. Place them in your `mods/YourMod/` namespace. They become accessible at `res://mods/YourMod/your_file.tscn` once the archive is mounted.

For scenes with custom nodes, include the `.godot/exported/` directory with the compiled scene data.

### Can I remove or unload a mod at runtime?

No. Once a resource pack is mounted, it cannot be unloaded without restarting the game. Disable mods through the launcher UI before launching.

### Is there a sandbox? Can mods access my files?

No sandbox. Mods run with the same privileges as the game. GDScript has `FileAccess` and can read/write to `user://` and `res://`. Only install mods from sources you trust.

### Can I mod the game on Linux/Steam Deck?

The mod loader is designed for Windows. The core Godot modding techniques (PCK mounting, script overrides) are cross-platform, but the specific file paths and launcher UI may need adaptation.

### Where are mod settings saved?

```
%AppData%\Road to Vostok Demo\mod_config.cfg
```

This stores which mods are enabled and their priority settings.

### Can I use C# instead of GDScript?

Road to Vostok uses the standard (non-.NET) Godot 4 build, so only GDScript is supported.

---

## Debug Techniques

### Print debugging

Add `print()` to your scripts. Output goes to:
```
%AppData%\Road to Vostok Demo\logs\godot.log
```

### Check what's in the scene tree

```gdscript
func _ready():
    print_tree_pretty()  # Prints the entire scene tree
```

### Check if a script override is active

```gdscript
# In any script — use load(), NOT preload()
# (preload is compile-time and won't see runtime overrides)
var weapon = load("res://Scripts/Weapon.gd")
print(weapon.resource_path)  # Shows the actual loaded script's path
```

### Read the conflict report

```
%AppData%\Road to Vostok Demo\modloader_conflicts.txt
```

This is the single most useful debugging tool. It shows:
- Load order
- Every file conflict
- Script analysis (chain status, super() usage)
- Critical warnings

---

## Next Steps

- [Tools & Resources](Tools-and-Resources) — useful links and downloads
- [Decompiling the Game](Decompiling-the-Game) — investigate game code
