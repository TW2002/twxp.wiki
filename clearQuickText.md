Purpose: Clears all user defined strings for use with [[formatString]] and [[echo]].

Syntax: clearQuickText

string: (optional) The string to be removed. This is the string that was specified when the QuickText was created.

Example:
```
# Create a QuickText
addQuickText "~Z" "^[0;31;44m"

# remove a specific QuickText
clearQuickText "~Z"

# Remove all existing texts
clearQuickText 
```

See [[addQuickText]] for more information.