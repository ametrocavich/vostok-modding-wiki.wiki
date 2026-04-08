# Road to Vostok Modding Wiki

Hey, welcome. This wiki is here to help you mod Road to Vostok using the Metro Mod Loader.

RTV runs on the Godot Engine, and the dev has said he'll never encrypt the game or block modding. That's awesome — it means we can do a lot with it. This wiki goes from zero to published mod, covering the stuff that actually trips people up along the way.

If you can write basic GDScript (or you're down to learn), you can make mods. If you just want to install mods and play, [Getting Started](Getting-Started) has you covered in about 5 minutes.

---

## Pages

### Setup
| Page | What's in it |
|------|-------------|
| [Getting Started](Getting-Started) | Install the mod loader, drop in a mod, play |
| [Decompiling the Game](Decompiling-the-Game) | Pull apart the .pck to see how the game works |

### Learn
| Page | What's in it |
|------|-------------|
| [Core Concepts](Core-Concepts) | Virtual filesystem, resource packs, `take_over_path()`, autoloads, preload timing |
| [Mod Structure](Mod-Structure) | File layout, `mod.txt` format, packaging |
| [Modding Techniques](Modding-Techniques) | Asset replacement, autoloads, script overrides — with real code |

### Compatibility & Publishing
| Page | What's in it |
|------|-------------|
| [Compatibility Guide](Compatibility-Guide) | Override chaining, conflict types, surviving EA updates |
| [Publishing](Publishing) | Package it up, put it on ModWorkshop, set up auto-updates |

### Walkthroughs
| Page | What's in it |
|------|-------------|
| [Item Spawner](Walkthrough-Item-Spawner) | Scene-based autoload, defensive coding, zero script overrides |
| [ToDOnClock](Walkthrough-ToDOnClock) | Script override chaining, the dual-tooltip gotcha |

### Reference
| Page | What's in it |
|------|-------------|
| [Tools & Resources](Tools-and-Resources) | Downloads, Godot docs, known engine bugs, file paths |
| [Troubleshooting](Troubleshooting) | Common problems, debug tricks, FAQ |

---

## A Note on Mod Loaders

This wiki focuses on the Metro Mod Loader, but huge credit goes to [VostokMods by Ryhon0](https://github.com/Ryhon0/VostokMods) — the original mod loader that got this whole modding scene started. Both loaders use the same `mod.txt` format and the same core Godot techniques (`take_over_path()`, autoloads, resource packs). Mods built for one generally work with the other. We're all just trying to make modding easier.

---

## Community

- [ModWorkshop — Road to Vostok](https://modworkshop.net/g/road-to-vostok) — browse and publish mods
- [VostokMods GitHub](https://github.com/Ryhon0/VostokMods) — the original mod loader
- [Godot Docs](https://docs.godotengine.org/en/stable/) — official engine documentation
- [GDRE Tools](https://github.com/GDRETools/gdsdecomp) — decompile the game
