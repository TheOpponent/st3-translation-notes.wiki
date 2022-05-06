Font data is contained in SKFONT.CG. This is a raw bitmap file with no header or footer. Each character is a 13 x 13 tile, with each tile being a 16-bit grayscale image with no alpha channel—`0000` is transparent and `FFFF` is white.

The only tile viewer program capable of viewing tiles at such an arbitrary size (rather than a multiple of 8) is [CrystalTile2](https://www.romhacking.net/utilities/818/). 

After opening SKFONT.CG, set the width and height fields in the Tile Property dialog to 13, and the tile format to 16-bit RGBa. The default palette in the Tile Viewer is arbitrary (the data itself has no color information). In-game, opacity is displayed in black. Bytes are big-endian, unlike most other data in the game. Each tile is comprised of 338 (`0x152`) bytes.

Press Ctrl+G after selecting a tile to see its location in the Offset field, then Enter to make it the first tile in the viewer. Raw data can then be seen by switching to the Hex Editor view (F6). If the file is updated in an external program while open in CrystalTile2, a prompt will appear to refresh the file.

## Notable Locations
Location | Contents
---------|---------
`0xC216` | Numbers 0-9
`0xCF4A` | Upper-case letters A-Z
`0xF19E` | Lower-case letters a-z
`0x548` | Period .
`0x3F6` | Comma ,
`0x7EC` | Colon : 
`0x93E` | Semicolon ;
`0xA90` | Question mark ?
`0xBE2` | Exclamation point !
`0x6306` | Single quotation mark '
`0x6458` | Double quotation mark "
`0x264A` | Dash -
`0x8D46` | ?!
`0x8E98` | !!


