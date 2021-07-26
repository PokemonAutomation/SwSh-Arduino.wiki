# Date Spam - Loto Farmer

## Program Description

LotoFarmer will farm the loto. It requires activating the VS glitch.

This program runs at 18.4 seconds per attempt.

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/NativePrograms/images/DateSpam-LotoFarmer.png" width="800">

### Setup of Settings

1. Text Speed: Fast
2. Casual mode: Off
3. System time: Un-synced
4. Y-Comm glitch must be active
   1. Verify glitch is active by checking for a "flash" when re-entering the game from the Home menu.

### Instructions

1. You must be standing in front of the PC.
2. Start the program in the [Change Grip/Order Menu](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Appendix:-ChangeGripOrderMenu).

***

### Options

This program does not have the ability to avoid the system update window. Should the window appear while the program is running, the program will enter a safe do-nothing loop within the Switch settings.

### Attempts:
```
const uint32_t SKIPS    =   100000;
```
Perform this many loto attempts. The only reason to set this number is if you’re also skipping to a den frame and you don’t want to overshoot. But be aware that this program isn’t intended to be an accurate date skipper. It may occasionally miss skips which can cause it to fall short.

### Mash B Duration:
```
const uint16_t MASH_B_DURATION  =   8 * TICKS_PER_SECOND;
```
Mash B this long to exit the dialog after attempt. You shouldn’t need to touch this. But for some languages (like German), you may need to increase this by a 1 or 2 seconds.

***

## Advanced features

### Serial Output:

This program outputs the number of loto attempts. This can be read by the serial programs.

***

## Troubleshooting

This program will not work if the system update window is present. Instead, it will safely enter a do-nothing loop within the settings.