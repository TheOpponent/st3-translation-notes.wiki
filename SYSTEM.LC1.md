The file ADVDATA/SYSTEM.LC1 contains RLE-compressed LCD screen images shown during gameplay. The dimensions of the LCD screen are 48 x 32, and images that are longer than 48 pixels are used for animations.

## Header
Offset | Length | Description
-------|--------|------------
`0x0`|4|The signature `4C 43 44 31`, or `LCD1` in ASCII
`0x4`|4|The size of this file, starting after the first 8 bytes
`0x8`|4|The number 16, purpose unknown
`0xc`|4|The number of images in this file (5)

## Offset Table
Following the header is a table describing each animation.

Offset | Length | Description
-------|--------|------------
`0x0`|4|Offset for this image, starting after the first 8 bytes
`0x4`|2|Height of this image, always 32
`0x6`|2|Width of this image, a multiple of 48
`0x8`|4|The number 1, purpose unknown
`0xc`|4|Number of bytes in this image
`0x10`|4|`00`

## Image Data
LCD data in this file is RLE-compressed. Each byte contains two components: the upper nybble contains the run length, the lower nybble contains an intensity. The intensity can be `0`, `7`, or `F`. Intensity `0` and `F` are black (pixel on) and white (pixel off) respectively. Intensity `7` is shown on the LCD screen as a pixel alternating on and off each cycle to achieve a transparency effect. For example, the bytes `FF40` is a run of 15 white pixels followed by a run of 4 black pixels. Images are written from top-left to bottom-right. Image data may be padded with `00`. 

For images that are a multiple of 48 in width, the full image is rendered first as a row of 48 x 32 images and then split vertically. These images are used as frames of animation and can be played in any order.