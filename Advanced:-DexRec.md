# Dex Rec Finder

Find a specific Pokédex Recommendation (Dex Rec). The purpose of dex recs is to increase the encounter odds of a particular Pokémon that you are trying to hunt. This program is typically used in combination with the [fishing](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Advanced:-ShinyHuntAutonomous-Fishing) and [overworld](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Advanced:-ShinyHuntAutonomous-Overworld) encounter bots.

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/SerialPrograms/images/DexRecFinder.png" width="800">

## Instructions

**Setup:**
- Select a Pokémon that you want to hunt.
- Go to the area where it spawns.
- Change the date so that the location has the correct weather to spawn the Pokémon that you want.

**Run Instructions:**
- Casual mode is off.
- Your text speed must be set to fast.
- You must have system time un-synced.
- The VS (Y-COMM) glitch must be active.
- Your cursor in your menu must be over the Pokédex.
- You must be in the overworld. (not inside the menu)
- Start the program in the [Change Grip/Order Menu](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Appendix:-ChangeGripOrderMenu).

The program will repeatedly date-skip and view the Pokédex. It has two operating modes:
1. No feedback. If you do not select a game language or a desired Pokémon, you must watch it and manually stop it when you see what you want.
2. With feedback. If you set the correct game language and a desired Pokémon, it will automatically stop when the desired Pokémon appears in the recommendations.

Once you have found what you want, save the game and disable the Y-COMM glitch to lock in the dex rec.

Note that a Pokémon will not appear as a dex rec if you already have it in your Pokédex, but your Pokédex is not complete. This also applies to the Isle of Armor and Crown Tundra Pokédexes if you have entered those areas.
> There is some evidence that suggests dex rec does not work unless you have a completed Pokédex. Thus, please complete your Pokédex before using this program.

## Options:
This program does not have the ability to avoid the system update window.

### Game Language

If set to "None", the program will not stop by itself. You must manually stop it when you see what you want.
Otherwise, set it to the language of your game so that the program can properly read what Pokémon appears in each set of recommendations.

### Desired Pokémon

Stop when this Pokémon is found. Requires the game language be set.

### View Time

View the Pokédex for this long before moving on to the next day skip.

### Back Out Time

Mash B for this long to return to the overworld from the Pokédex.
