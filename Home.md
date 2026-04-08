# Road to Vostok Modding Wiki

Hey, welcome! If you've been curious about modding Road to Vostok, you're in the right place.

RTV runs on the Godot Engine, and the dev has said he'll never encrypt the game or block modding. The community has taken that and run with it. This wiki is here to help you join in, whether you've never modded anything before or you're an experienced Godot developer.

**Just want to play with mods?** [Installing Mods](Installing-Mods) gets you set up in about 5 minutes. Download, drop files in a folder, play.

**Want to make mods?** [Your First Mod](Your-First-Mod) walks you through building a working mod from scratch. It's three files. No special tools, no massive builds, no SDK.

---

## Pages

### Getting Started
| Page | What's in it |
|------|-------------|
| [Installing Mods](Installing-Mods) | Install the mod loader, drop in a mod, play |
| [Your First Mod](Your-First-Mod) | Build a working mod from scratch (hello world) |
| [Decompiling the Game](Decompiling-the-Game) | Extract the game's source so you can see what to mod |

### Learn
| Page | What's in it |
|------|-------------|
| [Core Concepts](Core-Concepts) | Virtual filesystem, resource packs, `take_over_path()`, autoloads, preload timing |
| [Mod Structure](Mod-Structure) | File layout, `mod.txt` format, packaging |
| [Modding Techniques](Modding-Techniques) | Asset replacement, autoloads, script overrides, loading custom files |
| [Advanced Techniques](Advanced-Techniques) | Singleton replacement, shader control, scene UID stripping, coroutines, save/load, meta-programming |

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

This wiki focuses on the Metro Mod Loader, but huge credit goes to [VostokMods by Ryhon0](https://github.com/Ryhon0/VostokMods) - the original mod loader that got this whole modding scene started. Both loaders use the same `mod.txt` format and the same core Godot techniques (`take_over_path()`, autoloads, resource packs). Mods built for one generally work with the other. We're all just trying to make modding easier.

---

## Community

- [ModWorkshop for Road to Vostok](https://modworkshop.net/g/road-to-vostok) - browse and publish mods
- [VostokMods GitHub](https://github.com/Ryhon0/VostokMods) - the original mod loader
- [Godot Docs](https://docs.godotengine.org/en/stable/) - official engine documentation
- [GDRE Tools](https://github.com/GDRETools/gdsdecomp) - decompile the game
