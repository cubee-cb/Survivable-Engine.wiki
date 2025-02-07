Asset Packs are used to load content into the engine.
This includes everything from mobs adding items and mobs, to texture swaps, to entire games.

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

Each subfolder under the assetPack's folder is loaded by Warehouse (the engine's content manager) as a `category`, with the following categories allowed at time of writing:
```
common, character, ground, tile, dimension, biome, item, mob, worldgen, font, ui
```

Assets are accessible from all categories by referring to the id format `pack.category.item_id`, such as using `casey_time.item.casey` as the item drop of a tile.

Under each `category` folder, Warehouse uses the following subfolder names for each type:
```
spr, sfx, music, lua, json
```

`pack.json` provides details about the assetPack, in the following format:
```
{
  "internalName": "internal mod name",
  "nameSpace": "test_mod",
  "revision": 1,

  "tags": [
    "tag1"
  ]
}
```
Currently only `nameSpace` is used.

`game.json` is only required when creating game-type asset packs, and provides some more information about the game itself.
```
{
  // properties
  "tags": [
    "testgame"
  ],
  
  "startingDimension": "*.dimension.testmap",

  "startingPlayer": "*.character.test",

  "startingInventory": [
    "*.item.mountain_sign"
  ],

  "startingMobs": [
    "*.mob.chaser"
  ]
}
```
A lot of the fields are temporary (e.g. `startingMobs`, which spawns mobs at `(0, 0)`) and only implemented for testing at the moment.

You may notice the wildcard `*`. These are replaced with the `nameSpace` provided by the assetPack's `pack.json`, so that in the event you need to change your mod's namespace, you can do so without having to go through and update all of your `json` files. It may be replaced with a different symbol in the future, as I'd like to keep `*` for its proper wildcard meaning (`*.item.wood` == `item.wood` from ANY pack), but for now it uses the `*` for lack of a better idea at this time.