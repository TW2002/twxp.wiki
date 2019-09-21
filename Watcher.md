Watcher is a script that MUST be running in the bot.  Without it, many pieces on information for the bot will be wrong, and it will start behaving badly. 

Watcher keeps track of:
* Federation destorying fighters, setting AMTRAK sector param
* Players/Aliens destorying fighters
* Removing fighter sector param when twarp/pwarp fails
* Adding/Removing fighter sector param when pgrid message shows failure or success
* Clearing busts when someone else busts at a port
* Updating planet locations when pwarping
* Adding fighter params when manually laying fighters in a sector
* Capturing planet id when manually landing on a planet
* Capturing sector number when entering sector manually
* Captures port busts and fake busts
* Captures last rob port
* Capturing subspace channel changes
* Checks if bot is running, and if not, it starts it back up.  - IF YOU WANT THE BOT TO STAY KILLED, you must kill watcher.cts as well.

