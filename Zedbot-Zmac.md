Runs a macro of move commands a number of times.
This command requires that one of the bot move commands are called in
the macro as it waits for the 'Arrived at' and 'did not arrive at'
messages from the move commands before continuing each iteration.
The first parameter is the number of times to execute.
The rest of the command line is the macro.
Use an asterisk (*) to signify a press of the ENTER key.
Use (^m) to signify a belated press of the ENTER key.

Use the BACKSPACE key to ABORT.

Used with the J option of the move hotkeys.

Usage: > zmac [ITERATIONS] [MACRO STRING]
