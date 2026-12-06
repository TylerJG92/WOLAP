# West of Loathing AP Mod (WOLAP)

A client mod for [West of Loathing](https://store.steampowered.com/app/597220/West_of_Loathing/) that integrates the game with the [Archipelago multiworld multi-game randomizer](https://archipelago.gg/).

## Current Release

**WOLAP Client:** v1.0.1
**West of Loathing AP World:** v1.0.0

WOLAP is currently considered stable and playable, though development is ongoing and additional features and randomization options are planned.

Bug reports and feedback are welcome through the West of Loathing thread in the Archipelago Discord or through the GitHub issue tracker.

## Download

The latest WOLAP release mod files, YAML Template and/or AP World can be found on the [GitHub Releases page](https://github.com/TylerJG92/WOLAP/releases).

WOLAP is also available through Thunderstore for players using Thunderstore Mod Manager or r2modman.

## Getting Started

WOLAP can be installed in several ways:

- **Thunderstore Mod Manager** — Windows
- **r2modman** — Windows / Linux
- **Manual Installation** — Windows / Linux / macOS

Choose your platform for full installation instructions:

- [Windows Installation](docs/installation-windows.md)
- [Linux Installation](docs/installation-linux.md)
- [macOS Installation](docs/installation-macos.md)

> **Important:** If you are switching from a manual installation to Thunderstore or r2modman, follow the [Manual Uninstall Instructions](uninstalling-manual.md) first.

Already have WOLAP installed?

- [Updating WOLAP](docs/updating.md)

Having problems?

- [Troubleshooting & FAQ](docs/troubleshooting.md)

## What Does WOLAP Randomize?

The majority of West of Loathing's unique items and pickup locations are randomized through Archipelago.

This includes progression items, equipment, quest rewards, shop items, unique combat drops, and hundreds of locations throughout the base game.

The **Reckonin' at Gun Manor** DLC is also supported and can optionally be included in the randomization.

Most non-unique loot, repeatable combat drops, unlimited shop inventory, and Foragin' plants are currently not randomized.

## Archipelago Options

### WOLAP World Options:
These options affect the games world in general.

#### Horse selection
To help with vaious logic, there is now a Horse selection option in the YAML. 
Default: Normal Horse

#### Region Lock
This is an option that adds the locking of each specific region within the game. The player will start with Region A and Gun Manor unlocked (based on other settings). 
There are 3 options for Region lock:
* None
* Progressive
* Chaotic
None disables this option and is the default option.
Progressive will get region unlocks from the randomized pool with the item `Progressive Region Unlock` and unlocks in this order A->B->C->E->D->F->G->H
Chaotic creates a seperate item for each region unlocked (see v1.0.0 changelog for names) and will unlock its associated region when the item is found in the item pool. Chaotic also has a weight option associated with it, defaulting at 50, the lower the number the more chaotic the item placement, the higher the number the more likely that it is the lower level regions will unlock next.

#### Unbreakable tools
Prevents several important tools, such as the shovel, pickaxe, and El Vibrato headband, from being permanently consumed or broken.
Disabled by default.

#### Randomize Goblintongue
Randomizes the ability to speak Goblintongue.
Enabled by default. If disabled, Goblintongue is available from the beginning of the game.

### Mid Game Bridge Options:
These are the options that dictate what Bridge can be built and what will need to be done before it can be built. By Default **ALL** Bridge Methods are enabled, but the augmenting options are not.

#### Bridge Method: El Vibrato Model Bridge
This option if enabled will allow the "El Vibrato Model Bridge" to remain in the item randomized pool.
If disabled the item will be removed from the pool and thus you cannot use this option to progress to Frisco with.

#### Bridge Method: NexMex Bone Bridge
This option if enabled will allow the collection of 4 NexMex books and being able to get the Unlimited Bones perk from the Buffalo Bone Pile to be used to create the bridge to Frisco.
Disabling this option will not remove the NexMex books from randomization, only the ability to build the bridge with them. It will also turn the items from Progressive to Useful in the randomzed pool.

#### Bridge Method: Breadwood Lumber Bridge
This option if enabled will allow the completion of 5 quests for Breadwood to be able to have them build the bridge to Frisco.
Disabling this option will not remove the items or quests from the game, just the ability to build the bridge.

#### Bridge Method requires vanilla quest complete to build?
If enabled this option augments the Bridge Method(s) to require the player to also reach their normal vanilla completion places.

Bridge Method: El Vibrato Model Bridge will require the player be able to reach the check location "El Vibrato Construction Facility (Curious Copse) - HOSOM NOAN NOFU" to be able to also build the bridge.

Bridge Method: NexMex Bone Bridge will require the player to be able to reach the bone pile and at least 4 locations where they could have gotten NexMex books.

Bridge Method: Breadwood Lumber Bridge will require the player to be able to reach the end of 5 questlines for breadwood to consider the bridge buildable.

#### Additional Vanilla requirements for Breadwood Bridge?
If enabled this option augments "Bridge Method: Breadwood Lumber Bridge" further to include all 7 Breadwood Quests to build the Lumber Bridge.

This requires both "Bridge Method: Breadwood Lumber Bridge" and "Bridge Method: Breadwood Lumber Bridge" options enabled to have any effect.

### End Game Norton Options
These options dictate what items can be used for completing the game. **ALL** Norton methods are enabled by default, but the augmenting options are disabled.

#### Norton Method: El Vibrato Crown
If enabled this option allows the item "El Vibrato Crown" to be added to the loot needed to complete the game.

If disabled, the Crown will not be removed from the Randomized pool, but will change from Progressive to Useful and no longer be usable to give to Norton.

#### Norton Method: The Necromancer's Crown
If enabled this option allows the item "The Necromancer's Crown" to be added to the loot needed to complete the game.

If disabled, the Crown will be removed from the Randomized pool and will not be useable to give to Norton for game completion.

#### Norton Method: Gold Tooth Crown
If enabled this option allows the item "Gold Tooth Crown" to be added to the loot needed to complete the game.

If disabled, the Crown will not be removed from the Randomized pool, but will change from Progressive to Useful and no longer be usable to give to Norton.

#### Norton Method: Turnip Crown
If enabled this option allows the item "Turnip Crown" to be added to the loot needed to complete the game. 

If disabled, the Crown will not be removed from the Randomized pool, but will change from Progressive to Useful and no longer be usable to give to Norton.

#### Norton Method: Honey Jelly Bean
If enabled this option allows the item "Honey Jelly Bean" to be added to the loot needed to complete the game. 
Additionally the player will need to be aware they will have to complete the Train Heist quest before completion.

If disabled, the Honey Jelly Bean will be removed from the Randomized pool and the Train Heist quest will not be an option for the end of the game.

#### Vanilla quest completion required for Norton Method?
If enabled this option will augment the selected Norton Method(s) to require the vanilla method of getting the item as well as getting the item from the randomized pool for game completion.

Norton Method: El Vibrato Crown will require the player be able to reach the check location "El Vibrato Control Center (Deepest Delve Mine) - El Vibrato Quest Completion" to be able to give the El Vibrato Crown to Norton. 

Norton Method: The Necromancer's Crown will require the player be able to reach the check location "Necromancer's Tower - Necromancer Defeated" to be able to give the Necromancers Crown to Norton.

Norton Method: Gold Tooth Crown will require the player to be able to reach the check location "Fort of Darkness (Second Tent) - Bone Trader (23 Gold Teeth)" to be able to give the Gold Tooth Crown to Norton.

Norton Method: Turnip Crown will require the player to be able to reach the check location "The Silver Plater - Plated the Turnip" to be able to give the Turnip Crown to Norton. Additionally the ability to eat the Turnip will be turned off if this option is selected with the listed Norton Method.

Norton Method: Honey Jelly Bean will require the player be able reach the check location "Roy Bean's House - Honey Bean" to be able to enter the Train Heist quest.

### Sanity Options
These options are the ones labeled as "Tedious" and this may be harder to do or make a run last longer. They are all on by default as that was how prior versions had them, but now you may disable them instead of being forced into doing these locations!

#### Wander Sanity
Originally called Random Encounters, these checks are the one time random encounters for each region. each region has at least 3 Random Encounter within, some options may add additional!

#### Crate Sanity
Originally called Progressive Loot, these checks are all the crates that you can find throught the world. Specific numbered checks unlock crate rewards listed on the West of Loathing Wiki about crate drops.

#### Haystack Sanity
This feature turns on all haystacks as check locations, It will not remove the needle found within, just turns on the check location.

### DLC Options
These are the options related to the DLC of the game. By Default they are disabled so as new players without the DLC who just want to play a default YAML wont accidentally enable the DLC they cant access.

#### Enable Gun Manor DLC
Includes Gun Manor DLC items and locations in the randomization.
Requires ownership of **Reckonin' at Gun Manor**.

#### Randomize Gun Manor Coach
Randomizes the Ghost Coach required to access Gun Manor.
Only applies when Gun Manor randomization is enabled.

### Other Options
These are the Misc. Options that are noteworthy in the Yaml.

#### Deathlink
Enables the ability to send and recieve Deathlink Packets from the server.
If on the player will send a Deathlink whenever they loose a combat (this include forfiting too)
Recieving a deathlink will cause the `angry` buff to show up as it would if you were to loose a combat. Get too many and you will pass out.

### Start Inventory From Pool
Allows specified starting items to be removed from the randomized item pool instead of creating additional copies through normal Archipelago `start_inventory`.

## Gameplay Changes

West of Loathing was not originally designed around randomized progression, so WOLAP changes a number of vanilla mechanics to prevent progression problems and make the game work more naturally as an Archipelago world.

Some examples include:

- Missable checks can be recovered through Lloyd at The Jewel Saloon.
- Progression items appearing in randomized shops can generate Archipelago hints.
- Several quest sequences have protections against receiving items out of their normal vanilla order.
- Emperor Norton can be temporarily skipped if the player is not yet prepared to complete that progression.
- Certain normally missable or mutually-exclusive rewards have alternate ways to obtain their Archipelago checks.
- Several vanilla item and quest requirements have been adjusted where necessary for randomizer logic.

For the full list, see:

**[Mechanical and Logic Changes](docs/changelist.md)**

## Reporting Bugs

If you encounter a bug, please include as much information as possible about what you were doing when it occurred.

Bug reports can be submitted through the GitHub issue tracker or discussed in the West of Loathing thread on the Archipelago Discord.

For crashes, connection problems, or unexpected mod behavior, including your BepInEx `LogOutput.log` or Unity `Player.log` can be especially helpful.

## AI Usage Disclosure

- WOLAP is **not** vibe-coded.
- WOLAP does **not** contain AI-generated art.

### Xylen (Original Mod Dev)

In response to being asked on 8/4/26 if they used AI for the ap world: "Nope. In the interest of full, 100% honest disclosure, I used chatgpt exactly twice through development to try asking it about a couple of weird bugs that had me stuck. It basically just confirmed for me both times that the code I was looking at was fine so I went and manually found the bug elsewhere. None of the code (in the main games mod) is AI-generated" (https://discord.com/channels/731205301247803413/1273856413327822950/1534239231168479242)

### TylerJG92 (Current Active Mod Dev)

I do use ChatGPT as a development assistant to help me keep track of tasks, issues, long questlines/flags, and to explain code or help troubleshoot when I get stuck. I use strict working rules so it acts as a tutor and debugging assistant rather than writing the mod for me. I also use ChatGPT to help me with README files that needed reorganization [here](https://github.com/TylerJG92/WOLAP/blob/main/README.md) (including all linked documentation), this README was read beforehand and reviewed before posting as were all other documentation that is linked by it.

ChatGPT is not used to generate WOLAP gameplay or mod code. All code that is written for the game is either written by me, @TylerJG92, or @Lucasvdm (aka Xylen).

A small amount of AI-generated code has been used in internal packaging tools only. These tools are not part of the code that runs in-game.
This packager's code is used to grab all the items needed for a manual release on github and Thunderstore release, including the mods .dll plugin by running the .csproj to compile the mod and then formatting the files in the correct locations for both releases as well as my own personal local storage of each version. You can find this code [here](https://github.com/TylerJG92/WOLAP/tree/main/ModManager_Packager) and are the files titled `build-package.ps1` and `run-first.ps1` (`run-first.py` is to help others if they start helping in this project to set up the structure of the packager.)

## Documentation

- [Windows Installation](docs/installation-windows.md)
- [Linux Installation](docs/installation-linux.md)
- [macOS Installation](docs/installation-macos.md)
- [Manual Uninstall Instructions](uninstalling-manual.md)
- [Updating WOLAP](docs/updating.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Mechanical and Logic Changes](docs/changelist.md)
- [Full Changelog](docs/CHANGELOG.md)
