# Tools & Resources

Everything you need to decompile, build, test, and publish Vostok mods.

## Tools

**Mod Loader**
- [Metro Mod Loader on ModWorkshop](https://modworkshop.net/mod/55623) - the community mod loader this wiki covers

**Community Mods for Mod Developers**
- [Mod Configuration Menu (MCM)](https://modworkshop.net/mod/53713) by DoinkOink - gives your mod an in-game settings UI (sliders, toggles, keybinds, dropdowns, color pickers). Players configure your mod from the settings menu instead of editing files. [MCM Wiki](https://github.com/DoinkOink/Mod-Configuration-Menu-Road-To-Vostok/wiki) has the full integration guide

**Decompiling**
- [GDRE Tools / gdsdecomp](https://github.com/GDRETools/gdsdecomp) - GUI tool to decompile Godot games. Supports 2.x through 4.x
- [GodotPckTool](https://github.com/hhyyrylainen/GodotPckTool) - CLI tool for extracting and inspecting PCK files

**Assets**
- [ModZipExporter](https://github.com/Ryhon0/ModZipExporter) - Godot plugin to export mod archives with properly imported assets
- [Godot PCK Explorer](https://dmitriysalnikov.itch.io/godot-pck-explorer) - browse and extract PCK contents without the editor

**Development**
- [Godot Engine](https://godotengine.org/download/) - match the game's version (check GDRE Tools' output, currently early 2026 it's 4.6.1)
- [VS Code](https://code.visualstudio.com/) with the [GDScript extension](https://marketplace.visualstudio.com/items?itemName=geequlim.godot-tools) - syntax highlighting and autocomplete
- [7-Zip](https://www.7-zip.org/) - creates ZIPs with forward-slash paths (avoids the backslash bug)

**Publishing**
- [ModWorkshop](https://modworkshop.net) - where Vostok mods live

## Godot Docs Worth Bookmarking

- [GDScript Reference](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_basics.html) - language basics
- [GDScript Style Guide](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html) - naming conventions
- [Exporting Packs, Patches, and Mods](https://docs.godotengine.org/en/stable/tutorials/export/exporting_pcks.html) - official modding docs
- [Runtime File Loading](https://docs.godotengine.org/en/stable/tutorials/io/runtime_file_loading_and_saving.html) - loading resources at runtime
- [ResourceLoader API](https://docs.godotengine.org/en/stable/classes/class_resourceloader.html) - what's behind `load()` and `preload()`
- [Using Signals](https://docs.godotengine.org/en/stable/getting_started/step_by_step/signals.html) - Godot's event system

## Other Modding References

- [Godot Mod Loader Wiki](https://wiki.godotmodding.com/) - different loader, but the GDScript techniques translate
- [VostokMods Wiki](https://github.com/Ryhon0/VostokMods/wiki) - documentation for the original Vostok mod loader by Ryhon0

## Known Godot Bugs

- [#83542 - take_over_path + class_name](https://github.com/godotengine/godot/issues/83542) - scripts with `class_name` can only be overridden once. This is the big one.
- [Godot Mod Loader #338](https://github.com/GodotModding/godot-mod-loader/issues/338) - related discussion on class_name limitations

## File Paths

### Game Install
```
C:\Program Files (x86)\Steam\steamapps\common\Road to Vostok\
├── Road to Vostok.pck         ← decompile this
├── Road to Vostok.exe
├── override.cfg               ← mod loader config (you put this here)
├── modloader.gd               ← mod loader script (you put this here)
└── mods/                      ← mod archives go here
```

### User Data
```
%AppData%\Road to Vostok\
├── mod_config.cfg              ← profiles, enabled mods, priorities (auto-generated)
├── modloader_conflicts.txt     ← conflict report (Developer Mode only)
├── modloader_hooks/            ← hook pack cache (regenerated each launch)
└── logs/
    └── godot.log              ← print() output and errors
```

## Quick Reference

### mod.txt template
```ini
[mod]
name="My Mod Name"
id="my-mod-id"
version="1.0.0"
priority=0

[autoload]
MyModMain="res://mods/MyMod/Main.gd"

[updates]
modworkshop=12345
```

### Override pattern
```gdscript
# Main.gd (autoload)
extends Node

func _ready():
    overrideScript("res://mods/MyMod/Override.gd")
    queue_free()

func overrideScript(path: String):
    var script: Script = load(path)
    script.reload()
    var parent = script.get_base_script()
    script.take_over_path(parent.resource_path)
```

```gdscript
# Override.gd
extends "res://Scripts/OriginalScript.gd"

func _ready():
    super()
    # your stuff

func some_game_method():
    super()
    # your modifications
```

## Community

- **ModWorkshop**: browse existing mods for inspiration
- **Road to Vostok Steam Community**: general game and mod discussion
