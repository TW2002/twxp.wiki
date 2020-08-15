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

'''

The following system vars were added to hold quickstats data:

'''
    CURRENTTURNS - Returns the current number of TURNS remaining.
    CURRENTCREDITS - Returns the current number of Credits available.
    CURRENTFIGHTERS - Returns the current number of Fighters available.
    CURRENTSHIELDS - Returns the current number of Shields available.
    CURRENTTOTALHOLDS - Returns the total number of Holds in the current ship.
    CURRENTOREHOLDS - Returns the number of Holds containing Fuel Ore in the current ship.
    CURRENTORGHOLDS - Returns the number of Holds containing Organics in the current ship.
    CURRENTEQUHOLDS - Returns the number of Holds containing Equipment in the current ship.
    CURRENTCOLHOLDS - Returns the number of Holds containing Colonists in the current ship.
    CURRENTEMPTYHOLDS - Returns the number of Empty holds in the current ship.
    CURRENTPHOTONS - Returns the current number of Photons available.
    CURRENTARMIDS - Returns the current number of Armid Mines available.
    CURRENTLIMPETS - Returns the current number of Limpet Mines available.
    CURRENTGENTORPS - Returns the current number of Genesis Torpedoes available.
    CURRENTTWARPTYPE - Returns the current number of Photons available.
    CURRENTCLOAKS - Returns the current number of Cloaks available.
    CURRENTBEACONS - Returns the current number of Beacons available.
    CURRENTATOMICS - Returns the current number of Atomic Detonators available.
    CURRENTCORBOMITE - Returns the amount of Corbomite on the current ship.
    CURRENTEPROBES - Returns the current number of Either Probes available.
    CURRENTMINEDISR - Returns the current number of Mine Disrupters available.
    CURRENTPSYCHICPROBE - Returns TRUE (1) if the current ship has a Psychic Probe.
    CURRENTPLANETSCANNER - Returns TRUE (1) if the current ship has a Planet Scanner.
    CURRENTSCANTYPE - Returns the type of Long Range scanner on the current ship.
    CURRENTALIGNMENT - Returns the players current Alignment.
    CURRENTEXPERIENCE- Returns the players current Experience.
    CURRENTCORP- Returns the players current corp number.
    CURRENTSHIPNUMBER - Returns the number of the current ship.
    CURRENTSHIPCLASS - returns hte Class od the current ship.
    CURRENTQUICKSTATS - Returns a formatted string for use by Bots.
    CURRENTANSIQUICKSTATS - Returns a formatted string for use by Bots.
    CURRENTQS - Returns an unformatted string for use by Bots.
    CURRENTQSTAT - Returns an unformatted string for use by Bots.

