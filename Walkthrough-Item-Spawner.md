# Walkthrough: Building the Item Spawner Mod

This walkthrough breaks down the **Item Spawner Compatibility Edition** — a real, published mod that adds an in-game UI to spawn any item. It demonstrates scene-based autoloads, accessing game internals, and defensive coding for Early Access compatibility.

---

## What the Mod Does

Press `INSERT` to open a searchable item catalog. Select an item, click spawn, and it appears in your inventory (or gets placed in the world for furniture). The catalog auto-populates from the game's database.

---

## Mod Structure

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

Key decisions:
- **Scene-based autoload** — the `.tscn` file is the autoload, not a `.gd` script. This gives us a pre-built UI tree.
- **No script overrides** — the mod reads game data but never calls `take_over_path()`. This means it's compatible with every other mod.
- **"Compatibility Edition"** — specifically designed to work alongside overhaul mods like ImmersiveXP.

---

## Architecture: CanvasLayer

The root node is a `CanvasLayer`, which renders on top of the game's 3D world:

```gdscript
extends CanvasLayer

@export var window: Window
@export var list: ItemList
@export var categoriesButton: OptionButton
```

The `@export` variables are wired to child nodes in the `.tscn` scene. The `Window` is a Godot popup that shows/hides when you press INSERT.

**Why CanvasLayer?** It draws independently of the game camera, so your UI doesn't move with the player's view. It also means we don't need to touch any game UI scripts.

---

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

**Defensive checks everywhere:**
1. Don't process input if there's no scene loaded
2. Don't process input on the main menu
3. Don't process input if the UI manager doesn't exist yet
4. Only toggle when the game interface is open OR the window is already showing

This pattern is critical for EA compatibility — the game's scene structure can change between updates, and null checks prevent crashes.

---

## Building the Item Catalog

The catalog is built from two sources, with automatic fallback:

### Primary: Database.master.items (1.2.0+ style)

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

Every access is guarded: `typeof()` check, `"field" in obj` checks, null checks. This is how you write code that survives database restructures.

### Fallback: Scene Crawling

If the direct database path fails (maybe you're running an older game version, or ImmersiveXP replaced the database), the mod falls back to crawling the database's script constants for `PackedScene` entries:

```gdscript
func _collect_scene_entries(dedupe: Dictionary) -> void:
    var map := {}
    var database_class: GDScript = Database.get_script()

    while database_class:
        map.merge(database_class.get_script_constant_map())
        database_class = database_class.get_base_script()

    for p in map:
        if str(p).ends_with("_Rig"):
            continue  # Skip weapon rig scenes
        var v = map.get(p)
        if v is not PackedScene:
            continue
        # ... instantiate and extract item data
```

This walks the entire script inheritance chain (`get_base_script()` loop), catching items defined in both the original database and any mod that replaced it.

---

## Spawning Items

Two spawn paths, chosen by item type:

### Inventory items

```gdscript
func _spawn_from_itemdata(entry: Dictionary) -> bool:
    var item = entry.get("item_data", null)
    var interface = _get_interface()
    if interface == null:
        return false

    var slot_data = SlotData.new()
    slot_data.itemData = item
    slot_data.amount = _safe_default_amount(item)

    # Try auto-stacking first (ammo, meds, etc.)
    if _safe_call_bool(interface, "AutoStack", [slot_data, interface.inventoryGrid]):
        _safe_call(interface, "UpdateStats", [false])
        _safe_call(interface, "PlayEquip")
        return true

    # Otherwise create a new slot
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
        # Clean up the reference after placement
        (func():
            if is_instance_valid(iface):
                iface.contextItem = null
        ).call_deferred()
        return true
    return false
```

The `call_deferred()` pattern lets the game's placement system process the item on the next frame, avoiding state conflicts.

---

## Key Takeaways

1. **No script overrides = maximum compatibility.** The Item Spawner reads game state but never modifies game scripts. It works alongside every other mod.

2. **Defensive coding is mandatory.** Every property access is guarded with `typeof()`, `"field" in obj`, and null checks. This is how you survive EA updates.

3. **`_safe_call()` pattern** wraps `has_method()` + `callv()` into a single utility:
   ```gdscript
   func _safe_call(obj, method_name: String, args: Array = []) -> Variant:
       if obj == null or !obj.has_method(method_name):
           return null
       return obj.callv(method_name, args)
   ```
   Use this whenever you call game methods that might be renamed or removed in updates.

4. **Dual data paths** (direct database + scene crawl fallback) make the mod resilient to database changes.

5. **Scene-based autoloads** let you build complex UI in the Godot editor instead of constructing it in code.

---

## Next Steps

- [Walkthrough: ToDOnClock](Walkthrough-ToDOnClock) — script override chaining example
- [Publishing](Publishing) — put your mod on ModWorkshop
