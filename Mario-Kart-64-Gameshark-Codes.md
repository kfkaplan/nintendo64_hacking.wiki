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

# Fixes and Enhancements

These are codes others have created that I have compiled here that enhance the game experience and help make the game feel more "complete."  I usually keep them on whenever playing Mario Kart 64 on my Nintendo 64.  I have done my best to track down the original sources for these codes, mostly on old web boards, and include links to sources when I can find them.

## Disable anti-aliasing

Get rid of that nasty anti-aliasing blur and see the jagged edges of the pixels instead.  I prefer this mode, especially on modern LCD TVs.  Others may not.

    810EB3DC 0000
    810EB3DE 3216
    810EB40C 0000
    810EB40E 3216

Source: https://assemblergames.com/threads/is-it-possible-to-disable-anti-aliasing-in-n64-games-via-gameshark-cheats.59916/page-2#post-860473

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

## Players can choose the same characters

Allows more than one player to select the same character in multiplayer.

    810B3924 2400
    810B3936 7FFF
    810B39A4 2400
    810B39B6 7FFF
    810B3A38 2400
    810B3A4E 7FFF

Source: https://www.kodewerx.org/forum/viewtopic.php?f=18&t=2763&p=46046&hilit=810B3924+2400#p46046

## Enable music in 3 and 4 player modes

Turns on the music in 3 and 4 player modes, just like in 1 or 2 player.  Nintendo supposedly disabled this feature thinking that it adds lag to the game, but I never noticed a difference.  At least now you get a choice.   You can always toggle the music on and off by pressing L just like in 1 & 2 player modes.

    8128EC9C 240E
    8128EC9E 0001
    8128F9C4 2409
    8128F9C6 0001

Source: http://origami64.net/showthread.php?tid=553


## Results screen music loop bug fix

I saw this code the other day and realized nobody ever really noticed it.  The results screen music apparently loops so you never hear the last half the song due to a bug unless you wait ~50 minutes.  You can hear it in this youtube video: https://youtu.be/Iqqsewbj5Qw

This code fixes that bug.

    D03B16DC 0040
    803B16DC 0002

Source: https://gamehacking.org/vb/forum/video-game-hacking-and-development/retro-hacking/13947-mario-kart-64-results-screen-music-loop-fix#post13947