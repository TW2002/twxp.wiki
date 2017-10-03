Here is an outline of alot of the features in TWX Proxy.  I'm sure you'll
learn many more tricks as you become more familiar with the program.
Remember that every menu has a help option (+) that you can use to get
more detailed information on things.  Use this well and you'll be conquering
the universe in no time at all.

The Terminal Menu:  

The terminal menu is one of the most useful and
most powerful functions of TWX Proxy.  To access it, press '$' in your
telnet program (this key can be changed in the setup dialog).  You
should see a 'Main>' prompt.  Press '?' at this prompt for a list
of menus you can go into.

Data menu:  This menu is where you perform queries on all the data
TWX Proxy has captured.  As of v2.04, TWX Proxy captures data from:

1.  Sector displays (when you display a sector your in)
2.  Holo scans
3.  Midwarp
4.  Density scans
5.  Computer warp lane calculation
6.  CIM warp lane calculation
7.  Ether probe sector display
8.  CIM warp display
9.  CIM port display
10. Fig Refresh
11. Port Reports (CR) and when porting
12. V-Screen (Stardock location if unknown)

There is also an advanced bubble finder here.  It can be used to display
a summary of the bubbles picked up during ZTM (or exploration).

Script menu:  This menu allows you to manage your scripts.  While you
can do anything in this menu by right clicking the TWX icon anyway,
it is still very useful to have as it speeds up working considerably.
If you have a script going berserk, its always much easier to punch
the keys $-S-X or $-Z rather than having to click through a bunch of menus.

Port menu:  This menu is just like the data menu, only it has options
specific to getting information on the ports TWX Proxy has picked up from
your port CIM download.

Setup menu:  All the items in this menu are just an in-terminal reflection
of what you get when you right click the TWX icon, then 'setup'.

Burst feature:  Definitely MY MOST USED FEATURE.  The burst feature
lets you send a number of keys all at once (in one network packet).
This lets you move as fast as the game can possibly allow.  To make
use of this feature, press 'B' from the 'Main>' prompt, then type
in a bunch of stuff and hit enter.  The enter key is depicted as
the hash '*' character.  So, to bust a planet off from the stardock,
you could type 'quy.*clzdyps'.  You can easily resend the last burst
sent by pressing 'R' from the 'Main>' prompt.

Quick loading scripts:  Pressing a number (1-9) from the 'Main>' prompt
will execute a script with the corrisponding name (i.e. 1 would trigger
1.ts to activate).


Scripts:

Easily one of the most useful (and most talked about) features of
TWX proxy is its scripting power.  TWX Proxy permits multiple scripts
to be run at the same time, script event binding, even time trigger
scripts.  Scripts are basic text files which contain a sequence
of conditions and commands which are interpreted by the program.
You can easily edit any TWX script (except encrypted ones) in any
text editor.  This means you can easily write your own.

I won't go too far into how the scripting language works in this
document as I would only be repeating myself.  For a proper reference,
right click on TWX, go to Help, then click on 'Scripting Reference'.


Message History:

The message history keeps a record of almost all messages you 
recieve in the game.  These messages are stored in a viewable way.  
To see them, right click the TWX icon, select 'View', then 'History'.


Logging:

If you have logging enabled, TWX Proxy will automatically save all
incoming data to file.  These files will be stored in the Logs
folder and named according to the time/date the file was created.
I use this feature to record EVERYTHING for later reference, purging
old logs manually after they've been around for more than a couple
of weeks.  This feature has saved me many times.



TWX Proxy has many features, some are more obvious than others.  If
you want to take full advantage of its power, its really a good idea
to learn the scripting language.  The best way to do this is to have
a good look over the open source pack1 scripts - you can open these
in notepad and modify them whenever you like.  You also get access
to a selection of very powerful and configurable routines that can be
called from scripts (the pack2 routines).  For an example of what can
be done with these routines, refer to the Script pack2 Reference.