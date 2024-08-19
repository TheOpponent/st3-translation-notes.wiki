Hacking and disassembly is done with [Ghidra](https://ghidra-sre.org) and its extensions for the SuperH4 architecture. This setup procedure will need to be done only once, as 1ST_READ.BIN and SKFONT.CG are identical across all discs.

## Requirements
- [Ghidra version 10.0.4](https://github.com/NationalSecurityAgency/ghidra/releases/tag/Ghidra_10.0.4_build)
- Updated SuperH4.sinc file from the [Ghidra repository](https://github.com/NationalSecurityAgency/ghidra/tree/master/Ghidra/Processors/SuperH4/data/languages)
- [ghidra_sdc_ldr](https://github.com/lab313ru/ghidra_sdc_ldr)

Though Ghidra 10.0.4 is known to contain the log4j vulnerability, it is the most recent version that can support ghidra_sdc_ldr, which is required to load Dreamcast binaries. ghidra_sdc_ldr targeted version 10.0, but modifying the properties file will allow it to be loaded in the latest 10.0.x version of Ghidra. If the log4j vulnerability is a concern, follow the instructions in the [release notes of version 10.1](https://htmlpreview.github.io/?https://github.com/NationalSecurityAgency/ghidra/blob/Ghidra_10.1_build/Ghidra/Configurations/Public_Release/src/global/docs/WhatsNew.html) to patch version 10.0.4.

***

After extracting assets:
1. Follow the [instructions to install Ghidra](https://htmlpreview.github.io/?https://github.com/NationalSecurityAgency/ghidra/blob/Ghidra_10.0.4_build/GhidraDocs/InstallationGuide.html) on your system.
2. In the [SuperH4 language data directory in the Ghidra repository](https://github.com/NationalSecurityAgency/ghidra/tree/master/Ghidra/Processors/SuperH4/data/languages), download **SuperH4.sinc** and replace the same file in **Ghidra/Processors/SuperH4/data/languages** in your Ghidra 10.0.4 directory with this new version.
3. After downloading **ghidra_sdc_ldr**, extract **ghidra_sdc_ldr/extension.properties** and open it in a text editor. Change the **version=10.0** line to **version=10.0.4**, and replace the original file in the copy of ghidra_sdc_ldr you downloaded.
4. Install the modified ghidra_sdc_ldr extension zip in Ghidra by opening **File > Install Extension...** and clicking the green + button at the top of the window.
5. Create a new Ghidra non-shared project and import **1ST_READ.BIN**. For the Language, select "**SuperH4, default, 32, little, default**". The description should read "**SuperH-4(a) (SH4) little endian**". Click the Options button and set the Base Address to `8c010000`.

![0005151](https://user-images.githubusercontent.com/8432212/176923239-b8c4f964-b79d-4f0e-b1af-a290ce241dec.png)
![0005152](https://user-images.githubusercontent.com/8432212/176923479-7e51e96b-a601-4eea-8a12-935fc721693c.png)

5. Open 1ST_READ.BIN by double clicking it. Begin auto analysis with the default settings when prompted. After the analysis is complete, save the file.
6. Repeat steps 4 and 5 with **SKFONT.CG**, but use a Base Address of `8ccd7ec0`. Do not perform auto analysis, as it contains no code.

As you make changes, it is recommended that you save different copies of 1ST_READ.BIN with different names rather than save over the initial copy. Use a naming scheme such as the current date to keep track of changes.

## Additional Resources
- [Ghidra Cheat Sheet](https://ghidra-sre.org/CheatSheet.html)
- [SH7091 Programming Manual](https://fdocuments.net/document/dreamcast-sh4-program-manual.html?page=1)
- [Renesas SH Instruction Set Summary](http://www.shared-ptr.com/sh_insns.html)
- [Dreamcast Wiki: Useful programming tips](https://dreamcast.wiki/Useful_programming_tips)