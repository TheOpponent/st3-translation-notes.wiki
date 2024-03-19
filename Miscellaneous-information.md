# Game Start Point
Starting a new game from disc 1 loads S0101.SBX and begins gameplay at the subroutine defined at `0x1ed4b`. The flow of the first segment of the game is described by the sequence of subroutines from that point:
```
0x1ed4b|1_01
0x1ed50|1_02
0x1ed55|1_03
0x1ed5a|1_03_2
0x1ed61|_MOVE_1_NIGHT
0x1ed6f|1_04
0x1ed74|1_05
0x1ed79|_SUB_SET_PANEL
0x1ed88|_SUB_EYECATCH
```
Changing the subroutine name at `0x1ed4b` will cause the game to start from that point, followed by the next. Invalid names are ignored.

# Trust Values
Character status is stored in 32-byte regions starting at `8c5ba700`.

Address | Character
--------|----------
`8c5ba700` | Erica
`8c5ba720` | Glycine
`8c5ba740` | Coquelicot
`8c5ba760` | Lobelia
`8c5ba780` | Hanabi
`8c5ba7a0` | Grand-Mère
`8c5ba7c0` | Mell
`8c5ba7e0` | Ci
`8c5ba800` | Sakomizu
`8c5ba820` | Jean

Offset | Description
-------|------
`0x00` | Score, 2-byte signed. Starts at 0.
`0x02` | Mood, 2-byte signed. Starts at 0. 
`0x08` | Character is included in status screen if `01`, not present if any other value.
`0x1e` | Unknown, normally `00`; can be set to `01`.

Changes in score are also applied to mood simultaneously. Mood is set to 0 at the start of each chapter. Mood is normal between `00` and `09`, high at `0a` and greater, and low at any value below zero (`ffff` or lower). Larger values grant larger stat bonuses for combat stages—the largest possible bonus is granted at `1a`. Nominally, the largest possible stat increases from mood is Atk+8, Def+5, Mov+2, but story events can force different limits. Low mood results in no increases in stats.

# SRPG Addresses
A table of pointers located at `8c22c950` contains addresses for each unit. The first pointer is for the player unit. Each region is 1,552 bytes long.

Offset | Description
-------|------
`0x00` | Unit number
`0x02` | Unit type: 00=Player, 01=Enemy, 03=Neutral
`0x04` | Unit model: 01=Ogami allows access to captain commands in pause menu
`0x2c` | Maximum HP, 2 bytes
`0x2e` | Current HP, 2 bytes
`0x34` | Maximum MP, 2 bytes
`0x36` | Current MP, 2 bytes
`0x40` | AP display, 2 bytes. Does not reflect actual AP value.
`0x44` | Maximum AP, 2 bytes. Decreases after taking non-movement actions. Changing this affects unit range.
`0x70` | Attack stat 1
`0x71` | Defense stat 1
`0x72` | Move stat 1
`0x73` | Attack stat 2
`0x74` | Defense stat 2
`0x75` | Move stat 2
`0x76` | Attack stat 3
`0x77` | Defense stat 3
`0x78` | Move stat 3
`0x150` | Unit is guarding
`0x180` | Super attack ready

# Control Codes
In all places where text can be written outside of menu screens, the ASCII character `@` followed by letters can be used to change several properties of the text, up to the end of the string. Menu screens use different text writing routines and have their own set of control codes.

Code | Description
-----|------------
`@c` | Changes text color. See the below table for color codes.
`@fi` | Two numbers separated by a comma will set the indentation. Setting the first number to a negative number will shift the text to the left.
`@fs` | Two numbers separated by a comma will change the horizontal and vertical text size. The default value is `@fs26,26`.
`@fm` | Two numbers separated by a comma will determine how many pixels away the next character will be drawn. The default value is `@fm28,0`. System messages use a single space with these two codes in tandem to create a half-width space to manually align text: `@fs13,26@fm14,0　@fs26,26@fm28,0`
`@li` | Two numbers separated by a comma will offset the string. This is seldom used for half-height vertical offsets. The default value is `@li0,0`.
`@s` | Skip the specified number of characters.
`@t` | Two numbers separated by a comma will override the cursor position. System messages use codes such as `@t3,0` to place menu items in confirmation dialogs.
`@x` | Clears the text box.

## Text Colors
Code | Color
-----|------
0 | Black
1 | Blue
2 | Red
3 | Magenta
4 | Green
5 | Cyan
6 | Yellow
7 | White
8 | Black
9 | Dark Blue
10 | Dark Red
11 | Dark Magenta
12 | Dark Green
13 | Dark Cyan
14 | Dark Yellow
15 | Gray

# Text Box Properties
Memory regions with the header `ATXT` contain information on the current line on screen. These include properties of the text box, updated on each character draw and when a new line of text is started. Freezing the values for character properties will affect subsequent character draws.

Offset | Description
-------|------------
`0x0` | Header `ATXT`. This string is copied from `8c0f24e8`.
`0x10` | Pointer.
`0x18` | Pointer to text characters region.
`0x1c` | Pointer.
`0x20` | Maximum characters per line.
`0x22` | Maximum number of lines.
`0x26` | Horizontal position of current text character being drawn, 0-15.
`0x28` | Vertical position of current text character being drawn, 0-2.
`0x2c` | Horizontal size of character in text box. Default value is `1a`, 26 pixels.
`0x2d` | Vertical size of character in text box. Default value is `1a`, 26 pixels.
`0x2e` | Horizontal width of character in text box. 2-byte signed integer. Default value is `1c`, 28 pixels.
`0x30` | Line height in text box.

The address pointed to at `0x18` in the `ATXT` region contains properties for each character in the string.
Offset | Description
-------|------------
`0x0` | Contents of character in text box.
`0x2` | Horizontal size of character in text box. Default value is `1a`, 26 pixels.
`0x3` | Vertical size of character in text box. Default value is `1a`, 26 pixels.
`0x4` | Horizontal offset of character in text box. 2-byte signed integer. Default value is 0.
`0x6` | Vertical offset of character in text box. 2-byte signed integer. Default value is 0.
`0x8` | Horizontal width of character in text box. 2-byte signed integer. Default value is `1c`, 28 pixels.
`0xa` | Vertical offset for successive characters after character in text box. 2-byte signed integer. Default value is 0.
`0xc` | Color of character in text box. Default is 0, black.
`0xd` | Unknown.