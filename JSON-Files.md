# Font

Describes the properties of a Font. Includes information such as the texture, which characters are in the font, and the sizes of character glyphs.

Fields:
- `textureSheetName`: ID of the texture to used for the font. Glyphs are arranged in a horizontal line according to `glyphOrder`, with a width of `glyphSize`+`glyphGap` for each glyph.
- `glyphOrder`: The order of characters in the font sheet. If you need to support more or less characters for your font, add them here. Remember to escape characters that need it like `\` and `"`
- `glyphGap`: The size of space between letters in the sheet.
- `glyphSize`: The width of character glyphs in the sheet. Used for getting the glyph from the texture sheet as well as monospace mode printing.
- `glyphSizeOverrides`: Different widths for each character. Used for variable-width printing.

Example: Everscript Small (Angular)
```
{
  "textureSheetName": "@font.everscript_small_angular",

  "glyphOrder": " abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ1234567890():;<>.,\"'!?[]-$*_+=&#^\\|{}@`~%/",

  "glyphGap": 1,
  "glyphSize": 4,
  "glyphSizeOverrides": {
    " ": 2,
    "f": 3,
    "i": 3,
    "j": 2,
    "l": 3,
    "t": 3,
    "I": 3,
    "T": 3,
    "1": 3,
    "(": 2,
    ")": 2,
    ":": 1,
    ";": 1,
    "<": 3,
    ">": 3,
    ".": 1,
    ",": 1,
    "\"": 3,
    "'": 1,
    "!": 1,
    "?": 3,
    "[": 2,
    "]": 2,
    "+": 3,
    "=": 3,
    "#": 3,
    "^": 3,
    "\\": 3,
    "{": 3,
    "}": 3,
    "`": 3,
    "%": 3,
    "/": 3
  }
}
```

### Entity and subsidiaries

Contains information for creating entities, such as the player and mobs.

Fields:
- `texture`: ID of the texture sheet to use for this mob.
- `shadow`: ID of the texture to use as a shadow.
- `tags`: A list of strings to categorise the mob, such as `"enemy"` or `"flammable"` for example.
- `sounds`: ! Likely unnecessary holdover from early Warehouse. List of sound files to load.
- `hitbox`: The width and height of this mob's collision box. idk where the 3rd vertical axis is controlled off the top of my head.
- `rotationType`: Style of rotation the mob's sprites support. One of `None`, `TwoWay`, `Cardinal`, `Diagonal`, `EightWay`.
- `spriteDimensions`: Size of each sprite on the spritesheet, and how many pixels from the bottom the sprite's feet/centre is visually.
- `animationLayout`: Unused. Maybe will be removed. Was for setting up animations. `maybe i'll just let people set the sprite directly from lua...`
- `maxHealth`: Maximum health this mob can have.
- `regenerationPerSecond`: How much health this mob regenerates every second. `idk if this works. maybe will be removed in favour of lua`
- `invulnerabilitySeconds`: How many seconds this mob is invulnerable for by default after taking damage, etc.
- `affectedByGravity`: Whether this mob falls when in the air.
- `movementSpeedWalk` and `movementSpeedRun`: Unused. `probably will be removed in favour of letting people hardcode it in lua like they will anyway even though variables exist there too.`
- `inventorySize`: Size of this mob's inventory.

Example: Chaser Ghost
```
{
  // properties
  "texture": "@mob.chaser",
  "shadow": "@common.small_shadow",
  "tags": [
    "enemy"
  ],
  "sounds": [
  ],
  "hitbox": {"width": 10, "height": 8},

  "rotationType": "Cardinal",
  "spriteDimensions": {"width": 16, "height": 16, "feetOffsetY": 3},
  "animationLayout": [
    "-"
  ],

  // stats
  "maxHealth": 10,
  "inventorySize": 0,

  // lua
  "lua": "@mob.chaser",

  // eof
  "": ""
}
```

As you can probably tell by which I wanna remove, I made a hard pivot to Lua scripting shortly after giving the Json-loading system some properties that could be read in for C# mob AIs.
Only issue I can see is that Lua is just kinda hard to debug when run through MoonSharp, and a loss in performance with the interpreter's overhead.


### Template

AAAABBBBOOOOUUUUTTTT. 

Fields:
- `AAAA`: AAAA.

```
place.json // here
```