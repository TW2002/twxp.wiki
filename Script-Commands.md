Many of these commands exist only for internal use or backwards compatibility.

+  [[add]] - Adds a value to a variable.
+  [[addMenu]] - Adds a new TWX menu.
+  [[and]] - Performs a logical 'AND' on a variable.
+  [[branch]] - Tests a value and performs a conditional jump to a script label.
+  [[clearAllAvoids]] - Removes all sectors from TWX's internal Avoid list.
+  [[clearAvoid]] - Removes a single sector from TWX's internal Avoid list.
+  [[clearGlobals]] - Clears all global variables from memory.
+  [[clientMessage]] - Broadcast a block of formatted text to all connected telnet terminals.
+  [[closeMenu]] - Closes the open TWX menu.
+  [[connect]] - Connects TWX Proxy to a remote server.
+  [[cutLengths]] - Cuts the lengths of an array of strings.
+  [[cutText]] - Cuts a value out of a piece of text.
+  [[delete]] - Deletes a file.
+  [[disconnect]] - Disconnects TWX Proxy from the remote server.
+  [[divide]] - Performs mathematical division on a variable.
+  [[echo]] - Prints text to all connected telnet terminals.
+  [[fileExists]] - Checks to see if a file exists.
+  [[format]] - Formats a string for display.
+  [[getAllCourses]] - Populates an array with coarse plots from a specified sector.
+  [[getCharCode]] - Retrieves an ASCII character code from a single-character value.
+  [[getConsoleInput]] - Get input from a connected terminal without sending it to the remote server.
+  [[getCourse]] - Internally calculates a warp course using warp data in the TWX Proxy database.
+  [[getDate]] - Retrieves the date and stores it in a variable.
+  [[getDeafClients]] - Rtreieves the status of any deaf clients.
+  [[getDirList]] - Gets a list of files from a directory.
+  [[getDistance]] - Internally calculates the distance between two sectors through the use of the TWX Proxy Database.
+  [[getFileList]] - Populates a specified array with any files that match a specified Mask (like *.ts).
+  [[getInput]] - Gets a line of text from the user.
+  [[getLength]] - Retrieves the length of a block of text.
+  [[getMenuValue]] -Retrieve the display value of an existing menu.
+  [[getNearestWarps]] - Populates a specified array with surrounding sectors, sorted by distance.
+  [[getOutText]] - Retrieve any outgoing text from TWX Proxy's outgoing buffer.
+  [[getRnd]] - Generate a random number within a specified range.
+  [[getScriptVersion]] - Reports the version of the compiler used for a compiled script. (*.cts)
+  [[getSector]] - Retrieve the details of a specific sector from the TWX Proxy Database.
+  [[getSectorParameter]] - Retrieves a permanent user specified variable that has been assigned to a sector.
+  [[getText]] - Copies a value out of a line of text by using sub strings.
+  [[getTime]] - Retrieves the current system time, or a formatted value containing the time and/or date.
+  [[getTimer]] - Retrieves the Time Stamp Counter (RDTSC), which is the number of CPU ticks since power on.
+  [[getWord]] - Copies a specific word out of a line of text.
+  [[getWordCount]] - Counts the words in a string.
+  [[getWordPos]] - Finds the location of a value within a block of text.
+  [[gosub]] - Temporarily jumps to a block of code (or subroutine) with the ability to return to where it came from.
+  [[goto]] - Jumps to a different area within the script.
+  [[halt]] - Immediately and unconditionally terminates the script.
+  [[isEqual]] - Compares two values to see if they are equal.
+  [[isGreater]] - Compares two values to see if the first is greater than the second.
+  [[isGreaterEqual]] - Compares two values to see if the first is greater than or equal to the second.
+  [[isLesser]] - Compares two values to see if the first is less than the second.
+  [[isLesserEqual]] - Compares two values to see if the first is less than or equal to the second.
+  [[isNotEqual]] - Compares two values to see if they are not equal.
+  [[isNumber]] - Tests a value to see if it is a valid number.
+  [[killAllTriggers]] - Terminates all triggers in the script and its included subroutines.
+  [[killTrigger]] - Terminates a trigger.
+  [[killWindow]] - Unloads a script window.
+  [[listActiveScripts]] - Populates a user-specified array with a list of currently active scripts.
+  [[listAvoids]] - Populates a user-specified array with the list of internal Avoided sectors.
+  [[listSectorParameters]] - Populates an array with the list of Sector Parameters for the specified sector.
+  [[load]] -Loads a script from a file.
+  [[loadGlobal]] - Loads a variable from a global array without all that mucking around in INI files.
+  [[loadVar]] - Loads a variable from the config file associated with the current Database.
+  [[logging]] - Disables or enables TWX Proxy's logging feature while the script is running.
+  [[lowerCase]] - Converts all text within a variable to lower case.
+  [[MakeDir]] - Creates a directory.
+  [[mergeText]] - Concatenates two text values together to form one.
+  [[multiply]] - Performs mathematical multiplication on a variable.
+  [[openMenu]] - Activates an existing script menu or TWX Terminal Menu option.
+  [[or]] - Performs a logical 'OR' on a variable.
+  [[padLeft]] - Add spaces to the left of a variable.
+  [[padRight]] - Add spaces to the right of a variable.
+  [[pause]] - Pauses the script's execution, allowing it to wait for its triggers to activate.
+  [[processIn]] - Emulates incoming text from the remote server, activating matching Text and TextLine triggers.
+  [[processOut]] - Resumes processing out outgoing data that was trapped by a TextOutTrigger.
+  [[read]] - Reads a line of a text from a text file.
+  [[readToArray]] - Reads a text file directly into a TWX array.
+  [[RemoveDir]] - Removes a directory.
+  [[rename]] - Renames a file.
+  [[replaceText]] - Replaces a value, or set of values within a variable.
+  [[reqRecording]] - Ensures that data recording is turned ON.
+  [[return]]
+  [[round]]
+  [[saveGlobal]]
+  [[saveVar]]
+  [[send]]
+  [[setArray]]
+  [[setAvoid]]
+  [[setDeafClients]]
+  [[setDelayTrigger]]
+  [[setEventTrigger]]
+  [[setMenuHelp]]
+  [[setMenuKey]]
+  [[setMenuOptions]]
+  [[setMenuValue]]
+  [[setPrecision]]
+  [[setProgVar]]
+  [[setSectorParameter]]
+  [[setTextLineTrigger]]
+  [[setTextOutTrigger]]
+  [[setTextTrigger]]
+  [[setVar]]
+  [[setWindowContents]]
+  [[sound]]
+  [[splitText]]
+  [[stop]]
+  [[stripText]]
+  [[subtract]]
+  [[systemScript]]
+  [[trim]]
+  [[truncate]]
+  [[upperCase]]
+  [[waitFor]]
+  [[window]]
+  [[write]]
+  [[xor]]