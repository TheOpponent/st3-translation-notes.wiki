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
                                                                                             ; Add a mov instruction here to change vertical size
        8c10c75c 14 03           mov.b      r1,@(r0,r3)
        8c10c75e 43 60           mov        r4,r0
        8c10c760 ee 01           mov.l      @(r0,r14),r1
        8c10c762 2e e0           mov        #0x2e,r0
        8c10c764 1c e6           mov        #0x1c,r6                                         ; Text box vertical offset
        8c10c766 65 01           mov.w      r6,@(r0,r1)
        8c10c768 30 e0           mov        #0x30,r0
        8c10c76a 55 01           mov.w      r5,@(r0,r1)
        8c10c76c 43 60           mov        r4,r0
        8c10c76e ee 04           mov.l      @(r0,r14),r4
```
The instruction at `8c10c756 1a e1           mov        #0x1a,r1` will set the character size. Normally, this value is written to the bytes for horizontal and vertical sizes, creating square characters. Adding an instruction before `8c10c75c 14 03           mov.b      r1,@(r0,r3)` will set the vertical character size. Changing only the first value will create half-width text.

```asm
                             define_ATXT                                     XREF[1]:     8c0f258e(j)  
        8c0f25a0 00 e3           mov        #0x0,r3
        8c0f25a2 28 e0           mov        #0x28,r0
        8c0f25a4 35 0e           mov.w      r3,@(r0,r14)
        8c0f25a6 26 e0           mov        #0x26,r0
        8c0f25a8 35 0e           mov.w      r3,@(r0,r14)
        8c0f25aa 24 e0           mov        #0x24,r0
        8c0f25ac 35 0e           mov.w      r3,@(r0,r14)
        8c0f25ae 2a e0           mov        #0x2a,r0
        8c0f25b0 07 e1           mov        #0x7,r1
        8c0f25b2 15 0e           mov.w      r1,@(r0,r14)
        8c0f25b4 2c e0           mov        #0x2c,r0
        8c0f25b6 1a e1           mov        #0x1a,r1                                         Default value for character size
        8c0f25b8 14 0e           mov.b      r1,@(r0,r14)
        8c0f25ba 2d e0           mov        #0x2d,r0
        8c0f25bc 14 0e           mov.b      r1,@(r0,r14)
        8c0f25be 2e e0           mov        #0x2e,r0
        8c0f25c0 1c e1           mov        #0x1c,r1                                         Default value for h.offset
        8c0f25c2 15 0e           mov.w      r1,@(r0,r14)                                     Write #0x1c to h.offset
        8c0f25c4 30 e0           mov        #0x30,r0
        8c0f25c6 35 0e           mov.w      r3,@(r0,r14)
        8c0f25c8 32 e0           mov        #0x32,r0
        8c0f25ca 35 0e           mov.w      r3,@(r0,r14)
        8c0f25cc 34 e0           mov        #0x34,r0
        8c0f25ce 15 0e           mov.w      r1,@(r0,r14)                                     Write #0x1c to v.offset
        8c0f25d0 38 e0           mov        #0x38,r0
        8c0f25d2 35 0e           mov.w      r3,@(r0,r14)
        8c0f25d4 36 e0           mov        #0x36,r0
        8c0f25d6 35 0e           mov.w      r3,@(r0,r14)
        8c0f25d8 3c e0           mov        #0x3c,r0
        8c0f25da 35 0e           mov.w      r3,@(r0,r14)
        8c0f25dc 3a e0           mov        #0x3a,r0
        8c0f25de 35 0e           mov.w      r3,@(r0,r14)
        8c0f25e0 e3 64           mov        r14,ATXT_location
```
These instructions set text properties globally.