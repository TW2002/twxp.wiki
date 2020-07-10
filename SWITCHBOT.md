Purpose: Kills previous bot, and loads the specified or next bot.

Syntax: switchBot [BotAlias] [BotName]

BotAlias - The alias of the desired bot as configured in "twxp.cfg".<BR>
BotName - Specify the name of the bot.

Notes: If BotAlias is not specified, the next bot in twxp.cfg will be loaded.<BR>
BotName will overite an existing bot name.

Example:
```delphi
switchBot "mom"
switchBot "zed" "archie"