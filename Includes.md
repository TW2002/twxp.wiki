The new bot is using includes for almost everything.  If you want to create a new module for the bot, you may find using one of the includes in the source will be quicker and more stable.  Here are an example of some of the included routines available:

<pre><code>
#INCLUDES:
include "source\module_includes\bot\loadvars\bot"
include "source\module_includes\bot\helpfile\bot"
include "source\module_includes\bot\banner\bot"
include "source\bot_includes\player\quikstats\player"
include "source\bot_includes\player\getinfo\player"
include "source\bot_includes\planet\getplanetinfo\planet"
include "source\bot_includes\ship\getshipcapstats\ship"
include "source\bot_includes\ship\getshipstats\ship"
include "source\bot_includes\planet\landingsub\planet"
include "source\bot_includes\planet\landonplanetentercitadel\planet"
include "source\bot_includes\player\buy\player"
include "source\bot_includes\player\commasize\player"
</code></pre>

Place the include you wish to use at the bottom of the script file, as shown above.  The best way I have found to do this is to place the .ts file you want to compile in the location you want the command to live.  Example: /modes/grid/clear.ts

Then you can use the compile_all.bat or compile_modes.bat in the main mombot directory to automatically compile.