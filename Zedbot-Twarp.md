```
TWarps the player to a destination sector.
If the destination is unfigged it will attempt to TWarp adjacent
and then move into the destination sector.
Will TWarp direct into fedspace if Alignment is >= 1000.
Various commands can be executed at the destination automatically.

Usage: > twarp [SECTOR|SHORTCODE]{OPTIONS}
   or: > t [SECTOR|SHORTCODE]{OPTIONS}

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
