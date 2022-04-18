These hacks to the main executable will facilitate script editing.

Offset | Memory Location | Original Value | Remarks
-------|-----------------|-------|--------
`0xe25b6`|`8c0f25b6`|`1a e1`|Writes `0x1A` to R1. This value sets the character size. This is written by `8c0f25b8` and `8c0f25bc` to the `ATXT` region, allowing for square characters only.
`0xe25c0`|`8c0f25c0`|`1c e1`|Writes `0x1C` to R1. This value sets the character offset. This is written by `8c0f25c2` and `8c0f25ce` to the `ATXT` region, allowing for square characters only.
`0xfc656`|`8c10c656`|`04 e6`|Writes `0x4` to R6. This value sets the number of lines in the text box.
`0xfc658`|`8c10c658`|`10 e5`|Writes `0x10` to R5. This value sets the number of characters per line in the text box. Changing this and the value above will change the amount of memory allocated for the text box, as well as the number of characters before a line break is forced.
`0x21d574`-`0x21d8e7`|`8c22d574`-`8c22d8e7`||Strings for Koubu Knuckle.
`0x21fce5`-`0x223d08`|`8c22fce5`-`8c233d08`||Strings for various system messages.
