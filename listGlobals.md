Purpose: Retrieves a list of all available Bots.

Syntax: listGlobals $names $values

names  : A variable to hold the array of global names. <br>
values : A variable to hold the array of global values .

Notes: 

Example:
```
# Get an array of global vars.
listGlobals $names $values

# Display the list.
echo "**~CThere are ~D" $names "~C globals.**"
$i := 1
while $i <= $names
    echo $names[$i] " = " $values[$i]  "*"

    $i++
end
```
