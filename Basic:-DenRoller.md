# Den Roller

## Program Description

Roll a den forward by N days, show what it is, then reset.

Use this program to roll for a specific Pokémon in your den.

### Setup of Settings

1. Text Speed: Fast
2. Casual mode: Off
3. System time: Un-synced

> *If starting the game requires checking the internet (because it is digital on a non-primary Switch), you will need to open up `PokemonSettings.c` and change `START_GAME_REQUIRES_INTERNET` to true.*

### Instructions

1. Stand in front of a wishing piece den with watts collected.
   1. Your location should be safe from getting attacked by wild Pokémon.
2. Save.
3. Return to the overworld (not in a menu).
4. Start the program in the [Change Grip/Order Menu](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Appendix:-ChangeGripOrderMenu).

***

### Options

This program uses [`TOLERATE_SYSTEM_UPDATE_MENU_SLOW`](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Appendix:-GlobalSettings#tolerate-system-update-menu-slow) to bypass the system update window.

### Frame Skips:
```
const uint8_t SKIPS         =   3;
```
The number of frames to roll. The default is 3. But some people may prefer to save high-value dens more than 3 days back for added safety in case of accidental roll-over.

### Catchability:
```
//  ALWAYS_CATCHABLE    All pokemon in this den are catchable.
//  MAYBE_UNCATCHABLE   There may be uncatchable pokemon.
const Catchability CATCHABILITY     =   ALWAYS_CATCHABLE;
```
Some dens have uncatchable Pokémon (i.e. Mewtwo or Zeraora). If the den has any such uncatchable Pokémon, you must this to `MAYBE_UNCATCHABLE`.

## Delay Before Reset:
```
const uint16_t VIEW_TIME    =   5 * TICKS_PER_SECOND;
```
View the rolled Pokémon for this long before resetting.