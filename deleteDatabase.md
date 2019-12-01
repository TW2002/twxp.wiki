**Purpose:** Deletes the specified database, configuration, and optionally script data.

**Syntax:** deleteDatabase {Name} [DELETEALL]

{name}: The name of the database to be created.<br>
[DELETEALL]: If specified (in upper case), all script data files matching the database name will be deleted.<br>

**Notes:** warning - this action cannot be undone.

**Example:**
```
# Clear all databases - use with caution - all data will be deleted!
listDatabases $db
setVar $a 1
while ($a <= $db)
	deleteDatabase $db[$a] DELETEALL
	add $a 1
end
```