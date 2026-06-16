Welcome to the bridge-scripts wiki! This is the documentation for the scripts in this repo.

# Text Substitutions

### Usage
1. Edit one of the above properties of any file to include a [code](https://github.com/9yz/bridge-scripts/wiki/Built%E2%80%90In-Substitutions).
2. Run Text Substitutions from the right-click (context) or Tools menu.

#### Substitutions available:
- [List of Built-in Substitutions](https://github.com/9yz/bridge-scripts/wiki/Built%E2%80%90In-Substitutions)
- [List of Functional Substitutions](https://github.com/9yz/bridge-scripts/wiki/Functional-Substitutions)
- [Creating Custom Substitutions](https://github.com/9yz/bridge-scripts/wiki/Custom-Substitutions)

### Notes
- [Built-in](https://github.com/9yz/bridge-scripts/wiki/Built%E2%80%90In-Substitutions) & [Functional substitutions](https://github.com/9yz/bridge-scripts/wiki/Functional-Substitutions) are case-insensitive, while [custom substitutions](https://github.com/9yz/bridge-scripts/wiki/Custom-Substitutions) are case-sensitive.
- Substitutions are recursively analyzed - you can have multiple nested substitutions and they will be parsed from the "inside"-out. This allows you to combine them in unique ways, such as by passing the result of a metadata-accessing builtin substitution into a custom substitution.
- All substitutions are stored in a manner that allows very fast lookup of them - there is no runtime performance penalty for having 10 or 10,000 custom substitutions.
- A progress bar will appear when you are running the script with over 20 files selected.
- You can see statistics (number of files processed, time to complete) on the last time the script was run in the preferences panel.

### Preferences
This script has several preferences that can be accessed in the "Text Substitutions" pane in the program's preferences:
- **Code Delimiter**: This allows you to change the delimiters surrounding substitution targets. Due to an optimization, changing this setting will reload custom substitutions. Available options:
    - `[Single Brackets]`
    - `[[Double Brackets]]` (default)
    - `{Curly Brackets}`
    - `{{Double brackets}}`
    - `=Single Equals=`
    - `==Double Equals==`
- **Get Creation Date From**: Allows you to change which source time/date-based builtin substitutions get the date from. Options:
    - `EXIF` (recommended - the EXIF date is changed when using Bridge's "Edit Capture Time" feature)
    - `IPTC` (this date is *not* changed by the "Edit Capture Time" feature)
- **Separate Substitutions in Keywords**: When set, substitutions used in the Keywords field containing commas will be split into multiple keywords. For example, if the substitution `[[foods]]` is set to be substituted with `apples,crackers` and this setting is enabled, 2 tags will be created - one each for `apples` and `crackers`. Otherwise, only one tag will be created.
- **Reload Custom Substitutions**: A button that allows users to purge the list of custom substitutions in memory and reload them from disk. Also contains information on the number of custom substitution files and rules that are loaded.
- **Max Substitutions**: To prevent Bridge from crashing when an infinitely-recursive substitution is accidentally created, the script will automatically stop running after this many (default 500) substitutions have been encountered in a single metadata field. Users who are using many substitutions or heavily recursive substitutions may encounter this error and can raise this number to mitigate it. Too high a number may lead to bridge crashing when this script would otherwise error.
- **Fields to Analyze** Only these fields will be checked for custom substitutions when the program is run. Reducing the number of fields analyzed will improve performance. Only fields in IPTC Core (not IPTC Extension) are analyzed. The categories listed above, and file names are available for selection. The more fields that are analyzed, the longer the script takes to process. Fields available:
  - **Core**:
    - City
    - State/Province/Region
    - Country
    - Country Code
    - Location
    - Title
    - Headline
    - Description
    - Alt Text
    - Extended Description
    - Keywords
  - **Contact**:
    - Creator
    - Creator: Job Title
    - Creator: Address
    - Creator: City
    - Creator: State/Province
    - Creator: Country
    - Creator: Postal Code/Zip
    - Creator: Phone #
    - Creator: Email
    - Creator: Website
    - Credit
    - Source
    - Description Writer
    - Rights Usage Terms
  - **Misc**:
    - IPTC Subject Code
    - IPTC Scene Code
    - Intellectual Genre
    - Job Identifier
    - Instructions


# Copy Metadata
A simple interface for copying selected metadata fields between files. These fields can be copied:
- Headline
- Description
- Keywords
- Alt Text (Alt Text & Extended Description)
- Location (Sublocation, City, State, Country, and Country Code)
- Title

### Usage:
1. Select a file.
2. Right click > Copy Property... OR Tools > Copy Property...
3. Select the fields you would like to be copied
4. Select the files you would like to paste to
5. Right click > Paste Property OR Tools > Paste Property. You have the option of Overwriting the existing values or Appending, which appends Keywords but overwrites other fields.

This script does *not* use the system clipboard. The contents of the internal clipboard are reset between each copy operation.

# Lock Tagger
Allows for the selection, unlocking, and tagging of locked files from a group of locked and unlocked files. When run on a selection, the script can do one of these things:
- Select only the locked files
- Unlock all locked files and tag them with one of these:
  - 0-5 Stars
  - "Reject" rating
  - Any of the color labels (or no label)
### Usage:
1. Select a group of files that contains locked (and unlocked) files.
2. Run the script from Tools > Tag Locked Files...
3. A dialog opens, allowing you to choose how to tag the files
4. On subsequent usages, the dialog can be bypassed by holding Shift when selecting the Tools menu item - the last used setting from the dialog is used (persists between program restarts).


# Scratch Pad
Opens a simple, dockable text box for taking notes. Contents are not saved on program close.

### Usage:
1. Select Window > Scratch Pad
2. Move the newly-created window to the location of your choice.

# Instalation
1. Go to Preferences and select the "Startup Scripts" tab.
2. Click "Reveal Scripts in Explorer"
3. Place the script file in the folder that opens
4. Restart Bridge
5. When prompted upon restarting, choose to enable the script.
6. If the script is not enabled, go to Preferences > Startup Scripts and enable the script, then restart Bridge
