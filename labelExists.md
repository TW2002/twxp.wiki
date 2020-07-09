Purpose: Checks to see if a label exists.

Syntax: labelExists var {labelname}

var: The variable to hold the result of the file check. This variable will be set to TRUE (1) if the file exists, or FALSE (0) if it does not.

{labelname}: The name of the label to check.


Notes: This command is useful for finding out if a label exists before attempting to jump to it.

Example:
```
$Label := ":Meow"

labelExists $exists $Label
if $exists
    goto $Label
end

:Meow
```