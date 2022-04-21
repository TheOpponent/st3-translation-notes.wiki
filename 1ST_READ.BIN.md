These hacks to the main executable will facilitate script editing.

Offset | Memory Location | Original Value | Remarks
-------|-----------------|-------|--------
`0xaba66`-`0xadf0b`|`8c0bba66`-`8c0bdf0b`|`00`|Blank area 9,382 bytes long.
`0xae0f4`-`0xafd67`|`8c0be0f4`-`8c0bfd67`|`00`|Blank area 7,284 bytes long.
`0xb00f4`-`0xb1baf`|`8c0c00f4`-`8c0c1baf`|`00`|Blank area 6,884 bytes long.
`0xe25b6`|`8c0f25b6`|`1a e1`|Writes `0x1A` to R1. This value sets the character size. This is written by `8c0f25b8` and `8c0f25bc` to the `ATXT` region, allowing for square characters only.
`0xe25c0`|`8c0f25c0`|`1c e1`|Writes `0x1C` to R1. This value sets the character offset. This is written by `8c0f25c2` and `8c0f25ce` to the `ATXT` region, allowing for square characters only.
`0xfc656`|`8c10c656`|`04 e6`|Writes `0x4` to R6. This value sets the number of lines in the text box.
`0xfc658`|`8c10c658`|`10 e5`|Writes `0x10` to R5. This value sets the number of characters per line in the text box. Changing this and the value above will change the amount of memory allocated for the text box, as well as the number of characters before a line break is forced.
`0x204c60`-`0x2052bf`|`8c214c60`-`8c2152bf`|`00`|Blank area 1,632 bytes long.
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

This hack consists of a jump from `8c10c754` to a subroutine that makes extra register writes before the instructions that write text box properties to memory.
Address | Default value | Remarks
--------|---------------|--------
`8c0bba6c`|`0x1A`|Character horizontal size
`8c0bba72`|`0x1A`|Character vertical size
`8c0bba7c`|`0x1C`|Character horizontal offset
`8c0bba82`|`0x1C`|Line height
```asm
        8c10c754 01 d0           mov.l      ->set_text_props_sub,r0                          = 8c0bba6a
        8c10c756 2b 40           jmp        @r0                                              Text character size
        8c10c758 09 00           nop
        8c10c75a 00              ??         00h
        8c10c75b 00              ??         00h
                             PTR_set_text_props_sub_8c10c75c                 XREF[1]:     8c10c754(R)  
        8c10c75c 6a ba 0b 8c     addr       set_text_props_sub

        ...

                             set_text_props_sub                              XREF[1]:     8c10c75c(*)  
        8c0bba6a 2c e0           mov        #0x2c,r0
        8c0bba6c 0e e1           mov        #0xe,r1                                          Set character h.size
        8c0bba6e 14 03           mov.b      r1,@(r0,r3)
        8c0bba70 2d e0           mov        #0x2d,r0
        8c0bba72 1a e1           mov        #0x1a,r1                                         Set character v.size
        8c0bba74 14 03           mov.b      r1,@(r0,r3)
        8c0bba76 43 60           mov        r4,r0
        8c0bba78 ee 01           mov.l      @(r0,r14),r1
        8c0bba7a 2e e0           mov        #0x2e,r0
        8c0bba7c 0f e6           mov        #0xf,r6                                          Set character h.offset
        8c0bba7e 65 01           mov.w      r6,@(r0,r1)
        8c0bba80 30 e0           mov        #0x30,r0
        8c0bba82 1c e6           mov        #0x1c,r6                                         Override r6 with hardcoded v.off
        8c0bba84 55 01           mov.w      r5,@(r0,r1)
        8c0bba86 43 60           mov        r4,r0
        8c0bba88 ee 04           mov.l      @(r0,r14),r4
        8c0bba8a 01 d0           mov.l      PTR_LAB_8c0bba90,r0                              = 8c10c770
        8c0bba8c 2b 40           jmp        @r0=>LAB_8c10c770                                Return to set_test_props
        8c0bba8e 09 00           _nop
                             PTR_LAB_8c0bba90                                XREF[1]:     8c0bba8a(R)  
        8c0bba90 70 c7 10 8c     addr       LAB_8c10c770
```