# Modding Techniques

There are three core techniques for modding Road to Vostok. Most mods use a combination of them. This page covers each one with working code examples.

---

## Technique 1: Replacing Assets

The simplest form of modding. Place a file at the same `res://` path as the original, and the game loads yours instead.

### How it works

When the mod loader mounts your archive, any file that matches an existing `res://` path overwrites the original in the virtual filesystem. This works for:

- Textures (`.png`, `.jpg`, etc.)
- Audio (`.ogg`, `.wav`, `.mp3`)
- 3D models (`.glb`, `.gltf`)
- Any other resource file

### Example: Replacing a texture

To replace the game's crosshair texture at `res://Textures/UI/crosshair.png`:

```
YourMod.zip
├── mod.txt
└── Textures/UI/crosshair.png    ← same path as original
```

That's it. No code needed.

### The .remap / .import complication

Most game assets have been processed by Godot's import system. The original `.png` becomes a `.png.import` file plus an engine-optimized version in `.godot/imported/`. Simply dropping in a raw `.png` won't work if the game references the imported version.

**Solution:** Use [ModZipExporter](https://github.com/Ryhon0/ModZipExporter) to export asset replacements in the correct engine format, or decompile the game first (see [Decompiling](Decompiling-the-Game)) to understand the import structure.

---

## Technique 2: Autoload Scripts

Autoloads are singleton nodes that run alongside the game. Use them to add new functionality without touching existing code.

### When to use autoloads

- Adding UI overlays (menus, HUDs, debug panels)
- Running background logic (timers, trackers, systems)
- As an entry point for script overrides (Technique 3)
- Connecting to game signals

### Basic autoload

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

This node is added to the scene tree as a child of the mod loader for the entire game session.

### Scene-based autoload

For mods with UI, use a `.tscn` scene as the autoload. This lets you design your interface in the Godot editor:

```ini
[autoload]
ItemSpawner="res://mods/ItemSpawner/ItemSpawner.tscn"
```

The scene's root script runs just like a script autoload, but you get the full scene tree with pre-configured child nodes.

### Accessing game nodes from autoloads

The game world lives under `/root/Map/`. Common paths:

```gdscript
# The UI manager
var ui = get_node_or_null("/root/Map/Core/UI")

# The interface (inventory, etc.)
var interface = get_node_or_null("/root/Map/Core/UI/Interface")

# Check if the interface is open
func is_interface_open() -> bool:
    var ui = get_node_or_null("/root/Map/Core/UI")
    if ui == null or ui.gameData == null:
        return false
    return bool(ui.gameData.interface)
```

> **Always use `get_node_or_null()`** instead of `get_node()`. The game world doesn't exist on the main menu, and hard `get_node()` calls will crash.

### Self-destructing autoloads

If your autoload only needs to run setup code (like registering script overrides), free it after:

```gdscript
extends Node

func _ready():
    # Do setup work...
    setup_overrides()
    # Don't need to stay in the tree
    queue_free()
```

---

## Technique 3: Script Overrides (take_over_path)

The most powerful technique. Override any game script to change behavior, add features, or intercept function calls.

### The Override Pattern

Every script override follows the same three-step pattern:

**Step 1: Write the override script**

Your override `extends` the original game script by file path:

```gdscript
# mods/MyMod/WeaponOverride.gd
extends "res://Scripts/Weapon.gd"

func PlayFireAudio():
    super()  # call the original
    # Add your custom behavior
    print("Bang!")
```

**Step 2: Write the loader (Main.gd)**

Your autoload loads the override and calls `take_over_path()`:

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

**Step 3: Register the autoload in mod.txt**

```ini
[autoload]
MyMod="res://mods/MyMod/Main.gd"
```

### The `override_script()` helper explained

```gdscript
func override_script(path: String):
    var script: Script = load(path)     # Load your override
    script.reload()                      # Force Godot to re-parse it
    var parent = script.get_base_script() # Get the script it extends
    script.take_over_path(parent.resource_path)  # Replace the parent everywhere
```

This is the standard pattern used by every Vostok mod. You'll see it (or slight variations) in every mod that overrides scripts.

### Always call `super()`

When overriding a method, call `super()` to run the original code:

```gdscript
extends "res://Scripts/Character.gd"

func _ready():
    super()  # CRITICAL: run the original _ready()
    # Your additions here

func _process(delta):
    super(delta)  # CRITICAL: pass arguments through
    # Your additions here
```

**Why this matters:** If you skip `super()`, you break the override chain. Other mods that also override this script will have their code silently dropped. The mod loader's compatibility analyzer flags this as `NO SUPER`.

### Overriding multiple scripts

Just call `override_script()` multiple times:

```gdscript
func _ready():
    override_script("res://mods/MyMod/WeaponOverride.gd")
    override_script("res://mods/MyMod/CharacterOverride.gd")
    override_script("res://mods/MyMod/HUDOverride.gd")
    queue_free()
```

### Adding new variables and methods

Your override is a full subclass. You can add anything:

```gdscript
extends "res://Scripts/Weapon.gd"

# New variable
var shots_fired := 0

# New method
func get_accuracy() -> float:
    return 1.0 - (shots_fired * 0.01)

# Override existing method
func Fire():
    super()
    shots_fired += 1
```

### Override chaining

When multiple mods override the same script, they form a chain:

```
Your Mod's Script
    └── extends → Other Mod's Script
                      └── extends → Original Game Script
```

The last mod to call `take_over_path()` wins. If everyone calls `super()`, the chain works perfectly — each mod's code runs in order. This is why **priority matters** and why `super()` is non-negotiable.

### What you CANNOT do with overrides

- **Override scripts with `class_name` more than once** — Godot 4 bug ([#83542](https://github.com/godotengine/godot/issues/83542))
- **Redefine variables or constants** from the parent script
- **Override `_init()`** without causing double-execution issues
- **Override preloaded scripts** — if the game used `preload()`, the old version is already cached

---

## Choosing the Right Technique

| I want to... | Use... |
|---|---|
| Replace a texture, sound, or model | Asset replacement |
| Add a new UI panel or HUD element | Scene-based autoload |
| Run background logic | Script autoload |
| Change how an existing game system works | Script override |
| Add behavior to an existing game object | Script override |
| React to game events | Autoload + signal connections or script override |

Most real mods combine techniques. The [Item Spawner walkthrough](Walkthrough-Item-Spawner) uses a scene-based autoload. The [ToDOnClock walkthrough](Walkthrough-ToDOnClock) uses autoload + script overrides with chaining.

---

## Next Steps

- [Compatibility Guide](Compatibility-Guide) — make your overrides play nice
- [Walkthrough: Item Spawner](Walkthrough-Item-Spawner) — see autoloads in action
- [Walkthrough: ToDOnClock](Walkthrough-ToDOnClock) — see override chaining in action
