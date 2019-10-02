Purpose: Pauses script execution, waiting for a certain string of text from the remote server before continuing.

Syntax: waitFor {value}

{value}: The value to wait for.

Notes: If a trigger activates while this command is active, the command is immediately forgotten.

There is no reason why this command should be used instead of a trigger, except for the fact that it is easier to manage.

--- Micro --- I think you might not get what you are expecting if you use this command, in particular, the CURRENT_LINE system variable will  not contain the line that triggered the command. I recommend using [[setTrigger]] or [[waitOn]] instead. Please read Shadows Comments under [[WaitOn]] for further information.

Example:
```
waitfor "(ENTER for none):"
send LoginName "*"
waitfor "Trade Wars 2002 Game Server"
send Game
waitfor "module now loading."
send "*t***" Password "*"
```
