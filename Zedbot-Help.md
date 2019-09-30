```
Displays help in the form of lists of available commands.
The INTERNAL parameter displays the internal commands.
The EXTERNAL parameter displays the external commands
available through the z-options.cfg file (commands you add).
The LIST parameter displays a list of the internal commands
with short descriptions.
The XLIST parameter displays a list of external commands
with short descriptions.
The ALL parameter displays a complete command list.
Use A thru Z as a parameter to display a list of ALL commands
starting with the given letter.
Use help {TEXT} to SEARCH for text in the commands and their
descriptions. Example: help foton .
Place the search criteria in square brackets to force a search.
The parameter can also be a category. Available categories are:
COMBAT, CASH, RESOURCE, DATA, GRID, UTILITY, or DAEMON.
Help can be obtained for each command using the form [COMMAND ?].
Use the SORT parameter to sort the help list alphabetically.
Use the CONFIG parameter to view info about Z-Bot config files.
Help with no parameters displays the main help screen.

CONVENTIONS used in HELP's    Usage:   area are:

Square brackets  []  - denote a MANDATORY parameter.
Curly braces     {}  - denote an OPTIONAL parameter.
The pipe         |   - means  'or'  - you have a choice of the
                       parameters on either side of the pipe.

CAPITAL letters denote a parameter that needs to be replaced with
a value (example: SECTOR would need to be replaced by a number).
Small lettered parameters are typed in AS IS.

Usage: > help {list|xlist|internal|external|all}
   or: > help {a..z|sort|config|movesys|override|?}
   or: > help {CATEGORY}
   or: > help {SEARCH CRITERIA}
