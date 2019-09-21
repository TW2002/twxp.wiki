In the newest version of the bot, the commands write out their own help file.  For scripters who want to make their own script modules that do this, there is a nice couple of helper functions for this.  Here is a template to follow for any new scripts:
<pre><code>
	gosub :BOT~loadVars
	loadvar $GAME~ptradesetting


	setVar $BOT~help[1]  $BOT~tab&"           Planet Negotiate Trade Agrement          "
	setVar $BOT~help[2]  $BOT~tab&"           "
	setVar $BOT~help[3]  $BOT~tab&"    neg {f} {o} {e}    "
	setVar $BOT~help[4]  $BOT~tab&"                             "
	setVar $BOT~help[5]  $BOT~tab&"Options:"
	setVar $BOT~help[6]  $BOT~tab&"    {f}   sells as much fuel as possible"
	setVar $BOT~help[7]  $BOT~tab&"    {o}   sells as much organics as possible"
	setVar $BOT~help[8]  $BOT~tab&"    {e}   sells as much equipment as possible"
	setVar $BOT~help[9]  $BOT~tab&"                                                    "
	setVar $BOT~help[10] $BOT~tab&"          default is to sell all org and equip"
	setVar $BOT~help[11] $BOT~tab&"          "
	setVar $BOT~help[12] $BOT~tab&"           - Originally written by Cherokee"
	gosub :bot~helpfile

	setVar $BOT~script_title "Planet Negotiate"
	gosub :BOT~banner

	setVar $BOT~validPrompts "Citadel Planet"
	gosub :BOT~checkStartingPrompt
	setVar $startingLocation $player~CURRENT_PROMPT

       [INSERT CODE FOR SCRIPT HERE]


#INCLUDES:
include "source\module_includes\bot\loadvars\bot"
include "source\module_includes\bot\helpfile\bot"
include "source\module_includes\bot\banner\bot"
include "source\module_includes\bot\checkstartingprompt\bot"

</code></pre>

This will automatically write a new help file with the contents of the array as the file contents.  It auto formats and removed most problem characters. 

In addition, the helpfile include will also bring in switchboard, which is used to standardize output from the bot.  
<pre><code>
setvar $switchboard~message "Output this string*"
gosub :switchboard~switchboard
</code></pre>
This will autoformat the subspace message and/or echo to ansi depending on whether the bot is set to silent or not.