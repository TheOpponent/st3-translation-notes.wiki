The SBX file format is the primary format used in dialogue script files in _Sakura Taisen 3_. 

Information on this format is based on findings from [this forum thread](https://chief--net-ru.translate.goog/forum/topic.php?forum=2&topic=77&_x_tr_sch=http&_x_tr_sl=auto&_x_tr_tl=en&_x_tr_hl=en&_x_tr_pto=wapp) ([archived](https://web.archive.org/web/20220310162006/http://chief-net.ru/forum/topic.php?forum=2&topic=77)).

# Data Compression
The compression used is a variation of the PRS compression scheme used in many Sega titles starting from the Sega Saturn. Details on PRS compression can be found at:
- https://github.com/Sewer56/dlang-prs
- https://github.com/playegs/prs

Data sizes and addresses are little-endian unsigned integers.

The first 16 bytes consist of the following:
- The signature `41 53 43 52`, or `ASCR` in ASCII
- A 4-byte value describing the compressed data size including padding and `CPRS` footer (detailed below). 
- A 4-byte value describing the uncompressed data size
- A 4-byte value describing the actual compressed data size without padding

The rest of the file is the PRS-compressed data. 1-8 bytes of `00` are appended to reach a file size divisible by 4. These bytes are then followed by the  signature `43 50 52 53 00 00 00 00`, or `CPRS` followed by 4 `00` bytes. This signature and all preceding `00` bytes are included in the first compressed data total.

All script files, compressed or uncompressed, end with the signature `45 4F 46 43 00 00 00 00`, or `EOFC` followed by at least 4 `00` bytes (sometimes many more).

The forum thread has a post containing Python scripts to decompress SBX files and extract strings from the uncompressed files. It is mirrored [in this repository](https://github.com/TheOpponent/st3-translation-notes/raw/main/External/Sakura%20Wars%203%20%D0%A2%D0%B5%D0%BA%D1%81%D1%82%D1%8B%20%D0%B8%D0%B7%20%D1%81%D1%80%D0%B8%D0%BF%D1%82%D0%BE%D0%B2.zip).

# Script Format
The first 20 bytes of the uncompressed SBX file consist of the following:
- The signature `BA AF 55 CC`
- A 4-byte address of a dialogue offset table, a sequence 4-byte addresses for each string
- A 4-byte value describing the number of lines in this script
- A 4-byte address of a second table offsets, purpose currently unknown; appears to always be `0x18`
- A 4-byte value describing the number of offsets in the above table
- An unknown 4-byte value that seems to always be 0

Following this header are data areas:
- Script-specific bytecode
- The dialogue offset table
- Strings in Shift_JIS-2004

The dialogue offset table is a sequence of 4-byte addresses pointing to each string. Strings are encoded in Shift_JIS-2004 and terminated with a single byte `00`. The first offset in the dialogue offset table is an empty string, only a single `00` byte.

For voiced lines of dialogue, text in this file is seemingly overwritten with corresponding dialogue from the [LIPSYNC*.LIP](https://github.com/TheOpponent/st3-translation-notes/wiki/LIP-file-format) file on the disc. Changing the text in this file is not reflected in the game.

The file ends with at least 1 byte `40` as padding to a 4-byte alignment.