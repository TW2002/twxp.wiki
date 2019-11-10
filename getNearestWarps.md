Purpose: Populates a specified array with surrounding sectors, sorted by distance.

Syntax: getNearestWarps {array} {sector}

Notes: This command allows for simple Nearest-Item searches, without the need to create and maintain a breadth-first search structure. Be aware that this command takes into account any Avoids that may have been set using setAvoid. A variable matching the array name will be created with the size of the array, and the array will not necessarily have a size of Sectors.

Example:
```
# Find the closest figged sector
getNearestWarps $nearArray CURRENTSECTOR
setVar $i 1
while ($i <= $nearArray)
	setVar $focus $nearArray[$i]
	if ($figGrid[$focus] > 0)
		echo "*NearFig: " $i "*"
		return
	end
	add $i 1
end