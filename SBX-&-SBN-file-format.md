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

The rest of the file is the PRS-compressed data. 1-8 bytes of `00` are appended to reach a file size divisible by 4. These bytes are then followed by the  signature `43 50 52 53 00 00 00 00`, or `CPRS` followed by 4 `00` bytes. This signature and all preceding `00` bytes are included in the first compressed data total. Most PRS decompression tools can successfully output the original data if the first 16 bytes of the SBX file are skipped.

All script files, compressed or uncompressed, end with the signature `45 4F 46 43 00 00 00 00`, or `EOFC` followed by at least 4 `00` bytes (sometimes many more).

The forum thread has a post containing Python scripts to decompress SBX files and extract strings from the uncompressed files. It is mirrored [in this repository](https://github.com/TheOpponent/st3-translation-notes/raw/main/External/Sakura%20Wars%203%20%D0%A2%D0%B5%D0%BA%D1%81%D1%82%D1%8B%20%D0%B8%D0%B7%20%D1%81%D1%80%D0%B8%D0%BF%D1%82%D0%BE%D0%B2.zip).

# Script Format
The first 20 bytes of the uncompressed SBX file consist of the following:
- The signature `BA AF 55 CC`
- A 4-byte address of a string offset table, a sequence of addresses for each string
- A 4-byte value describing the number of strings in this script
- A 4-byte address of a second table of sets of four 4-byte values, purpose currently unknown; appears to always be `0x18`
- A 4-byte value describing the number of entries in the above table
- An unknown 4-byte value that seems to always be 0

Following this header are data areas:
- Script-specific bytecode
- The string offset table
- Strings in Shift_JIS-2004

The text offset table is a sequence of 4-byte addresses pointing to each string. Strings are encoded in Shift_JIS-2004 and terminated with a single byte `00`. The first offset in the dialogue offset table is an empty string, only a single `00` byte. For voiced lines of dialogue, text in this file is seemingly overwritten with corresponding dialogue from the [LIPSYNC*.LIP](https://github.com/TheOpponent/st3-translation-notes/wiki/LIP-file-format) file on the disc. Changing the text in this file is not reflected in the game.

The list of strings ends with a number of subroutine calls, and this amount matches the number of entries listed for the table of 4-byte values. Each set of 4-byte values follows this format:
1. An index, strictly increasing by 1
2. An unknown value
3. A data type, most commonly 0—if this value is 0, value 2 is also 0. Otherwise, this value denotes a relationship between values 2 and 4. 
4. An unknown value

The file ends with at least 1 byte `40` as padding to a 4-byte alignment.

For combat sequences, the SBN files in the SLG directory contain the relevant data. After the first 8 bytes containing the `ASCR` signature and the size of the file after the first 8 bytes, the format of these files is identical to the uncompressed SBX files.