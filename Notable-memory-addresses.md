Address | Notes
--------|------
`8c00ecd8` | Pointer to contents of current line. This line is copied to this address before it is drawn to the screen.
`8c00ece8` | Pointer to location of current line in SBX file loaded in memory. This also occurs during voiced lines, even though the text for voiced lines in SBX files is not displayed in the text box, instead being replaced by the equivalent text in the LIP file.
`8c4bf286` | Horizontal position of current text character being drawn, 0-15.
`8c4bf288` | Vertical position of current text character being drawn, 0-2.
`8c4c0154` | Counter for script location. Freezing this address prevents the game from advancing after dismissing the text box. Changing the value changes the next line.
`8c4c9838` | When the current line is voiced, this is set to the index of the voiced line in the LIP file. When the current line is unvoiced, this is set to a memory address, presumably for the text of the line in the SBX file in memory.
`8c4c9914` | Pointer to location of LIP file loaded in memory.
`8c4c9918` | Pointer to data for current voiced line of LIP file.
`8c4c991c` | Pointer to LIP control code currently being executed.
`8c4c9a28` | Pointer to address of current text character to be written to the text box. Can point to SBX or LIP data.
`8c5ba700` | Erica score. Trust scores are 2-byte signed integers.
`8c5ba702` | Erica score (duplicate?).
`8c5ba720` | Glycine score.
`8c5ba722` | Glycine score (duplicate?).

# Text Character Addresses
## Dialogue
Each successive character is found `0xE` addresses after the previous character.
Address | Notes
--------|------
`8c4bee40` | Contents of first character in text box.
`8c4bee42` | Horizontal size of first character in text box. Default value is `0x1A`, 26 pixels.
`8c4bee43` | Vertical size of first character in text box. Default value is `0x1A`, 26 pixels.
`8c4bee44` | Horizontal offset of first character in text box. 2-byte signed integer. Default value is 0.
`8c4bee46` | Vertical offset of first character in text box. 2-byte signed integer. Default value is 0.
`8c4bee48` | Horizontal width of first character in text box. 2-byte signed integer. Default value is `0x1C`, 28 pixels.
`8c4bee4a` | Vertical offset for successive characters after first character in text box. 2-byte signed integer. Default value is 0.
`8c4bee4c` | Color of first character in text box. Default is 0, black.
`8c4bee4d` | Unknown.

## One Long Day Messages
Messages in these text boxes begin at `8c4bf620` and have the same properties above.