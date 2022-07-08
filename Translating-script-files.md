The Python programs **read_sbx.py** and **read_lip.py** will parse the script files and create CSV files that can be edited and used to create translated script files using **write_sbx.py** and **write_lip.py**. These Python programs will read SBX, SBN, and LIP files in the **source** directory and create the CSV files in the **translate** directory. Edit these files with your translations, then run the **write** Python programs to create translated files in the **output** directory. The programs will also copy the CSV files into a **backups** directory, for your convenience.

The CSV files use the pipe character `|` as a delimiter, as it is not used in the scripts. When importing the CSV files into a spreadsheet program, you will need to define it as a custom delimiter. The pipe character was selected as the delimiter as commas cannot be used due to their common use in translated text, and tab characters cause conflicts with the lip movement command bytes in the LIP files.

## Requirements
- read_sbx.py, read_lip.py, write_sbx.py, write_lip.py from this repository
    - Dependency: [pythonnet](https://github.com/pythonnet/pythonnet)
- Text editor or spreadsheet program of your choice

----

1. Copy all files with the extension **SBX**, **SBN**, and **LIP** from the game files into **Scripts/source**. This directory will need to be created first.
    - SBX files are found in the **ADVDATA/SCRIPT** directory.
    - SBN files are found in the many subdirectories under the **SLG** directory. In this directory are a number of **G\*\*** subdirectories, and each contains a subdirectory named **E** that has SBN files.
    - LIP files are found in the **ADVDATA** directory. There is one LIP file in each disc.
2. Run **read_sbx.py** and **read_lip.py**. CSV files will be written into the **translate** directory and copies of them will be written into the **backups** directory. The backups directory is not read by any other Python program and is provided so that you will not need to run the **read** programs again if you need to revert any changes to your translation. 
    - read_sbx.py will create SBXU files in the source directory. These are the uncompressed SBX files that will be used by write_sbx.py and should not be deleted or modified.
3. Each line in the SBX and SBN files contains three fields:
    - The offset in the original file for each line
    - The word **code** or **dialogue** indicating the type of line
    - The text for the line

    Using a text editor or a spreadsheet program, edit only the **dialogue** lines with your translations by changing the Japanese text to the target language. If you use a spreadsheet program, specify `|` as the delimiter, and ensure the same delimiter is used when saving the file. If this isn't possible, save the edited script as a TSV instead, and use a text editor to replace the tab characters with `|`. Do not change any of the offsets or any **code** lines, as they are required for **write_sbx.py** to repack the game files. 

    The text limits for translated lines are as follows:
    - Normal dialogue: 3 lines of 37 characters each
    - LIPS choices: 36 characters
    - Analog LIPS prompt: 30 characters

    In the original scripts, two forward slashes `//` represent line breaks. Line breaking of the translated text is done automatically by the Python scripts. To manually break lines, insert two forward slashes `//` or a single backslash `\` between words: `Manual \ line break`.

    For voiced dialogue, the text in the SBX and SBN files are not used by the game. Instead, the corresponding string in the LIP files are used. These CSV files contain five fields in each line:
    - Voice file ID
    - The offset in the original file for each line
    - The text for the line
    - The offset for the lip movement commands
    - Lip movement command bytes

    Edit only the text for voiced lines. The character limit for normal dialogue above applies to voiced lines as well. All other data must not be changed, as they are required for **write_lip.py** to repack the LIP files.

    There is currently no known method to further classify lines as unvoiced/voiced dialogue or LIPS text, or to indicate the speaking character, so you will need to observe how each string is presented in-game as you edit.
4. After editing CSV files, run **write_sbx.py** and **write_lip.py**. The files will be written into the **output** directory. Line break overflows are detected by these programs and written into console output. If this occurs, correct the lines as instructed and run the Python program again until no warnings remain.
5. Replace the files in your working copy of the disc image with the output files and rebuild the image.

# Using Google Sheets for Translation
To collaborate with other translators, consider using Google Sheets to share the CSV files. The CSV files can be imported and extra columns and formatting added for annotations. With these features and access to the Google Sheets API (for example, using [gspread](https://docs.gspread.org/en/latest/)), more advanced localization practices are possible, such as:
- Multiple columns for translated text, selecting only the rightmost column that contains translated text (and keeping the Japanese text where no translations are written) in API calls
- Calculating the length of a translated line automatically to check for overflows using `LEN()` and `LOOKUP()`
- Using filters to show only rows where the Type column is equal to `dialogue`
- Notes columns for communication between translators and editors that are ignored in the download
- Keeping track of individual translation changes using the per-cell edit history feature
- Keeping track of translation authorship per section or sheet using color-coding and/or extra columns

Line breaks can be inserted using **Ctrl-Enter**, which will be reflected in the downloaded sheets, the same as manual line breaks with backslash `\`.

As an example, the columns for a sheet containing the data from a CSV file derived from an SBX script can be arranged as follows:

> Offset | Type | _Scene_ | _Character_ | Japanese | English | Edit 1 | Edit 2 (TL) | Edit 3 (Editor) | Final | _Text Length_ | _Notes_ | _Team notes_

Columns in italics are extra columns that are used only as notes for translators and editors. These can be ignored in API calls.

Using gspread, this example Python snippet can be used to access a sheet and retrieve only columns that contain Japanese text and English translations. In this example, column 4 is the Japanese text and columns 5-9 contain English text—the first column contains an initial translation, and five additional columns are reserved for revisions. Only the rightmost column is written to file.

```python
import gspread
from oauth2client.service_account import ServiceAccountCredentials

gc = gspread.service_account(filename='CREDENTIALS-FILE.json') # Generate a JSON credentials file

gsheet = gc.open_by_url("https://docs.google.com/spreadsheets/d/SPREADSHEET-ID") # Paste a Google Sheets URL
sheet = gsheet.get_worksheet(8) # This is the number of the sheet at the bottom row of tabs, starting from 0.
mydata = sheet.get_all_values()
output = ''

for i in mydata[1:]:
    # Retrieve the last column in range E-J that contains text.
    text = [j for j in i[4:10] if j != ""]

    if text == []:
        text = ""
    else:
        # Replace hard line breaks with line break sequence.
        text = text[-1].replace("\n","//")

    # Join offset, type, and text using |.
    output += '|'.join([i[0],i[1],text]) + "\n"

with open("output.csv","w",encoding="utf8") as file:
    file.write(output)
```

The output of this program can be renamed and used directly with **write_sbx.py**.

Different columns will be needed for the additional fields of the LIP files, and the Python code above changed accordingly.

## Calculating line length
This formula will calculate the length of one of the five English columns in the above column layout:

```
=IFNA(LEN(LOOKUP(1,ARRAYFORMULA(1/(F2:J2<>"")),F2:J2)))
```

Insert this formula into row 2 and autofill it into the rest of the column. Optionally, apply conditional formatting in this column to highlight results greater than 111 (37 * 3). Keep in mind that this formula does not account for line breaks that are done by the Python programs, so it is only a preliminary indicator of potential line breaks.