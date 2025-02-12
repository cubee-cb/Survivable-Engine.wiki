# Font

Fields:
- `textureSheetName`: ID of the texture to used for the font. Glyphs are arranged in a horizontal line according to `glyphOrder`, with a width of `glyphSize`+`glyphGap` for each glyph.
- `glyphOrder`: The order of characters in the font sheet. If you need to support more or less characters for your font, add them here. Remember to escape characters that need it like `\` and `"`
- `glyphGap`: The size of space between letters in the sheet.
- `glyphSize`: The width of character glyphs in the sheet. Used for getting the glyph from the texture sheet as well as monospace mode printing.
- `glyphSizeOverrides`: Different widths for each character. Used for variable-width printing.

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
