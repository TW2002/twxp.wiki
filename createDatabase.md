**Purpose:** Creates a new database with the specified name and size.

**Syntax:** createDatabase {Name} {Sectors} [Address] [ServerPort] [ListenPort] <Option=Value> ... 

{name}: The name of the database to be created.<br>
{sectors}: The size of the universe in sectors (0-30000).<br>
[Address]: Optionally specify the server address.<br>
[ServerPort]: Optionally specify the server port.<br>
[ListenPort]: Optionally specify the server protocol (default is Telnet).<br>
<Option-Value>: Additional settings to be configured

**Notes:** Additional options can be configured in the create command or with the [[editDatabase]] command.
           The database created is not automatically opened.

**Optional Parameter Names** 

ServerAddress - The name of the destination server.<BR>
ServerPort - The port of the destination server (default=2002).<BR>
ServerProtocal - The protocol of the destitution server (i.e. RLOGIN / Default = TELNET).<BR>
ListenPort - The port for clients to connect to (Default = 2300)<BR>
ServerProtocal - The protocol for client connections (always TELNET)<BR>
UseLoginScript - Boolean to enable login script (Default = False)<BR>
LoginScript - Name of the login script<BR>
LoginName - The name used to login to the TWGS.<BR>
Password' - The password used to login to the TWGS.<BR>
GameLetter - The gameletter to select from the main menu<BR>
IconFile - The icon file Name:Index to be displayed in the tray.<BR>

**Example:**
```
createDatabase "ClassicTW-GAmeA" 30000 "twgs.classictw.com" "LoginName=Micro" "Password=Meow" "GameLetter=A"
openDatabase "ClassicTW-GameA"
connect

createDatabase "ClassicTW-GameB" 30000
editDatabase "ClassicTW-GameB" "ServerAddress=twgs.classictw.com" "ServerPort=2002"
editDatabase "ClassicTW-GameB" "LoginName=Micro" "Password=Meow" "GameLetter=A"
openDatabase "ClassicTW-GameB"
connect
```