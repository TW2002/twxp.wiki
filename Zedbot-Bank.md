```
Handle transactions with the Galactic Bank.
Use the D parameter to deposit, W to withdraw, or T to transfer.
Leave it blank to get a bank balance.
The second parameter is the amount to deposit or withdraw.
Leave it blank to use the maximum amount for a deposit or
withdrawal but it MUST be set for a transfer.

You can use M for millions or T or K for thousands.
Example: 100k = 100,000

Use the last parameter for the PLAYER NAME to transfer to.

Start this command from Stardock. (Command or Stardock prompt)
The bot will return to the previous prompt after the transaction
except for a bank balance when it will wait at the Galactic Bank.

Usage: > bank {d|w} {AMOUNT}
   or: > bank [t] [AMOUNT] [PLAYERNAME]
