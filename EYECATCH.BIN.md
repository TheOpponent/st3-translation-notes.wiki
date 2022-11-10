The file ADVDATA/EYECATCH/EYECATCH.BIN contains strings that appear in the Team Status screen. It is loaded into memory at `8c6386c0`, as defined in 1ST_READ.BIN at `0x2174e0`.

Each string is prepended with a sequence of control codes. A table of pointers precede these strings.

Location | Address | Remarks
---------|---------|--------
`0x10cb0`|`8c649370`|Special attack listings. Original text is: `@x@c1@li0,3@fs26,26@fm14,0@lm0,35@fi6,0　@fm28,0　　必殺攻撃\n狼虎滅却　` followed by one of several strings starting at `0x116b0` `8c649d71`.
`0x11207`|`8c6498c7`|"やる気なし…"
`0x11242`|`8c649902`|"やる気十分！"
`0x1127d`|`8c64993d`|"やる気　まぁまぁ" (two-part line with differing control codes)
`0x11318`|`8c6499d8`|Strategy type
`0x11613`|`8c649aff`|Captain rank
`0x116b0`|`8c649d71`|Special attack names, 4 characters each
`0x11787`|`8c649e47`|Atk/Def/Mov stats