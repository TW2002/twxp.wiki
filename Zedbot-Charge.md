```
Moves the player to a destination sector without stopping.
This one moves fast, stopping for nothing. It's a safer alternative
to the mow command as it doesn't slow down to drop figs.
Various commands can be executed at the destination automatically.

Usage: > charge [SECTOR|SHORTCODE]{OPTIONS}
   or: > c [SECTOR|SHORTCODE]{OPTIONS}

      SECTOR - Destination sector number (1-SECTORS) or
   SHORTCODE - D for STARDOCK      - DB STARDOCK BACKDOOR
             - A for ALPHA         - AB ALPHA BACKDOOR
             - R for RYLOS         - RB RYLOS BACKDOOR
             - B for BASE          - TB TERRA BACKDOOR
             - S for SAFESECTOR
             - L for LASTSECTOR    - H  LAST HIT SECTOR
             - J for NEXT JUMP (requires test_JUMPLIST.txt)

     OPTIONS - G Gas               - K Kill
             - U Surround          - P Port
             - W WaveCap           - N {PLANETNUMBER} Land
             - C Cap               - V Call Saveme
             - X Holo-attack       - Z Buzz (1 fig waves)
             - E Clean             - M Run Macro
             - [BOTCOMMAND] Run a bot command with PARMS

Note: Options run in the following order if present:
      G E U W C Z K X M P N V
      P, N and V are mutually exclusive.
