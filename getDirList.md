Purpose: Gets a list of files from a directory.

Syntax: getDirList varArray <Directory> <Mask>

varArray: A variable array to hold the list of files.

Directory: Path of the desired directory.

Mask: Mask to filter directories.

Notes: Directory aand Mask aare optional. If Directory is ommited, then '.' will be used, which is the TWXP program directory. I mask is omitted, then '*' will be used.

Example:
```delphi
# Get an array of global vars.
getDirList $dirs "scripts" "mom*.*"

# Display the list.
echo "**~CThere are ~D" $dirs "~C directories.**"
$i := 1
while $i <= $dirs
    echo $dirs[$i] "*"

    $i++
end