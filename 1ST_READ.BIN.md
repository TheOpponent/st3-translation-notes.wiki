These hacks to the main executable will facilitate script editing.

Offset | Memory Location | Original Value | Remarks
-------|-----------------|-------|--------
`0xe25b6`|`8c0f25b6`|`1a e1`|Writes `0x1A` to R1. This value sets the character size. This is written by `8c0f25b8` and `8c0f25bc` to the `ATXT` region, allowing for square characters only.
`0xe25c0`|`8c0f25c0`|`1c e1`|Writes `0x1C` to R1. This value sets the character offset. This is written by `8c0f25c2` and `8c0f25ce` to the `ATXT` region, allowing for square characters only.
`0xfc656`|`8c10c656`|`04 e6`|Writes `0x4` to R6. This value sets the number of lines in the text box.
`0xfc658`|`8c10c658`|`10 e5`|Writes `0x10` to R5. This value sets the number of characters per line in the text box. Changing this and the value above will change the amount of memory allocated for the text box, as well as the number of characters before a line break is forced.
`0x21d574`-`0x21d8e7`|`8c22d574`-`8c22d8e7`||Strings for Koubu Knuckle.
`0x21fce5`-`0x223d08`|`8c22fce5`-`8c233d08`||Strings for various system messages.

## Changing Dialogue Box Text Properties
This routine sets properties for text in dialogue boxes.
```asm
        8c10c754 2c e0           mov        #0x2c,r0
        8c10c756 1a e1           mov        #0x1a,r1                                         ; Text character size
        8c10c758 14 03           mov.b      r1,@(r0,r3)
        8c10c75a 2d e0           mov        #0x2d,r0
                                                                                             ; Add a mov instruction to r1 here to change vertical size
        8c10c75c 14 03           mov.b      r1,@(r0,r3)
        8c10c75e 43 60           mov        r4,r0
        8c10c760 ee 01           mov.l      @(r0,r14),r1
        8c10c762 2e e0           mov        #0x2e,r0
        8c10c764 1c e6           mov        #0x1c,r6                                         ; Text box horizontal offset
        8c10c766 65 01           mov.w      r6,@(r0,r1)
        8c10c768 30 e0           mov        #0x30,r0
                                                                                             ; Add a mov instruction to r6 here to change line height
        8c10c76a 55 01           mov.w      r5,@(r0,r1)
        8c10c76c 43 60           mov        r4,r0
        8c10c76e ee 04           mov.l      @(r0,r14),r4
```
This routine will write a value to R1 and copy it to the bytes for horizontal and vertical sizes, creating square characters. Adding an instruction to write to R1 before `8c10c75c 14 03           mov.b      r1,@(r0,r3)` will set the vertical character size. Changing only the first value will create half-width text.

In the same vein, R6 contains the horizontal offset before subsequent characters, which is also used as the line height. To change only the horizontal offset, R6 must be redefined before the upcoming jump at `8c10c770` to `8c0f2da8`.