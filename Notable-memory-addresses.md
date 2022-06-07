Address | Notes
--------|------
`8c00ecd8` | Pointer to contents of current line. This line is copied to this address before it is drawn to the screen.
`8c00ece8` | Pointer to location of current line in SBX file loaded in memory. This also occurs during voiced lines, even though the text for voiced lines in SBX files is not displayed in the text box, instead being replaced by the equivalent text in the LIP file.
`8c00edac` | Pointer to `UMES` region.
`8c4c0154` | Counter for script location. Freezing this address prevents the game from advancing after dismissing the text box. Changing the value changes the next line.
`8c4c9838` | When the current line is voiced, this is set to the index of the voiced line in the LIP file. When the current line is unvoiced, this is set to a memory address, presumably for the text of the line in the SBX file in memory.
`8c4c9914` | Pointer to location of LIP file loaded in memory.
`8c4c9918` | Pointer to data for current voiced line of LIP file.
`8c4c991c` | Pointer to LIP control code currently being executed.
`8c4c9a28` | Pointer to address of current text character to be written to the text box. Can point to SBX or LIP data.
`8c5ba700` | Erica score. Trust scores are 2-byte signed integers.
`8c5ba702` | Erica score duplicate. This value determines mood.
`8c5ba720` | Glycine score.
`8c5ba722` | Glycine score duplicate. This value determines mood.

# Text Box Properties
In the region of `8c4bf200`, the header `ATXT` is written. Relative to this address are properties of the text box, updated on each character draw and when a new line of text is started. Freezing the values for character properties will affect subsequent character draws.
Offset | Notes
-------|------
`00` | Header `ATXT`. This string is copied from `8c0f24e8`.
`10` | Pointer.
`18` | Pointer to text characters region.
`1C` | Pointer.
`20` | Maximum characters per line.
`22` | Maximum number of lines.
`26` | Horizontal position of current text character being drawn, 0-15.
`28` | Vertical position of current text character being drawn, 0-2.
`2C` | Horizontal size of character in text box. Default value is `0x1A`, 26 pixels.
`2D` | Vertical size of character in text box. Default value is `0x1A`, 26 pixels.
`2E` | Horizontal width of character in text box. 2-byte signed integer. Default value is `0x1C`, 28 pixels.
`30` | Line height in text box.

# Text Character Addresses
## Dialogue
Text characters are defined at `8c4bee00` or `8c4bee40` when the game begins. Each successive character is found `0xE` addresses after the previous character.
Byte | Notes
--------|------
`0` | Contents of character in text box.
`2` | Horizontal size of character in text box. Default value is `0x1A`, 26 pixels.
`3` | Vertical size of character in text box. Default value is `0x1A`, 26 pixels.
`4` | Horizontal offset of character in text box. 2-byte signed integer. Default value is 0.
`6` | Vertical offset of character in text box. 2-byte signed integer. Default value is 0.
`8` | Horizontal width of character in text box. 2-byte signed integer. Default value is `0x1C`, 28 pixels.
`A` | Vertical offset for successive characters after character in text box. 2-byte signed integer. Default value is 0.
`C` | Color of character in text box. Default is 0, black.
`D` | Unknown.

## One Long Day Messages
Messages in these text boxes begin at `8c4bf620` and have the same properties above.