# Walkthrough: The Item Spawner Mod

This walks through the **Item Spawner Compatibility Edition**: a published mod that adds a searchable in-game UI to spawn any item. It shows how to build a mod that reads game internals without overriding any scripts, making it compatible with basically everything.

## What It Does

Press `INSERT` to open a searchable item catalog. Pick an item, click spawn, it shows up in your inventory (or gets placed in the world for furniture). The catalog auto-populates from the game's database.

## Structure

```
ItemSpawner.vmz
├── mod.txt
├── mods/ItemSpawner/
│   ├── ItemSpawner.gd        ← main script
│   └── ItemSpawner.tscn      ← UI scene (Window + ItemList + controls)
└── .godot/exported/...        ← compiled scene data
```

### mod.txt

```ini
[mod]
name="ItemSpawner Compatibility Edition"
id="item-spawner-ce"
version="1.0.0"

[autoload]
ItemSpawner="res://mods/ItemSpawner/ItemSpawner.tscn"

[updates]
modworkshop=55672
```

Key decisions here: it's a scene-based autoload (`.tscn`, not `.gd`) so we get a pre-built UI tree. And there are zero script overrides. The mod reads game data but never calls `take_over_path()`. That means it works alongside every other mod without conflicts.

## CanvasLayer Root

The root node is a `CanvasLayer`, which renders on top of the 3D world independently of the game camera:

```gdscript
extends CanvasLayer

@export var window: Window
@export var list: ItemList
@export var categoriesButton: OptionButton
```

The `@export` vars are wired to child nodes in the `.tscn`. Using a `CanvasLayer` means we don't touch any game UI scripts. Our UI just floats on top.

## Input Handling

```gdscript
func _input(event: InputEvent) -> void:
    var ui_manager = _get_ui_manager()
    if get_tree().current_scene == null:
        return
    if get_tree().current_scene.scene_file_path == "res://Scenes/Menu.tscn":
        return
    if ui_manager == null:
        return

    if event is InputEventKey and event.is_pressed() and event.keycode == KEY_INSERT:
        if window.visible or _ui_interface_open(ui_manager):
            toggleVisibility()
```

Lots of null checks. Don't process input if there's no scene, don't process on the main menu, don't process if the UI manager doesn't exist yet. This defensiveness is what keeps the mod from crashing when the game changes between updates.

## Building the Item Catalog

The catalog pulls from two sources, with automatic fallback:

### Primary path: Database.master.items

```gdscript
func _collect_itemdata_entries(dedupe: Dictionary) -> void:
    if typeof(Database) == TYPE_NIL:
        return
    if !("master" in Database):
        return

    var master = Database.master
    if master == null or !("items" in master):
        return

    for item in master.items:
        if item == null:
            continue
        var item_name = _safe_item_name(item)
        if item_name == "":
            continue

        var key = "itemdata|" + item_name
        if dedupe.has(key):
            continue
        dedupe[key] = true

        catalog.append({
            "name": item_name,
            "icon": _safe_item_icon(item),
            "type": _safe_item_type(item),
            "spawn_mode": "item_data",
            "item_data": item,
            "scene": null,
            "key": key,
        })
```

Every access is guarded: `typeof()` check, `"field" in obj`, null checks. This is how you write code that survives database restructures between game versions.

### Fallback: Scene crawling

If the direct path fails (maybe you're on an older game version, maybe another mod replaced the database), it falls back to crawling the database's script constants for `PackedScene` entries:

```gdscript
func _collect_scene_entries(dedupe: Dictionary) -> void:
    var map := {}
    var database_class: GDScript = Database.get_script()

    while database_class:
        map.merge(database_class.get_script_constant_map())
        database_class = database_class.get_base_script()

    for p in map:
        if str(p).ends_with("_Rig"):
            continue
        var v = map.get(p)
        if v is not PackedScene:
            continue
        # ... instantiate and extract item data
```

That `get_base_script()` loop walks the entire inheritance chain, catching items defined in both the original database and any mod that replaced it.

## Spawning

Two paths depending on item type:

> **Note:** The code below is simplified from the actual source for clarity. The real code has additional defensive checks (`"inventoryGrid" in interface`, null guards on every node access) and a separate furniture/catalogGrid branch for placeable items. See the full source in `ItemSpawner.vmz` for the production version.

### Normal items (inventory)

```gdscript
func _spawn_from_itemdata(entry: Dictionary) -> bool:
    var item = entry.get("item_data", null)
    var interface = _get_interface()
    if interface == null:
        return false

    var slot_data = SlotData.new()
    slot_data.itemData = item
    slot_data.amount = _safe_default_amount(item)

    # Furniture items get routed to the catalogGrid or world placement
    if str(_safe_item_type(item)) == "Furniture":
        # Try catalogGrid first, fall back to world placement
        return _spawn_entry_as_world_scene(entry)

    # Normal items: try auto-stacking (ammo, meds), then create new slot
    if _safe_call_bool(interface, "AutoStack", [slot_data, interface.inventoryGrid]):
        _safe_call(interface, "UpdateStats", [false])
        _safe_call(interface, "PlayEquip")
        return true

    if _safe_call_bool(interface, "Create", [slot_data, interface.inventoryGrid, false]):
        _safe_call(interface, "UpdateStats", [false])
        _safe_call(interface, "PlayEquip")
        return true

    _safe_call(interface, "PlayError")
    return false
```

### Furniture (world placement)

```gdscript
func _spawn_scene_for_context_place(scene: PackedScene) -> bool:
    var iface = _get_interface()
    var item = scene.instantiate()
    add_child(item)

    iface.contextItem = item
    if iface.has_method("ContextPlace"):
        iface.ContextPlace.call_deferred()
        (func():
            if is_instance_valid(iface):
                iface.contextItem = null
        ).call_deferred()
        return true
    return false
```

`call_deferred()` lets the game's placement system process the item on the next frame, avoiding state conflicts.

## Takeaways

**No script overrides = no conflicts.** This mod reads game state but never modifies game scripts. It works alongside everything.

**Defensive coding is essential in EA.** Every property access is guarded. The `_safe_call()` pattern wraps `has_method()` + `callv()` into one utility. Use it whenever you call game methods that might be renamed in an update:

```gdscript
func _safe_call(obj, method_name: String, args: Array = []) -> Variant:
    if obj == null or !obj.has_method(method_name):
        return null
    return obj.callv(method_name, args)
```

**Dual data paths** (direct database access + scene crawl fallback) make the mod resilient to database changes.

**Scene-based autoloads** let you build complex UI in the editor instead of constructing it all in code.

## What Next?

- [Walkthrough: ToDOnClock](Walkthrough-ToDOnClock) - script override chaining example
- [Publishing](Publishing) - get your mod on ModWorkshop
