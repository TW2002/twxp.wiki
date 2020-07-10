Purpose: Removes ANSI characters from a variable.

Syntax: stripANSI textVar ansiVar

textVar : A variable that will hold the resulting string. <BR>
ansiVar : An ANSI variable that will be stripped of ANSI codes.

Notes:

Example:
```delphi
setVar $StringANSI  "~BThis ~Cis ~Dan ~FANSI ~GString " 

stripANSI $StringText $StringANSI  

echo $StringANSI "*~0"
echo $StringText "*"