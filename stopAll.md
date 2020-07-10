Purpose: Stops all running scripts optionally including system scripts.

Syntax: stopAll System

System (optional): If this flag is present, system scripts will also be stopped.

Notes: This command will terminate all running scripts, except the script that called it. Use [[Halt]] to stop the currently running script.

Example:
```
# Shut everything down!
stopAll System
halt