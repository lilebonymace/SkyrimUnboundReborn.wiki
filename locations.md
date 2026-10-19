# locations : object[] (optional)

New locations. One element of this array is one starting location option (like **City** > **Solitude** or **Inn** > **The Winking Skeever**). New locations are included into the randomization, and you can also add randomization conditions.

## Properties

### fLocation : form (required)
This can be either an **Object Reference** that the player will be teleported to (a world object, usually an invisible marker like **XMarkerHeading**) or a **FormList** with such references, one of which will be picked randomly (it allows you to have multiple positions for one location, like in the vanilla **City** and **Town** locations). You can use an existing marker (which of course you can only see in **Creation Kit**), but usually you want to place a new marker, this can be done using **Creation Kit** or [Marker Placer](https://www.nexusmods.com/skyrimspecialedition/mods/63437). All references (markers) must be persistent - have **Persistent** flag in their record header or be located in a plugin that is not .esm/ESM-flagged (i recommend you add **Persistent** flag anyway).

### sName : string (optional)
The name of this location. If the name is not set, SUR will try to automatically retrieve it in the following priority: parent cell name > parent location name > parent worldspace name.

### sType : string (optional)
If your location belongs to one of the default types, this must be the name of that type. **Jail** locations can't be added this way, they are created automatically for addon-added holds. Valid values: **"City"**, **"Town"**, **"Inn"**, **"Wilderness"**, **"Border"**, **"Docks"**, **"Temple"**, **"Player Home"**, **"Homeless Shelter"**, **"Faction Headquarters"**, **"Bandit Camp"**, **"Warlock Lair"**, **"Vampire Lair"**, **"Other"**. **Other** can be used if your location doesn't belong to any of the default types and you don't want to create a new one. See [Notes about default location types](#notes-about-some-default-location-types).

### fLocationTypeList : form (optional)
If your location belongs to an addon-added location type, this is the **FormList** of that location type (the record specified in **fLocationTypeList** of that [location type](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/locationTypes)). This property can be used to add locations to location types added by other addons, as well as to the ones from your addon if you don't want to pre-fill the location type formlist (if you pre-fill it, you don't need to use this property).

### sHold : string (optional)
If your location belongs to one of the default holds, this must be the name of that hold. Valid values: **"Eastmarch"**, **"Falkreath"**, **"Haafingar"**, **"Hjaalmarch"**, **"The Pale"**, **"The Reach"**, **"The Rift"**, **"Whiterun"**, **"Winterhold"**, **"Solstheim"**, **"Other"**. "Other" can be used if your location doesn't belong to any of the default holds and you don't want to create a new one. Each location must have a hold assigned, whether it's via **sHold**, **fHoldList** or by prefilling your hold formlist.

### fHoldList : form (optional)
If your location belong to an addon-added hold, this is the **FormList** of that hold (the record specified in **fHoldList** of that [hold](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/holds)). This property can be used to add locations to holds added by other addons, as well as to the ones from your addon if you don't want to pre-fill the hold formlist (if you pre-fill it, you don't need to use this property). Each location must have a hold assigned, whether it's via **sHold**, **fHoldList** or by prefilling your hold formlist.

### fQuest : form (optional)
If you need to run a custom script when teleporting the player to this location, you can specify here your quest with the script. See [Locations with Scripts](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/Locations-with-Scripts).

### sParam : string (optional)
A custom string parameter passed as **locationParam** to your location script. See [Locations with Scripts](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/Locations-with-Scripts).

### sAutoLocalInhabitant : string (optional)
Sets how **Local Inhabitant = Auto** works for this location. Valid values: **"Disabled"**, **"Region"**, **"Settlement"**. If not set, the location type value will be used (for vanilla location types: **Player Home**, **Homeless Shelter**, **Faction Headquarters** = **"Settlement"**; **Bandit Camp**, **Warlock Lair**, **Vampire Lair** = **"Region"**, others = **"Disabled"**). This property can also be set for a location type, the location value overrides the location type value. Also check [Local Inhabitant for mod-added settlements](#local-inhabitant-for-mod-added-settlements)

### sForceLocation : string (optional)
When **Local Inhabitant** is enabled, to identify which settlement your location belongs to, SUR checks the **Location** record set in the properties of the cell (or the worldspace, if the cell doesn't have any location set) where your marker is placed. However, if you place a marker in a poorly-made mod-added interior that doesn't have a **Location** assigned or at the edge of a settlement, it's possible that your marker won't technically be in this settlement location. In this case, if you want the **Local Inhabitant** option to work with your location, you need to set **sForceLocation**. Valid values: **"Dawnstar"**, **"Falkreath"**, **"Markarth"**, **"Morthal"**, **"Riften"**, **"Solitude"**, **"Whiterun"**, **"Windhelm"**, **"Winterhold"**, **"Raven Rock"**, **"Dragon Bridge"**, **"Ivarstead"**, **"Karthwasten"**, **"Riverwood"**, **"Rorikstead"**, **"Shor's Stone"**.

### iAutoBounty : integer[] (optional)
Enables the **Auto Bounty** feature for this location type. Contains 3 elements: the minimum bounty, the maximum bounty and the bounty chance in % (0-100). You can set -1 in any of the three elements to use the default value (the one used for bandit camps) for that element. Overrides the same setting set on the location type. Example: 60% chance of bounty between 250 and 2500 septims:
```json
"iAutoBounty" : [ 250, 2500, 60 ]
```

### fAdditionalFriendFactions : form[] (optional)
Only for location types **"Bandit Camp"**, **"Warlock Lair"** and **"Vampire Lair"**. Allows to specify additional enemy factions that must be made friends with the player when starting in this location, in addition to the vanilla factions that are already used by default. (see "Notes about default location types")

### fAdditionalFriendFactionsInteriorOnly : form[] (optional)
Same as **fAdditionalFriendFactions**, but NPCs in these factions will only be made friends if they're in an interior cell (useful for tamed animals).

### conditions : object (optional)
Conditions that restrict what starting options the player can get randomly if this location is selected by the player or randomly, and when this location is included into the randomization if the location is randomized (i.e. conditions work in both directions). For example, **hasSpells : 1** (which means that the player must have spells with this location) prevents getting this location if the location is randomized and the player selected to have 0 spells. Or if the player left the number of spells random and this location was selected by the player or randomly, then the player won't get 0 spells. The player still can choose your location with any options they want manually. 

All conditions are optional.  

Conditions can be added to locations and location types. Conditions on the same level are combined via logical **AND**. Conditions on the location override the same conditions on its location type. Different conditions on the location and location type levels are combined via logical **AND**. You can also reset any condition on the location type by adding the same condition on the location with value -1 (for single number conditions) or [] (an empty array - for array conditions).  

If there are no locations with matching conditions in the location types and holds selected in the MCM, SUR ignores all conditions.  

It's recommended to only use conditions to exclude combinations of options that make no sense with your location, rather than just selecting the options that you like more. This makes it consistent with the conditions on default locations, prevents your location from being excluded from the randomization when it's not necessary (remember, conditions work in both directions), and prevents the situation when SUR can't find a matching location and has to ignore all conditions.   

Conditions:
- **never : 1.** Never true. Allows to exclude this location from the randomization.
- **raceIs : string[].** Allowed races. Valid values: **"Argonian"**, **"Breton"**, **"Dark Elf"**, **"Imperial"**, **"High Elf"**, **"Khajiit"**, **"Nord"**, **"Orc"**, **"Redguard"**, **"Wood Elf"**. **raceIs** on a location overrides **raceIsNot** on the location type.
- **raceIsNot : string[].** Races that are not allowed. **raceIsNot** on a location overrides **raceIs** on the location type.
- **sexIs : string.** Valid values: **"M"**, **"F"**, **"Any"**.
- **isVampire : 0/1.** Whether the player must not/must be a vampire.
- **isWerewolf : 0/1.** Whether the player must not/must be a werewolf.
- **armorTypeIs : string[].** Allowed armor types. Valid values: **"Clothes"**, **"Light"**, **"Heavy"**.
- **isInRags : 0/1.** Whether the player must not/must be in the **Rags** armor set.
- **armorIs : form[].** Allowed armor sets or FormLists with allowed armor sets (nested formlists are not supported). **armorIs** on a location overrides **armorIsNot** and **armorAddToRandom** on the location type and **armorAddToRandom** on the hold. It's allowed to specify here armors that are not included into the randomization by default. For example, faction armor usually shouldn't be included into the randomization, but you can specify it in **armorIs** so that it will be auto selected with your faction location. Also read [Notes about armorIs/armorIsNot/armorAddToRandom](#notes-about-armorisarmorisnotarmoraddtorandom).
- **armorIsNot : form[].** Armor sets or FormLists with armor sets that are not allowed (nested formlists are not supported). **armorIsNot** on a location overrides **armorIs** on the location type. **armorIsNot** on a location has priority over **armorAddToRandom** on the location type and the hold if they contain same armor sets. Also read [Notes about armorIs/armorIsNot/armorAddToRandom](#notes-about-armorisarmorisnotarmoraddtorandom).
- **armorAddToRandom : form[].** Armor sets or FormLists with armor sets (nested formlists are not supported) that will be added to the armor randomization if this location is selected. **armorAddToRandom** on the location has priority over **armorIsNot** on the location type if they contain same armor sets. **armorAddToRandom** on the location overrides **armorAddToRandom** on the location type, and is combined with **armorAddToRandom** on the hold and the race. Also read [Notes about armorIs/armorIsNot/armorAddToRandom](#notes-about-armorisarmorisnotarmoraddtorandom).
- **headgearIs : string[].** Allowed values of the **Headgear** option. Valid values: **"Nothing"**, **"Default"**, **"Hood"**. Specifying "Hood" as the only allowed headgear prevents getting armors with **NoRandomHood** flag.
- **hasWeapon : 0/1.** Whether the player must not/must have at least one weapon. Doesn't count items from the **Inventory** tab as weapons.
- **hasSpells : 0/1.** Whether the player must not/must have at least one spell. 0 prevents getting armors with **MageOutfit** flag. 
- **hasWeaponOrSpells : 0/1.** Whether the player must not/must have at least one weapon or spell. 0 prevents getting armors with **MageOutfit** flag.
- **wealthMin : 1-4.** The minimum required wealth level. 1 = **Beggar**, 2 = **Poor**, 3 = **Medium**, 4 = **Wealthy**. 2+ prevents getting rags as outfit.
- **wealthMax : 1-4.** The maximum required wealth level. 
- **hasBounty : 0/1.** Whether the player must not/must have a bounty on their head. Has priority over the **iAutoBounty** bounty chance.

An example for a location that is by some reason only fits noble breton or high elf spell warriors:
```json
"conditions" : {
    "raceIs" : [ "Breton", "High Elf" ],
    "armorTypeIs" : [ "Light", "Heavy" ],
    "hasWeapon" : 1,
    "hasSpells": 1,
    "wealthMin" : 3
}
```
For the list of default conditions, see [Conditions on default locations, location types and holds](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/Conditions-on-default-locations,-location-types-and-holds).

#### Notes about armorIs/armorIsNot/armorAddToRandom:
- For default armor sets you must specify here the corresponding **ArmorSets_...** (not **ArmorSet_...**) leveled list from Skyrim Unbound.esp. For addon-added armor sets you must specify here the same form as in **fArmorSet**. 
- It's recommended to use formlists so that other people can add more armors to them, if that makes sense in your case. Also, if there are [already existing formlists](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/Records-Reference#formlists) in SUR that you can use, use them.
- There are armor filters such as the **"Only Entry-Level Armors"** option, randomization restrictions (clothes must not be given with shields, heavy armor must not be given with only a dagger as a weapon) and [armor flags](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/armors#sflags--string-optional) that are applied on top of these conditions. For example, if your location doesn't include any entry-level armors but the player enabled **"Only Entry-Level Armors"**, your locations will be excluded from the randomization. Or if your locations includes both entry-level armors and non-entry-level armors, only entry level armors will be given with your location.

### sFlags : string[] (optional)
Flags here are strings in the array. To add a flag, add it to the array. Flags:
- **"DisableNearbyPredators"** - Enables the default auto predators disabler script for this location. It automatically disables nearby predators in a certain radius from the player when the player is teleported. It only disables actors that have **ActorTypeAnimal** keyword and are in one of the following factions: **PredatorFaction**, **SkeeverFaction**, **TrollFaction**. It's always automatically enabled for **Wilderness** locations, you don't need to add this flag to them.
- **"AlwaysGiveLightIfRandom"** - By default when the light (torch/lantern) is set to **Random**, SUR gives the player a light with 100% chance if the player spawns inside an interior, the parent location of which has **LocTypeDungeon** keyword, if the player is not a vampire or khajiit, doesn't have **Candlelight** or **Magelight** spell. This flag allows to enable this feature for other locations.

## Notes about some default location types

### Wilderness
Nearby predators are automatically disabled for wilderness locations, as if the **DisableNearbyPredators** flag was set for them.

### Bandit Camp, Warlock Lair and Vampire Lair
All the faction management is handled automatically for all locations of these types, including addon-added ones, however the method used only works correctly for locations that met certain conditions.
To better understand these limitations, you need to know how it works. It needs to detect the NPCs in the starting location. If the player starts in an interior, it follows the player through any number of interior cells, detecting NPCs in these cells. Once the player reaches an exterior or if the player started in an exterior, it detects NPCs in a certain area around the player and stops. Therefore, there are the following limitations:
1) If the location has a single interior cell, the player must start in that interior.
2) If the location has multiple interior cells, all the interior cells must be connected in a chain that looks like Exterior > Interior > Interior, where there's only one way you can get from one end to the other end, and the player must start in the final/farthest interior cell, so that the player always goes from that cell through all the other interior cells and all of them are loaded before exiting to the exterior.
3) If the location has interior cell(s) and multiple entrances to the interior, these entrances must not be too far from each other in the exterior.
4) If the locations only has an exterior, then it's fine (if it's not too big).

This limits where the starting marker can be placed and doesn't allow to use locations with complex cell structures such as most forts.

Only NPCs that have at least one faction from the corresponding SUR formlist (**BanditCamp/WalorkLair/VampireLairFactions(InteriorOnly)**) are made friends with the player. If enemies in your location use unique factions, specify them via the **fAdditionalFriendFactions**/**fAdditionalFriendFactionsInteriorOnly** property.
The following factions are already included in these formlists and therefore work by default:
- **Bandit Camp**: **BanditFaction**
- **Warlock Lair**: **WarlockFaction**, **NecromancerFaction**, **WarlockAllyFaction**, **SkeletonFaction**
- **Vampire Lair**: **VampireFaction**, **VampireThrallFaction**, **DLC1VampireCompanionFaction**, interior-only: **WolfFaction**

For the default locations SUR also does various additional preparations, such as unlocking locked chests and doors or giving the player the key, disabling or activating triggerboxes that trigger NPC voice lines/scenes or make the NPCs attack you. It's recommended to do the same for addon-added locations when needed, via [a script](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/Locations-with-Scripts).

## Limitations

Starting locations in Helgen or very nearby are probably a bad idea since v3.0.0 makes it so the MQ101 quest is only completed after the player is teleported to the starting location. Therefore, if you start in Helgen, you'll likely see how it's transformed.

#
## Template

```json
"locations" :
[
    {
        "fLocation" : "0x0|Plugin Name.esp",
        "sName" : "Location Type Name",
        "sType" : "City/Town/Inn/Wilderness/Border/Docks/Temple/Player Home/Homeless Shelter/Faction Headquarters/Bandit Camp/Warlock Lair/Vampire Lair/Other",
        "fLocationTypeList" : "0x0|Plugin Name.esp",
        "sHold" : "Eastmarch/Falkreath/Haafingar/Hjaalmarch/The Pale/The Reach/The Rift/Whiterun/Winterhold/Solstheim/Other",
        "fHoldList" : "0x0|Plugin Name.esp",
        "fQuest" : "0x0|Plugin Name.esp",
        "sParam" : "CustomParameter",
        "sAutoLocalInhabitant" : "Disabled/Region/Settlement",
        "sForceLocation" : "Dawnstar/Falkreath/Markarth/Morthal/Riften/Solitude/Whiterun/Windhelm/Winterhold/Raven Rock/Dragon Bridge/Ivarstead/Karthwasten/Riverwood/Rorikstead/Shor's Stone",
        "iAutoBounty" : [ 250, 2500, 0-100 ],
        "fAdditionalFriendFactions" : [ "0x0|Plugin Name.esp", "0x0|Plugin Name.esp" ],
        "fAdditionalFriendFactionsInteriorOnly" : [ "0x0|Plugin Name.esp", "0x0|Plugin Name.esp" ],
        "conditions" : {
            "never" : 1,
            "raceIs" : [ "Argonian", "Breton", "Dark Elf", "Imperial", "High Elf", "Khajiit", "Nord", "Orc", "Redguard", "Wood Elf" ],
            "raceIsNot" : [ "Argonian", "Breton", "Dark Elf", "Imperial", "High Elf", "Khajiit", "Nord", "Orc", "Redguard", "Wood Elf" ],
            "sexIs" : "M/F/Any",
            "isVampire" : 0-1,
            "isWerewolf" : 0-1,
            "armorTypeIs" : [ "Clothes", "Light", "Heavy" ],
            "isInRags" : 0-1,
            "armorIs" : [ "0x0|Plugin Name.esp", "0x0|Plugin Name.esp" ],
            "armorIsNot" : [ "0x0|Plugin Name.esp", "0x0|Plugin Name.esp" ],
            "armorAddToRandom" : [ "0x0|Plugin Name.esp", "0x0|Plugin Name.esp" ],
            "headgearIs" : [ "Nothing", "Default", "Hood" ],
            "hasWeapon" : 0-1,
            "hasSpells": 0-1,
            "hasWeaponOrSpells" : 0-1,
            "wealthMin" : 1-4,
            "wealthMax" : 1-4
        },
        "sFlags" : [ "DisableNearbyPredators", "AlwaysGiveLightIfRandom" ]
    }
]
```

## Examples

See the Orc Strongholds, Thalmor and Bruma addons.

## Local Inhabitant for mod-added settlements

**How to check where the player started in conditions on dialogues, etc.? How to implement conditions on dialogues, etc. when implementing Local Inhabitant for non-vanilla settlements?**

You can create a custom quest for your location and set a custom **Global Variable**, which you can then check via [**GetGlobalValue**](https://ck.uesp.net/wiki/Condition_Functions).

Alternatively, there is a reference **StartingLocationMarker** placed by SUR at the position where the player starts. You can then check its location using one of the following [condition functions](https://ck.uesp.net/wiki/Condition_Functions): **GetInCurrentLoc**, **GetInCurrentLocFormList**, **GetInCell**, **GetInSameCell**, **IsInSameCurrentLocAsRef**, **GetDistance**.

To check the value of the **Local Inhabitant** option, check global variables **PlayerIsLocalInhabitantOfSettlement**/**PlayerIsLocalInhabitantOfRegion** (**"Disabled"** = 0/0, **"Region"** = 0/1, **"Settlement"** = 1/1).

If you need to check if the player started as a **Local Inhabitant** in a specific settlement, you need to combine the checks for the global value/**StartingLocationMarker** and **PlayerIsLocalInhabitantOfSettlement**/**PlayerIsLocalInhabitantOfRegion**.

Example for dialogues that must be disabled if the player is a local inhabitant in a specific settlement:
```
Subject.GetGlobalValue(PlayerIsLocalInhabitantOfSettlement) = 0 OR
StartingLocationMarker.GetInCurrentLoc(the settlement location) = 0
```

Example for dialogues that must be enabled only if the player is a local inhabitant in a specific settlement:
```
Subject.GetGlobalValue(PlayerIsLocalInhabitantOfSettlement) = 1 AND
StartingLocationMarker.GetInCurrentLoc(the settlement location) = 1
```