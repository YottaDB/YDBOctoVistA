# YDBVistAOcto
This allows for mapping of VistA FileMan files to Octo SQL tables. Mapping is
supported by FileMan's SQLI utilities.

# Installation
## Pre-requisites

 * YottaDB and Octo must be installed

## Routine Installation

Copy the `_YDBOCTOVISTAM.m` routine into your routines directory.

## Running

The software has two modes of operation:

 1. Map all VistA files
 2. Map a selected VistA file

Both utilities require that you have a `DUZ` set to allow modification of the SQLI Files for keywords and the SQLI mapping. The following examples can be copied and pasted; but you can adapt them if you already have a VistA symbol table properly set-up (e.g. by using `^XUP`).

## Mapping All VistA Files

To map all VistA FileMan Files run the following command:

```
YDB>S DUZ=.5,DIQUIET=1,DUZ(0)="@" D DT^DICRW,MAPALL^%YDBOCTOVISTAM("vista.sql")
```

This will create a file in the current directory named `vista.sql` that can be used with Octo to generate a mapping between Octo/SQL and FileMan files. You can change the `vista.sql` argument to another filename or complete file path if required.

`MAPALL` takes an optional 2nd parameter by reference for options. A currently
supported option of `ExternalDates` is to add an extra field after each Fileman
formatted date for that date presented in a ISO 8601 format, as in the
following example:

```
YDB>S DUZ=.5,DIQUIET=1,DUZ(0)="@",O("ExternalDates")=1 D DT^DICRW,MAPALL^%YDBOCTOVISTAM("vista_ext_dates.sql",.O)
```

## Indexes
Both `MAPALL` and `MAPONE` also write a second file with `CREATE INDEX`
statements for all Fileman old-style cross-references in the selected files.
E.g. if your file name is `vista.sql`, the file containing the indexes is
`vista_indexes.sql`.

Here's a sample index:

```
DROP INDEX IF EXISTS `PATIENT_XB_NAME`;
CREATE INDEX `PATIENT_XB_NAME` ON `PATIENT` (`NAME`);
```

*Indexes need Octo 2.0.0 or later.*

If you want the indexes, load them AFTER you load the main SQL file, as the main file
creates the tables to which the indexes refer. Indexes take a long time to build, and
take up a lot of space. You may be better served by only creating indexes on tables you are
interested in. If you load the main SQL file again, it drops and recreates the tables, which
also drops their indexes, so load the index file again after it.

> The indexes come from SQLI's index tables. SQLI projects only regular
> (traditional) Fileman cross-references whose set logic ends in `DA)`. MUMPS,
> trigger and other special cross-references aren't included, and neither are
> new-style indexes defined in the INDEX file (#.11). If several cross-references
> are on the same field (e.g. `B` and `C` on the .01), each one gets its own
> `CREATE INDEX`, and Octo shares a single cross reference between them.

## Mapping a Single VistA File
To map a single VistA FileMan File run the following command (shown with File 200)

```
YDB>S DUZ=.5,DIQUIET=1,DUZ(0)="@",FileNumber=200 D DT^DICRW,MAPONE^%YDBOCTOVISTAM("vista"_FileNumber_".sql",FileNumber)
File or Subfile Number:  (.11-9999999.9201): 200// <enter>
     Done.  See SQLI files for changes.
     Error count: 0
```

This will create a file in the current directory named `vista200.sql` that can
be used with Octo to generate a mapping between Octo/SQL and FileMan files. You
can change the `vista200.sql` argument to another filename or complete file
path if required. The file's indexes are written to `vista200_indexes.sql`
(see [Indexes](#indexes)).

## Mapping the Lab Chemistry Data
Lab Chemistry data in VistA does not live in a Fileman File, and Fileman cannot
access it. As such, SQLI cannot represent it, and previously it was not available
in Octo. It's represented as nested pieces (outer `^` pieces, and then inner `!` 
pieces).

It's now supported in the SQL file `lab_chem_result.sql`.

## Troubleshooting
If you get a crash at `SETOF+3^DMSQD`, this is caused by bad Fileman Data
Dictionaries sent in patch `ECX*3.0*178`. See
https://gitlab.com/YottaDB/DBMS/YDBOctoVistA/-/issues/26 for how to fix this.

# OCTO Functions
Contained in `_YDBOCTOVISTAF.m` file. Copy to your routines directory to use
and then load `_YDBOCTOVISTAF.sql` to define the functions in Octo. After that,
you should be able to embed the code in SQL.

Contains a number of functions written in M that serve as helpers to extend
the SQL dialect for specific use cases as follows.

## Date Functions
### `CURRTIMESTAMP/GETDATE(V/S/M)`
THIS FUNCTION IS NOW REMOVED AS IT IS AVAILABLE IN OCTO.

Returns today's date/time. Without any arguments, returns today's date in the
$HOROLOG format. V: Fileman Format. S: US Format. M: $HOROLOG format.

To perform the same operations in Octo:

- V: `select timestamp_to_fileman(now()::timestamp);`
- S: `select now()::date;` (outputs Octo default formatted date)
- M: `select timestamp_to_horolog(now()::timestamp);`

### `DATEFORMAT(value, formatcode)`
Formats datetime based on datetime type returns MM/DD/YYYY HH:MM:SS as default. Function Uses "5ZSP" for fileman dates unless formatcode is otherwise specified. If fileman date is detected function calls VA routine `$$FMTE^XLFDT(value,format)` to format

### `FMADD(Fileman Date 1, days, hours, minutes, seconds)`
Call $$FMADD^XLFDT to add/subtract date/time to produce another Fileman date. See https://hardhats.org/kernel/html/x-fmadd-xlfdt.html for more information.

### `FMDIFF(Fileman Date 1, Fileman Date 2, [1-3])`
Call $$FMDIFF^XLFDT to return the difference between two Fileman dates. See https://hardhats.org/kernel/html/x-fmdiff-xlfdt.html for more information.

### `FMNOW()`
Call $$NOW^XLFDT to return the current date/time in Fileman Format. Can be combined with other FM\* date functions to calculate date differences.

## String Functions
### `IFNULL(value, replacer)`
Takes a passed field and replaces a null value with whatever is passes as the second argument

### `LEFTY(value, characters)`
Return left x characters from value

### `NUMBER(value)`
Function returns the mumps equivalent of +value, numeric portion returned only

### `PATINDEX(value, searchstring)`
Function returns the position of the first occruence of search string in value

### `RIGHTY(value, characters)`
Function returns right x characters from value

### `SUBSTRING(value, start, range)`
THIS FUNCTION IS NOW REMOVED AS IT IS AVAILABLE IN OCTO.

### `TOKEN/MPIECE(value, seperator, token#)`
Remapper for Mumps `$Piece` function

## Fileman Related
### `FMGET(file#, [field# or name] ,keys(1-6))`
VistA Fileman specific, uses VA Routine `$$GET1^DIQ` to take foreign keys (up to 6) and fetch a field from the specified file
