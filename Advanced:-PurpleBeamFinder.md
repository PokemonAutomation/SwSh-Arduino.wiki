# Purple Beam Finder

## Program Description

A smart version of [BeamReset](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Basic:-BeamReset). Reset for a purple beam and automatically stop when a rare beam is found.

> **This program requires video feedback!**

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/SerialPrograms/images/PurpleBeamFinder.png" height="600">

[Demo Video.mov](https://cdn.discordapp.com/attachments/755635697737531544/817957563287076864/PurpleBeamFinder.mp4)

### Setup of Settings

1. Screen size: Must be 100% within the Switch settings
2. Text Speed: Slow
2. Casual mode: Off

### Instructions

1. Stand in front of an empty den with watts collected.
2. Verify there are no purple beams visible in the background.

   > If there are, it may detect the background beam instead
3. Save in the position listed in #1
4. Return to the overworld
5. Navigate and start the program in the [Change Grip/Order Menu](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Appendix:-ChangeGripOrderMenu).

   > When the program finds a purple beam, it will make a lot of noise to get your attention. Ensure you [setup sound](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Tutorial:-Windows_Serial#step-7-setup-sound) if viewing through the program interface.

***

## Options

This program uses [`TOLERATE_SYSTEM_UPDATE_MENU_SLOW`](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Appendix:-GlobalSettings#tolerate-system-update-menu-slow) to bypass the system update window.

### Extra Line

Talking to the den has an extra line in German. Set this to true if this is the case.

### Timeout Delay

Reset if no beam is detected after this long.

***

### Video Feedback:

   > **THIS PROGRAM REQUIRES A CAPTURE CARD**

The program uses the capture card to identify the difference between red and purple raid beams.