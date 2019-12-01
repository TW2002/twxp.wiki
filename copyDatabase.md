**Purpose:** Copies an existing database with the specified name and loads the new database.

**Syntax:** copyDatabase {SourceName} {DestName} 

{SourceName}: The name of the database to be copied.<br>
{DestName}: The name of the destination database.<br>

**Notes:** Options can be configured with the [[editDatabase]] command after a database is copied. 
The new database is automatically loaded and selected.

**Example:**
```
copyDatabase "DefaultDB" "ClassicTW-1"

editDatabase "ServerName" "twgs.classictw.com"
editDatabase "ServerPort" 2002
editDatabase "LoginName" "Micro"
editDatabase "Password" "Meow"
editDatabase "GameLetter" "A"

connect
```