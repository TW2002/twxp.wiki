**Purpose:** Gets the difference between two Unix/Julian Datetimes.

**Syntax:** getDateTimeDiff {DateTime}

{Difference}: The name of the var to hold the current Unix/Julian DateTime.

Notes: You can compare two Unix/Julian DateTimes with [[dateTimeDiff]].
       A Unix/Julian DateTime is the total number of seconds since January 1, 1970.

**Example:**
```
# Get the Unix/Julian DateTime and save it.
getDateTime $Start
saveVar $Start

# At a later time load the previos $Start DateTime,
# and a get a new $End DateTime.
saveVar $Start
getDateTime $End

# Compare the two DateTimes, returns 'dd:hh:mm:ss'.
dateTimeDiff $Diff $Start $End
echo $Diff "*"

# You can also specift the part of the date you want.
dateTimeDiff $Diff $Start $End "Days"
echo $Diff "*"
dateTimeDiff $Diff $Start $End "Hours"
echo $Diff "*"
dateTimeDiff $Diff $Start $End "Mins"
echo $Diff "*"
dateTimeDiff $Diff $Start $End "Secs"
echo $Diff "*"
```