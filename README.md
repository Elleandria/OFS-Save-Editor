# OFS Save Editor

Save editor for Ore Factory Squad. Portable Windows EXE, no install required.

**Updated for game v1.2.0 "Age of Circuits".** If you used v1.1.0 or older, please update. See [Upgrading from v1.1.0 or older](#upgrading-from-v110-or-older).

## What You Can Edit

- **Money** - Set your balance, up to the game's own limit.
- **Player Level** - Set your level directly, up to the game's cap of 14. Changing it resets XP toward the next level to 0.
- **Players** - Set stamina and radiation dose for every player in the save.
- **Upgrades** - All 18 upgrades, organized by Factory, Licenses and Equipment tabs. The game's real max level is enforced for each one. One-click "Max Everything" or max by category.
- **Player Bag** - Add, remove or change item quantities. The weight limit is based on your current Backpack upgrade level (Lv0: 50 lbs → Lv4: 100 lbs), with a visual bar showing how full your bag is.
- **Main Storage** - Edit warehouse zone contents. Add or remove any item in the editor's list.
- **Statistics** - View your lifetime stats and daily economy breakdown (read-only).

80+ items with in-game icons, searchable by name: ores, ingots, plates, bars, blocks, refined materials, crafted goods, oil products, electronics and digsite finds.

## How To Use

1. Close Ore Factory Squad completely. Steam Cloud syncs on launch/exit, so if the game is running, your edits will be overwritten.
2. Run OFS Save Editor.
3. Click to open. The file dialog points directly to your saves folder.
4. Make your changes.
5. Click Save. The dialog defaults back to the same folder so you can overwrite the original.
6. Launch the game.

## Save File Location

```
%USERPROFILE%\AppData\LocalLow\threeW\Ore Factory Squad\Saves\
```

Each save slot is a subfolder (OFS_0001, OFS_0002, etc.) containing a `SAVE.GZ` file.

## Back Up Your Saves

The editor enforces upgrade max levels and bag weight, and creates a `SAVE.GZ.backup` each time you save. It doesn't hurt to keep your own copy too.

## Saves From Before Game v1.2.0

The game resets and refunds upgrades the first time it loads an older save, which would undo any upgrade edits. Load the save in the game once, save it, then edit your upgrades. The editor warns you if you open one of these saves.

## Upgrading From v1.1.0 or Older

Older versions of the editor had two bugs that could affect your save. To check for them, open your save in v1.2.0 or newer:

- **Overview tab** - If a player is marked **STALE COPY**, click **Remove**. It's a damaged duplicate caused by Steam IDs being rounded, and the game ignores it.
- **Upgrades tab** - If you see **Tool levels out of sync**, click **Fix**.

Then click Save.

## Windows Warning

The EXE is unsigned, so Windows SmartScreen may warn you when you run it. The editor only changes save files. It does not inject into or modify the running game.
