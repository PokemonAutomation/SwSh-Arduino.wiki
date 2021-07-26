# Date Spam - Daily Highlight Farmer

## Program Description

Farm the daily highlight watt trader in Crown Tundra. It requires activating the VS glitch.

This program runs at 15.5 seconds per purchase.

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/NativePrograms/images/DateSpam-DailyHighlightFarmer.png" width="800">

### Setup of Settings

1. Text Speed: Fast
2. Casual mode: Off
3. System time: Un-synced
4. Y-Comm glitch must be active
   1. Verify glitch is active by checking for a "flash" when re-entering the game from the Home menu.

### Instructions

1. You must be standing in front of the daily highlights watt trader in Snowslide Slope.
2. Start the program in the [Change Grip/Order Menu](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Appendix:-ChangeGripOrderMenu).

***

### Options

This program does not have the ability to avoid the system update window. Should the window appear while the program is running, the program will enter a safe do-nothing loop within the Switch settings.

### Fetch Attempts:
```
const uint32_t SKIPS            =   100000;
```
Perform this many purchases. The only reason to set this number is if you’re also skipping to a den frame and you don’t want to overshoot. But be aware that this program isn’t intended to be an accurate date skipper. It may occasionally miss skips which can cause it to fall short.

### Periodically Save the Game:
```
const uint16_t SAVE_ITERATIONS  =   0;
```
If set to anything other than zero, the program will periodically save the game at the specified interval. In rare cases, the date-skipping can cause the game to crash, thus periodic saves can be enabled to reduce the amount of work that is lost.

***

## Advanced features

### Serial Output:

   > **THESE SETTINGS ARE ONLY APPLICABLE IF YOU ARE USING A SERIAL UART**

This program outputs the number of purchase attempts. This can be read by the serial programs.

***

## Troubleshooting

This program will not work if the system update window is present. Instead, it will safely enter a do-nothing loop within the settings.