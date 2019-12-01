**Purpose:** Creates a new database with the specified name and size.

**Syntax:** editDatabase {option} {value}

{Option}: The name of the option to be modified.<br>
{value}: The value to be applied to the option.<br>

**Available Options:**

ServerAddress: The server address.<br>
ServerPort]: The server port.<br>
ServerProtocol: The server protocol (default is Telnet).<br>
ClientPort: The server port.<br>
ClientProtocol: The server protocol (default is Telnet).<br>
GameLetter: The letter for the game this database is for.<br>
TW Passwort: This option has not released in TW2002, but it is here just in case.<br>
GamePassword: The game password is a global password the Gameop can set on a gmae.<br>
LoginName: The name that will be used for login.<br>
Alias: The name that will be given to your character.<br>
password: The password required to enter the game.<br>
UseLoginScript: Specifies if a login script should be used.<br>
LoginScript: The name of the login script.<br>

**Notes:** The name and sectors options can only be set by the [[createDatabase]] command.

**Example:**
```
createDatabase ClassicTW-1 5000 twgs.classictw.com 2002

editDatabase "LoginName" "Micro"
editDatabase "Password" "Meow"
editDatabase "GameLetter" "A"

connect
```