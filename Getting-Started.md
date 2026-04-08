# Getting Started

This is the quick version. Nothing complicated here, just a few files in the right places and you're modding.

## What You Need

- Road to Vostok installed via Steam
- Windows 10 or 11
- Something that can make .zip files (Windows built-in is fine, or grab 7-Zip)

## Install the Mod Loader

1. Download the latest release from [ModWorkshop](https://modworkshop.net/mod/55623). You'll get two files: `override.cfg` and `modloader.gd`
2. Put `override.cfg` in your game install folder. Right-click Road to Vostok in Steam → Manage → Browse local files, and drop it next to the game .exe
3. Put `modloader.gd` in `%APPDATA%/Road to Vostok Demo/`; hit Win+R and paste that path

Done. That's the whole install.

## Create the Mods Folder

Make a folder called `mods` in the game install directory (same place you put `override.cfg`):

```
Road to Vostok Demo/
├── override.cfg
├── Road to Vostok.exe
├── Road to Vostok.pck
└── mods/                 ← make this
    ├── SomeMod.vmz
    └── AnotherMod.zip
```

## Install a Mod

1. Grab a mod from [ModWorkshop](https://modworkshop.net/g/road-to-vostok)
2. Drop the `.vmz` or `.zip` file into `mods/`
3. Launch the game

The mod loader UI pops up before the main menu. You'll see your mod listed. Check the box to enable it and hit Launch.

## Check That It Worked

If you want to verify, open the log at `%APPDATA%/Road to Vostok Demo/logs/godot.log`. You should see something like:

```
[ModLoader] Scanning mods folder...
[ModLoader] Found: SomeMod.vmz
[ModLoader] Loading mod "Some Mod" (some-mod 1.0.0)
```

Errors? Check [Troubleshooting](Troubleshooting).

## What's Actually Happening

When Godot starts, it reads `override.cfg` from the game directory. That file tells it to load `modloader.gd` as an autoload, which is a script that runs before everything else.

From there, the mod loader:
1. Scans `mods/` for archives
2. Shows the launcher UI
3. Waits for you to pick your mods and hit Launch
4. Mounts each mod's archive into Godot's virtual filesystem
5. Creates autoload nodes from each mod's `mod.txt`
6. Starts the game

For the deeper technical picture, see [Core Concepts](Core-Concepts).

## What Next?

If you just want to play with mods, you're done. Browse [ModWorkshop](https://modworkshop.net/g/road-to-vostok) and have fun.

If you want to make mods, head to [Decompiling the Game](Decompiling-the-Game) to crack open the source, then [Mod Structure](Mod-Structure) and [Modding Techniques](Modding-Techniques) to start building.
