```
Smart Passive Gridder.
Passively grids the universe, slowly, methodically, and
turn consciously.
Use  ON  as the first parameter. Optionally use the second
parameter to set the amount of turns to conserve.
Use the  HUNT  parameter to grid sectors owned by players who
are offline, or aliens.
Use the  RABID  parameter to grid enemy sectors regardless.
Use the  SR  parameter to engage the Sector Responder if attacked.
Use the  SS=XXX  parameter to broadcast high density
sectors over SS (where XXX is the minimum density).
Default is 500. Use ss=off to turn density broadcasting off.
Sectors are written to a file in the TWX root called
test_Z-SPG_HIGH_DENSITY_REPORT.txt.
The REFILL parameter will refill mines, limps, figs and
shields at STARDOCK as necessary.
The  CALL  parameter will do a CALL SAVEME when SPG stops.
The  RETURN  parameter will return you to base when done.
The SCRUB parameter will jump to your SAFESECTOR to clear limps,
and then to BASE. (SAFESECTOR and BASE must be set in Bot Options)

Use the tilde key to ABORT locally. Use the  OFF parameter
to ABORT remotely.

You can use the BRANCHES or FORKS parameter to display the number
of BRANCHES left. (and then exit SPG)

Start this command from the COMMAND prompt.

Usage: > spg [on|off|branches|forks] {MINTURNS} {ss=XXX|ss=off}
           {hunt|rabid} {sr} {refill} {call|scrub|return}
