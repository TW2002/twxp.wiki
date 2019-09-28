```
Cascaded Cannon Setter.
Sets the Sector cannons for all the planets in sector which have
cannons and fuel. The planets share the burden of delivering the
specified damage shot between them.
The parameter is the amount of damage to inflict on a ship if it
enters the sector.
You can use M for millions or T or K for thousands.
Example: 100k = 100,000

Also sets the atmospheric cannons to the specified damage.
Specify NOATMOS as the second parameter to leave the atmospheric
cannons as they are.
Specify ATMOSOFF as the second parameter to turn them OFF.

Start this command from the Citadel prompt.

Usage: > ccs [DAMAGE] {noatmos|atmosoff}
