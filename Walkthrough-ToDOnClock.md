# Walkthrough: The ToDOnClock Mod

This breaks down **ToDOnClock** ("Show ToD When Looking At Alarm Clock"), a small mod that demonstrates script override chaining, the dual-tooltip gotcha, and how a tiny mod can sit cleanly on top of a huge overhaul.

## What It Does

When you look at an alarm clock in the game (on the ground or in your inventory), the tooltip shows the current in-game time: `Alarm Clock (14:35)`.

Simple feature, but it needs to override two separate code paths and chain correctly with ImmersiveXP.

## The Dual-Tooltip Problem

Road to Vostok has two completely separate tooltip systems:

| Context | Code path | When it fires |
|---|---|---|
| **Inventory** | `Pickup.UpdateTooltip()` sets `gameData.tooltip` | Hovering an item in the inventory |
| **World** | `HUD._physics_process()` reads data and sets `label.text` | Looking at an item on the ground |

If you only override `UpdateTooltip()`, the time shows in your inventory but not when you look at a clock sitting on a shelf. The mod loader flags this as `TOOLTIP WARNING`.

ToDOnClock overrides both.

## Structure

```
ToDOnClock.zip
├── mod.txt
└── ToDOnClock/
    ├── Main.gd          ← registers overrides, then self-destructs
    ├── HUD.gd           ← world tooltip override
    └── AlarmClock.gd    ← inventory tooltip override
```

> **Namespace note:** This mod puts its files under `ToDOnClock/` instead of `mods/ToDOnClock/`. Both work fine, but `mods/YourModName/` (as recommended in [Mod Structure](Mod-Structure)) is safer for avoiding accidental collisions with game paths.

> The mod also ships a `Database.gd` replacement to swap the alarm clock scene. That's a heavier approach (the [Compatibility Guide](Compatibility-Guide) warns about Database.gd overrides). We'll focus on the override chaining pattern here since that's the reusable technique.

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

`priority=1` is the important bit. ImmersiveXP defaults to priority 0. By setting 1, ToDOnClock loads after ImmersiveXP, so its `take_over_path()` runs on top. The chain becomes: ToDOnClock → ImmersiveXP → Vanilla.

## Main.gd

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

Standard pattern. Register two overrides, free yourself. Nothing to stick around for.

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
    super()  # let vanilla (or ImmersiveXP) set the tooltip first
    if slotData and slotData.itemData.name == "Alarm Clock":
        gameData.tooltip += " (" + GetToD() + ")"
```

Extends by file path (not class name), runs `super()` first so the base tooltip text is set, then appends the time, but only for alarm clocks. `Simulation.time` is the game's internal time-of-day value.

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
    super(delta)  # let the full chain run first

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

This one's more involved because the vanilla `_physics_process` rewrites `label.text` every frame. We call `super(delta)` to let the whole chain run, then check if the tooltip says "Alarm Clock" and surgically insert the time. The `_alarm_time_shown` cache prevents rewriting the label 60 times per second when nothing changed.

## The Chain in Action

With ImmersiveXP installed:

```
When you look at an alarm clock on the ground:

1. Vanilla HUD._physics_process()
   → Sets label.text = "Alarm Clock"

2. ImmersiveXP's HUD._physics_process()
   → Calls super(delta)  ← runs vanilla
   → Adds its own HUD stuff

3. ToDOnClock's HUD._physics_process()
   → Calls super(delta)  ← runs ImmersiveXP (which runs vanilla)
   → Sees "Alarm Clock" in label.text
   → Appends " (14:35)"
   → Final: "Alarm Clock (14:35)"
```

Works because ImmersiveXP loads at priority 0, ToDOnClock at priority 1, and both call `super()`. The loader reports `CHAIN OK`.

Without ImmersiveXP? Chain is just ToDOnClock → Vanilla. Works the same way.

## Takeaways

**Priority controls chain order.** Set `priority=1` to load after the mods you're building on top of.

**Call `super()` first** in lifecycle methods. Let the chain run, then modify the result.

**Read the game's code.** The dual-tooltip system means one override isn't enough. You need to decompile and find all the relevant code paths.

**Self-destructing autoloads** are clean. Don't leave nodes in the tree if they're not doing anything.

**Override chaining just works** when everyone follows the rules. A tiny mod like this can sit on top of a massive overhaul without either one knowing about the other.

## What Next?

- [Compatibility Guide](Compatibility-Guide) - the full picture on compatible mods
- [Publishing](Publishing) - get it on ModWorkshop
