**Purpose:** TWGS Login Script

**Description:** A login script for standard TWGS systems (tested for version 1.01.39).  Will enter in a user name, log into the game, passing all the messages, and deposit the user at the game command prompt.  To use, you will need to set the appropriate program variables:
```
    LOGINNAME - Your login name (to the TWGS system)
    PASSWORD - The password to your game account
    GAME - The letter of the game on the system
```
**Trigger Point:** On server connection.

**Other:** Useful to put this script in the 'Connection accepted'
                    program event if you need to log in quickly.