# Tools & Resources

Everything you need to decompile, create, test, and publish Vostok mods.

---

## Essential Tools

### Mod Loader
- **Metro Mod Loader** (RTV Community Mod Loader) — the mod loader this wiki documents

### Decompiling
- **[GDRE Tools / gdsdecomp](https://github.com/GDRETools/gdsdecomp)** — GUI tool to decompile Godot games (extract + recover GDScript source). Supports Godot 2.x–4.x
- **[GodotPckTool](https://github.com/hhyyrylainen/GodotPckTool)** — CLI tool to extract/inspect PCK files

### Asset Tools
- **[ModZipExporter](https://github.com/Ryhon0/ModZipExporter)** — Godot plugin to export mod archives with properly imported assets
- **[Godot PCK Explorer](https://dmitriysalnikov.itch.io/godot-pck-explorer)** — View, extract, and edit PCK contents without the Godot editor

### Development
- **[Godot Engine 4.6.1](https://godotengine.org/download/)** — Match the game's engine version for opening decompiled projects
- **[VS Code](https://code.visualstudio.com/)** with the [GDScript extension](https://marketplace.visualstudio.com/items?itemName=geequlim.godot-tools) — code editor with syntax highlighting and autocomplete
- **[7-Zip](https://www.7-zip.org/)** — archive tool that writes forward-slash paths (avoids the backslash bug)

### Publishing
- **[ModWorkshop](https://modworkshop.net)** — the platform for publishing and distributing Vostok mods

---

## Reference Documentation

### Godot Engine
- **[GDScript Reference](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_basics.html)** — language syntax, types, keywords
- **[GDScript Style Guide](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html)** — naming conventions, formatting
- **[Exporting Packs, Patches, and Mods](https://docs.godotengine.org/en/stable/tutorials/export/exporting_pcks.html)** — official Godot modding docs
- **[Runtime File Loading](https://docs.godotengine.org/en/stable/tutorials/io/runtime_file_loading_and_saving.html)** — loading resources at runtime
- **[ResourceLoader API](https://docs.godotengine.org/en/stable/classes/class_resourceloader.html)** — the class behind `load()` and `preload()`
- **[Using Signals](https://docs.godotengine.org/en/stable/getting_started/step_by_step/signals.html)** — Godot's event system

### Godot Modding Community
- **[Godot Mod Loader Wiki](https://wiki.godotmodding.com/)** — docs for a different mod loader, but the GDScript techniques are broadly applicable
- **[VostokMods Wiki](https://github.com/Ryhon0/VostokMods/wiki)** — the original Vostok mod loader documentation (by Ryhon0)

### Known Godot Bugs Affecting Modding
- **[#83542 — take_over_path + class_name](https://github.com/godotengine/godot/issues/83542)** — scripts with `class_name` can only be overridden once
- **[Godot Mod Loader #338](https://github.com/GodotModding/godot-mod-loader/issues/338)** — related discussion on class_name limitations

---

## Important File Paths

### Game Installation
```
C:\Program Files (x86)\Steam\steamapps\common\Road to Vostok Demo\
├── Road to Vostok Demo.pck    ← game data to decompile
├── Road to Vostok Demo.exe    ← game executable
├── override.cfg               ← mod loader config (you place this)
└── mods/                      ← mod archives go here
```

### User Data
```
%AppData%\Road to Vostok Demo\
├── modloader.gd               ← mod loader script (you place this)
├── mod_config.cfg              ← mod enable/disable settings (auto-generated)
├── modloader_conflicts.txt     ← compatibility report (auto-generated)
└── logs/
    └── godot.log              ← game log with print() output
```

---

## Quick Reference: mod.txt Template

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

## Quick Reference: Override Pattern

```gdscript
# Main.gd (autoload)
extends Node

func _ready():
    override_script("res://mods/MyMod/Override.gd")
    queue_free()

func override_script(path: String):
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
    # Your additions here

func some_game_method():
    super()
    # Your modifications here
```

---

## Community

- **ModWorkshop** — browse and download existing mods for inspiration
- **VostokMods Discord** — community discussion and mod support
- **Road to Vostok Steam Community** — general game discussion and mod sharing
