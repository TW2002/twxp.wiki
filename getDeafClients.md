getDeafClients


Purpose: Rtreieves the status of any deaf clients.

Syntax: getDeafClients var

var: A variable that will contain TRUE if any dead clients are found.

Notes:

Example:
```delphi
getDeafClients $Deaf
if $Deaf = FALSE then
  ToggleDeaf
end