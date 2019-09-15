TWX Proxy Script Reference v2.04



Welcome to the TWX Proxy script reference. This document is designed specially for programmers, scripters, or just people that want to learn TWX Proxy a little better. Unfortunately there is currently no specification detailing language syntax or the internals of how things actually work, although easily the best way of learning this is to just read over the open source pack1 scripts or the unencrypted portions of the pack2 scripts and see how they work.


Contents



Script Commands

Many of these commands exist only for internal use or backwards compatibility.

+ [[Add|Add]]
+ [[addMenu]]
+ [[and|AND]]
+ branch
   clearAllAvoids
   clearAvoid
   clientMessage
   closeMenu
   connect
   cutText
   delete
   disconnect
   divide
   echo
   fileExists
   getAllCourses
   getCharCode
   getConsoleInput
   getCourse
   getDate
   getDistance
   getFileList
   getInput
   getLength
   getMenuValue
   getNearestWarps
   getOutText
   getRnd
   getScriptVersion
   getSector
   getSectorParameter
   getText
   getTime
   getTimer
   getWord
   getWordPos
   gosub
   goto
   halt
   isEqual
   isGreater
   isGreaterEqual
   isLesser
   isLesserEqual
   isNotEqual
   isNumber
   killAllTriggers
   killTrigger
   killWindow
   listActiveScripts
   listAvoids
   listSectorParameters
   load
   loadVar
   logging
   lowerCase
   mergeText
   multiply
   openMenu
   or
   pause
   processIn
   processOut
   read
   readToArray
   rename
   replaceText
   reqRecording
   return
   round
   saveVar
   send
   setArray
   setAvoid
   setDelayTrigger
   setEventTrigger
   setMenuHelp
   setMenuOptions
   setMenuValue
   setPrecision
   setProgVar
   setSectorParameter
   setTextLineTrigger
   setTextOutTrigger
   setTextTrigger
   setVar
   setWindowContents
   sound
   stop
   stripText
   subtract
   systemScript
   upperCase
   waitFor
   window
   write
   xor
Script Macros

Do not confuse script macros with commands. Although they are used in the same way, they differ on a technical level. These macros basically act as a substitute for groups of commands. They are a quick and easy way to write powerful scripts.

   IF
   INCLUDE
   WAITON
   WHILE
System Values

The system values can be accessed from anywhere in a script simply by using their name. Their values will change depending upon the environment.

   ALPHACENTAURI
   ANSI_0
   ANSI_1
   ANSI_10
   ANSI_11
   ANSI_12
   ANSI_13
   ANSI_14
   ANSI_15
   ANSI_2
   ANSI_3
   ANSI_4
   ANSI_5
   ANSI_6
   ANSI_7
   ANSI_8
   ANSI_9
   CONNECTED
   CURRENTANSILINE
   CURRENTLINE
   CURRENTSECTOR
   DATE
   FALSE
   GAME
   GAMENAME
   LICENSENAME
   LOGINNAME
   PASSWORD
   PORT.BUILDTIME
   PORT.BUYEQUIP[sector]
   PORT.BUYFUEL[sector]
   PORT.BUYORG[sector]
   PORT.CLASS[sector]
   PORT.EQUIP[sector]
   PORT.EXISTS[sector]
   PORT.FUEL[sector]
   PORT.NAME[sector]
   PORT.ORG[sector]
   PORT.PERCENTEQUIP[sector]
   PORT.PERCENTFUEL[sector]
   PORT.PERCENTORG[sector]
   PORT.UPDATED
   RAWPACKET
   RYLOS
   SECTOR.ANOMOLY[sector]
   SECTOR.BACKDOORCOUNT[sector]
   SECTOR.BACKDOORS[sector][index]
   SECTOR.BEACON
   SECTOR.CONSTELLATION
   SECTOR.DENSITY[sector]
   SECTOR.EXPLORED[sector]
   SECTOR.FIGS.OWNER[sector]
   SECTOR.FIGS.TYPE
   SECTOR.FIGS.QUANTITY[sector]
   SECTOR.LIMPETS.OWNER[sector]
   SECTOR.LIMPETS.QUANTITY[sector]
   SECTOR.MINES.OWNER[sector]
   SECTOR.MINES.QUANTITY[sector]
   SECTOR.NAVHAZ[sector]
   SECTOR.PLANETCOUNT[sector]
   SECTOR.PLANETS[sector][index]
   SECTOR.SHIPCOUNT[sector]
   SECTOR.SHIPS[sector][index]
   SECTOR.TRADERCOUNT[sector]
   SECTOR.TRADERS[sector][index]
   SECTOR.UPDATED[sector]
   SECTOR.WARPCOUNT[sector]
   SECTOR.WARPINCOUNT[sector]
   SECTOR.WARPSIN[sector][index]
   SECTOR.WARPS[sector][index]
   SECTORS
   STARDOCK
   TIME
   TRUE
Terminal Menu References

The terminal menu references are the names of the built-in TWX Terminal Menus. These menus can be accessed using the menu scripting commands (addMenu, setMenuValue, getMenuValue, etc)

   TWX_ACCEPTEXTERNAL
   TWX_BUBBLESIZE
   TWX_BURST
   TWX_CACHE
   TWX_CONNECT
   TWX_DATA
   TWX_DATABASE
   TWX_DATABASE_CREATE
   TWX_DATABASE_DELETE
   TWX_DATABASE_EDIT
   TWX_DATABASE_SELECT
   TWX_DATABASE_VIEW
   TWX_DUMPSCRIPTVARS
   TWX_EDITBURST
   TWX_EXIT
   TWX_HOLOSCAN
   TWX_KILL
   TWX_LISTACTIVE
   TWX_LISTDIRECTORY
   TWX_LISTENPORT
   TWX_LISTPORTS
   TWX_LISTUPGRADEDPORTS
   TWX_LOADLASTSCRIPT
   TWX_LOADSCRIPT
   TWX_LOCALECHO
   TWX_LOG
   TWX_LOGANSI
   TWX_MAIN
   TWX_PLOTCOURSE
   TWX_PORT
   TWX_RECONNECT
   TWX_REPEATBURST
   TWX_SCRIPT
   TWX_SCRIPTKEY
   TWX_SCRIPTTEXT
   TWX_SETUP
   TWX_SHOWANOM
   TWX_SHOWBACKDOORS
   TWX_SHOWBUBBLE
   TWX_SHOWBUBBLES
   TWX_SHOWCLIENTS
   TWX_SHOWDENSITY
   TWX_SHOWFIGS
   TWX_SHOWMINES
   TWX_SHOWPORT
   TWX_SHOWSECTOR
   TWX_SHOWSPECIALPORT
   TWX_SHOWTRADERS
   TWX_STOPALL
   TWX_STOPALLFAST
   TWX_TOGGLEDEAF
   TWX_TOTALSCANNED