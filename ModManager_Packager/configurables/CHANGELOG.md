# Changelog

# v1.0.4
> V1.0.4 of the Client is compatable with worlds generated with v1.0.0 and later.
> NOTE: There is no update to the APWorld with this update, continue using APWorld v1.0.3

## Client Changes:
* Fixed the check location `Dirtwater Band - Watch The Aristocrats Play (Ring The Bell)` from being able to be collected prematurely.

## APWorld Changes:
No changes to the APWorld were made in this version, continue using APWorld version 1.0.3

---
# v1.0.3
> V1.0.3 of both the APWorld and Client are compatable with worlds generated with v1.0.0 and later. 
>
> NOTE: This version of the APWorld does change how generation is handled. Please make sure to update your yaml template.

## Client Changes:
* Fixed a typo bug where `Tea Service (With Tea)` was not sending

## APWorld Changes:
* Removed UT Interpret Slot Data Implamentation as it was not needed.
* Added item `Glass Eye` to DLC Only List:
    * Was causing an item to fill that could not send to games without the DLC enabled leading to a "recieved item" popup that was empty.
* Removed Items that are only needed on the Runaway Train quest from the pool unless the `Honey Jelly Bean` Is selected as a Norton Method.
* Updated Yaml options for `Bridge Method` and `Norton Method` to now be a Set Option instead of multiple toggles.
    * By default all options are selected and can be removed. 
    * `Random (Single)` and `Random (Multiple)` are also options for the methods that will choose either a single method or multiple methods (1 included).
        * If no option is selected it will now default to selecting `Random (Single)` for that method
        * If Either Random Option is selected they will override selected options. `Random (Multiple)` will be used if both random options are selected.

---
# v1.0.2
> V1.0.2 of both the APWorld and Client are compatable with worlds generated in v1.0.0, with slight generation hiccups that are minor.

## Client Changes:
* Fixed a bug railcamp2 Failed to unlock as a result of either region unlocking  in the cutscene of the train moving to Region E or the early return of Soupstock unlocking instead.
* Fixed a bug where `Deathlink` will always send (if enabled) when done talking to the Clown Hunter.

## APWorld Changes:
* Fixed the missing region table addon for `Breadwood`, causing Region D to not unlock in logic in `Chaotic Region Unlock` unless you also had Region E unlocked.
* Adjusted a logic requirement for the location `El Vibrato Chamber (Curious False Mountain) - TIMESQUEEZE Cowsbane Seeds` showing in logic when you can also grow the seeds. (since it was sent to the missed check shop)
* Adjusted Logic for requirements on how to get the Keystone for El Vibrato.
* Added Addtional Location access rule for Dannys Tannery when the generator wants the player to access that Region via Circus Inside.

---
# v1.0.1

## Client Changes:
* Fixed a bug where when in `Chaotic Region Lock` you get the `Year supply of Dynamite`, `Comfortable Saddle` and the `Horses Anti-Neigh-Cromancy Amulet` in just the right order, the map icons dont replace eachother.

---
# v1.0.0

>WARNING: This is a breaking update! You MUST Regenerate your Slot Seed and Yaml Template/options to use this update.
WOLAP v1.0.0 Is not compatable with any prior APWorld, and must be used with the newest version APWorld attached below. If you attempt to use this client with a world generated under an older APWorld, your game will fail to send checks, you will not get the right items, ect.

## Client Changes:

* Added popup dialog to lock check `Fort Cowardice - Pie Safe` behind a selection to avoid accidental check not sending
* Shortened the `El Vibrato Cylinder` location names to abbriviations to avoid truncation
* Fixed a bug where if the `Letter to Roy` is given to Roy before going to the postal station, it locks the player out of the first paperstack's check
* Added a fallback in one of the ghostwood quests for if the player is at logging quest progression 2 and dosent have the visitor permit.
* Added missed shop price Variety that is based now on AP Item flags.
* Added Can of Kerosene to Dirtwater Mercantile
* Added ability to find `Lost Dutch Oven Mine` from Wandering Region C
* Fixed a bug that still allowed pete (and also random map unlock's sometimes) to override the `Region D - 3rd encounter` check location
* Changed `Strange Stone Arrow`, `El Vibrato Transponder` and `El Vibrato Device` to new `Progressive El Vibrato Device`
* Changed all 3 `El Vibrato Cylinder` items into a single `Progressive El Vibrato Cylinder` item
* Changed all items for Curly's Meat Quest into a single `Progressive Curly's Meat` item so player gets them in order
* Changed all Jellybean items (excluding the Honey Jellybean) into a single `Progressive Jellybean` Item so player gets them in order
* Added the code nessecary for the player to be granted the 3 new currency items `5,000 Meat`, `1,000 Meat` and `100 Meat`
* Added Shop Warning for when the player is about to sell an item that is used for progression or needed for checks
* Added feature where items sold to Lloyd at the Missed shop in his bar get forwarded to the `Dirtwater Mercantile`store to keep the missed item shop decluttered. 
* Added DeathLink features:
    * Added toggle to options to be able to turn on or off DeathLink from within the game
    * If DeathLink is turned on, Player passes a Death to the AP Server whenever they lose a combat or choose to give up a combat.
        * In special events (ie blowing up your dough at Kellog Ranch or Summoning Duke Bovicus in the wrong condition) you will also send a deathlink.
    * When a DeathLink is recieved from the server, the players Anger will rise by 1 as if they lost a combat. If it gets too high the player will pass out and end back up in front of the Dirtwater Jewel.
* Added Misspoint for `Danny's Tannery (St. Rage Shed) - Grady's Cowsbane Seeds` if you send Grady to Dirtwater without asking him about Cowsbane.
* Added Check Locations and Misspoints for new check location `El Vibrato Chamber (Curious False Mountain) - TIMESQUEEZE Cowsbane Seeds`
* Fixed flag routine bug that locked the player out of getting `Jeweler's Cabin - Spectacles` after giving the specticals to the blind soldier in Fort Unnecessary.
* Added `Stardust` as an item in the item pool to be used for the `Dave B Defeated` check location.
    * Added a fallback to use if Dave B has not been defeated yet, it will now ask if you really want to use the item.
* Added support for new `Gun Manor Boiler Room - Wishing Well Token` check.
* Added support for new check locations `Gun Manor Hedge Maze - Tea Leaf Bush` and `Gun Manor Boiler Room - Boiler Spout` to introduce the entire line of Tea Service to the randomize pool.
* Fixed a bug that skips over `Region D - 3rd encounter` even without pete (skip chance)
* Added workaround for check `Kellogg Ranch (Kitchen) - Dough Baked`, once complete if the player does the steps again they will get the `Kellogg Flakes` item like they would in vanilla.
* Added `Wander Sanity` Support in the code. When toggled off, the code will instead give you its vanilla items in *most* places, with the exception of still randomized tools like the shovel, skill books and the varmit skinning knife.
* Added support for 2 new items in the item pool `Kellogg Ranch Brochure` and `Goblin Flapjacks x2`
* Added `Crate Sanity` Support in the code. When toggled off the code will instead give you its vanilla items in *most* places, with the exception of still randomized 1 item `Perfumed Pocket Square` due to it being a `Stench Resistance` item and crate sanity can unlock all its items from the very beginning if the player is *very* determined, so to avoid having Stench Resistance open too early in logic, the item will remain randomized.
* Added `Haystack Sanity` Support in the code. Only change is when toggled on, haystacks in addition to their needle will also give a check.
* Added an extra bit of script for the halves of Curly's map, now it forces the player to read the first half so they can get the other half check from Hallow way. The script will also require that both maps be in the inventory to combine regardless of which map half is being used.
* Added `Bridge Method` support to now gate the game further so it isnt so fast. The player will be able to choose what bridge they would like to go after and the code now locks the other options not selected.
* Added `Norton Method` support to now gate the game further so it isnt so fast. The player will be able to choose what Item is associated with their end game for Norton, and all other non selected options will not work to end the game.
* Added a suprise in the end credits to give recognition to helpers.
* Added dialog in the `Rail camp (west)` and at `Frisco` with your Pardner to remind you what your options were you chose in the yaml as your method.
* Added 6 check locations for `Dirtwater Band` to recruit each member and to go play the bell in the dirtwater stage once they are all recruited.
* Added Support for `Region Lock` in the clients code based on passed slot data.
* Added support for 7 new check locations for `Wander Sanity`: `Wander Sanity - Cultist Encounter {number} (Pale Horse)`, These checks will only be active in the world if the player selects the Pale Horse as their horse in the Yaml, This replaces the last known places to get the Necromancy Books within the game, now you can only get them via the randomization pool.
* Moved **The Perfessor's House** from Region B to A to prevent Region Lock players from being able to access Region B too early, (for some reason the games code wouldn't allow disabling unlocking the map location when wandering Region A or C without doing this so it was the only option.)
* Added new map location for if the player in `Region Lock` is able to get to `Railroad Camp (west)` before building the railroad, it now displays as `Giant Canyon` with a suiting map icon.
* Added Rope to the shop in dirtwater to remove dependency on the `A Length of Rope` item in the Archipelago.
* Fixed a bug that can sometimes cause any of the Saint Return items to dissapear after they have been returned, if the player fights the boss it is associated with after returning the item.

## AP World Changes:

* Fixed Dirtwater shops logic to include indirect conditions so they realize they are in logic on time
* Fixed `Ghostwood Office Supply - Stapler` Logic to now ALSO check for `Ghostwood Visitor's ID`
* Added logic to `Gustavson Gulch Destroyed - Dynamite Crate` to include an `or player has Gustavson Gulch Treasure Cave Key` since it will be forwarded to the missed shop when the player goes to collect the treasure from the cave.
* Removed Item `PotempkinRemains Of The Potemkin Gang` from item pool as the reason it was there in the first place was proven wrong.
* Updated `El Vibrato Fluid x5` to progressive and made the vending machine checks require them to be given to the player to become in logic.
* Reverted access rule for `Tony's Boots` to no longer look at the mushroom map to see if it is in logic.
* Removed Logic requirement for `Deepest Delve Mine` that requires `Can of Kerosene`
* Changed `Can of Kerosene` from a progression item to filler
* Updated `Cheap Cigar` to `Cheap Cigar X3` for extra stench resistance/quest progressions
* Updated `Lost Dutch Oven Mine`'s Region access for better logic (see below, new choice fixed this even better)
* Fixed a bug where the helper `can_get_breadwood_lumber` was looking for `Overdue Breadwood Book x5` when it should have been looking for `Breadwood Bread Bowl x5`
* Updated all mention of `Strange Stone Arrow`, `El Vibrato Transponder` and `El Vibrato Device` with the new `Progressive El Vibrato Device` items
* Changed all 3 `El Vibrato Cylinder` items into a single `Progressive El Vibrato Cylinder` item for smoother logic.
* Changed all items for Curly's Meat Quest into a single `Progressive Curly's Meat` item so player gets them in order
* Changed all Jellybean items (excluding the Honey Jellybean) into a single `Progressive Jellybean` Item so player gets them in order
* Added 3 new currency items to the pool:
    * `5,000 Meat` is a Deprioritized Progression item, there will be 2 in the pool.
    * `1,000 Meat` is a Useful item, there will always be 3 in the pool
    * `100 Meat` is a filler item, there will always be 5 in the pool but can randomize extras if there is space to do so.
* Added DeathLink to the yaml options as a toggle, player can also turn it on or off from within the options in game.
* Added New check location for `El Vibrato Chamber (Curious False Mountain) - TIMESQUEEZE Cowsbane Seeds`
    * Added logic rules that allow this check to show up if the player can get to and activate the Time Squeezer before they get all required items to grow them at Lazy-A-Dude ranch
    * Added misspoints and proper logic to bring this into logic if the player is able to grow the item at Lazy-A-Dude ranch instead.
* Added Logic rule for `Mr. Gun's Manliness Room- Booze Cart` to require the `Shower Curtain` to convince the person to leave the cart and thus allowing the checks to be gotten off the cart.
* Added `Stardust` to item pool and updated `Dave B Defeated` check to include Stardust or pickaxe as logic requirements to do this check.
* Added `Gun Manor Boiler Room - Wishing Well Token` as a new check location in the Gun Manor DLC.
* Added Check Location `Gun Manor Hedge Maze - Tea Leaf Bush`
    * Added rule logic to require `Tea Service` to be able to get this check
* Added Check Location `Gun Manor Boiler Room - Boiler Spout`
    * Added rule logic to require `Tea Service (With Tea Leaves)` to be able to get this check
* Added new region `Gun Manor Boiler Room` to place checks grouped together into the boiler room.
* Fixed a logic bug that can show `Gun Manor Visitor's Center - Photo` too early in logic.
* Renamed all checks for `Random Event` into `Wander Sanity`
* Added `Wander Sanity` as a toggleable option in the yaml. Toggling off will cause the game to no longer generate checks, and instead replace the items there with their vanilla item.
    * Dissabling will change `Bottle of Ghost Whisky` from a Progressive item to a Useful item as it is no longer required for any checks, but is still required to get the ghost ring which is a really nice and useful item in the game.
* Added 2 new items to the item pool `Kellogg Ranch Brochure` and `Goblin Flapjacks x2`, both are considered filler, and the kellogg brochure toggles off with the `Wander Sanity`.
* Added `Crate Sanity`, Replaced `Progressive Loot` as its logic names. This is a toggleable yaml option that will cause the items to either randomize or be placed back in their vanilla location. (see client update for exception)
* Added 16 new check locations under a toggleable YAML option called `Haystack Sanity`, this only adds more checks to the pool on each haystack that is currently accessable within the game as it is.
* Restructured the YAML file within options creators to include option groups
    * Sanity Options added that include `Wander Sanity`, `Crate Sanity` and `Haystack Sanity`, all 3 options are toggled on by default
    * DLC Options added that now includes `Gun Manor DLC Enabled` and `Randomize Gun Manor Coach`, both are also now disabled by default, so players who dont have the DLC and are trying a blind randomizer with default settings wont accidentally keep these options on.
* Fixed a logic bug where `Morton's Quarry (Tiny Diverticulum) - Hex Puzzle` wasnt looking to see if the player could get `Abandoned Mine (Side Tunnel 2) - Drilling Machine`
* Added Universal Tracker integration! No longer will a Yaml be needed for UT to work with WOLAP. All options will now be sent directly into UT so it can do its generation better.
* Added `Bridge Method` Yaml option, Now the player may choose in their Yaml what bridge method of the 3 they would like to persue. All other Methods will be locked out after generation.
    * `Vanilla Completion Required?` Yaml option added to augment the `Bridge Method` option, if enabled the player will be required to go to all locations associated with unlocking that bridge method (i.e. For the El Vibrato Model Bridge, the player must get the item from the randomizer but also be able to get to and has to get to the Curious Copse to do the quest to build the item in the game [get its check])
    * `(Breadwood Lumber Bridge Vanilla) Increase number of Breadwood quests?` Yaml option augments the Vanilla Completion Required option even further to now also require all 7 Breadwood quests be completed for the lumber bridge to be built instead of the normal 5.
* Added `Norton Method` Yaml option. Now the player may choose in their Yaml what method(s) to end the game with. Any unselected method will no longer work in the game to complete it.
    * `Require Vanilla Completions for Norton?` Yaml option was added to Augment the `Norton Method`, if enabled the player not only will be required to get the item needed from the randomizer pool, but also be able to complete the quest that would normally give you said item.
* Added a region `End Credits` that now will look for if the player can get the required item in the `Norton Method` and get to the location for the quest (if the vanilla completion option is on) before showing "Go-Mode".
    * Moved the `Temp Victory Item` into the End Credit Region.
* Removed all the Indirect Conditons in the Rules and instead turned on `explicit_indirect_conditions` so the Server will now update with every check. Small enough world this isnt much of a problem but Was the only way I could find to resolve an issue with updates of `Bridge Method` and `Norton Method` to be able to see anything in logic past `Frisco` as the conditions were not allowing the bool to update logic properly ever.
* Added 6 checks for `Dirtwater Band`
    * `Dirtwater Band - Recruit Wasco` added
    * `Dirtwater Band - Recruit Jaw Harp Player` added
    * `Dirtwater Band - Recruit Washboard Player` added
    * `Dirtwater Band - Recruit Guitar Man` added
    * `Dirtwater Band - Recruit Booper` added
    * `Dirtwater Band - Watch The Aristocrats Play (Ring The Bell)` added
* Added `Region Lock` option to the Yaml, Players can choose between 3 options:
    * `None` will not lock the regions
    * `Progressive` will lock all regions except for A and Gun Manor, and they unlock in order (A->B->C->E->D->F->G->H) *It is intentional that C unlocks E*
    * `Chaotic` All Regions except A and Gun Manor are locked and they can unlock randomly, once unlocked it will unlock a single map location in that region where you can go to wander/unlock other map points. All normal unlock routes to other regions need to be used still (I.E. Abandoned Pickle Factory still needs you to go to the dirtwater jail and use the poster)
        * `Chaotic` has a Weight Range. The Higher the weight is the more likely that lower level regions will unlock first, the lower the weight is the more chaotic the changes are but may result in higher level regions unlocking sooner. Enemy Difficulty per region **HAS NOT** been adjusted, so unlocks in higher level regions from region A can be a problem sometimes.
        * `Chaotic` Region Lock Item names are as follows:
            * `Comfortable Saddle` will unlock Region B
            * `Horse's Nose Plugs` will unlock Region C
            * `Rubber Horse Shoes` will unlock Region D
            * `Horse's Anti-Neigh-Cromancy Amulet` will unlock Region E
            * `Horse's Cool Shades` will unlock Region F
            * `Horse's H.O.R.S.E Badge (Horses Organization of Real Safety Enthusiests)` will unlock Region G
            * `Horse's Hoarse Throat Spray` will unlock Region H
    * DLC Enabled function will still work as before, accessable from Region A right at the begining of the game so if the ghost carrage is not randomized, you may need to go here very early and very unprepared.
* Adjusted misc logic settings for better logic
* Moved the Perfessors house in the Region Ref Table into Region A instead of B, no longer causing the Perfessors house to require the `Comfortable Saddle` to be considered in logic if Region Lock is selected in the Yaml.
* Removed dependency of `A Length of Rope` for logic checks, they can be easily found wandering and I added more to the shop in dirtwater as well.

---
# v0.3.6
All save files and APWorlds generated with v0.3.0 remain compatible with WOLAP v0.3.6 and APWorld v0.3.2. No regeneration is required to continue playing, but the corrected generation logic will only apply to newly generated APWorld seeds under APWorld v0.3.2 (from v0.3.0)

## Client Mod Changes
* Fixed a bug with Dirtwater shop hinting where `Dirtwater (Grady's Fine Leather Goods) - Bonus Item` was still hinting early

---
# v0.3.5
All save files and APWorlds generated with v0.3.0 remain compatible with WOLAP v0.3.5 and APWorld v0.3.2. No regeneration is required to continue playing, but the corrected generation logic will only apply to newly generated APWorld seeds under APWorld v0.3.2 (from v0.3.0)

## Client Mod Changes
* Fixed a bug that caused the check location `Random Encounter (Region D) - 3rd Encounter` to be skipped
* Fixed a bug where Dirtwater's extra shops were hinting the `Bonus Item` in their shop that was not quite in the shop yet.

## APWorld Changes (From between v0.3.4 and v0.3.5 of WOLAP)
* Added forgotten player arg to `state.can_reach_region("Map Region D", player)` for medical container checks logic
* Added Redundant `state.can_reach_location("Ghostwood Town Hall - Issued Permit", player)` to `get_location("Ghostwood Town Hall - Issued ID")`

---
# v0.3.4
All existing save files and AP Worlds generated with v0.3.0 remain compatible with WOLAP v0.3.4 and APWorld v0.3.1. No regeneration is required to continue playing, but the corrected generation logic will only apply to newly generated AP Worlds under APWorld v0.3.1...

## Client Mod Changes
* Fixed a bug that shows a harmless dialogue failure within early Ghostwood quest progression.

## APWorld Changes
* Added `CanReachRegion` for `Map Region D` for logic generation when considering Medical containers as they do not require crowbar or lockpicking to open them while wandering there.
* Updated Ghostwood Logic for `Ghostwood Town Hall - Issued Permit` to no longer require the sharpened pencil, cactus check and the sharpen the pencil check, instead this is now applied to `Ghostwood Town Hall - Issued ID`

---

# v0.3.3
All save files and AP Worlds Generated with v0.3.0 will be fine to upgrade to v0.3.3 without causing the game to break. No regeneration needed.

## Client Mod Changes
* Fixed missing flag that allowed the player to enter the circus at all
* Added Misspoint for `Clown Campsite - Circus Information` when entering the circus as it locks the player out of this check once they have entered the circus.

---
# v0.3.2
All save files and AP Worlds Generated with v0.3.0 will be fine to upgrade to v0.3.1 without causing the game to break. No regeneration needed.

## Client Mod Changes
* Fixed checklocation code looking for `Bizarre Ruin - Half-Buried Pedestal` when it should have been looking for `Bizarre Ruin (Humming Cave) - Half-Buried Pedestal`
* Fixed checklocation code looking for `Deepest Delve Mine (Level 2) - Bracelet` when it should have been looking for `Deepest Delve Mine (Level 3) - Bracelet`

---
# v0.3.1

All save files and AP Worlds Generated with v0.3.0 will be fine to upgrade to v0.3.1 without causing the game to break. No regeneration needed.

## Client Mod Changes

- Fixed a bug where the player can accidentally be locked out of the Norton dialog until they have all the crowns and the honey jellybean
  - Intended design and what it was fixed now to do is to re-unlock the dialog with Norton once the player gets ANY of the crowns or the Honey Jellybean.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## v0.3.0

> **Important:** v0.3.0 contains generation-breaking AP World changes, including new locations, renamed locations, and changed item identities. A new v0.3.0 AP World and a newly generated seed are required to use the new world logic and content.

## AP World Changes

### New Checks and Items

- Added a new `Clown Campsite - Circus Information` check for the alternate free Circus Ticket route.
- Added `Hellstrom Ranch - Lucky Horseshoe`.
- Added `Year Supply of Dynamite Crafted - 52 Dynamite`.
- Added four El Vibrato vending machine checks to the Soupstock Lode chamber:
  - `El Vibrato Chamber (Soupstock Lode) - Vending Machine KROKUZ CHOTAZAK`
  - `El Vibrato Chamber (Soupstock Lode) - Vending Machine KROKUZ GACHAKUZ`
  - `El Vibrato Chamber (Soupstock Lode) - Vending Machine KROKUZ NOHONOKSTA`
  - `El Vibrato Chamber (Soupstock Lode) - Vending Machine KROKUZ TASTA STAZAK`
- Added `El Vibrato Food Cube` and `El Vibrato Rum x3` to the filler pool.
- Split the old generic `El Vibrato Cylinder` into three location-specific progression items:
  - `El Vibrato Cylinder (Lost Dutch Oven Mine)`
  - `El Vibrato Cylinder (Curious Flat Plain)`
  - `El Vibrato Cylinder (Curious False Mountain)`

### El Vibrato Logic

- Updated El Vibrato progression to use the appropriate location-specific cylinder instead of requiring three copies of one generic cylinder.
    - Curious Abandoned Well facility progression now uses the Lost Dutch Oven Mine cylinder.
    - Curious Flat Plain machinery/checks use the Curious Flat Plain cylinder.
    - Curious False Mountain Chronokey fabrication uses the Curious False Mountain cylinder.
    - El Vibrato Quest Completion now requires the relevant progression from all three cylinder routes.
- Updated `Curious Flat Plain - Explorer Skeleton` to require the El Vibrato Transponder.
- Separated the Soupstock Lode El Vibrato chamber into its own logical region.
- Physical access to the Soupstock Lode chamber no longer requires the Transponder, while the four vending-machine checks themselves do.
- Cleaned up Lost Dutch Oven Mine logic so locations that can make use of readily available vanilla Can of Oil are not unnecessarily locked behind Percussive Maintenance.
- Fixed logic for the Soupstock Lode chamber chest and related El Vibrato checks following testing.

### Ghostwood Logic

- Reworked Ghostwood location logic to follow the actual quest sequence instead of allowing later checks to become logical from owning quest items too early.
- Later Ghostwood locations now build from the logical reachability of earlier quest milestones.
- Updated the logical sequence for:
  - Ghost Cactus
  - Sharpened Pencil
  - Issued Permit
  - Issued ID
  - Office Supply Stapler
  - Stapled Report
  - IDDTF
  - Staple Remover
  - The Final Form
  - Permit Finally Processed
- `Ghostwood Salooooon - Whiskey Bottle` now also requires the player to have logically reached the Issued ID portion of the Ghostwood quest.

### Progression and Access Logic

- Updated Tony's Boots logic so it can be unlocked through normal Fort of Darkness progression or with the Mushroom Map.
- Changed the Mushroom Map to progression classification so it can properly support Tony's Boots logic.
- Added the Lucky Cap requirement to `Circus Kid - Lucky Cap Trade`.
- Added the missing Shovel requirement to `Desert House - Macready's Grave`.
- Further restricted Macready's Grave logic to require reaching the appropriate Gun Manor progression.
- Removed Can of Oil as a required AP progression item and reclassified it as filler, since oil is readily obtainable through vanilla gameplay.
- Updated affected mine logic to account for Can of Oil being obtainable outside the AP item pool.
- Removed the Silver-Toothed Skull as a required Jumbleneck Mine safe logic gate.
- Fixed several additional logic issues discovered during final generation and gameplay testing.

### Item Pool and Classification Changes

- Reworked a large number of item classifications from `useful` to `filler` where the items do not actually need to be protected by Archipelago logic.
    - This gives players significantly more flexibility when excluding locations without starving the filler pool.
- Reclassified `The Worst Gun` as filler.
- Reclassified the Mushroom Map as progression.
- Reclassified Can of Oil as filler.
- Changed `Human Ashes x2` to always place two bundles in the pool, guaranteeing four ashes rather than relying on extra filler copies. This allows the client to reliably detect when all four ashes have been consumed and Dave B has become impossible.

### Location Naming and Cleanup

- Restored the vanilla name `Kaye Ridge Mine` instead of `Kole Ridge Mine`.
- Renamed several El Vibrato locations to include their associated overworld entrance, making checks easier to identify in trackers and spoiler logs.
- Renamed `Deepest Delve Mine (Level 2) - Bracelet` to `Deepest Delve Mine (Level 3) - Bracelet`.
- Clarified several other location names, including Circus, Cowrruption, Bizarre Ruin, and El Vibrato checks.

## Client Changes

### Missed Check Recovery

- Expanded the missed-check recovery system for checks that can become permanently unavailable through normal gameplay.
- Moved the missed-check recovery shop to Lloyd, the bartender at The Jewel Saloon in Dirtwater.
- Missed checks sent to Lloyd now receive randomized storage prices from **100 to 1250 Meat**.
- Added dialogue explaining Lloyd's randomized storage fees.
- Missed-check data is reconstructed when loading a save so forwarded checks continue to work across game sessions.
- The Silver Turnip plating check uses its original **5000 Meat** cost when recovered instead of receiving a random recovery price.

### Shop Hinting

- Added Archipelago hinting for progression items sold in randomized shops.
- Shop hints are sent when relevant progression inventory becomes available rather than requiring the player to manually scout the location.
- Added hinting support for Lloyd's missed-check recovery inventory.
- Updated hint creation to use the Archipelago-supported `Unspecified` hint status.
- Fixed Tony's Boots not triggering its shop hints.
- Added visit-aware hinting for Wanderin' Sally:
  - First visit only considers Items 1–8.
  - Second visit only considers Items 9–10.
  - Third visit only considers Items 11–13.
  - Sixth visit considers Item 14.
- This prevents Sally from hinting items that have not entered her inventory yet.
- Added safeguards for shop items whose AP scout information has not finished loading yet. (This seems to only be in the missed shop and I have only seen it show in the log on already hinted items.. Please ping @TylerJG92 in the discord or leave an issue on the github if you encouter log warning or notice the hinting isnt working for other or all shops.)

### Ghostwood Overhaul

- Reworked the flow of Ghostwood's bureaucracy quests to prevent AP-delivered items from accidentally skipping quest steps.
- Added a dedicated Ghostwood logging-quest progression flag so the quest follows the intended order.
- Added additional handling for the Ghostwood whiskey quest to reduce permanent lockouts from a vanilla bug.
- Added a way to borrow a Ghost Pencil for the whiskey quest when necessary, complete with additional Ghostwood paperwork.
- Added safeguards so the borrowed pencil cannot incorrectly be reclaimed while it is still being used by the mayor.
- Ghostwood ID names are now selected during the tutorial-skip sequence before entering the main game.
- AP-delivered Ghostwood Visitor IDs and Temporary Visitor Permits received before those names are selected are held until setup is complete, then granted correctly.
- Cleaned up and retested the Ghostwood dialogue and progression flow.

### New Checks and El Vibrato Changes

- Added client support for the three location-specific El Vibrato Cylinder items.
- Updated each cylinder to grant a separate in-game El Vibrato fuse so the three progression routes remain distinct.
- Added the `Clown Campsite - Circus Information` check to the game scripts.
- Added the `Hellstrom Ranch - Lucky Horseshoe` check.
- Added the `Year Supply of Dynamite Crafted - 52 Dynamite` check.
- Fixed the dynamite crafting check so it remains available after progressing beyond its original main-quest trigger point.
- Added all four Soupstock Lode El Vibrato vending-machine checks.
- The vending machine now allows each AP check to be completed once and tracks the four options separately.
- Once all four AP vending checks have been completed, the machine returns to its normal post-check behavior.
- Added client item handling for `El Vibrato Food Cube` and `El Vibrato Rum x3`.
- Fixed the 9th progressive El Vibrato container failing to send its check.

### Missed-Check and Sequence-Break Fixes

- Added missed-check forwarding for both General Gob's Hat and General Gob's Pistol when General Gob leaves without using the persuasion routes that normally award them.
- Fixed missed-check forwarding for `Lazy-A Dude Ranch - Cowsbane Harvest` when the seeds are sold to Barnaby Bob.
- Added forwarding for `Stearns Ranch Cellar - Blood Altar` if the Goblet of Blood is thrown into the Jumbleneck Mine pit before talking with the doll to get the password to the alter check.
- Added forwarding for `Circus - Slide Whistle Reward` if the Lost and Found is emptied before the Slide Whistle reward can be obtained.
- Added forwarding for `Halloway's Hideaway - Half of Curly's Map` if Curly's treasure is obtained before Halloway's map-half check.
- Added forwarding for `Gun Manor Parlor - Sofa Cushions (Murdered Chili)` when the gunless chili is stomped on to murder it.
- Added forwarding for `Jeweler's Cabin - Spectacles` when the binoculars are given to the blind soldier at fort unnessicary.
    - The Spectacles check can also remain available at the jeweler after the spectacles themselves have already been used.
- Added forwarding for `The Daveyard Mausoleum - The Skeleton of Dave B. Defeated` if all four Human Ashes are consumed before Dave B can be fought.
- Added forwarding for `Desert House - Macready's Grave` if the Gun Manor lawyer ghost is killed before being sent to investigate the grave.
- Added the Alamo Rent-A-Mule map unlock when resolving the bowlegged soldier through alternate routes, while forwarding the now-missed mule check to allow access to Region H without the Comedy Flier.

### Main Quest and Honey Bean Fixes

- Fixed the Honeyed Jellybean becoming permanently unavailable after certain main-quest progression.
- Prevented the Honeyed Jellybean from being eaten when the player does not currently have the Ant-Eye Virus.
    - Fixed its no-virus interaction so the proper dialogue appears.
- Added a Norton workaround that allows the player to enter Frisco before they are ready to resolve Norton or deal with the Ant-Eye Virus.
    - Using this workaround leaves Norton and the train quest unresolved so the player can return later with the required progression while still allowing the player to get the checks for Dr. Morton as well as unlocking the Honeyed Jellybean for purchase.

### Other Gameplay Fixes

- Fixed the Silver Turnip plating price being bypassed through the missed-check system.
- Fixed `The Great Garbanzo's Hideout - Bean-Iron Deposit` missing its normal interaction dialogue.
- Fixed Saint Pope being fightable repeatedly.
- Fixed several Ghostwood dialogue/progression edge cases discovered during testing.
- Restored Can of Oil to Dirtwater Mercantile now that it is no longer treated as an AP progression requirement.
- Fixed several location-name mismatches between the client and AP World.
- Adjusted AP location scouting waits to reduce delayed item-result dialogue appearing after the player has already moved on, while reducing the noticeable freeze caused by longer waits.

### Archipelago / Client Infrastructure

- Updated `Archipelago.MultiClient.Net` from **6.6.1 to 6.7.1**.
- Updated the client version to **v0.3.0**.
- Improved save-load rebuilding for missed-check and shop-related state.
- Added additional safeguards around item scouting and shop hint processing.

-------------------------------------------------------------------------------------------------------------------------

## v0.2.4
- Updated Thunderstore to correct Game version
- Added Notation about AI Usage per Archipelago Community Rules
- Updated additional documentation to now include correct installation methods

-------------------------------------------------------------------------------------------------------------------------

## v0.2.3
- Added support for installing WOLAP through Thunderstore and Thunderstore-compatible mod managers.
- Added automatic handling of the required WOLAP dependencies so the game's original files no longer need to be manually replaced during installation.