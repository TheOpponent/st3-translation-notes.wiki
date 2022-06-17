This page lists changes to files made by the English translation currently in progress by the Taisho Romanization. All content in this page is subject to change.

# Changed Text Properties
* Text box character limit:
  * Original: 16 (includes line break)
  * Changed: 38
* Text offset:
  * Original: 28 x 28
  * Changed: 11 x 28
* Text size:
  * Original: 26 x 26
  * The text size is unchanged. New tiles assume a character width of 9, with only the offset changed so the tiles overlap on blank areas.
* LIPS character limit:
  * Original: 18, calculated by division of dialog box width
  * Changed: 36, hardcoded
# Changed Tiles
* `0x8fea`, character code `81AE`
  * New: "Atk"
* `0x913c`
  * New: "Def", character code `81AF`
* `0x928e`
  * New: "Mov", character code `81B0`
# Changed Strings
## ADVDATA/EYECATCH/EYECATCH.BIN
The strings at `0x11787` were changed to use the new "Atk", "Def", and "Mov" tiles in place of the original kanji.
* `0x11787`
  * `@fs21,21` changed to `@fs24,24`
  * Character `8D55` changed to `81AE` ("Atk")
  * `@fs12,21@fm13,0` changed to `@fs24,24@fm12,0`
* `0x117c0`
  * `@fs21,21` changed to `@fs24,24`
  * Character `9668` changed to `81AF` ("Def")
  * `@fs12,21@fm13,0` changed to `@fs24,24@fm12,0`
* `0x117e3`
  * `@fs21,21` changed to `@fs24,24`
  * Character `88DA` changed to `81B0` ("Mov")
  * `@fs12,21@fm13,0` changed to `@fs24,24@fm12,0`
* `0x11805`
  * `@fs20,20` changed to `@fs24,24`
  * Character `9668` changed to `81AF` ("Def")
  * `@fs12,21@fm13,0` changed to `@fs24,24@fm12,0`