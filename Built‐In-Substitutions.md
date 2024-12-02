These substitutions are built into the program. To use them, wrap the substitution target in double brackets in one of the supported fields, then run the script through the right-click (context) or Tools menu. For example, typing `[[tTime]]` in the description of a file will replace it with the time the file was created (ex. `14:22`). Likewise, `[[tFileName]]` will be replaced with the name of the file it is typed in (such as `IMG_1234.jpg`).

### Supported Properties
Substitutions will be detected and replaced in these properties, in this order:
- City, State, Country, Sublocation
- Title
- Headline
- Alt Text, Extended Description
- Description

### Notes:
- Built-in substitutions cannot be overwritten by user-created substitutions.
- Built-in substitutions are all case-insensitive.


# Creation Time Retrieval
Substitutions for accessing the time and date the file was created. Takes the date from the EXIF `DateTimeOriginal` field (this is different from the Date Created field in the metadata panel so that the date can be easily updated through Bridge's edit capture time feature).

## tDate
The file's creation date in `YYYY-MM-DD` format.

## tDatePretty, tDateP
The file's creation date in the format `Monthname, day, year`. Ex. `November 1st, 1999`.

## tDatePrettyShort, tDatePS
The file's creation date in the format `Monthabbr, day, year`. Ex. `Nov. 1st, 1999`.

## tDay
The numerical day of the month the file was created.

## tDayPretty, tDayP
The day of the week the file was created. 

**Due to ExtendScript limitations, this will print what day it was at the time the file was created *in the timezone your computer is set to*.**

## tMonth
The numerical month the file was created.

## tMonthPretty, tMonthP
The name of the month the file was created. Ex. `November`.

## tMonthPrettyShort, tMonthPS
The abbreviation for the name of the month the file was created. Ex. `Nov.`

## tYear, tYr
The year the file was created.

## tYearShort, tYrS
The last 2 digits of the year the file was created.

## tTime12
The 12-hour time the file was created. Ex. `4:37 pm`.

## tTime, tTime24
The 24-hour time the file was created.

## tTimeOfDay, tTOD
The name for the time of day the file was created. 
- 0:00-5:59 = night
- 6:00-9:59 = morning
- 10-13:59 = day
- 14:00-16:59 = afternoon
- 17:00-19:59 = evening
- 20:00-23:59 = night

## tHour, tHr
The hour the file was created.

## tMinute, tMin
The minute the file was created. Includes a leading 0 for single-digit numbers.

## tSecond, tSec
The second the file was created. Includes a leading 0 for single-digit numbers.

## tDateTime, tDT
The date and 24-hour time the file was created. Ex. `2024-11-23 14:21`.

## tISO
The date, time, and timezone the file was created in ISO 8601 format. Ex. `2024-10-05T11:06:49.12-07:00`



# Metadata Retrieval
Substitutions for accessing other properties of the file.

## mFileName, mName
The system name for the file this value is a property of. Includes the file extension. Ex. `IMG_1234.jpg`.

## mTitle
The value in the IPTC Title property.

## mHeadline
The value in the IPTC Headline property.

## mCreditLine, mCredit
The value in the IPTC Credit Line property.

## mSublocation
The value in the IPTC Sublocation property.

## mLocation
The values in the Country, State/Province, and City IPTC properties. Ex. `United States, California, San Francisco`.

## mCity
The value in the IPTC City property.

## mState, mProvince
The value in the IPTC State/Province property.

## mCountry
The value in the IPTC Country property.
