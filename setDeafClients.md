Purpose: Sets the deaf status on all clients.

Syntax: setDeafClients var

var: An optional variable that will wake clients if set to FALSE.
By default the command will deafen all clients.

Notes:

Example:
```delphi
setDeafClients
  echo "Processing CIM Ports..."
  send "^r"
  waitfor ":"
setDeafClients FALSE
