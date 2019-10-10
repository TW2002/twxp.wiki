Purpose: Removes ANSI characters from a variable.

Syntax: stripANSI textVar ansiVar

textVar : A variable that will hold the resulting string. <BR>
ansiVar : An ANSI variable that will be stripped of ANSI codes.

Notes:

Example:
```delphi
setVar $StringANSI  ANSI_1 & "This " & ANSI_2 & "is " & ANSI_3 & "an " & ANSI_4 & "ANSI " & ANSI_5 & "String " 

stripANSI $StringText $StringANSI  

echo $StringANSI "*" ANSI_7
echo $StringText "*"