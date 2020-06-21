# New Features

+ [[Quick Script Loader]] - Quickly load your favorite scripts off the menu.
+ [[Bot Loader]] - Load your favorite bot, killing support scripts used by other bots.
+ [[Notification Icons]] - Now you can now change the Icon for each database.
+ [[Update Checker]] - Make sure you are running the latest version.
+ [[RLogin Support]] - Connect to a TWGS that is listening for RLogin connections.
+ [[Remote Connections]] - Connect to proxy from multiple remote locations.
+ [[Streaming Mode]] - Obscure sector numbers for live streaming.

<!-- # Library Commands

Need an efficient way to do common tasks without all that mucking around in #include files?

Library commands are scripts that can optionally be pre-loaded and are ready for use by any script. 
Since they not actually part of your script, library commands do not increase the size of your compiled 
script, and do not require complex variable formatting like include files. Pre-loading Library commands 
makes them a fast and efficient way to get work done, since they are loaded before your script even runs.
Weather you just need to read QuickStats, catalog ships and planets, or kill the player that just hit 
your grid, library commands are your answer.

+  [[catalogShips|Not Implimented]] - Not Implimented Yet :(
+  [[catalogPlanets|Not Implimented]] - Not Implimented Yet :(
+  [[getCurrentShip|Not Implimented]] - Not Implimented Yet :(
+  [[getPrompt|Not Implimented]] - Not Implimented Yet :(
+  [[getStatus|Not Implimented]] - Not Implimented Yet :(
+  [[getQuickStats]] - Updates stats from the '/' command.
+  [[gridKill|Not Implimented]] - You wish :)  -->

# Commands Added in 2.06

+  [[addQuickText]] - Sets text snippets for [[echo]].
+  [[clearGlobals]] - Clears all global variables from memory.
+  [[clearQuickText]] - Clears text snippets for [[echo]].
+  [[copyDatabase]] - Copies an existing database with the specified name and loads it.
+  [[createDatabase]] - Creates a new database with the specified name and size.
+  [[deleteDatabase]] - Deletes an existing database, configuration, and script data.
+  [[dirExists]] - Checks to see if a directory exists.
+  [[editDatabase]] - Edits the details of an existing database.
+  [[find]] - Finds the specified value in s sorted array.
+  [[getBotList]] - Retrieves a list of all available Bots.
+  [[getDeafClients]] - Retrieves the status of any deaf clients.
+  [[listDatabases]] - Retrieves a list of active databases.
+  [[loadGlobal]] - Loads a variable from a global array.
+  [[modulus]] - Calculates the remainder of a division operation.
+  [[reqversion]] - Will halt script if the TWX version is to old.
+  [[saveGlobal]] - Saves a variable to a global array.
+  [[selectDatabase]] - Selects and loads and existing database.
+  [[setAutoTrigger]] - Creates a trigger that will respond to the event instead of jumping to a label.
+  [[setDeafClients]] - Sets the deaf status on all clients.
+  [[sort]] - Sorts a two dimensional array by selected column.
+  [[stripANSI]] - Removes ANSI characters from a variable.
+  [[switchBot]] - Kills previous bot, and loads the specified or next bot.
+  [[updateQuickStats]] - Updates stats from the '/' command.

New [[System Variables]] to hold [[QuickStats|updateQuickStats]] data and a few others.

# Commands Added in 2.05

+  [[cutLengths]] - Cuts the lengths of an array of strings.
+  [[format]] - Applies a specified format to a string.
+  [[getDirList]] - Gets a list of files from a directory.
+  [[getWordCount]] - Counts the words in a string.
+  [[MakeDir]] - Creates a directory.
+  [[padLeft]] - Add spaces to the left of a variable.
+  [[padRight]] - Add spaces to the right of a variable.
+  [[RemoveDir]] - Removes a directory.
+  [[setMenuKey]] - Sets the menu key used to activate TWX.
+  [[splitText]] - Splits a string into an array of words.
+  [[trim]] - Removes leading and trailing spaces from a string.
+  [[truncate]] - Calculates the integral part of a specified decimal number.
