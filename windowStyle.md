Code Example:
```
    window meow 300 200 "Meow" NOSCALE
    windowStyle meow COLOR "$FFFFFF" "$402020" 
    windowStyle meow FONT "Courier New" 12 STRIKEOUT underline
    windowStyle meow POS bottom right 5
    appendWindow meow "Greetings Programs...**"

    sleep 1
    clearWindow meow
    appendWindow meow "END-OF-LINE!!! Program.**"
```