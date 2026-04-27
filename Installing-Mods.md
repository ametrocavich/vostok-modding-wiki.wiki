# Installing Mods

You don't need to know anything about modding to play with mods. This page gets you from zero to playing with mods in a few minutes.

## Install the Mod Loader

1. Download the latest Metro Mod Loader release from [ModWorkshop](https://modworkshop.net/mod/55623). You'll get two files: `override.cfg` and `modloader.gd`.
2. Right-click Road to Vostok in Steam → Manage → Browse local files. This opens the game install folder.
3. Drop **both** files next to the game `.exe`.

That's it. The mod loader is installed.

## Create the Mods Folder

Make a folder called `mods` in the game install directory (same place you put the two files):

```
Road to Vostok/
├── override.cfg
├── modloader.gd
├── Road to Vostok.exe
├── Road to Vostok.pck
└── mods/                 ← make this
```

## Install a Mod

1. Download a mod from [ModWorkshop](https://modworkshop.net/g/road-to-vostok)
2. Drop the `.vmz` or `.zip` file directly into the `mods/` folder
3. Launch the game

The mod loader UI pops up before the main menu. You'll see your mods listed. Check the boxes to enable the ones you want and hit **Launch Game**.

## The Launcher

The launcher has two tabs:

- **Mods** — enable/disable each mod and set its load-order priority. Higher priority loads later and wins file conflicts. The right-side preview shows what'll actually load.
- **Updates** — for mods that publish a ModWorkshop ID in their `mod.txt`, check for and install newer versions without leaving the launcher.

Your settings are saved automatically, so you don't need to reconfigure every time you play.

### Profiles

Above the mod list is a profile dropdown. Profiles save full enable/disable + priority sets — useful for swapping between, say, a "tactical" loadout and a "vanilla+QoL" loadout without re-checking boxes every time.

- **+** creates a new profile from your current selection. The pencil and trash buttons rename and delete the active one.
- **Share** copies the active profile to your clipboard so you can paste it to a friend (or paste one from them). Profiles only reference mods by id and version — they don't bundle the mods themselves, so the recipient still needs to install them.
- Selecting **Vanilla** in the dropdown disables every mod for the next launch without touching your other profiles.

### Suspicious Code Warnings

The loader does a quick static scan of every mod for patterns seen in actual malicious mods (obfuscated string decoding paired with process spawning, anti-debug crashes, etc.). Mods that match get a small red **suspicious code** tag, and clicking Launch Game with one enabled pops a confirmation dialog before the game starts.

It's not a virus scanner — a determined attacker can write around the patterns. Always install mods from sources you trust.

### Developer Mode

There's a **Developer Mode** checkbox in the toolbar. Toggle it on for verbose logging, a conflict report at `%APPDATA%\Road to Vostok\modloader_conflicts.txt`, and the ability to load loose unpacked mod folders. Most players don't need it — it's there for mod authors.

## If Something Goes Wrong

**From the launcher**: select **Vanilla** in the profile dropdown. The confirm dialog disables every mod, wipes mod state, and restarts the launcher clean. Your installed mods stay in `mods/`.

**Auto-recovery**: if the game crashes twice in a row on launch, the loader automatically resets to safe state on the third try.

**If the launcher itself is broken or you can't reach the UI**, drop one of these empty files in the game folder (no extension):

- `modloader_disabled` — the loader sits idle on next launch. No UI, no mods. Delete the file to re-enable.
- `modloader_safe_mode` — next launch resets the loader's state, then deletes the marker file itself.

**Logs** are at `%APPDATA%\Road to Vostok\logs\godot.log`. The [Troubleshooting](Troubleshooting) page covers the common issues.

To uninstall the loader entirely, delete `override.cfg` and `modloader.gd` from the game folder. The game starts normally without them.
