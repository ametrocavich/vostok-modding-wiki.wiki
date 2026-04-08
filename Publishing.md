# Publishing Your Mod

Once your mod works, here's how to get it on ModWorkshop and set up automatic updates.

---

## Packaging Checklist

Before uploading, verify:

- [ ] `mod.txt` is at the **root** of the archive (not nested in a subfolder)
- [ ] `name`, `id`, and `version` fields are set
- [ ] Archive uses **forward-slash** paths (not Windows backslashes)
- [ ] No leftover debug `print()` statements spamming the log
- [ ] Tested with the mod loader's compatibility analyzer (no critical warnings)
- [ ] Tested with at least one other popular mod installed
- [ ] Archive is `.vmz` or `.zip` format

---

## Uploading to ModWorkshop

1. Go to [ModWorkshop](https://modworkshop.net) and log in
2. Click **Upload Mod**
3. Fill in:
   - **Name** — your mod's display name
   - **Description** — what it does, known compatibility notes
   - **Game** — select "Road to Vostok"
   - **Category** — choose the most appropriate one
4. Submit the mod page

### Adding the download

1. Edit your mod page
2. Go to **Downloads & Updates**
3. Upload your `.vmz` or `.zip` file
4. In **Dependencies & Instructions**, select the **"VostokMods .ZIP"** template
5. Click **Publish Mod**

---

## Setting Up Auto-Updates

The mod loader can automatically download updates from ModWorkshop. To enable this for your mod:

### 1. Find your ModWorkshop ID

Go to your mod's edit page on ModWorkshop. The URL looks like:
```
https://modworkshop.net/mod/55672/edit
```
The number (`55672`) is your mod ID.

### 2. Add the updates section to mod.txt

```ini
[mod]
name="My Mod"
id="my-mod"
version="1.0.0"

[updates]
modworkshop=55672
```

### 3. How it works

When a user has auto-updates enabled, the mod loader:
1. Reads your `version` field from `mod.txt`
2. Checks ModWorkshop's API for the latest version
3. If the version on ModWorkshop is newer, downloads and replaces the local archive
4. Keeps a `.bak` copy of the old archive temporarily

### 4. Pushing an update

1. Bump the `version` in your `mod.txt` (e.g., `1.0.0` → `1.1.0`)
2. Re-package your mod archive
3. On ModWorkshop, go to **Downloads & Updates**
4. Upload the new version
5. Click the **radio button** next to the latest version to make it active
6. Set the version name via the **gear menu** to match your `mod.txt` version

The version in ModWorkshop's "Downloads & Updates" must match the `version` field in your `mod.txt`. A mismatch triggers unnecessary downloads.

---

## Versioning Best Practices

Use [Semantic Versioning](https://semver.org/):

```
MAJOR.MINOR.PATCH

1.0.0 → 1.0.1   Bug fix
1.0.0 → 1.1.0   New feature, backwards compatible
1.0.0 → 2.0.0   Breaking change
```

**For EA-driven updates** (your mod broke because the game updated, not because you added features), bump the PATCH version and note the game version in your changelog:

```
1.0.1 — Updated for RTV Demo build 2025.03.15
```

---

## Writing a Good Description

Your ModWorkshop description should include:

1. **What the mod does** — one sentence
2. **How to use it** — controls, configuration
3. **Compatibility** — known compatible/incompatible mods
4. **Game version tested** — which build you verified against
5. **Installation** — remind users they need the mod loader

---

## Next Steps

- [Troubleshooting](Troubleshooting) — common issues and how to fix them
