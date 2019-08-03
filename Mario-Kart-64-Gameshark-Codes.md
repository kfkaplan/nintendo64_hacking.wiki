# Table of contents

* [Disable music](#disablemusic)

* [CPU racers endlessly spawn items](#cpuspamitems)

* [Always get item ??](#alwaysgetitem)

* [Cup Course Customizer](#cupcoursecustom)

* [Course Randomizer](#randocup)

* [Random points awarded in GP mode](#randopoints)

* [Randomly Scaled Tracks](#randoscale)

* [Frog Mode](#frog)

* [Chaos Edition](#chaos)

* [VS Mode CPU Bots](#vsbots)

* [Replace Green & Red Shells With Blue Shells](#shellswap)

* [Random Mushroom Boosts](#randshrooms)

* [Always Mushroom Boosting](#alwaysshrooms)

* [Fixes and Enhancements](#enhancements)
  * [Disable anti-aliasing](#disableaa)
  * [Widescreen](#widescreen)
  * [Can Choose Same Characters in Multiplayer](#samechars)
  * [Music in 3 and 4 Player Mode](#multiplayermusic)
  * [Music Bug Fix](#musicfix)
  
<a name="disablemusic"/>

# Disable music

Disables nearly all the music in the game.  Some item jingles like the lightning bolt, ghost, and stars in multiplayer still play music, but the rest of it is completely disabled.

```
Set music volume to zero (by Triclon)
811930D0 0000
811930D2 0000
811930D4 0000
811930D6 0000

No race starting sound effects (by HyperHacker?)
803B03CB 0000

No star jingle (by Triclon)
803B03CE 0000

No GP results screen music (by Triclon)
803B0410 0000

No music when you lose GP mode and have to restart a race and no music for VS and battle modes mode results screen (by Triclon)
813B03CC 0000

No trophy music (by Triclon)
803B03D3 0000
```

<a name="cpuspamitems"/>

# CPUs endlessly spawn items

This is the opposite of Parasyte's "CPU Racers Never Use Items" code. CPUs always spawn items, and turn the track into a banana and fake item box filled mess.  Combine with the "Always get item ??" code to make the CPUs constantly spawn a single item (such as fake item boxes).

Watch the videos:

https://youtu.be/CK8GFcHUpU4

https://youtu.be/TxiHyRX-1xc

```
8101ACE0 2400
8101ACF0 2400
8101AD08 2400
8101AD20 2400
```

<a name="alwasygetitem"/>

# Always get item ??

This code preempts the game's random item generation so that you always get item ??.  This modifies the second to last line in the "Get Random Item" function's ASM (documented here: https://github.com/abitalive/MarioKart64/blob/master/Notes/item_rng.txt) where the register $v0 stores the random item returned.

```
8107AF34 2402
8107AF36 00??

??=
00: Nothing
01: Single Banana
02: Multi Bananas
03: Single Green Shell
04: Triple Green Shell
05: Single Red Shell
06: Triple Red Shell
07: Blue Shell
08: Lightning Bolt
09: Fake Item Box
0A: Star
0B: Ghost
0C: Single Mushroom
0D: Two Mushrooms
0E: Three Mushrooms
0F: Super Mushroom
```

<a name="cupcoursecustom"/>

# Cup Course Customizer

I have created a little online javascript utility that generates Gameshark codes to customize the cups and courses in the game.  It should work in any browser.  It also lets you set the number of courses per cup.  If you want more than 4 courses per cup, you can only play 1 cup, but you can play up to 16 courses for an All Cups Tour.

Link to the cup course customizer: https://kfkaplan.github.io/nintendo64_hacking/mario_kart_64_cup_builder.html

This is based on my notes on modifying a Cup's courses: https://github.com/kfkaplan/nintendo64_hacking/wiki/Notes-for-Mario-Kart-64#cup-courses

<a name="randocup"/>

# Course Randomizer

Play a GP cup with four random courses or VS. mode with random courses.  How it works is I mapped out where in RAM the grand prix course order is stored, and then used a bunch of random number generator queries to scramble the Mushroom Cup.  The first line of code forces you to play the Mushroom Cup and the rest of it is random number generator queries to scramble the Mushroom Cup's course order.

Notes on the random number generator: https://github.com/kfkaplan/nintendo64_hacking/wiki/Notes-for-Mario-Kart-64#querying-the-random-number-generator-to-trigger-random-events

Notes on modifying a Cup's courses: https://github.com/kfkaplan/nintendo64_hacking/wiki/Notes-for-Mario-Kart-64#cup-courses

    8018EE09 0000
    D02BA290 00B0
    810F2BB4 0000
    D02BA290 00B1
    810F2BB4 0001
    D02BA290 00B2
    810F2BB4 0002
    D02BA290 00B3
    810F2BB4 0003
    D02BA290 00B4
    810F2BB4 0004
    D02BA290 00B5
    810F2BB4 0005
    D02BA290 00B6
    810F2BB4 0006
    D02BA290 00B7
    810F2BB4 0007
    D02BA290 00B8
    810F2BB4 0008
    D02BA290 00B9
    810F2BB4 0009
    D02BA290 00BA
    810F2BB4 000A
    D02BA290 00BB
    810F2BB4 000B
    D02BA290 00BC
    810F2BB4 000C
    D02BA290 00BD
    810F2BB4 000D
    D02BA290 00BE
    810F2BB4 000E
    D02BA290 00BF
    810F2BB4 0012
    D02BA290 00C0
    810F2BB6 0000
    D02BA290 00C1
    810F2BB6 0001
    D02BA290 00C2
    810F2BB6 0002
    D02BA290 00C3
    810F2BB6 0003
    D02BA290 00C4
    810F2BB6 0004
    D02BA290 00C5
    810F2BB6 0005
    D02BA290 00C6
    810F2BB6 0006
    D02BA290 00C7
    810F2BB6 0007
    D02BA290 00C8
    810F2BB6 0008
    D02BA290 00C9
    810F2BB6 0009
    D02BA290 00CA
    810F2BB6 000A
    D02BA290 00CB
    810F2BB6 000B
    D02BA290 00CC
    810F2BB6 000C
    D02BA290 00CD
    810F2BB6 000D
    D02BA290 00CE
    810F2BB6 000E
    D02BA290 00CF
    810F2BB6 0012
    D02BA290 00E0
    810F2BB8 0000
    D02BA290 00E1
    810F2BB8 0001
    D02BA290 00E2
    810F2BB8 0002
    D02BA290 00E3
    810F2BB8 0003
    D02BA290 00E4
    810F2BB8 0004
    D02BA290 00E5
    810F2BB8 0005
    D02BA290 00E6
    810F2BB8 0006
    D02BA290 00E7
    810F2BB8 0007
    D02BA290 00E8
    810F2BB8 0008
    D02BA290 00E9
    810F2BB8 0009
    D02BA290 00EA
    810F2BB8 000A
    D02BA290 00EB
    810F2BB8 000B
    D02BA290 00EC
    810F2BB8 000C
    D02BA290 00ED
    810F2BB8 000D
    D02BA290 00EE
    810F2BB8 000E
    D02BA290 00EF
    810F2BB8 0012
    D02BA290 00F0
    810F2BBA 0000
    D02BA290 00F1
    810F2BBA 0001
    D02BA290 00F2
    810F2BBA 0002
    D02BA290 00F3
    810F2BBA 0003
    D02BA290 00F4
    810F2BBA 0004
    D02BA290 00F5
    810F2BBA 0005
    D02BA290 00F6
    810F2BBA 0006
    D02BA290 00F7
    810F2BBA 0007
    D02BA290 00F8
    810F2BBA 0008
    D02BA290 00F9
    810F2BBA 0009
    D02BA290 00FA
    810F2BBA 000A
    D02BA290 00FB
    810F2BBA 000B
    D02BA290 00FC
    810F2BBA 000C
    D02BA290 00FD
    810F2BBA 000D
    D02BA290 00FE
    810F2BBA 000E
    D02BA290 00FF
    810F2BBA 0012

<a name="randopoints"/>

# Random points awarded in GP mode

This code queries the game's random number generator (see https://github.com/kfkaplan/nintendo64_hacking/wiki/Notes-for-Mario-Kart-64#querying-the-random-number-generator-to-trigger-random-events) to randomly updates the number of points awarded for 1st, 2nd, 3rd and 4th place in GP mode using the "Points awarded for place" codes created by SubDrag.  1st through 4th place are randomly awarded 1, 3, 6, or 9 points.  Different placements can be awarded the same number of points (ie. 1st and 4th could both randomly win 9 points).

    D02BA290 0001
    800F0B18 0001
    D02BA290 0002
    800F0B18 0003
    D02BA290 0003
    800F0B18 0006
    D02BA290 0004
    800F0B18 0009
    D02BA290 0005
    800F0B19 0001
    D02BA290 0006
    800F0B19 0003
    D02BA290 0007
    800F0B19 0006
    D02BA290 0008
    800F0B19 0009
    D02BA290 0009
    800F0B1A 0001
    D02BA290 000A
    800F0B1A 0003
    D02BA290 000B
    800F0B1A 0006
    D02BA290 000C
    800F0B1A 0009
    D02BA290 000D
    800F0B1B 0001
    D02BA290 000E
    800F0B1B 0003
    D02BA290 000F
    800F0B1B 0006
    D02BA290 0010
    800F0B1B 0009

<a name="randoscale"/>

# Randomly Scaled Tracks (v1.0)

When you load a track, randomly set the vertical scale on the track track to +/- 5.0 times the regular height.  This code queries the game's random number generator to randomly set the scale value from a list of possible values a few times a second.  Whenever you load a track, the scale value will be random.  Sometimes a track will load with a random scale value that makes it unplayable and you will have to reset.  If anyone knows a way to fix this, let me know.

This code was inspired by Snooplax's video "Mario Kart 64 Scaled to Random Numbers": https://youtu.be/-G2l3y2WzBo

Explanation of the scaling function: https://tcrf.net/Mario_Kart_64#Track_Scaling_Function

Explanation on querying the random number generator from my notes: https://github.com/kfkaplan/nintendo64_hacking/wiki/Notes-for-Mario-Kart-64

    D02BA290 0001
    810DC608 C0A0 
    D02BA290 0002
    810DC608 C080
    D02BA290 0003
    810DC608 C060
    D02BA290 0004
    810DC608 C040
    D02BA290 0005
    810DC608 C020
    D02BA290 0006
    810DC608 C000
    D02BA290 0007
    810DC608 BFC0
    D02BA290 0008
    810DC608 BF80
    D02BA290 0009
    810DC608 BF00
    D02BA290 0010
    810DC608 0000
    D02BA290 0011
    810DC608 3F00
    D02BA290 0012
    810DC608 3F80
    D02BA290 0013
    810DC608 3FC0
    D02BA290 0014
    810DC608 4000
    D02BA290 0015
    810DC608 4020
    D02BA290 0016
    810DC608 4040
    D02BA290 0017
    810DC608 4060
    D02BA290 0018
    810DC608 4080
    D02BA290 0019
    810DC608 40A0

<a name="frog"/>

# Frog Mode (v 1.0)



Frog mode is a Gameshark code that changes the core gameplay of Mario Kart 64 through clever manipulation of button activators and states.  Instead of accelerating with the A button, you must repeatedly push the control stick to make your character hop like a frog, like in the game Frogger.  If you try to accelerate with A, you will spin out.  Cars on Toad's Turnpike will now flatten you instead of making you tumble.  This mode was originally designed for Toad's Turnpike, but can be played on any track.

Watch the video: https://youtu.be/kgbEC-4-qpg

Known bugs:
* Pushing control stick in main menu presses R which selects "Data".  Use d-pad instead to navigate menus.
* Occasionally jumping will not  accelerate you forward after getting hit by a car.  You will need to jump again.  Not sure how to fix.

The jump height modifier should be on for all players:

    8102AA80 3C1B //Jump height modifier start
    8102AA82 4090  //Height of jump, 4090 seems to work well but you can adjust it
    8102AAA0 AC9B //Jump height modifier end

For player 1:

    //Make character green like a frog
    81164B20 FFFF //Green tint for frog color
    81164B40 FFFF //Black tint for frog color

    //Pushing control stick triggers an R jump to hop like a frog
    D30F691C 0000 //If c-stick is pushed in any direction 
    80196505 0010 //Auto-press R to jump, using button activator 2

    //Move forward when you hop
    D00F6A4F 000A //If jump and off ground states are on
    800F6A4F 0002 //Disable off ground state but leave jump state on so kart can accelerate
    D00F6A4F 001A //If jump, off ground, and “BOING!” states are all on
    800F6A4F 0002 //Turn off other states, but leave jump state on so that kart can accelerate
    D00F6A4F 002A //If jump, off ground, and “BOING!” states are all on
    800F6A4F 0002 //Turn off other states, but leave jump state on so that kart can accelerate
    D00F6A4F 0002 //If jump state is active
    800F6A4D 0010 //Dash zone boost mid-air to jump and accelerate forward at the same time

    //Get flattened by cars instead of tumbling
    D00F6A4C 0004 //if state is flattened (to fix bug where always squished)
    800F699E 0000 //set state activator to not squished 
    D00F6A4C 0001 //If state is vertical tumble (hit by car)
    800F699E 0001 //set state activator to squished
    D00F6A4C 0009 //if state is vertical tumble + unflattening (hit by car + tumbling)
    800F699E 0001 //set state activator to squished
    D00F699E 0001 //If state activator is squished
    800F6A4C 0008 //set state to unflattening (avoids double flattening that happens when set to 0004)

    //Fix bug with hitting top of car not squishing player
    D10F6A4C 0810 //If unflattening (after car hit mid air) and dash zone boosting (forward on jump)
    800F6A4F 0000 //set jump state to off

    //If you try to accelerate or use the breaks, kart will spin out
    //Use the joystick to hop instead
    D20F6914 0000 //If A, B, Start, Z, or the D-pad pressed 
    800F699F 0080 //Set spin out (save) state activator, if A or B only tapped you will skit for a bit and stop
    D00F6914 0010 //If Z pressed (fire weapon) [or c-down, I think the game remaps it to Z]
    800F699F 0000 //Turn off spin out (save) state activator so player can fire weapons without spinning out
    D00F6914 0020 //If start button is pressed
    800F699F 0000 //Turn off spin out (save) state activator so player can pause game without spinning out

For player 2:

    //Make character green like a frog
    81164B22 FFFF //Green tint for frog color
    81164B42 FFFF //Black tint for frog color

    //Pushing control stick triggers an R jump to hop like a frog
    D30F692C 0000 //If c-stick is pushed in any direction 
    8019650D 0010 //Auto-press R to jump, using button activator 2

    //Move forward when you hop
    D00F7827 000A //If jump and off ground states are on
    800F7827 0002 //Disable off ground state but leave jump state on so kart can accelerate
    D00F7827 001A //If jump, off ground, and “BOING!” states are all on
    800F7827 0002 //Turn off other states, but leave jump state on so that kart can accelerate
    D00F7827 002A //If jump, off ground, and “BOING!” states are all on
    800F7827 0002 //Turn off other states, but leave jump state on so that kart can accelerate
    D00F7827 0002 //If jump state is active
    800F7825 0010 //Dash zone boost mid-air to jump and accelerate forward at the same time

    //Get flattened by cars instead of tumbling
    D00F7824 0004 //if state is flattened (to fix bug where always squished)
    800F7776 0000 //set state activator to not squished 
    D00F7824 0001 //If state is vertical tumble (hit by car)
    800F7776 0001 //set state activator to squished
    D00F7824 0009 //if state is vertical tumble + unflattening (hit by car + tumbling)
    800F7776 0001 //set state activator to squished
    D00F7776 0001 //If state activator is squished
    800F7824 0008 //set state to unflattening (avoids double flattening that happens when set to 0004)

    //Fix bug with hitting top of car not squishing player
    D10F7824 0810 //If unflattening (after car hit mid air) and dash zone boosting (forward on jump)
    800F7827 0000 //set jump state to off

    //If you try to accelerate or use the breaks, kart will spin out
    //Use the joystick to hop instead
    D20F6924 0000 //If A, B, Start, Z, or the D-pad pressed 
    800F7777 0080 //Set spin out (save) state activator, if A or B only tapped you will skit for a bit and stop
    D00F6924 0010 //If Z pressed (fire weapon) [or c-down, I think the game remaps it to Z]
    800F7777 0000 //Turn off spin out (save) state activator so player can fire weapons without spinning out
    D00F6924 0020 //If start button is pressed
    800F7777 0000 //Turn off spin out (save) state activator so player can pause game without spinning out

For player 3:

    //Make character green like a frog
    81164B24 FFFF //Green tint for frog color
    81164B44 FFFF //Black tint for frog color

    //Pushing control stick triggers an R jump to hop like a frog
    D30F693C 0000 //If c-stick is pushed in any direction 
    80196515 0010 //Auto-press R to jump, using button activator 2

    //Move forward when you hop
    D00F85FF 000A //If jump and off ground states are on
    800F85FF 0002 //Disable off ground state but leave jump state on so kart can accelerate
    D00F85FF 001A //If jump, off ground, and “BOING!” states are all on
    800F85FF 0002 //Turn off other states, but leave jump state on so that kart can accelerate
    D00F85FF 002A //If jump, off ground, and “BOING!” states are all on
    800F85FF 0002 //Turn off other states, but leave jump state on so that kart can accelerate
    D00F85FF 0002 //If jump state is active
    800F85FD 0010 //Dash zone boost mid-air to jump and accelerate forward at the same time

    //Get flattened by cars instead of tumbling
    D00F85FC 0004 //if state is flattened (to fix bug where always squished)
    800F854E 0000 //set state activator to not squished 
    D00F85FC 0001 //If state is vertical tumble (hit by car)
    800F854E 0001 //set state activator to squished
    D00F85FC 0009 //if state is vertical tumble + unflattening (hit by car + tumbling)
    800F854E 0001 //set state activator to squished
    D00F854E 0001 //If state activator is squished
    800F85FC 0008 //set state to unflattening (avoids double flattening that happens when set to 0004)

    //Fix bug with hitting top of car not squishing player
    D10F85FC 0810 //If unflattening (after car hit mid air) and dash zone boosting (forward on jump)
    800F85FF 0000 //set jump state to off

    //If you try to accelerate or use the breaks, kart will spin out
    //Use the joystick to hop instead
    D20F6934 0000 //If A, B, Start, Z, or the D-pad pressed 
    800F854F 0080 //Set spin out (save) state activator, if A or B only tapped you will skit for a bit and stop
    D00F6934 0010 //If Z pressed (fire weapon) [or c-down, I think the game remaps it to Z]
    800F854F 0000 //Turn off spin out (save) state activator so player can fire weapons without spinning out
    D00F6934 0020 //If start button is pressed
    800F854F 0000 //Turn off spin out (save) state activator so player can pause game without spinning out


For player 4:

    //Make character green like a frog
    81164B26 FFFF //Green tint for frog color
    81164B46 FFFF //Black tint for frog color

    //Pushing control stick triggers an R jump to hop like a frog
    D30F694C 0000 //If c-stick is pushed in any direction 
    8019651D 0010 //Auto-press R to jump, using button activator 2

    //Move forward when you hop
    D00F93D7 000A //If jump and off ground states are on
    800F93D7 0002 //Disable off ground state but leave jump state on so kart can accelerate
    D00F93D7 001A //If jump, off ground, and “BOING!” states are all on
    800F93D7 0002 //Turn off other states, but leave jump state on so that kart can accelerate
    D00F93D7 002A //If jump, off ground, and “BOING!” states are all on
    800F93D7 0002 //Turn off other states, but leave jump state on so that kart can accelerate
    D00F93D7 0002 //If jump state is active
    800F93D5 0010 //Dash zone boost mid-air to jump and accelerate forward at the same time

    //Get flattened by cars instead of tumbling
    D00F93D4 0004 //if state is flattened (to fix bug where always squished)
    800F9326 0000 //set state activator to not squished 
    D00F93D4 0001 //If state is vertical tumble (hit by car)
    800F9326 0001 //set state activator to squished
    D00F93D4 0009 //if state is vertical tumble + unflattening (hit by car + tumbling)
    800F9326 0001 //set state activator to squished
    D00F9326 0001 //If state activator is squished
    800F93D4 0008 //set state to unflattening (avoids double flattening that happens when set to 0004)

    //Fix bug with hitting top of car not squishing player
    D10F93D4 0810 //If unflattening (after car hit mid air) and dash zone boosting (forward on jump)
    800F93D7 0000 //set jump state to off

    //If you try to accelerate or use the breaks, kart will spin out
    //Use the joystick to hop instead
    D20F6944 0000 //If A, B, Start, Z, or the D-pad pressed 
    800F9327 0080 //Set spin out (save) state activator, if A or B only tapped you will skit for a bit and stop
    D00F6944 0010 //If Z pressed (fire weapon) [or c-down, I think the game remaps it to Z]
    800F9327 0000 //Turn off spin out (save) state activator so player can fire weapons without spinning out
    D00F6944 0020 //If start button is pressed
    800F9327 0000 //Turn off spin out (save) state activator so player can pause game without spinning out

<a name="chaos"/>

# Chaos Edition (v 1.0)

This mode use the game's random number generator (RNG) to apply state activators to each character so that they will constantly spin, jump, boost, tumble, ect.   Have fun trying to race your friends.  Battle mode will lead to a quick death.  I decided to omit the star and ghost activators because they give you temporary invincibility to the random state effects. I have also omitted the lightning hits because they made it hard to drive anywhere.

Watch the video: https://youtu.be/-rdZ-Tx_Tns

This is the culmination of my research into the game's RNG and state activators.  See my notes for how it all works: https://github.com/kfkaplan/nintendo64_hacking/wiki/Notes-for-Mario-Kart-64

    //Player 1
    D02BA290 0001 //IF RNG == 01
    800F699E 0002 //Mushroom boost
    D02BA290 0002 //IF RNG == 02
    800F699F 0080 //Spinout (save)
    D02BA290 0003 //IF RNG == 03
    800F699C 0001 //Shell hit
    D02BA290 0004 //IF RNG == 04
    800F699D 0002 //Large feather jump
    D02BA290 0005 //IF RNG == 05
    800F699C 0002 //Start boost
    D02BA290 0006 //IF RNG == 06
    800F699E 0010 //Small feather jump
    D02BA290 0007 //IF RNG == 07
    800F699D 0010 //Spiny/Crab hit (spinout)
    D02BA290 0008 //IF RNG == 08
    800F699F 0002 //Mole hit

    //Player/CPU 2
    D02BA290 0011 //IF RNG == 11
    800F7776 0002 //Mushroom boost
    D02BA290 0012 //IF RNG == 12
    800F7777 0080 //Spinout (save)
    D02BA290 0013 //IF RNG == 13
    800F7774 0001 //Shell hit
    D02BA290 0014 //IF RNG == 14
    800F7775 0002 //Large feather jump
    D02BA290 0015 //IF RNG == 15
    800F7774 0002 //Start boost
    D02BA290 0016 //IF RNG == 16
    800F7776 0010 //Small feather jump
    D02BA290 0017 //IF RNG == 17
    800F7775 0010 //Spiny/Crab hit (spinout)
    D02BA290 0018 //IF RNG == 18
    800F7777 0002 //Mole hit
    
    //Player/CPU 3
    D02BA290 0021 //IF RNG == 21
    800F854E 0002 //Mushroom boost
    D02BA290 0022 //IF RNG == 22
    800F854F 0080 //Spinout (save)
    D02BA290 0023 //IF RNG == 23
    800F854C 0001 //Shell hit
    D02BA290 0024 //IF RNG == 24
    800F854D 0002 //Large feather jump
    D02BA290 0025 //IF RNG == 25
    800F854C 0002 //Start boost
    D02BA290 0026 //IF RNG == 26
    800F854E 0010 //Small feather jump
    D02BA290 0027 //IF RNG == 27
    800F854D 0010 //Spiny/Crab hit (spinout)
    D02BA290 0028 //IF RNG == 28
    800F854F 0002 //Mole hit

    //Player/CPU 4
    D02BA290 0031 //IF RNG == 31
    800F9326 0002 //Mushroom boost
    D02BA290 0032 //IF RNG == 32
    800F9327 0080 //Spinout (save)
    D02BA290 0033 //IF RNG == 33
    800F9324 0001 //Shell hit
    D02BA290 0034 //IF RNG == 34
    800F9325 0002 //Large feather jump
    D02BA290 0035 //IF RNG == 35
    800F9324 0002 //Start boost
    D02BA290 0036 //IF RNG == 36
    800F9326 0010 //Small feather jump
    D02BA290 0037 //IF RNG == 37
    800F9325 0010 //Spiny/Crab hit (spinout)
    D02BA290 0038 //IF RNG == 38
    800F9327 0002 //Mole hit

    //CPU 5
    D02BA290 0041 //IF RNG == 41
    800FA0FE 0002 //Mushroom boost
    D02BA290 0042 //IF RNG == 42
    800FA0FF 0080 //Spinout (save)
    D02BA290 0043 //IF RNG == 43
    800FA0FC 0001 //Shell hit
    D02BA290 0044 //IF RNG == 44
    800FA0FD 0002 //Large feather jump
    D02BA290 0045 //IF RNG == 45
    800FA0FC 0002 //Start boost
    D02BA290 0046 //IF RNG == 46
    800FA0FE 0010 //Small feather jump
    D02BA290 0047 //IF RNG == 47
    800FA0FD 0010 //Spiny/Crab hit (spinout)
    D02BA290 0048 //IF RNG == 48
    800FA0FF 0002 //Mole hit

    //CPU 6
    D02BA290 0051 //IF RNG == 51
    800FAED6 0002 //Mushroom boost
    D02BA290 0052 //IF RNG == 52
    800FAED7 0080 //Spinout (save)
    D02BA290 0053 //IF RNG == 53
    800FAED4 0001 //Shell hit
    D02BA290 0054 //IF RNG == 54
    800FAED5 0002 //Large feather jump
    D02BA290 0055 //IF RNG == 55
    800FAED4 0002 //Start boost
    D02BA290 0056 //IF RNG == 56
    800FAED6 0010 //Small feather jump
    D02BA290 0057 //IF RNG == 57
    800FAED5 0010 //Spiny/Crab hit (spinout)
    D02BA290 0058 //IF RNG == 58
    800FAED7 0002 //Mole hit


    //CPU 7
    D02BA290 0061 //IF RNG == 61
    800FBCAE 0002 //Mushroom boost
    D02BA290 0062 //IF RNG == 62
    800FBCAF 0080 //Spinout (save)
    D02BA290 0063 //IF RNG == 63
    800FBCAC 0001 //Shell hit
    D02BA290 0064 //IF RNG == 64
    800FBCAD 0002 //Large feather jump
    D02BA290 0065 //IF RNG == 65
    800FBCAC 0002 //Start boost
    D02BA290 0066 //IF RNG == 66
    800FBCAE 0010 //Small feather jump
    D02BA290 0067 //IF RNG == 67
    800FBCAD 0010 //Spiny/Crab hit (spinout)
    D02BA290 0068 //IF RNG == 68
    800FBCAF 0002 //Mole hit

    //CPU 8
    D02BA290 0071 //IF RNG == 71
    800FCA86 0002 //Mushroom boost
    D02BA290 0072 //IF RNG == 72
    800FCA87 0080 //Spinout (save)
    D02BA290 0073 //IF RNG == 73
    800FCA84 0001 //Shell hit
    D02BA290 0074 //IF RNG == 74
    800FCA85 0002 //Large feather jump
    D02BA290 0075 //IF RNG == 75
    800FCA84 0002 //Start boost
    D02BA290 0076 //IF RNG == 76
    800FCA86 0010 //Small feather jump
    D02BA290 0077 //IF RNG == 77
    800FCA85 0010 //Spiny/Crab hit (spinout)
    D02BA290 0078 //IF RNG == 78
    800FCA87 0002 //Mole hit

<a name="vsbots"/>

# Add CPU controlled bots to VS. Mode (v1.1)

Updates:
* v1.2 - Added conditionals for setting the AI to D0.  This makes these codes more compatible with other Gameshark codes.
* v1.1 - Now the bots will use items without the need for a controller to be plugged into the console.

Turn human players in VS. mode into a CPU controlled bots that don't cheat and properly uses items!  Finally a more realistic AI that feels almost like you are playing humans!  This make use of the "DO" AI type (normally the AI in GP mode is set to "90").  I have added in auto selecting the character on the character selection screen.  These bots use the random number generator (see https://github.com/kfkaplan/nintendo64_hacking/wiki/Notes-for-Mario-Kart-64#querying-the-random-number-generator-to-trigger-random-events) to press 'Z' and random times to fire off any weapons they might pick up.  Finally the CPU can fire shells and other weapons properly!  I recommend you make separate Gameshark codes for each player so you can choose which players are bots and which are humans. 

A few caveats:

-CPUs will only fire items from item boxes on an actual console.  I have not been able to get this to work on emulators.  Leave out the CPUs never use auto items when on an emulator.  If you can figure out a way to get this to work on an emulator, please let me know!

-This really only works in VS mode.  In Battle mode, the CPU will just sit there.  While it somewhat works in GP mode, the mode glitches out and the no CPU using items code means the CPUs never use items.  You could try turning off the no CPU uses items code for GP mode.

    
    //CPU never uses auto items it normally gets, ensures CPU only uses items it gets from item boxes, turn on no matter which players you make bots
    8101ACF0 1000

    //Player 1 controlled by CPU
    81196500 FF01 //Trick N64 into thinking controller is plugged in
    81196502 0401
    81196504 0000 //Ensure button and control stick activators default to 0000
    81196506 0000
    8018EDE4 0001 //select Mario, change value to select different character
    8018EDE8 0001 //auto select character (no controller required)
    D00F6990 00C0 //CPU controlled using D0 AI
    800F6990 00D0
    D02BA290 0011 //If RNG == 11
    80196504 0020 //Set button activator 1 to Z
    D02BA290 0012 //If RNG == 12
    80196504 0020 //Set button activator 1 to Z
    D02BA290 0013 //If RNG == 13
    80196504 0020 //Set button activator 1 to Z

    //Player 2 controlled by CPU
    81196508 FF01 //Trick N64 into thinking controller is plugged in
    8119650A 0401
    8119650C 0000 //Ensure button and control stick activators default to 0000
    8119650E 0000
    8018EDE5 0002 //select Luigi, change value to select different character
    8018EDE9 0001 //auto select character (no controller required)
    D00F7768 00C0 //CPU controlled using D0 AI
    800F7768 00D0  
    D02BA290 0021 //If RNG == 21
    8019650C 0020 //Set button activator 1 to Z
    D02BA290 0022 //If RNG == 22
    8019650C 0020 //Set button activator 1 to Z
    D02BA290 0023 //If RNG == 23
    8019650C 0020 //Set button activator 1 to Z

    //Player 3 controlled by CPU
    81196510 FF01 //Trick N64 into thinking controller is plugged in
    81196512 0401
    81196514 0000 //Ensure button and control stick activators default to 0000
    81196516 0000
    8018EDE6 0003 //select Yoshi, change value to select different character
    8018EDEA 0001 //auto select character (no controller required)
    D00F8540 00C0  //CPU controlled using D0 AI
    800F8540 00D0
    D02BA290 0031 //If RNG == 31
    80196514 0020 //Set button activator 1 to Z
    D02BA290 0032 //If RNG == 32
    80196514 0020 //Set button activator 1 to Z
    D02BA290 0033 //If RNG == 33
    80196514 0020 //Set button activator 1 to Z


    //Player 4 controlled by CPU
    81196518 FF01 //Trick N64 into thinking controller is plugged in
    8119651A 0401
    8119651C 0000 //Ensure button and control stick activators default to 0000
    8119651E 0000
    8018EDE7 0004 //select Toad, change value to select different character
    8018EDEB 0001 //auto select character (no controller required)
    800F9318 00C0 //CPU controlled using D0 AI
    800F9318 00D0  
    D02BA290 0041 //If RNG == 41
    8019651C 0020 //Set button activator 1 to Z
    D02BA290 0042 //If RNG == 42
    8019651C 0020 //Set button activator 1 to Z
    D02BA290 0043 //If RNG == 43
    8019651C 0020 //Set button activator 1 to Z


<a name="shellswap"/>

# Replace Green & Red Shells With Blue Shells (v1.0)

Replace all shells (including triples) with blue shell.  Made by taking Code Master’s weapon modifier codes and using conditionals to check and replace green and red single and triple shells (03-06) with a single blue shell (07).

    1P & 2P modes P1
    D0165F5D 0003
    80165F5D 0007
    D0165F5D 0004
    80165F5D 0007
    D0165F5D 0005
    80165F5D 0007
    D0165F5D 0006
    80165F5D 0007
    D0165F5D 0007
    80165F8A 0007
    1P & 2P modes P2
    D016603D 0003
    8016603D 0007
    D016603D 0004
    8016603D 0007
    D016603D 0005
    8016603D 0007
    D016603D 0006
    8016603D 0007
    D016603D 0007
    8016606A 0007
    3P & 4P Modes P1
    D016611D 0003
    8016611D 0007
    D016611D 0004
    8016611D 0007
    D016611D 0005
    8016611D 0007
    D016611D 0006
    8016611D 0007
    D016611D 0007
    8016614A 0007
    3P & 4P Modes P2
    D01661FD 0003
    801661FD 0007
    D01661FD 0004
    801661FD 0007
    D01661FD 0005
    801661FD 0007
    D01661FD 0006
    801661FD 0007
    D01661FD 0007
    8016622A 0007
    3P & 4P Modes P3
    D01662DD 0003
    801662DD 0007
    D01662DD 0004
    801662DD 0007
    D01662DD 0005
    801662DD 0007
    D01662DD 0006
    801662DD 0007
    D01662DD 0007
    8016630A 0007
    3P & 4P Modes P4
    D01663BD 0003
    801663BD 0007
    D01663BD 0004
    801663BD 0007
    D01663BD 0005
    801663BD 0007
    D01663BD 0006
    801663BD 0007
    D01663BD 0007
    801663EA 0007

<a name="randshrooms"/>

# Random Mushroom Boosts (v 1.0)

The following code will apply random mushroom boosts to the players and/or CPUs.  It is similar to the Chaos Edition code.  Use for a crazy fun race.

    Mario Kart 64 (U)
    Random Mushroom Boosts

    Player 1
    D02BA290 0001
    800F699E 0002
    
    Player/CPU 2
    D02BA290 0002
    800F7776 0002
    
    Player/CPU 3
    D02BA290 0003
    800F854E 0002
    
    Player/CPU 4
    D02BA290 0004
    800F9326 0002
    
    CPU 5
    D02BA290 0005
    800FA0FE 0002
    
    CPU 6
    D02BA290 0006
    800FAED6 0002

    CPU 7
    D02BA290 0007
    800FBCAE 0002

    CPU 8
    D02BA290 0008
    800FCA86 0002


<a name="alwaysshrooms"/>

# Always Mushroom Boosting (v 1.0)

The following code will make it so you, other players, and CPUs will always be mushroom boosting.  

    Mario Kart 64 (U)
    Always Mushroom Boosting
    
    Player 1
    D00F6A4E 0000
    800F699E 0002
    
    Player/CPU 2
    D00F7826 0000
    800F7776 0002
    
    Player/CPU 3
    D00F85FE 0000
    800F854E 0002

    Player/CPU 4
    D00F93D6 0000
    800F9326 0002

    CPU 5
    D00FA1AE 0000
    800FA0FE 0002
    
    CPU 6
    D00FAF86 0000
    800FAED6 0002
    
    CPU 7
    D00FBD5E 0000
    800FBCAE 0002
    
    CPU 8
    D00FCB36 0000
    800FCA86 0002

<a name="enhancements"/>

# Fixes and Enhancements

These are codes others have created that I have compiled here that enhance the game experience and help make the game feel more "complete."  I usually keep them on whenever playing Mario Kart 64 on my Nintendo 64.  I have done my best to track down the original sources for these codes, mostly on old web boards, and include links to sources when I can find them.

<a name="disableaa"/>

## Disable anti-aliasing

Get rid of that nasty anti-aliasing blur and see the jagged edges of the pixels instead.  I prefer this mode, especially on modern LCD TVs.  Others may not.

    810EB3DC 0000
    810EB3DE 3216
    810EB40C 0000
    810EB40E 3216

Source: https://assemblergames.com/threads/is-it-possible-to-disable-anti-aliasing-in-n64-games-via-gameshark-cheats.59916/page-2#post-860473

<a name="widescreen"/>

## 16:9 Anamorphic Widescreen 

Widescreen makes playing on modern TVs look much better.  This code works for all game modes.

    D00DC533 0000
    81150148 3FDF
    D00DC533 0001
    81150148 4060
    D00DC533 0003
    81150148 3FDF
    D00DC533 0004
    81150148 3FDF

Source: http://forum.pj64-emu.com/showthread.php?p=63340

<a name="samechars"/>

## Players can choose the same characters


Allows more than one player to select the same character in multiplayer.

    810B3924 2400
    810B3936 7FFF
    810B39A4 2400
    810B39B6 7FFF
    810B3A38 2400
    810B3A4E 7FFF

Source: https://www.kodewerx.org/forum/viewtopic.php?f=18&t=2763&p=46046&hilit=810B3924+2400#p46046

<a name="multiplayermusic"/>

## Enable music in 3 and 4 player modes

Turns on the music in 3 and 4 player modes, just like in 1 or 2 player.  Nintendo supposedly disabled this feature thinking that it adds lag to the game, but I never noticed a difference.  At least now you get a choice.   You can always toggle the music on and off by pressing L just like in 1 & 2 player modes.

    8128EC9C 240E
    8128EC9E 0001
    8128F9C4 2409
    8128F9C6 0001

Source: http://origami64.net/showthread.php?tid=553

<a name="musicfix"/>

## Results screen music loop bug fix

UPDATE/NOTE: I have tested this code and it does not seem to work.  If anyone has any idea how to get it to work properly, please let me know.

I saw this code the other day and realized nobody ever really noticed it.  The results screen music apparently loops so you never hear the last half the song due to a bug unless you wait ~50 minutes.  You can hear it in this youtube video: https://youtu.be/Iqqsewbj5Qw

This code fixes that bug.

    D03B16DC 0040
    803B16DC 0002

Source: https://gamehacking.org/vb/forum/video-game-hacking-and-development/retro-hacking/13947-mario-kart-64-results-screen-music-loop-fix#post13947