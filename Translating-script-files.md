The scripts **read_sbx.py** and **read_lip.py** will parse the script files and create CSV files that can be edited and used to create translated script files using **write_sbx.py** and **write_lip.py**. These Python scripts will read SBX, SBN, and LIP files in the **source** directory and create the CSV files in the **translate** directory. Edit these files with your translations, then run the **write** Python scripts to create translated files in the **output** directory. The scripts will also copy the CSV files into a **backups** directory, for your convenience.

The CSV files use the pipe character `|` as a delimiter, as it is not used in the scripts. When importing the CSV files into a spreadsheet program, you will need to define it as a custom delimiter.

## Requirements
- read_sbx.py, read_lip.py, write_sbx.py, write_lip.py from this repository
- Text editor or spreadsheet program of your choice

----

1. Copy all files with the extension **SBX**, **SBN**, and **LIP** from the game files into **Scripts/source**. This directory will need to be created first.
    - SBX files are found in the **ADVDATA/SCRIPT** directory.
    - SBN files are found in the many subdirectories under the **SLG** directory. In this directory are a number of **G\*\*** subdirectories, and each contains a subdirectory named **E** that has SBN files.
    - LIP files are found in the **ADVDATA** directory. There is one LIP file in each disc.
2. Run **read_sbx.py** and **read_lip.py**. CSV files will be written into the **translate** directory and copies of them will be written into the **backups** directory. The backups directory is not read by any other script and is provided so that you will not need to run the **read** scripts again if you need to revert any changes to your translation. 
3. Each line in the SBX and SBN files contains three fields:
    - The offset in the original file for each line
    - The word **code** or **dialogue** indicating the type of line
    - The text for the line

    Using a text editor or a spreadsheet program, edit only the **dialogue** lines with your translations. If you use a spreadsheet program, specify `|` as the delimiter, and ensure the same delimiter is used when saving the file. If this isn't possible, save the edited script as a TSV instead, and use a text editor to replace the tab characters with `|`. Do not change any of the offsets or any **code** lines, as they are required for **write_sbx.py** to repack the game files. 

    The text limits for translated lines are as follows:
    - Normal dialogue: 3 lines of 37 characters each
    - LIPS choices: 36 characters
    - Analog LIPS prompt: 30 characters

    Line breaking is done automatically by the Python scripts. To manually break lines, insert a single backslash `\` between words: `Manual \ line break`.

    For voiced dialogue, the text in the SBX and SBN files are not used by the game. Instead, the corresponding string in the LIP files are used. These CSV files contain five fields in each line:
    - Voice file ID
    - The offset in the original file for each line
    - The text for the line
    - The offset for the lip movement commands
    - Lip movement command bytes

    Edit only the text for voiced lines. The character limit for normal dialogue above applies to voiced lines as well. All other data must not be changed, as they are required for **write_lip.py** to repack the LIP files.

    There is currently no known method to further classify lines as unvoiced/voiced dialogue or LIPS text, so you will need to observe how each string is presented in-game as you edit.
4. After editing CSV files, run **write_sbx.py** and **write_lip.py**. The files will be written into the **output** directory. Line break overflows are detected by these scripts and written into console output. If this occurs, correct the lines as instructed and run the Python script again until no warnings remain.
5. Replace the files in your working copy of the disc image with the output files and rebuild the image.

# Using Google Sheets for Translation
To collaborate with other translators, consider using Google Sheets to share the CSV files. The CSV files can be imported and extra columns and formatting used for annotations.

The sheets can be exported individually and downloaded as TSV files, with further edits done in a text editor to replace the tab characters with `|` delimiters. If you have access to the Google Sheets API (for example, using [gspread](https://docs.gspread.org/en/latest/)), more advanced localization practices are possible, such as:
- Multiple columns for translated text, selecting only the right-most column that contains translated text (and keeping the Japanese text where no translations are written) in API calls
- Using filters to show only rows where the second column is equal to `dialogue`
- Notes columns for communication between translators and editors that are ignored in the download