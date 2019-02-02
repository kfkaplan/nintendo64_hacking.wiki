# The “heartbeat” of Mario Kart 64

The byte 8018D3FB is a counter that counts from 00, 01, 02, 03, 04, 05 and then loops back around to 00 a few times a second.  In other words, the byte constantly counts from zero to five, then resets, so I call it the “heartbeat”.  You have six possible values constantly repeating regularly.  It appears to be related to the timer 8018D3FF nearby in the RAM, but I can’t figure out exactly the game is using it for.  It might be used for the timing and display of short animations like wheel smoke.

This is very useful because you can execute repeated events that turn on/off using a Gameshark conditional code (here I have chosen 05 but 00 -> 04 also should work).  A few times a second, 1/6 of the time the conditional will be true and the RAM write code (80 or 81) will be on, and 5/6 of the time the conditional will be false:

    D018D3FB 0005
    8XYYYYYY ZZZZ

You can also combine it with other equal to (D0 or D1) conditionals like so:

    DABBBBBB CCCC
    D018D3FB 0005
    8XYYYYYY ZZZZ

As an example, you can make player 1 hop repeatedly with the following code:

    D018D3FB 0005 //If heartbeat == 05
    80196505 0010 //Set button activator 2 for player 1 to press R to hop

# Querying the random number generator to trigger random events

Mario Kart 64 has a 2 byte unsigned int random number generator (RNG) that constantly updates every frame in the game.  This can be queried by Gameshark conditional (D) codes to cause the codes to execute memory writes to trigger events probabilisticly.

Mario Kart 64's RNG is the same as Super Mario 64's RNG.  This video explains how the RNG works https://www.youtube.com/watch?v=MiuLeTE2MeQ

The RNG memory address:

    802BA290

The 1 byte version RNG activation code triggers a random event about once every 10 seconds:

    D02ABA290 00??
    8???????? ????

The 2 byte version RNG activation code triggers a random event about 1-2 times per hour:

    D12ABA290 ????
    8???????? ????

Multiple activators with the same 80 or 81 memory write but pointing to different RNG values with the D0 or D1 conditional will increase the chance of an event occurring.
    