Purpose: Finds the specified value in an array of strings.

Syntax: sort <SourceArray> <SortedArray>

SourceArray: The source array to be sorted.<BR>
FoundArray: An array to hold the sorted list.<BR>

Notes: 

Example: 
```
# Create an array.
$Names[1] := "Fleet Admiral Clausewitz"
$Names[2] := "Captain Zyrain"
$Names[3] := "Captain Wilson"
$Names[4] := "Admiral Nelson"

# Sort the array
sort $Found $Sorted

# Display the results.
echo "Sorted " $Sorted " items.*"
$i := 1
while $i <= $Sorted
    echo $Sorted[$i] "*"
    $i++
end

:Done
echo "That's all Folks!*"
```
