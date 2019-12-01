**Purpose:** Uses the specified format string to format and insert values into the resulting string.

**Syntax:** formatString {var} {format} [{values...}]

{var}: A variable to hold the resulting string.<br>
{format}: A string that is used to define how the final string will appear.<br>
{values...}: A series of values that will be inserted into the resulting string.<br>

**Notes:** A limited version of this command is introduced in v2.6, but formatting is not supported. Any format specifiers (i.e. {0:C2}) will be ignored, because this type of formatting would be difficult to implement in Delphi.

TWX3 will process this command by passing it directly to the .net string.format command:
https://docs.microsoft.com/en-us/dotnet/api/system.string.format?view=netcore-3.0#Starting

You can also format a string literal as an interpolated string identified with the special $ character:
https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/interpolated

The interpolated version literally compiles into a formatString command, but it is generally easier to read and understand since there is no need to sequentially list arguments after the format string.

**Example:**
```
# Format a string containing the server address adn then echo...
stringFormat $var "Connecting to {0} on port {1}..." SERVERNAME SERVERPORT
echo $var

# Echo an interpolated string using $
echo $"Connecting to {SERVERNAME} on port {SERVERPORT}..."

# You can also include system snippets or snippets created with setQuickText
echo $"~5Connecting to ~1{SERVER}~5...~0*"

# Interpolated strings can be used as an argument for any command,
# including the new SetAutoTrigger command
SetAutoTrigger 11 "Please enter your" $"{PLAYER.LOGINNAME}*"
```
