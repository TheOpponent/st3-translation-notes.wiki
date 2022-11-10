The file ADVDATA/EYECATCH/EYECATCH.BIN contains strings that appear in the Team Status screen. It is loaded into memory at `8c6386c0`, as defined in 1ST_READ.BIN at `0x2174e0`.

Each string is prepended with a sequence of control codes. A table of pointers precede these strings.

Location | Address | Remarks
---------|---------|--------
`0x10cb0`|`8c649370`|Special attack listings. Original text is: <br /><br />`@x@c1@li0,3@fs26,26@fm14,0@lm0,35@fi6,0　@fm28,0　　必殺攻撃`<br />`狼虎滅却　`<br /><br /> followed by a table of pointers for the next string. The line break represents byte `0A`. See below for a table of these pointers.
`0x11207`|`8c6498c7`|"やる気なし…"
`0x11242`|`8c649902`|"やる気十分！"
`0x1127d`|`8c64993d`|"やる気　まぁまぁ" (two-part line with differing control codes)
`0x11318`|`8c6499d8`|Strategy type
`0x11613`|`8c649aff`|Captain rank
`0x116b0`|`8c649d71`|Special attack names, 4 characters each
`0x11787`|`8c649e47`|Atk/Def/Mov stats

## String pointers
Location | Pointer | Reference | String
---------|---------|-----------|-------
`0xb644`|`7093648c`|`0x10cb0`|`@x@c0@li0,3@fs26,26@fm14,0@lm0,35@fi6,0　@fm28,0　　必殺攻撃`<br />`狼虎滅却　`
`0x10c58`|`c798648c`|`0x11207`|`@x@li0,0@c0@fs21,21@fm23,0@fi0,0@lm0,22@li1,11やる気なし…`
`0x10c5c`|`0299648c`|`0x11242`|`@x@li0,0@c0@fs21,21@fm23,0@fi0,0@lm0,22@li1,11やる気十分！`
`0x10c60`|`3d99648c`|`0x1127d`|`@x@li1,0@c0@fs21,21@fm23,0@fi10,0@lm0,22やる気@li1,0@c0@fs21,21@fm23,0@fi10,0@lm0,22`<br />`　まぁまぁ`
`0x10c64`|`9d99648c`|`0x112dd`|`@x@li0,0@c0@fs21,21@fm23,0@fi0,0@lm0,22@li1,11エラーぴょん`
`0x10c68`|`d899648c`|`0x11318`|`@x@li0,-5@c0@fs22,22@fm24,0@fi0,0@lm0,24　　タイプ：通常型`
`0x10c6c`|`139a648c`|`0x11353`|`@x@li0,-5@c0@fs22,22@fm24,0@fi0,0@lm0,24　　タイプ：攻撃型`
`0x10c70`|`4e9a648c`|`0x1138e`|`@x@li0,-5@c0@fs22,22@fm24,0@fi0,0@lm0,24　　タイプ：防御型`
`0x10c74`|`899a648c`|`0x113c9`|`@x@li0,-5@c0@fs22,22@fm24,0@fi0,0@lm0,24　　タイプ：究極型`
`0x10c78`|`c49a648c`|`0x11404`|`@x@li0,-5@c0@fs22,22@fm24,0@fi0,0@lm0,24　　エラーだぴょん`
`0x10c80`|`ff9a648c`|`0x1143f`|`@x@li0,10@c0@fs21,23@fm23,0@fi11,0@lm0,28新入り隊長`
`0x10c84`|`339b648c`|`0x11473`|`@x@li0,10@c0@fs21,23@fm23,0@fi1,0@lm0,28ハリキリ隊長`
`0x10c88`|`689b648c`|`0x114a8`|`@x@li0,10@c0@fs21,23@fm23,0@fi1,0@lm0,28　中堅隊長`
`0x10c8c`|`9b9b648c`|`0x114db`|`@x@li0,10@c0@fs21,23@fm23,0@fi1,0@lm0,28ベテラン隊長`
`0x10c90`|`d09b648c`|`0x11510`|`@x@li0,10@c0@fs21,23@fm23,0@fi1,0@lm0,28パワフル隊長`
`0x10c94`|`059c648c`|`0x11545`|`@x@li0,10@c0@fs21,23@fm23,0@fi1,0@lm0,28　熱血隊長`
`0x10c98`|`389c648c`|`0x11578`|`@x@li0,10@c0@fs21,23@fm23,0@fi1,0@lm0,28　闘魂隊長`
`0x10c9c`|`6b9c648c`|`0x115ab`|`@x@li0,10@c0@fs21,23@fm23,0@fi1,0@lm0,28しっかり隊長`
`0x10ca0`|`a09c648c`|`0x115e0`|`@x@li0,10@c0@fs21,23@fm23,0@fi1,0@lm0,28　堅実隊長`
`0x10ca4`|`d39c648c`|`0x11613`|`@x@li0,10@c0@fs21,23@fm23,0@fi1,0@lm0,28　鉄壁隊長`
`0x10ca8`|`069d648c`|`0x11646`|`@x@li0,10@c0@fs21,23@fm23,0@fi1,0@lm0,28黒髪の貴公子`
`0x10cac`|`3b9d648c`|`0x1167b`|`@x@li0,10@c0@fs21,23@fm23,0@fi1,0@lm0,28エラーぴょん`
`0x10cf8`|`709d648c`|`0x116b0`|`刀光剣影`
`0x10cfc`|`799d648c`|`0x116b9`|`疾風迅雷`
`0x10d00`|`829d648c`|`0x116c2`|`金∀無欠`
`0x10d04`|`8b9d648c`|`0x116cb`|`紫電一閃`
`0x10d08`|`949d648c`|`0x116d4`|`古今無双`
`0x10d0c`|`9d9d648c`|`0x116dd`|`金城鉄壁`
`0x10d10`|`a69d648c`|`0x116e6`|`震天動地`
`0x10d14`|`af9d648c`|`0x116ef`|`エラー。`