```
<div class="text-red bg-red-light mb-2">
  .text-red on .bg-red-light
</div>
pro_AdjacentSpeedBuy.ts
=Description: Speedbuy from adjacent sectors. Select the products you want and the amount and it will speedbuy fuel, organics, and equipment w/o having to reset the script. Adjacent ports are shown by type and the port select will display quantities of product on-hand for selling.

pro_AssetCheck.ts
=Description: Script to output corp assets to SS. Includes fig and mine deployments, planet assets, ship assets and will check for overloaded bases.

The script can be ran from a Citadel, planet surface, or sector prompt.

Now bot friendly or friendly to those that use the default values for the report. A 5 second delay is used to allow a user to hit the ~ key to access the menu or let the script run with default values.

Additional deployed fighter information is provided to show the number of sectors with x warps that are figged. A ztm is needed for accurate game warps since the information is displayed as:
13,309 of 19,989 Sectors - 66.58% Coverage
with 1 Warp(s): 2,737 of 3,949 warps possible.
with 2 Warp(s): 3,597 of 6,357 warps possible.
with 3 Warp(s): 3,439 of 5,123 warps possible.
with 4 Warp(s): 2,154 of 2,896 warps possible.
with 5 Warp(s): 948 of 1,160 warps possible.
with 6 Warp(s): 434 of 505 warps possible.
584,706 Total Fighters Deployed

pro_BaseMove.cts
=Description: ProBaseMove will move all of your warpable planets in a sector to another sector of your choice using Twarp, Xport, or a combination of xport/twarp if you do not have enough ships to move the planets. Twarp mode is just that, move the planet, twarp back and repeats.

Limitations of xport range is based on the current ship you are in, other ships do not matter. Twarp will be used from the first ship that starts the xport sequence to move planets when more planets than ships exist.

An option to pickup sector fighters and place on the first warpable planet in the sector is provided. A single fighter will be left in the sector set to whatever the original was in regard to pers or corp.

You MUST have a planet scanner for this version to function. I may include a no-planet scanner required version for the future.

This script WILL reset CN9 to SPACE.

NOTE: This is the first release of this script and it is most likely not ID 10 T proof, but if you have problems just let me know.

pro_Bubble.cts
=Description: ProBubble is user configurable (min/max bubble size) script used to find bubbles in a game and then provide a list of sectors in the bubbles.

A 20k game will require approx 2 minutes dependent on processor speed.

You MUST have an accurate ZTM (proZTM4 works well) for the script to be accurate.

As always, any feedback on the script (good or bad) is appreciated. Leave me a message on classicTW.com.

pro_cannondamage.cts
=Description: A cannon damage script for use when mothing. Reports damage on SS and ore used for first moth when the ~ is pressed. Second moth will determine cannon settings, ore remaining and next cannon damage.

First moth report on SS:
Total blast 2371 points from 2 planet(s).
Planet 1 for 1346 points using 4038 units of ore
Planet 2 for 1025 points using 3075 units of ore

Second moth report on SS:
Total blast 2309 points from 2 planet(s).
Planet 1 damage: 1305 Cannons 03%
Ore Remaining: 126585 Next Blast: 1266

Planet 2 damage: 1004 Cannons 02%
Ore Remaining: 147588 Next Blast: 984

Release Notes:
Messages are displayed in a TWX window automatically as cannon hit occur. The subspace message is now sent using the ~ key to prevent sending messages at a bad time.

pro_ecolonizer5.cts
=Description: A red/blue colonizing script that uses twarp, bwarp/twarp back or ewarp/twarp back modes. Colonize a single planet or select specific planets in a sector to fill (start at sector prompt for all).

A window shows progress on cols moved, ore used, ore remaining from source, and time (thx dizturbed).

All jumps are fuse protected and blue options are only available when alignment allows fed jumps direct. A BTTW mode is available to bypass all safeties in regard to fusing to speed the script up. If BTTW is used, the monitoring window will close but all quantities are still monitored.

A help command to explain the menu options is available.

pro_EprobeRemote.cts
=Description: 

pro_fueler.cts
=Description: 

pro_gameassets.cts
=Description: 

pro_GameInfo_4.cts
=Description: 
A script for the sysOp to document their game information and allow a copy/paste of the output in the classictw.com and TWCentral.com forums.

The script outputs HTML files using CSS formatting to provide the Op pages to post on their own website.

Options allow for all game documentation to be placed on the same page or create seperate pages for each game. Information on the game can be a summary or full output that includes all ships and planets in the game.
Release Notes:
You can create all of the files internal to the game with the attached script provided your path is:
"C:\Program Files\Epic Interactive Strategy\TWGS\Game\TW25\ANSI\" with ANSI after each dir like TWxx (you may have to manually create the dir). The script will also provide HTML and forum formatting to post game info.

pro_GameOpen.cts
=Description: The script allows the sysOp to open games at a preset time.

Bang a closed game, log in through admin, start the script and select the game(s) to open, set the hour, set the minutes (two digit) and select start.

Eliminate RL from preventing your opening your games at the advertised time.

pro_gd.cts
=Description: 

pro_gt.cts
=Description: 

pro_masscitbuilderv09.ts
=Description: # move cols/product to planet from a donor planet for Citadel upgrade
 Enhancements planned:
 done (1) Auto generation of the sectors/planets from the TL - list saved to file
 (2) Checking against the upgrade tracking to see if a trip to a sector is required - ignoring L6 and upgrades in progress
 done (3) Window status of donar planet, x of y sectors done status, current fill planet status
 done (4) Possibly the use of a second planet if the first runs low on cols/product.
 done (5) Generation of best route
 Done (6) Turns monitoring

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

