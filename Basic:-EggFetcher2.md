# EggFetcher2

Fetch eggs into your boxes without hatching them.

This program is used with [EggHatcher](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Basic:-EggHatcher) to fetch and hatch eggs. Thus you first fetch a bunch of eggs with EggFetcher, then you hatch them with EggHatcher.

This program is also used to build a reservoir of eggs for running the faster [EggCombined2](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Basic:-EggCombined2) and [EggSuperCombined2](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Basic:-EggSuperCombined2) programs.

## Instructions:
- Casual mode is off.
- Your text speed must be set to fast.
- The “Send to Boxes” option must be set to “Automatic”.
- Your bike must be fully upgraded.
- The parents are already deposited at the Route 5 daycare center.
- Your party is full and none are eggs.
- The cursor in the menu is over the Town Map.
- You must be on Route 5.
- You must be on your bike.
- You must be in the overworld. (not in the menu)
- There is nothing in front of you that can be interacted with.
- Start the program in the [Change Grip/Order Menu](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Appendix:-ChangeGripOrderMenu).

*If you are playing in Japanese or Italian, you need to [set a flag](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Appendix:-GlobalSettings#japanese-egg-fetching) or this program will not work.*

## Strongly Recommended:
- Masuda Method: The Pokémon in the daycare are of different languages.
- Have the Oval Charm.
- Have the Shiny Charm.

For parents with neutral compatibility (same species or different OT), this program will fetch a box of eggs every ~15 min. or so.

It is okay to let this program fill all your boxes. If there's no room, you simply will not receive any more eggs. No harm is done.

## Serial Output:

This program outputs the number of fetch attempts. This can be read by the serial programs.

## Options:

This program uses [`TOLERATE_SYSTEM_UPDATE_MENU_FAST`](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Appendix:-GlobalSettings#tolerate-system-update-menu-fast) to bypass the system update window.

In addition to the main options below, there are more [global options](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Appendix:-GlobalSettings) that can be configured if you encounter problems.

### Fetch Attempts:
```
const uint16_t MAX_FETCH_ATTEMPTS = 2000;
```
Make this many attempts to fetch an egg. The only reason to set this option is to avoid over-fetching of eggs and clogging up all your boxes.