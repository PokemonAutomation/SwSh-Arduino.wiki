# Purple Beam Finder

A smart version of [BeamReset](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Basic:-BeamReset). Reset for a purple beam and automatically stop when a rare beam is found.

### This program requires video feedback.

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/SerialPrograms/images/PurpleBeamFinder.png" height="600">

[Demo Video.mov](https://cdn.discordapp.com/attachments/755635697737531544/817957563287076864/PurpleBeamFinder.mp4)

## Instructions

- Screen size must be 100%.
- Casual mode is off.
- Your text speed must be set to SLOW.
- You must stand in front of an empty den with watts collected.
- There must be no purple beams visible in the background. (or it may detect that instead.)
- You must be saved in the above position.
- Start the program in the [Change Grip/Order Menu](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Appendix:-ChangeGripOrderMenu).

When the program finds a purple beam, it will make a lot of noise to get your attention.

## Options:

This program uses [`TOLERATE_SYSTEM_UPDATE_MENU_SLOW`](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Appendix:-GlobalSettings#tolerate-system-update-menu-slow) to bypass the system update window.

### Extra Line

Talking to the den has an extra line in German. Set this to true if this is the case.

### Timeout Delay

Reset if no beam is detected after this long.