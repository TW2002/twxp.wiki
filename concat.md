Purpose: Combines the text from multiple strings into a single string.

This command is similar to [[MergeText]] which can combine two strings.

Syntax: concat var {value...} 

var: The variable to hold the resulting string.

{value...}: The strings to be combined.

Notes: This command is used internally by the compeller and should not be called directly.

Example:
```delphi
# Old style - before operators were supported
setvar $msg "Sector fighter report:"
concat $msg "There are " $Figs " corrently in sector " $sector "."
echo $msg

# Use operators instead:
$msg := "Sector fighter report:"
$msg &= "There are " $Figs " corrently in sector " $sector "."
echo $msg
```
