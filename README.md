# Ink cartridge

One adjustable ink cartridge for Blender, for the inside of an inkjet printer.

![Two ink cartridges, one turned to show its copper contacts](images/preview.jpg)

- **Complete:** case, lid, label, contacts and print head
- **Any size**
- **A coloured strip** on the label, to tell black from colour
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Ink cartridge.blend`, or append the **Ink cartridge** object to your scene. Select it and change the settings in its **Ink cartridge** modifier.
2. **For a common size,** use the settings under [Common sizes](#common-sizes).
3. Replace the placeholder materials: **Body** and **Film** with [Plastic](https://github.com/StoryUniverseStudio/plastic), **Label** and **Marker** with [Modern paper](https://github.com/StoryUniverseStudio/modern-paper), **Contacts** with [Brass](https://github.com/StoryUniverseStudio/brass), and **Head** with [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel).

It stands on its print head, and the origin is under its middle. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Width | The size |
| Depth | Front to back |
| Height | The size |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Body, Label, Marker, Film, Contacts, Head | The materials |
| Detail | Hero, Standard or Background |

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "ink-cartridge:Hero"
```

| Object | Size | What it is |
|---|---|---|
| Ink cartridge | 34 × 47 × 42 mm | The size in our printer |

Sizes are X × Y × Z.

Names, sizes and origins match at every level, so you can swap one level for another.

## Where the design comes from

It's a common kind from the 2000s. The sizes are estimates, and it doesn't fit a real printer. It's made for our [Printer](https://github.com/StoryUniverseStudio/printer).

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Brass](https://github.com/StoryUniverseStudio/brass), [Modern paper](https://github.com/StoryUniverseStudio/modern-paper), [Plastic](https://github.com/StoryUniverseStudio/plastic) and [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version
