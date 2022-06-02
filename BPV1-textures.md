Several files contain collections of sequences of PVR textures with the signature `BPV1`. The header contains information on the number of textures, their PVR formats, and dimensions. The pixel data for the textures are then stored one after another with no intervening headers.

Information on this format is based on findings from [DerekPascarella](https://github.com/DerekPascarella) and the PVR format as documented at https://github.com/nickworonekin/puyotools/wiki/PVR-Texture. 

## Header
The first 16 bytes consist of the following:
- The signature `42 50 56 31`, or `BPV1` in ASCII
- A 4-byte value describing the size of this `BPV1` chunk, starting after the first 8 bytes
- A 4-byte value describing the sub-header length, usually `0x8`
- A 4-byte value describing the number of textures in this chunk, 1 or more

## Offset Tables and Data
Following the header are two offset tables, both containing a number of entries equal to the number of textures.

The first table contains data describing entries in the next table. Each entry contains the following data:
- An offset for the entry in the next table, starting after the first 8 bytes
- An unknown value, usually `00 00 80 40`
- An unknown value, possibly an ID

The second table contains information on the texture.
- An offset for the pixel data, starting after the first 8 bytes
- 2 `00` bytes
- The PVR format, 1 byte each for pixel format and data format. These bytes may contain PVR formats that are not currently documented.
- 8 `00` bytes
- A 4-byte value describing the width of the texture
- A 4-byte value describing the height of the texture
- 20 `00` bytes

Following the tables is the PVR texture data for each entry, one after the other. This data can be copied into a handcrafted PVR file with the corresponding format data written into the header to form a valid PVR texture. However, some entries contain undocumented or invalid texture formats, such as `0210`.

## BTLA header
Larger files may contain a table with a signature of `BTLA` preceding a collection of `BPV1` chunks.

This table consists of the following:
- The signature `42 54 4C 41`, or `BTLA` in ASCII
- A 4-byte value describing the total file size of this chunk and the following `BPV1` chunks
- A 4-byte value describing this sub-header length, usually `0x8`
- A 4-byte value describing the number of `BPV1` chunks, 1 or more

This is followed by a list of offsets for the `BPV1` chunks, starting after the first 8 bytes.