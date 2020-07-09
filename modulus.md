Purpose: Sets var to the remainder after dividing var by value.

Syntax: modulus var {value} 

var: The variable that will devide by the value.

{value}: The amount the variable will be devided by (must be a number <> 0).



Notes: This command is a typical way to perform basic mathematics within TWX script.

Since mathematical and logical operators were introduced in v2.00, it is also possible to add to a variable using the following method:

setVar $value ($value % 1)

Example:

calculate exactly how many trips we're making
and how much we're carrying on our last trip

```delphi
# Old style - will echo "7 % 4 = 3"
setVar $trips 7
modulus $trips 4
echo "7 % 4 = " $trips

# Since modulas is also an operator, it is not necessary to use "setVar"
$trips := 7
echo "7 % 4 = " ($trips % 4)

```
