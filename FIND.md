Purpose: Finds the specified value in an array of strings.

Syntax: Find (Array) (Value) (Index) [Start]

array: The source array to be searched.<BR>
value: The value to search for.<BR>
Index: A var to hold the index of the found item.<BR>
Start (Optional): The index of the found item where the search will start.<BR>

Notes: You can use find on a sorted or unsorted array of strings.

Example: 
```
# Create an array.
$Names[1] := "Fleet Admiral Clausewitz"
$Names[2] := "Captain Zyrain"
$Names[3] := "Captain Wilson"
$Names[4] := "Admiral Nelson"

# Search for the all occurances of "Captain".
$Start := 1
while True
    find $Names "Captain" $Index $Start

    if $Index = 0 
        # Find will return 0 if no matches were found.
        goto :Done
    else
        # Display the start index and matchine item.
        echo $Start " : " $Names[$Index] " found.*"
    end

    # Increment the start index.
    $Start++
end

:Done
echo "That's all Folks!*"
```
