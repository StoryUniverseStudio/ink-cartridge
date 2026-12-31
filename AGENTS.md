# Ink cartridge: notes for AI agents

One adjustable ink cartridge for Blender, for the inside of an inkjet printer. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Ink cartridge.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Ink cartridge.blend", link=False) as (src, dst):
    dst.objects = ["Ink cartridge"]
ink_cartridge = dst.objects[0]
bpy.context.scene.collection.objects.link(ink_cartridge)

modifier = ink_cartridge.modifiers["Ink cartridge"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Width"]).value = 0.03
ink_cartridge.update_tag()
```

## What to rely on

- **Origin:** under the middle, at the print head. The contacts face +Y, towards the back of the printer.
- **Material slots:** `Body`, `Label`, `Marker`, `Film`, `Contacts`, `Head`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **The label is blank.** Nothing is printed on it.

## Change it

The script is `ink-cartridge/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render it from the front, the back and below, at all three detail levels.
