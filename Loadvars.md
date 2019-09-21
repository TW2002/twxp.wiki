The loadvars subroutine is important to any new Mombot module you want to write.  It will save you a bunch of time and headache, and also sets up the help file creation as well.

The most often used variables are loaded in this routine.  If one is missing, you will need to add it manually. 

The list of variables loaded are:
<pre><code>
:loadVars
	loadVar $mode
	loadVar $command 
	loadVar $SWITCHBOARD~bot_name
	setVar  $bot_name $SWITCHBOARD~bot_name
	loadvar $planet~planet_file
	loadvar $ship~cap_file
	loadVar $user_command_line 
	loadVar $parm1
	loadVar $parm2
	loadVar $parm3
	loadVar $parm4
	loadVar $parm5
	loadVar $parm6
	loadVar $parm7
	loadVar $parm8
	loadVar $bot_turn_limit
	loadVar $PLAYER~unlimitedGame
	loadVar $MAP~stardock
	loadVar $MAP~rylos
	loadVar $MAP~alpha_centauri
	loadvar $MAP~home_sector
	loadvar $MAP~backdoor
	loadVar $silent_running
	loadVar $botIsDeaf
	loadvar $switchboard~self_command
	loadvar $planet~planet
	loadVar $password
	loadvar $letter
	loadVar $game~port_max
	loadVar $folder
	loadVar $game~photon_duration
</code></pre>