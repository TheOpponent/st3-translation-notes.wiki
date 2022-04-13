# Executable Sizes
Disc | File | Size
-----|------|-----
1|1ST_READ.BIN|`0x239d0c` - 2268428 bytes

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

# Text Colors
Code | Color
-----|------
00 | Black
01 | Blue
02 | Red
03 | Magenta
04 | Green
05 | Cyan
06 | Yellow
07 | White
08 | Black
09 | Dark Blue
10 | Dark Red
11 | Dark Magenta
12 | Dark Green
13 | Dark Cyan
14 | Dark Yellow
15 | Gray