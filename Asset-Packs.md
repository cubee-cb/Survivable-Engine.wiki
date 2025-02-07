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
