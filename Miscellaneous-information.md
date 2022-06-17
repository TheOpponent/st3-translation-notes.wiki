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
Scores are 2-byte signed integers and begin at 0.

# Control Codes
In all places where text can be written, the ASCII character `@` followed by letters can be used to change several properties of the text, up to the end of the string.

Code | Remarks
-----|--------
`@c` | Changes text color. See the below table for color codes.
`@fi` | Two numbers separated by a comma will set the indentation. Setting the first number to a negative number will shift the text to the left.
`@fs` | Two numbers separated by a comma will change the horizontal and vertical text size. The default value is `@fs26,26`.
`@fm` | Two numbers separated by a comma will determine how many pixels away the next character will be drawn. The default value is `@fs28,0`. System messages use a single space with these two codes in tandem to create a half-width space to manually align text: `@fs13,26@fm14,0　@fs26,26@fm28,0`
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