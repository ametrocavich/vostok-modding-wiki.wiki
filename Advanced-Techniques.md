# Advanced Techniques

The [Modding Techniques](Modding-Techniques) page covers the fundamentals. This page catalogs the advanced patterns used by real overhaul mods like **ImmersiveXP** (Oldman's Immersive Overhaul), which overrides 20+ game scripts and demonstrates the full range of what's possible.

Every technique here comes from working, published mod code.

---

## Replacing Singletons at Runtime with `set_script()`

`take_over_path()` works for scripts that haven't been loaded yet, but the `Database` singleton is already instantiated when your mod runs. To override it, you need to replace the script on the live node:

```gdscript
var script: Script = load("res://MyMod/Database.gd")
script.take_over_path("res://Scripts/Database.gd")
Database.set_script(script)
```

This works for any already-instantiated node or resource. For example, overriding a shared `GameData` Resource:

```gdscript
gameData.set_script(load("res://MyMod/GameData.gd"))
```

After `set_script()`, the object runs your code and gains any new variables you've defined.

---

## Extending Resources to Add State

Game resources (like `GameData`) are shared globally. By extending them with `set_script()`, you can add new variables that all your override scripts can access:

```gdscript
# MyMod/GameData.gd
extends "res://Scripts/GameData.gd"

var isSuppressed = false
var isInteracting = false
var displayTime = false
```

Once you call `gameData.set_script(load("res://MyMod/GameData.gd"))`, those variables exist on `gameData` everywhere in the game.

---

## Shared Settings via Custom Resources

For mods with many configurable settings, create a custom `Resource` subclass and serialize it as a `.tres` file:

```gdscript
# MyMod/MySettings.gd
extends Resource
class_name MyModSettings

var featureEnabled = true
var difficulty = 1.0
var maxEnemies = 6
```

Save a `.tres` instance in the Godot editor. Then every override script preloads the same resource:

```gdscript
var settings = preload("res://MyMod/MySettings.tres")

func _process(delta):
    if !settings.featureEnabled:
        super(delta)
        return
    # custom behavior...
```

All scripts share the same resource instance, so changing a value in one place affects all of them. This is how ImmersiveXP manages 46+ settings across 18 override scripts.

---

## Conditional `super()` for Feature Toggles

Instead of always running custom code, check a setting and call `super()` (vanilla behavior) when the feature is off:

```gdscript
func _physics_process(delta):
    if !settings.betterCameraShake:
        super(delta)
        return
    # custom camera shake implementation...
```

This pattern makes individual features opt-out while keeping the override in place for the chain. Every override script in ImmersiveXP uses this — users can disable individual features via the mod's config without needing separate mod files.

---

## Modifying Resource Properties at Runtime

You don't always need to replace a whole resource. Load it and change specific properties:

```gdscript
func ModifyUseTime(resFile: String, time: float) -> Resource:
    var resource = ResourceLoader.load(resFile)
    resource.time = time
    return resource
```

**Important:** Keep a reference to modified resources (store them in an array or dictionary). If all references are lost, Godot's reference counting may garbage-collect the resource and your changes disappear:

```gdscript
var modifiedRes: Array = []

func _ready():
    modifiedRes.append(ModifyUseTime("res://Items/Bandage.tres", 3.0))
```

---

## Scene Inheritance for UID Stripping

Godot 4 scenes reference scripts by UID, which breaks `take_over_path()`. The workaround: create an inherited scene that re-assigns scripts by **path** instead of UID.

```
; akm_rig_mod.tscn
[ext_resource type="PackedScene" path="res://Items/Weapons/AKM/AKM_Rig.tscn" id="1"]
[ext_resource type="Script" path="res://Scripts/WeaponRig.gd" id="2"]

[node name="AKM_Rig" instance=ExtResource("1")]
script = ExtResource("2")
```

Then update your Database.gd to reference the mod scene instead of the original:

```gdscript
const AKM_Rig = preload("res://Scenes/akm_rig_mod.tscn")
```

ImmersiveXP uses this for 25 weapon rigs. It's the only reliable way to override scripts that are referenced by UID in scenes.

---

## Reflection and Meta-Programming

GDScript's `get_script_constant_map()` lets you iterate over all constants in a script, including inherited ones. This is powerful for auto-discovery:

```gdscript
@tool
extends Node

func RebuildItemList() -> void:
    var constants = get_script().get_script_constant_map()
    for name in constants:
        if constants[name] is PackedScene and not "_Rig" in name:
            var itemPath = constants[name].resource_path
            var dataPath = itemPath.replace(".tscn", ".tres")
            if ResourceLoader.exists(dataPath):
                var resource = load(dataPath)
                if resource is ItemData:
                    master.items.append(resource)
```

This is how ImmersiveXP's Database.gd auto-builds the item list from all `const` preloads, avoiding hardcoded item lists that break when new items are added.

---

## Dynamic Node Injection

Add new child nodes to game objects at runtime:

```gdscript
# Add a debug line drawer to an AI entity
var LineDrawer = preload("res://MyMod/DrawLine3D.gd").new()

func _ready():
    add_child(LineDrawer)
    super()
```

This works for any node type — debug visualizers, audio players, particle effects, collision shapes.

For audio:
```gdscript
var audioInstance = preload("res://MyMod/AudioPlayer.tscn")
var click = audioInstance.instantiate()
add_child(click)
click.PlayInstance(audioLibrary.firemodeAuto)
```

---

## Simulating Input

Trigger game actions programmatically:

```gdscript
# Trigger a reload
Input.action_press("reload")
Input.action_release("reload")

# Trigger a crouch (used for sprint-to-crouch transitions)
if Input.is_action_just_pressed("sprint"):
    Input.action_press("crouch")
    Input.action_release("crouch")
```

Use this sparingly — it simulates real key presses and can interact with other input handlers.

---

## Coroutine-Based Timing

`await` with `create_timer()` lets you write timed sequences as readable linear code instead of state machines:

```gdscript
func StagedReload():
    gameData.isReloading = true
    # Play animation and wait
    animator["parameters/conditions/Magazine_Attach_Empty"] = true
    await get_tree().create_timer(0.1).timeout
    animator["parameters/conditions/Magazine_Attach_Empty"] = false

    # Wait for animation to complete
    await get_tree().create_timer(reloadDelay).timeout

    # Insert magazine
    interface.InsertMagazine(data, weaponSlot, magazine)
    gameData.isReloading = false
```

ImmersiveXP uses this extensively for staged weapon reloads (5+ timed steps each) and distance-based shot sound delays.

---

## AnimationTree Parameter Control

Manipulate AnimationTree state machines directly:

```gdscript
# Trigger an animation state
animator["parameters/conditions/Reload_Empty"] = true

# Query animation length dynamically
func GetAnimationLength(stateName: String) -> float:
    var node = animator.tree_root.get_node(stateName) as AnimationNodeAnimation
    var animation = animations.get_animation(node.animation)
    return animation.length
```

---

## Shader Parameter Modification

Change visual effects at runtime:

```gdscript
# NVG noise reduction
NVGMaterial.set_shader_parameter("noise", 15.0)

# Weather system via global shader parameters
RenderingServer.global_shader_parameter_set("Snow", winterValue)
RenderingServer.global_shader_parameter_set("Wind", windValue)
RenderingServer.global_shader_parameter_set("Rain", rainValue)

# Scope rendering
ocular.set_shader_parameter("Opacity", ocularOpacity)
activeOptic.reticle.set_shader_parameter("size", reticleSize)
```

`RenderingServer.global_shader_parameter_set()` affects all shaders that reference that parameter — useful for world-wide effects like weather.

---

## NavigationServer for Procedural Placement

Use the navigation mesh to find valid positions for spawned objects:

```gdscript
var nav_map = get_world_3d().get_navigation_map()
var x = origin.x + randf_range(-7.0, 7.0)
var z = origin.z + randf_range(-7.0, 7.0)
var requested = Vector3(x, origin.y, z)
var valid_pos = NavigationServer3D.map_get_closest_point(nav_map, requested)
global_transform.origin = valid_pos
```

This ensures randomly placed objects (mines, loot, etc.) land on walkable surfaces.

---

## Runtime Groups for Cross-Mod Queries

Add nodes to groups at runtime so other systems can find them:

```gdscript
func _ready():
    super()
    add_to_group("Door")
```

Then query:
```gdscript
var doors = get_tree().get_nodes_in_group("Door")
for door in doors:
    door.Lock()
```

Groups are a lightweight way to categorize game objects without modifying their scripts.

---

## Save/Load with ResourceSaver

Build a full persistence system using Godot's resource serialization:

```gdscript
func SaveMap(mapName: String):
    var save_data = SaveData.new()
    for container in get_tree().get_nodes_in_group("Container"):
        save_data.containers.append({
            "name": container.name,
            "position": container.global_position,
            "items": container.get_items()
        })
    ResourceSaver.save(save_data, "user://" + mapName + ".tres")

func LoadMap(mapName: String):
    var path = "user://" + mapName + ".tres"
    if ResourceLoader.exists(path):
        var save_data = ResourceLoader.load(path)
        # Restore state from save_data...
```

---

## Intermod Compatibility Checks

Check if another mod is loaded before applying behavior:

```gdscript
func Movement(delta):
    # If FreeLook mod is present, defer to it
    if McmHelpers != null and McmHelpers.RegisteredMods.has("FreeLook"):
        super(delta)
    else:
        # Our custom movement code
```

This lets your mod coexist with specific other mods by detecting them at runtime.

---

## Context Menu Modification

Add or rename buttons in the game's existing context menus:

```gdscript
func ShowContextMenu():
    super()
    if interface.contextItem.slotData.itemData.type == "Weapon":
        if !interface.contextItem.slotData.chamber and interface.contextItem.slotData.amount > 0:
            var useButton = buttons.get_node("Use")
            useButton.text = "Chamber Round"
            useButton.show()
```

---

## What ImmersiveXP Modifies (Scope Reference)

For a sense of what a full overhaul mod looks like:

| System | Changes |
|--------|---------|
| **AI** | Visibility calculations, hearing, suppressive fire, door interaction, reload behavior |
| **Weapons** | Jamming, condition degradation, staged reloads, chamber tracking, ADS zoom |
| **Camera** | DOF blur for ADS/NVG, enhanced camera shake, Perlin noise sway |
| **Movement** | Sprint/crouch transitions, weapon lowering, enhanced headbob |
| **HUD/UI** | Interact dot, condition colors, context menu additions, tooltip modifications |
| **Inventory** | Auto-equip, holster during item use, magazine swap, weapon repair |
| **World** | Weather shader parameters, mine randomization, room replacements |
| **Survival** | Temperature system, hypothermia, transition costs |
| **Loot** | Reduced tables, persistent loot across sessions, save/load |
| **Level Design** | 9 replacement room scenes, custom decals, 3D assets |

This is 30+ GDScript files, 25+ weapon rig scenes, room scenes, textures, and a custom resource type — all using the same `mod.txt` + autoload + `take_over_path()` foundation covered in this wiki.

---

## Next Steps

- [Modding Techniques](Modding-Techniques) — the foundational techniques this page builds on
- [Compatibility Guide](Compatibility-Guide) — critical when your mod touches this many scripts
- [Walkthrough: Item Spawner](Walkthrough-Item-Spawner) — a non-override approach for comparison
