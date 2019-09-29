```
Plot a `safe' course from one sector to another.
Displays the output over Subspace and writes to a file called
test_BESTCOURSE.txt in the TWX Root.

The first Parameter is the FROM sector, unless there is no second
parameter, in which case the first parameter is used as the
destination sector and the current sector is used as the FROM sector.
The second parameter is the destination sector.

This will check various courses and offer up a fully figged route if
available. If not, it will offer the route with the least enemy figs,
according to the database.

The heading will display DIRECT COURSE if the course did not require
any detours from the default path (mow or charge straight to it),
otherwise it will display BEST COURSE.

Use the GO parameter to accept the course and attempt to move there.
The GO option assumes you have NO SCANNERS or TWARP (like in a pod).
Use the GO option VERY carefully! (like as a last resort >:)
GO must be the last parameter on the command line.

Run the FIGS command before COURSE for better results.

Usage: > course [FROM SECTOR|TO SECTOR] {TO SECTOR} {go}
