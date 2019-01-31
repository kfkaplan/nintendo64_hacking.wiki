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