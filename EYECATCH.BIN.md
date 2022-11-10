The file ADVDATA/EYECATCH/EYECATCH.BIN contains strings that appear in the Team Status screen. It is loaded into memory at `8c6386c0`, as defined in 1ST_READ.BIN at `0x2174e0`.

Each string is prepended with a sequence of control codes. A table of pointers precede these strings.

Location | Address | Remarks
---------|---------|--------
`0x10cb0`|`8c649370`|Special attack listings. Original text is: `@x@c1@li0,3@fs26,26@fm14,0@lm0,35@fi6,0　@fm28,0　　必殺攻撃\n狼虎滅却　` followed by a table of pointers for the next string. The line break represents byte `0A`. See below for a table of these pointers.
`0x11207`|`8c6498c7`|"やる気なし…"
`0x11242`|`8c649902`|"やる気十分！"
`0x1127d`|`8c64993d`|"やる気　まぁまぁ" (two-part line with differing control codes)
`0x11318`|`8c6499d8`|Strategy type
`0x11613`|`8c649aff`|Captain rank
`0x116b0`|`8c649d71`|Special attack names, 4 characters each
`0x11787`|`8c649e47`|Atk/Def/Mov stats

## Special attack name pointers
Location | Pointer | Reference | String
---------|---------|-----------|-------
`0x10cf8`|`709d648c`|`0x116b0`| 搭光剣影
`0x10cfc`|`799d648c`|`0x116b9`| 疾風迅雷
`0x10d00`|`829d648c`|`0x116c2`| 金∀無欠
`0x10d04`|`8b9d648c`|`0x116cb`| 紫電一閃
`0x10d08`|`949d648c`|`0x116d4`| 古今無双 
`0x10d0c`|`9d9d648c`|`0x116dd`| 金城鉄壁
`0x10d10`|`a69d648c`|`0x116e6`| 震天動地
`0x10d14`|`af9d648c`|`0x116ef`| エラー。