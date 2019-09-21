Purpose: Populates a user-specified array with the list of Sector Parameters that exist for the specified sector.

Syntax: listSectorParameters {sector} {ArrayName}

Notes: A variable matching the name of the array will be created to hold the count and size of the array. So if you named the array $array, then $array will equal the number of Sector Parameters, $array[1] will be the name of the first Sector Parameter, $array[2] the second, and so on.

Example:

# Delete all Sector Parameters from the Database
setVar $a 1
while ($a <= SECTORS)
	listSectorParameters $a $parms
	setVar $b 1
	while ($b <= $parms)
		setSectorParameter $parms[$b] ""
		add $b 1
	end
	add $a 1
end