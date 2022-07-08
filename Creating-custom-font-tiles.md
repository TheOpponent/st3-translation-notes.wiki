SKFONT.CG is a raw bitmap containing all characters used by the game, and many more which are not used. These tiles can be replaced by creating new graphics and converting it into the unique 4bpp format used by the game.

See the [documentation on SKFONT.CG](https://github.com/TheOpponent/st3-translation-notes/wiki/SKFONT.CG#notable-locations) for tile locations that should be replaced for translations, and the [current translation changes](https://github.com/TheOpponent/st3-translation-notes/wiki/Current-translation-changes) for tiles that have been changed for the English translation.

## Requirements
- [CrystalTile2](https://www.romhacking.net/utilities/818/)
- convert_png_tiles.py in this repository
  - Dependencies: [NumPy](https://pypi.org/project/numpy/), [Pillow](https://python-pillow.org)
- Graphic editor
- Ghidra
- *Optional*: Hex editor
---

### Creating new tiles
1. In a graphic editor, create a new image with a height of 26 pixels and width of 26 pixels for each tile. Each tile in this strip will replace consecutive tiles.
2. Fill the background with black, and set the palette to these 16 colors:
```
000000 101010 202020 303030 404040 505050 606060 707070 808080 909090 A0A0A0 B0B0B0 C0C0C0 D0D0D0 E0E0E0 F0F0F0
```
3. Create the new tiles.
    - In the English translation, only the first 9 columns from the left are used, with the remaining 17 pixels left blank. The hack uses an offset of 11 pixels per tile, leaving 2 pixels between each character. The game uses a monospace font, so this should be taken into account when writing text.
4. Save the image as a RGB-color PNG image. Though the final image is grayscale, saving the image as grayscale will result in palette changes that will prevent proper conversion to 4bpp.
5. Run **convert_png_tiles.py** with the PNG image as the first argument. Copy the output binary to the clipboard.

### Replacing tiles

1. Open **SKFONT.CG** in **CrystalTile2**. The file type filter will need to be changed to **All files (\*.\*)** to find SKFONT.CG.
2. Open the tile viewer tab (F5) and set the following properties:
    - Width: **26**
    - Height: **13**
    - Tile form: **GBA 8bpp**
        - GBA 8bpp is the mode that renders the tiles most clearly, though it is incorrect.
3. Identify the tile to change, then press **Ctrl-G** to update the Offset field to that of the selected tile. Press **Enter** to change the tile viewer window to focus on the selected tile, and note the address in the Offset field.
4. Open SKFONT.CG in **Ghidra**. Press **Ctrl-Home** to go to the top of the file, then press **G** to open the Go To prompt. Enter `+` followed by the offset, e.g. `+C216`. Alternatively, add the offset to the base address `8ccd7ec0` and navigate to that address.
5. Open the Bytes window (find it in the **Window** menu if it's not already open). Click the pencil button at the top to enable editing, then with the correct byte highlighted, paste the bytes from convert_png_tiles.py. Accept the confirmation from Ghidra.
6. Export the edited file using **File > Export Program...** or pressing **O**. Change the format to **Binary** and save into the location of your working disc image files.
7. Ghidra will always save files with a .BIN extension, i.e. SKFONT.CG.BIN. This will need to be removed manually. Open the directory where the program was exported, then delete the original SKFONT.CG and rename SKFONT.CG.BIN.
8. After SKFONT.CG is replaced, CrystalTile2 will prompt to reload the file. Do so and confirm that the replacement was done correctly, then rebuild the disc image.

For faster testing, you can use a hex editor instead of Ghidra to perform the byte replacement. However, because Ghidra is used for writing new code as well as tiles, the new bytes will need to be copied to the Ghidra project as well.
