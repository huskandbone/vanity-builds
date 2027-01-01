# Vanity 0.2.31

**An early build.** It works, but it's new and changes often. It never changes your saved Glamourer designs or your Penumbra collections' settings.

A Dalamud plugin for FINAL FANTASY XIV that keeps your characters and their outfits in one place. Each character has a base look, with as many outfits under it as you like. One click puts a whole outfit on: clothes, dyes, face, mod options and body profile.

## What it does

- **Mod options per outfit.** Each outfit remembers the options of your sculpt, makeup, ears, tail and clothing mods, and puts them on with it. You don't need a copy of a mod or a collection for every look.
- **Clothes by the mod's name**, not the game item's, with a choice of version when a mod sits on several items.
- **A colour wheel for every part of an item**: colour, shine, glow and finish. Rows that colour nothing are left out, a button lights a row up on you, colours drag from one spot to another, and a row, a part or everything can be reset.
- **New colours for a mod.** Pick a colour for a bow or ribbon, see it on you as you pick, and add it to the mod as an option.
- **Nothing changes by accident.** An outfit is locked until you press Edit, and only Save changes it. You can put other clothes on over it any time, and save them as a new outfit, or over one you already have, if you want to keep them.
- **Place your facewear**: move, turn and size glasses and clips, whole or piece by piece, for each outfit. The mod stays as it is.
- **Highlights off for the hair only**, while ears and tail keep theirs.
- **Import from Glamourer**: brings in the clothes of your saved designs.
- **A small quick panel** to switch outfits while you play.

## What you need

- **Penumbra** and **Glamourer**, both switched on.
- **Customize+**, only if you want a body profile per outfit.

Use one outfit switcher at a time: another one, such as Character Select+, will put its own look over Vanity's.

## Install

1. In game, type `/xlsettings` and open **Experimental**.
2. Under **Custom Plugin Repositories**, paste this link, press **+**, make sure it's ticked, then **Save and Close**:

   ```
   https://raw.githubusercontent.com/huskandbone/plugins/main/repo.json
   ```

3. Type `/xlplugins`, search for **Vanity**, and press **Install**.

## Start

1. Set your look up as usual, type `/vanity`, and press **New character**. What you have on becomes its first outfit.
2. Press **New outfit** for another, or **Import from Glamourer**.
3. Press **Edit this outfit**, change what you like, then **Save**.

| Command | What it does |
|---|---|
| `/vanity` | Opens Vanity |
| `/vanity quick` | The quick panel |
| `/vanity wear <outfit>` | Puts an outfit on |
| `/vanity character <name>` | Puts a character on |
| `/vanity next`, `/vanity back` | The next outfit, or the one before |
| `/vanity again` | Puts the last outfit on once more |
| `/vanity off` | Takes off everything Vanity put on |

## Good to know

- **New colours are the one thing that writes to your mods.** The mod's settings file is backed up first, and every colour can be taken out again.
- Vanity sends nothing anywhere. It's made to work with sync plugins, but that hasn't been tried between two players yet.

Made by Husk & Bone.

FINAL FANTASY XIV © SQUARE ENIX CO., LTD. This is a fan-made plugin, not affiliated with or endorsed by Square Enix.
