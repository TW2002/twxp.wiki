Purpose: Creates a 2-dimensional array with all course plots and distances where the StartSector is the specified sector, and the EndSector is the 1st dimension index.

Syntax: getAllCourses {array} {sector}

{array}: The user-specified array to populate, and associated variable which will equal the static array's size. This need not pre-exist, and any existing values will be overwritten.

{sector}: The starting sector for all of the plots.

Notes: This is a useful command if you need multiple plots or distances from the same start sector. This command works comparably to getCourse. Be aware, the plots that are returned take into account any Avoids which may have been added to the internal Avoid list by the setAvoid command.

If you used this command with StarDock specified as the start sector, the first few array elements would be as follows:
```
$array[1] = the distance from SD to sector 1
$array[1][1] = the start sector (StarDock in this example)
$array[1][2] = the first hop in the course from StarDock to sector1
$array[1][3] = the second hop, and so on.
...
$array[2] = the distance from SD to sector 2
$array[2][1] = the start sector (StarDock again)
$array[2][2] = the first hop in the course from StarDock to sector2
... and so on.

Example:

# Locate all unfigged sectors 8 hops from Terra and show the course
setVar $hops 8
getAllCourses $courses 1
setVar $a 1
while ($a <= SECTORS)
	if ($courses[$a] = $hops) and ($figGrid[$a] = 0)
		echo "*" $a ", Course:"
		setVar $b 1
		while ($b <= ($courses[$a] + 1))
			echo "  " $courses[$a][$b]
			add $b 1
		end
	end
	add $a 1
end
```