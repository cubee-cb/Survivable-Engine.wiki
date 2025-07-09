Asset Packs are used to load content into the engine.
This includes everything from adding items and mobs, to texture swaps, to entire games.

They follow a fairly simple structure:
```
assetPack/
- pack.json
- game.json
- character/
  - json/
  - lua/
  - sfx/
  - spr/
- common/
- dimension/
- font/
- ground/
- item/
- mob/
- worldgen/
```

### Categories

Each subfolder under the assetPack's folder is loaded by Warehouse (the engine's content manager) as a `category`, with the following categories allowed at time of writing:
```
common, character, ground, tile, dimension, biome, item, mob, worldgen, font, ui
```

### Asset types

Assets are accessible from all categories by referring to the id format `pack.category.item_id`, such as using `casey_time.item.casey` as the item drop of a tile.

Under each `category` folder, Warehouse uses the following subfolder names for each type:
```
spr, sfx, music, lua, json
```

### pack.json

`pack.json` provides details about the assetPack, in the following format:
```
{
  "internalName": "internal mod name / translation key",
  "nameSpace": "test_mod",
  "revision": 1,

  "authors": [
    "author1"
  ],

  "tags": [
    "tag1"
  ]
}
```
Currently only `nameSpace` is used.

### game.json

`game.json` is only required when creating game-type asset packs, and provides some more information about the game itself.

Only one game can be loaded at a time. The engine will load the first one it finds and ignore any others included in later packs. The content from these other game packs will still be loaded, however, so you could for example add all of Everlost Isle's content to a completely unrelated game given there have been no breaking changes to the engine, and vice versa.

```
{
  // properties
  "tags": [
    "testgame"
  ],

  "hudLayout": "@ui.hud",
  "inventoryLayout": "@ui.inventory",
  
  "startingDimension": "@dimension.testmap",

  "startingPlayer": "@character.test",

  "startingInventory": [
    "@item.mountain_sign"
  ],

  "startingMobs": [
    "@mob.chaser"
  ]
}
```
A lot of the fields are temporary and only implemented for testing at the moment. (e.g. `startingMobs`, which spawns the listed mobs at `(0, 0)`)

Some other things that maybe should be here:
- Setting the game's tickrate.
- Save data name. (like save things under `everlost-isle` instead of the engine default folder so as not to conflict with other game packs' save files)

### Special ID characters (`*`, `@`)

You may have noticed the `@` symbols in the `game.json`. These are replaced with the assetPack's `nameSpace`, provided by its `pack.json`.
In the event you need to change your mod's namespace, using `@item.dirt` instead of `dirtmod.item.dirt` means you can do so without having to go through and update all of your `json` and `lua` files.

In addition, you can use `*.item.glue_stick` to use the item `glue_stick` from ANY loaded mod, though if multiple exist the item chosen may change unexpectedly since it only uses the first found match at the moment. For example, if you have an item using texture `*.item.stick`, then `industry.item.stick` and `campfire_food.item.stick` *should* both be valid, but whichever ID is found first will be the one used for the item.
