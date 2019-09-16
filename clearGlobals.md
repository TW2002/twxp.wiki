Purpose: Clears all global variables from memory.

Syntax: clearGlobals

Notes: Use with caution, as other scripts may be using globals.

Example:
```delphi
#Sendng script
clearGlobals
saveGlobal $CommandOptions
load "script2.ts"

#Receiving script
loadGlobal $CommandOptions
