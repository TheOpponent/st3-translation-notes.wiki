The SBX/SBN file format is the primary format used in dialogue script files in Sakura Taisen 3. SBX files are PRS-compressed and used in primary story chapters. SBN files are uncompressed and are used for SRPG segments.

These files contain exactly one [ASCR chunk](https://github.com/TheOpponent/st3-translation-notes/wiki/ASCR-format).

The Chief-Net forum thread has a post containing Python programs to decompress SBX files and extract strings from the uncompressed files, which are the basis for the programs in this repository. It is mirrored [in the External directory](https://github.com/TheOpponent/st3-translation-notes/raw/main/External/Sakura%20Wars%203%20%D0%A2%D0%B5%D0%BA%D1%81%D1%82%D1%8B%20%D0%B8%D0%B7%20%D1%81%D1%80%D0%B8%D0%BF%D1%82%D0%BE%D0%B2.zip).

## PRS Compression
PRS-compressed data in this game use a variation of the PRS compression scheme used in many Sega titles starting from the Sega Saturn. Details on PRS compression can be found at:
- https://github.com/Sewer56/dlang-prs
- https://github.com/playegs/prs

Data sizes and addresses are little-endian unsigned integers.

The first 16 bytes of the a PRS-compressed file consist of the following:
Offset|Length|Description
------|------|-----------
`0x0` | 4 | The original data signature, a 4-character ASCII sequence
`0x4` | 4 | The compressed data size including padding and `CPRS` footer (detailed below)
`0x8` | 4 | Uncompressed data size
`0xC` | 4 | Actual compressed data size without padding

The rest of the file is the PRS-compressed data. 1-8 bytes of `00` are appended to reach a file size divisible by 4. These bytes are then followed by the  signature `43 50 52 53 00 00 00 00`, or `CPRS` followed by 4 `00` bytes. This signature and all preceding `00` bytes are included in the first compressed data total. Most PRS decompression tools can successfully output the original data if the first 16 bytes of the compressed file are skipped.

All script files, compressed or uncompressed, end with the signature `45 4F 46 43 00 00 00 00`, or `EOFC` followed by at least 4 `00` bytes (sometimes many more).

## Additional Information
- [SBX statistics](https://github.com/TheOpponent/st3-translation-notes/wiki/SBX-statistics)