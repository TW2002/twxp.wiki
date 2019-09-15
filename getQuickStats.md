Purpose: Updates stats from the '/' command.

Syntax: updateQuickStats [silent]

silent: An optional paramater that will supress the output of this command.


Notes: updateQuickStats is pre-loaded library command that sends '/' and waits on the response.
TWX Extractor automatically parses the response any time quickstats is displayed and populates 
CURRENT* System Constants including CURRENTQUICKSTATS, which is a formated text that a bot can
display on the screen or send over SubSpace.

Example:

```delphi
updateQuickStats Silent
send "'*" CURRENTQUICKSTATS "*"
echo "ShipClass : " CURRENTSHIPCLASS
