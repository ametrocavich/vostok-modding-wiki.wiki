# Getting Started

This page walks you through installing the Metro Mod Loader and loading your first mod.

---

## Prerequisites

- **Road to Vostok** installed via Steam
- **Windows 10/11** (the mod loader is Windows-only for now)
- A file archiver that can create `.zip` files (Windows built-in works, or use 7-Zip)

---

## Step 1: Install the Metro Mod Loader

1. Download the latest release from [ModWorkshop](https://modworkshop.net/mod/55623)
2. You'll get two files:
   - `override.cfg`
   - `modloader.gd`
3. Place `override.cfg` in your **game installation folder**:
   - Right-click Road to Vostok in Steam → Manage → Browse local files
   - Drop `override.cfg` here, next to the game `.exe`
4. Place `modloader.gd` in your **game data folder**:
   - `%APPDATA%/Road to Vostok Demo/`
   - You can get there by pressing `Win+R` and typing that path

That's it. The mod loader is installed.

---

## Step 2: Create the Mods Folder

Create a folder called `mods` in your game installation directory (same folder where you put `override.cfg`). This is where all your mods go.

```
Road to Vostok Demo/
├── override.cfg          ← mod loader config
├── Road to Vostok.exe
├── Road to Vostok.pck
└── mods/                 ← create this folder
    ├── SomeMod.vmz
    └── AnotherMod.zip
```

---

## Step 3: Install a Mod

1. Download a mod from [ModWorkshop](https://modworkshop.net/g/road-to-vostok)
2. Place the `.vmz` or `.zip` file directly into the `mods/` folder
3. Launch the game

When the game starts, the Metro Mod Loader UI will appear before the main menu. You'll see your mod listed in the **Mods** tab. Check the box to enable it, then click **Launch**.

---

## Step 4: Verify It's Working

After clicking Launch, check the Godot log file for confirmation:

**Log location:** `%APPDATA%/Road to Vostok Demo/logs/godot.log`

You should see lines like:
```
[ModLoader] Scanning mods folder...
[ModLoader] Found: SomeMod.vmz
[ModLoader] Loading mod "Some Mod" (some-mod 1.0.0)
```

If you see errors instead, check the [Troubleshooting](Troubleshooting) page.

---

## How It Works (The Short Version)

When Godot starts, it reads `override.cfg` from the game directory. This file tells Godot to load `modloader.gd` as an autoload script — a singleton that runs before anything else.

The mod loader then:
1. Scans the `mods/` folder for `.vmz`, `.zip`, and `.pck` files
2. Opens the launcher UI (the three-tab window you see)
3. Waits for you to configure mods and click Launch
4. Mounts each enabled mod's archive into Godot's virtual filesystem
5. Reads each mod's `mod.txt` and creates their autoload nodes
6. Starts the game

For the full technical breakdown, see [Core Concepts](Core-Concepts).

---

## Next Steps

- **Want to play with mods?** You're done! Browse [ModWorkshop](https://modworkshop.net/g/road-to-vostok) and drop mods into your `mods/` folder.
- **Want to create mods?** Continue to [Decompiling the Game](Decompiling-the-Game) to get access to the game's source files, then follow [Mod Structure](Mod-Structure) and [Modding Techniques](Modding-Techniques).
