# Modding Techniques

Four techniques cover just about everything you'd want to do. Most mods combine a couple of them.

## Technique 1: Replacing Assets

The simplest kind of mod. Put a file at the same `res://` path as the original, and the game loads yours instead. Works for textures, audio, models, any resource file. No code needed.

To replace the game's crosshair at `res://Textures/UI/crosshair.png`:

```
YourMod.zip
├── mod.txt
└── Textures/UI/crosshair.png    ← same path as original
```

That's literally it.

### The .remap / .import thing

Most game assets get processed by Godot's import system. The original `.png` becomes a `.png.import` plus an engine-optimized binary. Dropping in a raw `.png` might not work if the game references the imported version. Use [ModZipExporter](https://github.com/Ryhon0/ModZipExporter) to export replacements in the right format, or [decompile the game](Decompiling-the-Game) to understand the import structure.

## Technique 2: Autoload Scripts

Autoloads are singleton nodes that live alongside the game. Use them to add new stuff without touching existing code: UI overlays, background systems, keybinds, or as the entry point for script overrides.

### Basic example

**mod.txt:**
```ini
[mod]
name="My Timer Mod"
id="my-timer"
version="1.0.0"

[autoload]
MyTimer="res://mods/MyTimer/Main.gd"
```

**mods/MyTimer/Main.gd:**
```gdscript
extends Node

var elapsed := 0.0

func _ready():
    print("[MyTimer] Started!")

func _process(delta):
    elapsed += delta
```

This node hangs around for the whole game session.

### Scene-based autoloads

You can also use a `.tscn` scene as the autoload, which lets you design UI in the Godot editor instead of building it all in code:

```ini
[autoload]
ItemSpawner="res://mods/ItemSpawner/ItemSpawner.tscn"
```

### Accessing game nodes

The game world lives under `/root/Map/`. Some useful paths:

```gdscript
var ui = get_node_or_null("/root/Map/Core/UI")
var interface = get_node_or_null("/root/Map/Core/UI/Interface")

func is_interface_open() -> bool:
    var ui = get_node_or_null("/root/Map/Core/UI")
    if ui == null or ui.gameData == null:
        return false
    return bool(ui.gameData.interface)
```

Always use `get_node_or_null()` instead of `get_node()`. The game world doesn't exist on the main menu, and a hard `get_node()` call will crash.

### Self-destructing autoloads

If your autoload just needs to register some script overrides and then it's done, free it:

```gdscript
extends Node

func _ready():
    setup_overrides()
    queue_free()
```

## Technique 3: Script Overrides (take_over_path)

This is where it gets powerful. Override any game script to change behavior, add features, or intercept function calls.

### The pattern

Every script override follows the same steps:

**Write the override script**: extends the original by file path:

```gdscript
# mods/MyMod/WeaponOverride.gd
extends "res://Scripts/Weapon.gd"

func PlayFireAudio():
    super()  # call the original
    print("Bang!")
```

**Write the loader**: autoload that registers the override:

```gdscript
# mods/MyMod/Main.gd
extends Node

func _ready():
    override_script("res://mods/MyMod/WeaponOverride.gd")
    queue_free()

func override_script(path: String):
    var script: Script = load(path)
    script.reload()
    var parent = script.get_base_script()
    script.take_over_path(parent.resource_path)
```

**Register in mod.txt:**

```ini
[autoload]
MyMod="res://mods/MyMod/Main.gd"
```

That `override_script()` helper is the standard pattern you'll see in basically every Vostok mod. Load your script, force Godot to re-parse it with `reload()`, get the script it extends, and take over that path.

### Always call `super()`

When you override a method, call `super()` to run the original code:

```gdscript
extends "res://Scripts/Character.gd"

func _ready():
    super()  # run the original _ready
    # your additions here

func _process(delta):
    super(delta)  # pass arguments through
    # your additions here
```

If you skip `super()`, you break the override chain. Other mods that also override this script will have their code silently dropped. The mod loader's compatibility analyzer flags this as `NO SUPER`.

### Override multiple scripts

Just call `override_script()` for each one:

```gdscript
func _ready():
    override_script("res://mods/MyMod/WeaponOverride.gd")
    override_script("res://mods/MyMod/CharacterOverride.gd")
    override_script("res://mods/MyMod/HUDOverride.gd")
    queue_free()
```

### Adding new stuff

Your override is a full subclass. You can add variables, methods, whatever:

```gdscript
extends "res://Scripts/Weapon.gd"

var shots_fired := 0

func get_accuracy() -> float:
    return 1.0 - (shots_fired * 0.01)

func Fire():
    super()
    shots_fired += 1
```

### Override chaining

When multiple mods override the same script, they form a chain. The last mod to call `take_over_path()` wins. If everyone calls `super()`, the chain works and each mod's code runs in order. This is why priority matters and why `super()` is non-negotiable.

```
Your Mod's Script
    └── extends → Other Mod's Script
                      └── extends → Original Game Script
```

### What you can't do

- Override `class_name` scripts more than once (Godot 4 bug [#83542](https://github.com/godotengine/godot/issues/83542))
- Redefine variables or constants from the parent script
- Override `_init()` without double-execution issues
- Override preloaded scripts. If the game used `preload()`, the old version is already cached

## Technique 4: Loading Custom Files at Runtime

Once the mod loader mounts your zip, every file inside it is accessible through normal `res://` paths. This isn't limited to scripts and scenes. You can ship any file in your mod and read it at runtime: JSON configs, translation data, CSV tables, custom resources, whatever you need.

### Reading a data file

```gdscript
# Your mod ships a JSON file at mods/MyMod/data.json
# After the zip is mounted, it's available at res://mods/MyMod/data.json

var file = FileAccess.open("res://mods/MyMod/data.json", FileAccess.READ)
var json_text = file.get_as_text()
file.close()
var data = JSON.parse_string(json_text)
```

### Loading a Godot resource

```gdscript
# .tres, .translation, .theme, etc. all work the same way
var my_resource = load("res://mods/MyMod/custom_data.tres")
```

### Adding translations

Godot has a built-in `TranslationServer` that handles localization. If your mod ships `.translation` or `.po` files, you can register them at runtime:

```gdscript
extends Node

func _ready():
    var translation = load("res://mods/MyTranslation/messages.zh.translation")
    TranslationServer.add_translation(translation)
```

Any game code that uses Godot's `tr()` function for its strings will pick up your translations automatically. For strings that are hardcoded in scripts (not going through `tr()`), you'd need to override those specific scripts using the [take_over_path pattern](#technique-3-script-overrides-take_over_path) to swap in translated text.

### Writing to user space

Your mod can also save data (configs, state, logs) to the user directory:

```gdscript
# user:// maps to %AppData%/Road to Vostok Demo/
var file = FileAccess.open("user://my_mod_config.json", FileAccess.WRITE)
file.store_string(JSON.stringify(my_settings))
file.close()
```

The key idea is that once your zip is mounted, the files inside are first-class citizens in Godot's filesystem. You don't need PCK files or special export tools. Just put your files in the zip, and `load()` or `FileAccess.open()` them from their `res://` path.

## Choosing Your Approach

| I want to... | Use... |
|---|---|
| Swap a texture, sound, or model | Asset replacement |
| Add a new UI panel or HUD overlay | Scene-based autoload |
| Run background logic (timers, trackers) | Script autoload |
| Change how a game system works | Script override |
| Add behavior to a game object | Script override |
| React to game events | Autoload + signals, or script override |
| Add translations or localization | Custom file loading + TranslationServer |
| Ship config files, data tables, JSON | Custom file loading from your autoload |

Most real mods mix these. The [Item Spawner walkthrough](Walkthrough-Item-Spawner) uses a scene-based autoload. The [ToDOnClock walkthrough](Walkthrough-ToDOnClock) uses autoload + script overrides with chaining.

## What Next?

- [Compatibility Guide](Compatibility-Guide) - make your overrides play nice
- [Walkthrough: Item Spawner](Walkthrough-Item-Spawner) - autoloads in action
- [Walkthrough: ToDOnClock](Walkthrough-ToDOnClock) - override chaining in action
