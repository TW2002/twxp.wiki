Purpose: Creates a new database with the specified name and size.

Syntax: editDatabase {option} {value}

{Option}: The name of the option to be modified.
{value}: The value to be applied to the option.

Available Options
ServerAddress: The server address.
ServerPort]: The server port.
ServerProtocol: The server protocol (default is Telnet).
ClientPort: The server port.
ClientProtocol: The server protocol (default is Telnet).
GameLetter: The letter for the game this database is for.
TW Passwort: This option has not released in TW2002, but it is here just in case.
GamePassword: The game password is a global password the Gameop can set on a gmae.
LoginName: The name that will be used for login.
Alias: The name that will be given to your character.
password: The password required to enter the game.
UseLoginScript: Specifies if a login script should be used.
LoginScript: The name of the login script.

Notes: The name and sectors options can only be set by the [[createDatabase]] command.

Example:
```
createDatabase ClassicTW-1 twgs.classictw.com 2002

editDatabase "LoginName" "Micro"
editDatabase "Password" "Meow"
editDatabase "GameLetter" "A"

connect
```