```
Quasor Cannon Setter.
Enter the amount of damage you want to inflict for each cannon.
You can use M for millions or T or K for thousands.
Example: 100k = 100,000
If the result is below 1% after rounding it will be set to 1%.
If the result is above 100% after rounding it will be set to 100%.
Use OFF to set the cannon to 0%.
You must set the atmos cannon specifically, the sector cannon, if
left blank, will be set to the same damage as the atmos cannon.
The setting for the atmos cannon takes into account the cost of
the sector cannon blast.

Usage: > qset [ATMOS DAMAGE|off] {SECTOR DAMAGE|off}
