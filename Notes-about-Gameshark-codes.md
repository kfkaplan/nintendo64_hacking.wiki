# Notes about Gameshark conditional statements

Equal to conditional codes (e.g., D0XXXXXX YYYY) can stack.  This includes the 1 byte D0 and 2 byte D1 versions.

You can make codes that look like this where all the conditions must be met before the RAM write (80 or 81) code executes.  This is the same as a logical AND.


    D0XXXXXX YYYY
    D0XXXXXX YYYY
    D1XXXXXX YYYY
    8XYYYYYY ZZZZ


Unfortunately, it seems that the not equal versions of these conditionals D2 and D3 are not stackable.  You can only include one of these before the RAM write 80 or 81 code that executes when a condition is not met.

# Notes about Gameshark code injection and looping

Gameshark codes execute in an infinite loop.  Somehow, the Gameshark injects its own executable code into the N64 that picks off a few CPU cycles periodically to do its own thing (like a retrovirus).  The entire sequence of code in a block appears to execute one line after another before letting the N64 do its own thing for a while and then looping back to the top of the code block to execute again.

    N64 processor does stuff and updates all the memory
    Gameshark code block starts executing
    Gameshark block line 1 checks or updates memory address
    Gameshark block line 2 checks or updates memory address
    ect……
    Gameshark code block ends
    Go back to top….

This means that lines that check the RAM (D0, D1, D2, D3) or write to the RAM (80, 81, 88, 89) affect all subsequent lines below themselves inside a Gameshark code block.  The order of the lines in a code block matters.   Especially for complicated Gameshark codes with multiple lines that check and/or update the same memory address.

In the example below, the byte at AAAAAA is set to CC so the conditional following it never execute the line after that.

    80AAAAAA 00CC
    D0AAAAAA 00BB //This conditional will never execute the next line since byte AAAAAA will always equal CC
    80DDDDDD 00EE

You can string conditional statements together such that if the first one executes, the subsequent conditionals can check the memory address modified by the previous conditional and then execute an additional line.  This is equivalent to having a single if statement executing multiple lines.

    D0AAAAAA 00BB //If AAAAAA == BB
    80CCCCCC 00DD //set CCCCCC to DD
    D0CCCCCC 00DD //if CCCCCC == DD
    80EEEEEE 00FF //set EEEEEE to FF (this only occurs if AAAAAA == BB)

You can force a memory address to some default value and then modify it temporarily when some condition is met.  When the Gameshark code block loops back around again, the memory address goes back to the default value you set if the condition is no longer met.

    80AAAAAA 00BB  //Normally AAAAAA is set to BB by default
    D0CCCCCC 00DD //But if CCCCCC == DD
    80AAAAAA 00EE  //Temporarily change AAAAAA to EE


# Bitwise logic examples with the Gameshark

NOT

    D2AAAAAA 00XX //If NOT AAAAAA == XX 
    80CCCCCC 00ZZ //Set CCCCCC to ZZ


AND:

    D0AAAAAA 00XX //If AAAAAA == XX
    D0BBBBBB 00YY //AND if BBBBBB == YY
    80CCCCCC 00ZZ //Set CCCCCC to ZZ

OR:

    D0AAAAAA 00XX //If AAAAAA == XX 
    80CCCCCC 00ZZ //Set CCCCCC to ZZ
    D0BBBBBB 00YY //OR if BBBBBB == YY
    80CCCCCC 00ZZ //Set CCCCCC to ZZ


By setting a single memory address with a logic statement, you can then use conditionals on that memory address to execute subsequent lines of code.  The single memory address can also be an empty memory address unused by the game, which can be used to make the Gameshark do even more complex bitwise operations such as XOR.

AND EXECUTING MULTIPLE LINES:

    D0AAAAAA 00XX //If AAAAAA == XX
    D0BBBBBB 00YY //AND if BBBBBB == YY
    80CCCCCC 00ZZ //Set CCCCCC to ZZ
    D0CCCCCC 00ZZ //If CCCCCC == ZZ
    Do something…
    D0CCCCCC 00ZZ //If CCCCCC == ZZ
    Do something else…
    D0CCCCCC 00ZZ //If CCCCCC == ZZ
    And so on and so forth…

OR EXECUTING MULTIPLE LINES:

    D0AAAAAA 00XX //If AAAAAA == XX 
    80CCCCCC 00ZZ //Set CCCCCC to ZZ
    D0BBBBBB 00YY //OR if BBBBBB == YY
    80CCCCCC 00ZZ //Set CCCCCC to ZZ
    D0CCCCCC 00ZZ //If CCCCCC == ZZ
    Do something…
    D0CCCCCC 00ZZ //If CCCCCC == ZZ
    Do something else…
    D0CCCCCC 00ZZ //If CCCCCC == ZZ
    And so on and so forth…

XOR:

    80AAAAAA 0000 //AAAAAA is an unused mem address set to 00 by default, this acts as the value for checking if the OR is true or not
    D0CCCCCC 00DD //If CCCCCC == DD
    80AAAAAA 0001 //Set AAAAAA to 01
    D0EEEEEE 00FF  //if EEEEEE == FF
    80AAAAAA 0001 //Set AAAAAA to 01
    D0CCCCCC 00DD //If CCCCCC == DD and…
    D0EEEEEE 00FF  //if EEEEEE == FF
    80AAAAAA 0001 //Set AAAAAA to 00
    D0AAAAAA 0001 //If AAAAAA == 01 (CCCCCC == DD XOR EEEEEE == FF)
    80GGGGGG 00FF //Set GGGGGG to 01
    D0AAAAAA 0001 //If AAAAAA == 01….
    …execute more lines if you want….


# FAQ:

## How do you hack?
I use a Gameshark Pro 3.3 and real hardware.  I find the Gameshark’s built in memory viewer/modifier extremely useful.  I stare at codes and notes on the internet, and I keep my own notes.  I typically type up codes I want to test and then check them a few times before going through the trouble of typing them into the Gameshark.

## Does it take a long time to type in Gameshark codes?
Yes.  I am thinking about getting an old PC and the wire that connects to the Gameshark to speed up the process.  Modifying and testing codes on the fly requires constantly cycling the power on and off.