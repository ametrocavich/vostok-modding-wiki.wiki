# Walkthrough: Building the ToDOnClock Mod

This walkthrough breaks down **ToDOnClock** ("Show ToD When Looking At Alarm Clock") — a small mod that demonstrates **script override chaining**, the **dual-tooltip problem**, and how a simple mod composes cleanly with a large overhaul.

---

## What the Mod Does

When you look at an alarm clock in the game (either on the ground or in your inventory), the tooltip shows the current in-game time: `Alarm Clock (14:35)`.

Simple feature, but it requires overriding **two different code paths** and **chaining correctly with ImmersiveXP**.

---

## The Dual-Tooltip Problem

Road to Vostok has two completely separate systems for displaying item tooltips:

| Context | Code path | Trigger |
|---|---|---|
| **Inventory** | `Pickup.UpdateTooltip()` sets `gameData.tooltip` | Hovering an item in the inventory UI |
| **World** | `HUD._physics_process()` reads data and sets `label.text` | Looking at an item on the ground |

A mod that only overrides `UpdateTooltip()` will show the time in your inventory but **not** when looking at a clock on the ground. The mod loader flags this as `TOOLTIP WARNING`.

ToDOnClock overrides both paths.

---

## Mod Structure

```
ToDOnClock.zip
├── mod.txt
└── ToDOnClock/
    ├── Main.gd          ← autoload: registers overrides, then self-destructs
    ├── HUD.gd           ← world tooltip override
    └── AlarmClock.gd    ← inventory tooltip override
```

### mod.txt

```ini
[mod]
name="Show ToD When Looking At Alarm Clock"
id="show-tod-on-clock"
version="0.0.2"
priority=1

[autoload]
ToDOnClock="res://ToDOnClock/Main.gd"

[updates]
modworkshop=54878
```

**`priority=1`** is the key detail. ImmersiveXP has priority 0 (default). By setting priority 1, ToDOnClock loads **after** ImmersiveXP, so its `take_over_path()` runs on top of ImmersiveXP's overrides. The chain becomes: **ToDOnClock → ImmersiveXP → Vanilla**.

---

## Main.gd: The Self-Destructing Loader

```gdscript
extends Node

func _ready():
    overrideScript("res://ToDOnClock/HUD.gd")
    overrideScript("res://ToDOnClock/AlarmClock.gd")
    queue_free()

func overrideScript(overrideScriptPath: String):
    var script: Script = load(overrideScriptPath)
    script.reload()
    var parentScript = script.get_base_script()
    script.take_over_path(parentScript.resource_path)
    return script
```

This is the standard override pattern. Two overrides are registered, then the autoload frees itself — it has no further purpose.

---

## AlarmClock.gd: Inventory Tooltip

```gdscript
extends "res://Scripts/Pickup.gd"

func GetToD() -> String:
    var hours   = int(Simulation.time) / 100
    var minutes = int(Simulation.time) % 100
    minutes = int(floor(minutes * 0.6 / 5.0) * 5)
    if minutes >= 60:
        minutes = 0
        hours  += 1
    hours = hours % 24
    return "%02d:%02d" % [hours, minutes]

func UpdateTooltip():
    super()  # Run vanilla (or ImmersiveXP's) tooltip logic first
    if slotData and slotData.itemData.name == "Alarm Clock":
        gameData.tooltip += " (" + GetToD() + ")"
```

**Key points:**
- `extends "res://Scripts/Pickup.gd"` — extends by file path, not class name
- `super()` runs first, so the base tooltip text is set before we append
- Only modifies the tooltip for alarm clocks, leaves everything else untouched
- `Simulation.time` is the game's internal time-of-day value

---

## HUD.gd: World Tooltip (The Tricky One)

```gdscript
extends "res://Scripts/HUD.gd"

var _alarm_time_shown := ""

func GetTime() -> String:
    var hours   = int(Simulation.time) / 100
    var minutes = int(Simulation.time) % 100
    minutes     = int(floor(minutes * 0.6 / 5.0) * 5)
    if minutes >= 60:
        minutes = 0
        hours  += 1
    hours = hours % 24
    return "%02d:%02d" % [hours, minutes]

func _physics_process(delta):
    super(delta)  # CRITICAL: let the full chain run first

    if tooltip.visible and "Alarm Clock" in label.text:
        var t = GetTime()
        if t != _alarm_time_shown or "(" not in label.text:
            _alarm_time_shown = t
            var idx  = label.text.rfind(" (")
            var base = label.text.substr(0, idx) if idx != -1 else label.text
            label.text = base.replace("Alarm Clock", "Alarm Clock (" + t + ")")
    else:
        _alarm_time_shown = ""
```

**Why this is more complex than the inventory path:**

1. **`super(delta)` runs first.** The vanilla (or ImmersiveXP's) `_physics_process` sets `label.text` every frame. We run after it and modify the result.

2. **We don't call `super()` and then set — we append.** The base code writes the full tooltip text. We check if it contains "Alarm Clock" and surgically insert the time.

3. **The `_alarm_time_shown` cache** prevents rewriting `label.text` 60 times per second when nothing changed. We only rewrite when:
   - The in-game time changes
   - The base chain reset the text (detected by `"(" not in label.text`)

4. **`rfind(" (")` handles re-entry.** If the label already has our time appended, we strip it and re-append the fresh time.

---

## The Override Chain in Action

With ImmersiveXP installed:

```
When you look at an alarm clock on the ground:

1. Vanilla HUD._physics_process()
   → Sets label.text = "Alarm Clock"

2. ImmersiveXP's HUD._physics_process()
   → Calls super(delta)  ← runs vanilla
   → Adds its own HUD modifications

3. ToDOnClock's HUD._physics_process()
   → Calls super(delta)  ← runs ImmersiveXP (which runs vanilla)
   → Sees "Alarm Clock" in label.text
   → Appends " (14:35)"
   → Final: "Alarm Clock (14:35)"
```

This works because:
- ImmersiveXP loads at priority 0
- ToDOnClock loads at priority 1 (after ImmersiveXP)
- Both call `super()`, so the chain is unbroken
- The mod loader reports `CHAIN OK`

Without ImmersiveXP, the chain is just ToDOnClock → Vanilla, and it works identically.

---

## Key Takeaways

1. **Priority controls chain order.** Set `priority=1` to ensure you load after mods you want to build on top of.

2. **Always call `super()` first** in lifecycle methods. Let the chain run, then modify the result.

3. **Understand the game's code paths.** The dual-tooltip system means a single override isn't enough. Decompile the game and read the source to find all relevant code paths.

4. **Self-destructing autoloads** (`queue_free()` after setup) are clean — don't leave nodes in the tree if you don't need them.

5. **Override chaining is composable** when everyone follows the rules. A tiny mod like ToDOnClock can sit on top of a massive overhaul like ImmersiveXP without either knowing about the other.

---

## Next Steps

- [Compatibility Guide](Compatibility-Guide) — the full picture on writing compatible mods
- [Publishing](Publishing) — put your mod on ModWorkshop
