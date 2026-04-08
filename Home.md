# Road to Vostok Modding Wiki

Welcome to the **definitive guide** for modding Road to Vostok using the **Metro Mod Loader**.

Road to Vostok is built on the Godot Engine, and the developer has committed to never encrypting the game or preventing modding. This wiki covers everything you need to know — from installing the mod loader to publishing your first mod on ModWorkshop.

---

## Who This Wiki Is For

- **New modders** who want to create their first mod
- **Experienced Godot developers** looking for Road to Vostok specifics
- **Players** who want to understand how mods work and troubleshoot issues

No prior modding experience is required. If you can write basic GDScript (or are willing to learn), you can make mods.

---

## Quick Navigation

### Setup
| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Install the mod loader and get your first mod running |
| [Decompiling the Game](Decompiling-the-Game) | Extract and read the game's source files |

### Learn
| Page | Description |
|------|-------------|
| [Core Concepts](Core-Concepts) | Virtual filesystem, resource packs, `take_over_path()`, autoloads, preload timing |
| [Mod Structure](Mod-Structure) | File layout, `mod.txt` reference, and packaging rules |
| [Modding Techniques](Modding-Techniques) | Asset replacement, autoload scripts, script overrides — with working code |

### Compatibility & Publishing
| Page | Description |
|------|-------------|
| [Compatibility Guide](Compatibility-Guide) | Override chaining, conflict types, surviving EA updates |
| [Publishing](Publishing) | Package, upload to ModWorkshop, and set up auto-updates |

### Walkthroughs
| Page | Description |
|------|-------------|
| [Walkthrough: Item Spawner](Walkthrough-Item-Spawner) | Scene-based autoload, defensive coding, no script overrides |
| [Walkthrough: ToDOnClock](Walkthrough-ToDOnClock) | Script override chaining, the dual-tooltip problem |

### Reference
| Page | Description |
|------|-------------|
| [Tools & Resources](Tools-and-Resources) | Essential tools, Godot docs, known bugs, file paths |
| [Troubleshooting & FAQ](Troubleshooting) | Common problems, debug techniques, FAQ |

---

## Key Differences: Metro Mod Loader vs. VostokMods

This wiki covers the **Metro Mod Loader**, which works differently from the original VostokMods injector:

| Feature | VostokMods | Metro Mod Loader |
|---------|-----------|-----------------|
| **Injection method** | `--main-pack Injector.pck` launch option | `override.cfg` autoload injection |
| **UI** | Built-in config screen | Full launcher with 3 tabs (Mods, Compatibility, Updates) |
| **Load order** | Priority prefix in filename | Priority spinbox per mod (-999 to 999) |
| **Conflict detection** | None | Static analysis without mounting — detects conflicts, broken chains, overhauls |
| **Auto-updates** | ModWorkshop version check | ModWorkshop with batched API, download buttons, activity log |
| **Mod formats** | `.vmz` (renamed zip) | `.vmz`, `.zip`, and `.pck` |
| **EA compatibility** | Broke with DirectX demo update | Uses `override.cfg`, more resilient to game updates |

Both loaders use the same **mod.txt format** and the same core Godot modding techniques (`take_over_path()`, autoloads, resource replacement). Mods built for one generally work with the other.

---

## Community Resources

- **[ModWorkshop — Road to Vostok](https://modworkshop.net/g/road-to-vostok)** — Browse and publish mods
- **[VostokMods GitHub](https://github.com/Ryhon0/VostokMods)** — The original mod loader (reference)
- **[Godot Documentation](https://docs.godotengine.org/en/stable/)** — Official Godot 4 docs
- **[Godot RE Tools](https://github.com/GDRETools/gdsdecomp)** — Decompile the game
