These hacks to the main executable will facilitate script editing.

Offset | Memory Location | Original Value | Remarks
-------|-----------------|-------|--------
`0xfc656`|`8c10c656`|`04 e6`|Writes `0x4` to R6. This value sets the number of lines in the text box.
`0xfc658`|`8c10c658`|`10 e5`|Writes `0x10` to R5. This value sets the number of characters per line in the text box. Changing this and the value above will change the amount of memory allocated for the text box, as well as the number of characters before a line break is forced.