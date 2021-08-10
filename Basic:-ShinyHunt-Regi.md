# Shiny Hunt: Regi

## Program Description

Soft-reset for a shiny Regi golem. This program requires you to watch it since it won’t stop on a shiny.

<img src="https://github.com/PokemonAutomation/SwSh-Arduino/raw/master/Documentation/NativePrograms/images/ShinyHunt-Regi.jpg" width="800">

### Setup of Settings

1. Text Speed: Fast
2. Casual mode: Off
3. System time: Un-synced
4. You must have 7 or more badges or you cannot catch the Regi.

### Instructions

1. You must be standing in front of and facing the Regi statue with the lights activated.
2. Save in the above position.
3. Start the program in the [Change Grip/Order Menu](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Appendix:-ChangeGripOrderMenu).

   > Additional Recommendations: Make sure your lead Pokémon is not shiny. That way if you hear the shiny sound, you know it’s the Regi and not your own lead Pokémon.

***

### Options

This program uses [`TOLERATE_SYSTEM_UPDATE_MENU_FAST`](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Appendix:-GlobalSettings#tolerate-system-update-menu-fast) to bypass the system update window.

### Wait Time:
```
const uint16_t WAIT_TIME    =   12 * TICKS_PER_SECOND;
```
Wait this long after initiating the battle before resetting.


## Advanced Settings:
These are advanced settings. You shouldn’t need to touch these unless something isn’t working and you’re trying to debug it yourself.


### Rollover Prevention:
```
const uint32_t TOUCH_DATE_INTERVAL = (uint32_t)4 * 3600 * TICKS_PER_SECOND;  //  4 hours
```
This is useful if your game is holding a den and you do not want an unintentional date-skip to destroy it.

Prevent the den from rolling over by periodically touching the date at this interval. Set this value to zero to disable the feature.

***

## Advanced features

### Serial Output:

   > **THESE SETTINGS ARE ONLY APPLICABLE IF YOU ARE USING A SERIAL UART**

This program outputs the number of attempted encounters. This can be read by the serial programs.