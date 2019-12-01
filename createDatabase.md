Purpose: Creates a new database with the specified name and size.

Syntax: createDatabase {Name} {Sectors} [Address] [port] [protocol]

{name}: The name of the database to be created.
{sectors}: The size of the universe in sectors (0-30000).
[Address]: Optionally specify the server address.
[port]: Optionally specify the server port.
[protocol]: Optionally specify the server protocol (default is Telnet).

Notes: Additional options can be configured with the [[editDatabase]] command.

Example:
```
createDatabase ClassicTW-1 twgs.classictw.com 2002

editDatabase "LoginName" "Micro"
editDatabase "Password" "Meow"
editDatabase "GameLetter" "A"

connect
```