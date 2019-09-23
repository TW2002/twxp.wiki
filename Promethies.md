```
pro_AdjacentSpeedBuy.ts
-Purpose:
=Description: 
-Usage:
-Features:
-Notes:
-Example:

pro_AssetCheck.ts
-Purpose:
=Description: 
-Usage:
-Features:
-Notes:
-Example:

pro_BaseMove.cts
-Purpose:
=Description: 
-Usage:
-Features:
-Notes:
-Example:

pro_Bubble.cts
-Purpose:
=Description: 
ProBubble is user configurable (min/max bubble size) script used to find bubbles in a game and then provide a list of sectors in the bubbles.

A 20k game will require approx 2 minutes dependent on processor speed.

You MUST have an accurate ZTM (proZTM4 works well) for the script to be accurate.

As always, any feedback on the script (good or bad) is appreciated. Leave me a message on classicTW.com.
-Usage:
-Features:
-Notes:
-Example:

pro_cannondamage.cts
-Purpose:
=Description: 
-Usage:
-Features:
-Notes:
-Example:

pro_ecolonizer5.cts
-Purpose: A red/blue colonizing script
=Description: 
A red/blue colonizing script that uses twarp, bwarp/twarp back or ewarp/twarp back modes. Colonize a single planet or select specific planets in a sector to fill (start at sector prompt for all).

A window shows progress on cols moved, ore used, ore remaining from source, and time (thx dizturbed).

All jumps are fuse protected and blue options are only available when alignment allows fed jumps direct. A BTTW mode is available to bypass all safeties in regard to fusing to speed the script up. If BTTW is used, the monitoring window will close but all quantities are still monitored.

A help command to explain the menu options is available.
-Usage:
-Features:
-Notes:
-Example:

pro_EprobeRemote.cts
-Purpose:
=Description: 
-Usage:
-Features:
-Notes:
-Example:

pro_fueler.cts
-Purpose:
=Description: 
-Usage:
-Features:
-Notes:
-Example:

pro_gameassets.cts
-Purpose:
=Description: 
-Usage:
-Features:
-Notes:
-Example:

pro_GameInfo_4.cts
-Purpose:
=Description: 
A script for the sysOp to document their game information and allow a copy/paste of the output in the classictw.com and TWCentral.com forums.

The script outputs HTML files using CSS formatting to provide the Op pages to post on their own website.

Options allow for all game documentation to be placed on the same page or create seperate pages for each game. Information on the game can be a summary or full output that includes all ships and planets in the game.
Release Notes:
You can create all of the files internal to the game with the attached script provided your path is:
"C:\Program Files\Epic Interactive Strategy\TWGS\Game\TW25\ANSI\" with ANSI after each dir like TWxx (you may have to manually create the dir). The script will also provide HTML and forum formatting to post game info.
-Usage:
-Features:
-Notes:
-Example:

pro_GameOpen.cts
-Purpose:
=Description: 
-Usage:
-Features:
-Notes:
-Example:

pro_gd.cts
-Purpose:
=Description: 
-Usage:
-Features:
-Notes:
-Example:

pro_gt.cts
-Purpose:
=Description: 
-Usage:
-Features:
-Notes:
-Example:

pro_masscitbuilderv09.ts
-Purpose:
=Description: 
-Usage:
-Features:
-Notes:
-Example:

pro_md.cts
-Purpose:
=Description: 
-Usage:
-Features:
-Notes:
-Example:

pro_Monitor.cts
-Purpose:
=Description: 
-Usage:
-Features:
-Notes:
-Example:

pro_mt.cts
-Purpose:
=Description: 
-Usage:
-Features:
-Notes:
-Example:

pro_Ping.cts
-Purpose:
=Description: 
-Usage:
-Features:
-Notes:
-Example:

pro_Ping.ts
-Purpose:
=Description: 
A ping script that uses a 10 ping send to get the min/max/average pings. The script turns off messages and then restores them when the script completes. Comments about your ping are provided. ;)
Release Notes:
Formatting change and additional header information. Also optional file save of results that allows formattng as either pure text or classictw.com forum color text. A 5 second delay that runs a default "no file save" allows bot use.

--------------------------------
ProPing v1.6
Game: TWGameworld
Ran on: 09/27/08 @ 4:57:55 PM
--------------------------------
ping : 187 ms
ping : 203 ms
ping : 188 ms
ping : 187 ms
ping : 188 ms
ping : 172 ms
ping : 204 ms
ping : 172 ms
ping : 172 ms
ping : 234 ms
--------------------------------
Min: 172Max: 234 Average: 190
High/Low Removed Average: 187
Min:Max Split: 62
--------------------------------
Minimal Lag Detected

--------------------------------
Patience Hell! Time to SD someone!
--------------------------------
-Usage:
-Features:
-Notes:
-Example:

pro_planet_display.ts
-Purpose:
=Description: 
-Usage:
-Features:
-Notes:
-Example:

pro_Relog.cts
-Purpose:
=Description: 
-Usage:
-Features:
-Notes:
-Example:

pro_ScriptPack.txt
-Purpose:
=Description: 
-Usage:
-Features:
-Notes:
-Example:

pro_ShipAnalysis.cts
-Purpose:
=Description: 
-Usage:
-Features:
-Notes:
-Example:

pro_SSWarpSpec.ts
-Purpose:
=Description: 
-Usage:
-Features:
-Notes:
-Example:

pro_ZTM4.ts
-Purpose:
=Description: 
Although hard to read because of formatting: The script performed a 20k ZTM in 5 hours 1 minute in testing. Accuracy was 99.988% or missed 6 warps in a 52,595 warp universe.

Performance

20k Sub Zero Edit with 52595 Warps
Warp Spec written after 1st Pass
Monitoring: Who's Online, Warps Found, 7 Warps-In (slows it down)

Start Time: 17:04:22
Pass Time Required Warps Accuracy Elapsed Time Time
1 1:13:58 46183 87.808% 1:13:58 18:18:30
2 0:56:35 50088 95.233% 2:10:43 19:15:05
3 2:43:42 52471 99.764% 4:54:25 21:58:47
4 0:06:48 52589 99.988% 5:01:15 22:05:35

Note: Pass 1 uses an adaptive plotting method, and you may think,
based on the percent complete display, that it will take a
lot longer than the time above to finish,it won't. It may
take a few minutes longer depending on some factors, but
not to the extent you will be thinking.

Features

1. Bot friendly using a 10 second delay to run default settings

2. Restarts after a disconnect (you need your own relog script)

3. Option to save the warp spec after the first pass to a file.
This allows you to complete the first pass, automatically
create the warp spec, resume your ZTM, and allow you to email
the file to a corpie. Saved as (game name)warpSpec.txt.

4. SS warp spec send option when the ztm is completed. SS stays
active until killed. Option is automatic in bot or default
mode. Please make sure you have SS set. ;)

5. Ability to have corpies ZTM part of the universe (first selects
1 - xx, second selects xx to xxx, third selects xxx to SECTORS).

6. Option to view warps found during ZTM. This allows the user
to determine if they have found enough warps for whatever they
are wanting to do. The script will resume where it was stopped.

7. Option to view 7 warps-in found during 1st two passes.

8. Option to show who is online during ZTM interogation mode.

9. Computer or interogation mode (tested mainly with int mode).

10. Skips explored sectors to speed the ZTM up.

11. Data Options:
a. Write dead-end list.
b. Write 7 warps-in list.
c. Write SWATH warp data.
(Note SWATH updates when you run the ZTM this is
provided in the event a corpie only has SWATH)
d. Write a traffic analysis showing high traffic sectors
(Very high traffic may indicate a large bubble passes
through the sector).

12. Universe stats window showing the breakdown by number of sectors

Bug Fixes:

Additional windows opening on relog after a dropped connection.
Corp/split ztm mode, DE check checking all sectors.
-Usage:
-Features:
-Notes:
-Example:

pro_ZTMSpeed20.cts
-Purpose:
=Description: 
-Usage:
-Features:
-Notes:
-Example:

pro_ZTM_Speed.ts
-Purpose:
=Description: 
-Usage:
-Features:
-Notes:
-Example:

