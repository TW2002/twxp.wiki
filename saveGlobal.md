Purpose: Saves a variable to a global array without all that mucking around in INI files.

Syntax: saveGlobal var

var: The name of the varable to save to Globals.

Notes: Variables can be stored in one script and loaded in another, but data will be lost when TWX closes or clearGlobals is called.

Example:
```delphi
#Sendng script
clearGlobals
saveGlobal $CommandOptions
load "script2.ts"

#Receiving script
loadGlobal $CommandOptions
