# locationTypes : array of objects (optional)

New location types. One element of this array is one location type (such as City or Inn). 

## Properties:

### fLocationTypeList : form (required)
You need to create a FormList record for your location type and reference it here. You can either pre-fill this formlist with all the new locations that belong to this type, or keep the formlist empty and make SUR fill it by setting this formlist in the "fLocationTypeList" property on each of the new locations that belong to this type (not needed if you fill the formlist yourself).

### sName : string (required)
The name of your location type.

### sDescription : string (optional)
The description of your location type that is displayed at the bottom of the MCM.

### fQuest : form (optional)
(see Running Scripts section) The quest hosting the custom script.

### sParam : string (optional)
(see Running Scripts section) A custom string parameter passed as locationTypeParam to custom scripts.

### sAutoLocalInhabitant : string (optional)
Sets how Local Inhabitant = Auto works for locations of this type. This property can also be set for a specific location, the location value overrides the location type one. Valid values: "Region", "Settlement". If not set, Local Inhabitant will be set to Disabled.

### iAutoBounty : integer[] (optional)
Enables the Auto Bounty feature for this location type. Contains 3 elements: the minimum bounty, the maximum bounty and the chance of bounty in percents. You can set -1 as the minimum and/or maximum bounty to use default bounty (the one used for bandit camps). Example: 60% chance of bounty between 250 and 2500 septims - "iAutoBounty" : [ 250, 2500, 60 ]

### conditions : object (optional)
Adds conditions that restrict when this location type is included into the randomization. All conditions have logical AND between them. All conditions are optional. If there are no locations of the location types selected by the player with matching conditions in the holds selected by the player, it ignores all conditions.

Conditions:
- **never : 1.** Never true.
- **raceIs : array of strings.** Valid values: "Argonian", "Breton", "Dark Elf", "Imperial", "High Elf", "Khajiit", "Nord", "Orc", "Redguard", "Wood Elf".
- **raceIsNot : array of strings.**
- **hasSpells : 0/1**
- **hasWeapon : 0/1.** Doesn't count items from the Inventory MCM tab as weapons.
- **hasWeaponOrSpells : 0/1.** Doesn't count items from the Inventory MCM tab as weapons.
- **isInArmor : 0/1.** 0 = True if the player is in clothes. 1 = True if the player is in light or heavy armor.
- **isInRags : 0/1.** Check is the player is in the "Rags" armor set.
- **isVampire : 0/1.**
- **isWerewolf : 0/1.**
- **wealthIsOrLowerThan : 1-4.** 1 = Beggar, 2 = Poor, 3 = Medium, 4 = Wealthy.
- **wealthIsOrHigherThan : 1-4.**

an example for a location that is by some reason only fits noble breton or high elf spell warriors:
```json
"conditions" : {
    "raceIs" : [ "Breton", "High Elf" ],
    "hasSpells": 1,
    "hasWeapon" : 1,
    "isInArmor" : 1,
    "wealthIsOrHigherThan" : 3
}
```

but actually only use conditions when they are really needed.

### sFlags : string[] (optional)
Flags here are strings in the array. To add a flag, add it to the array (at any position). Flags:
- "DisableNearbyPredators" : Enables the default auto predators disabler mechanism for this location. It automatically disables nearby predators in a certain radius from the player when the player is teleported. It only disables actors that have ActorTypeAnimal keyword and are in one of the factions: PredatorFaction, SkeeverFaction, TrollFaction. It's always automatically enabled for Wilderness locations, no need to add this flag to them.
- "AlwaysGiveLightIfRandom" : By default when the light (torch/lantern) is set to Random, SUR gives the player a light with 100% chance if the player spawns inside an interior whose parent location has LocTypeDungeon keyword, if the player is not a vampire, doesn't have Candlelight or Magelight spell. This flag allows to enable this feature for other locations

# holds : object[] (optional)

New holds. One element of this array is one hold. 

## Properties:

### fHoldList : form (required)
You need to create a FormList record for your hold and reference it here. You can either pre-fill this formlist with all the new locations that belong to this hold, or keep the formlist empty and make SUR fill it by setting this formlist in the "fHoldList" property on each of the new locations that belong to this hold (not needed if you fill the formlist yourself).

### sName : string (required)
The name of your hold.

### fCrimeFaction : form (optional)
A Faction record, the so called "crime faction" of your hold (the faction that is reponsible for tracking crimes in this hold). Specifying this property enables the Bounty option for your hold and automatically generates a Jail location for it.

# locations : object[] (optional)

New locations. One element of this array is one location option (such as City > Solitude or Inn > The Winking Skeever). 

## Properties:

### fLocation : form (required)
This can be either an object reference that the player will be teleported to (a world object, usually an invisible marker like XMarkerHeading) or a FormList with such references, one of which will be picked randomly (it allows you to have multiple positions for one location, like in the default City and Town locations). You can use an existing marker (which of course you can only see in Creation Kit), but usually you want to place a new marker, this can be done using Creation Kit or [Marker Placer](https://www.nexusmods.com/skyrimspecialedition/mods/63437). All references (markers) must be persistent (have Persistent flag in their record header or/and be located in a plugin that is not .esm/.esm-flagged. i recommend to add Persistent flag anyway), whether it's one specified in fLocation, or ones included in a formlist specified in fLocation.

### sName : string (optional)
The name of your starting location. If the name is not set, SUR will try to automatically retrieve it in the following priority: parent cell > parent location > parent worldspace.

### sType : string (optional)
If your location belongs to one of the default types, this must be the name of that type. Jail locations can't be added this way, they get created automatically for addon-added holds. There are also default types Player Home and Other that are hidden if no addons extend them. "Other" can be used if your location doesn't belong to any of the default types and you don't want to create a new one. Valid values: "City", "Town", "Inn", "Wilderness", "Border", "Docks", "Temple", "Player Home", "Homeless Shelter", "Faction Headquarters", "Bandit Camp", "Warlock Lair", "Vampire Lair", "Other". See notes about default location types below.

### fLocationTypeLists : form (optional)
If your location belongs to an addon-added location type, this is its formlist record (the one specified in the "fLocationTypeList" property of that location type). This can be used to add locations to location types added by other addons, as well as to the ones from your addon if you don't want to pre-fill the formlist (if you pre-fill it, you don't need to use this property).

### sHold : string (optional)
If your location belongs to one of the default holds, this must be the name of that hold. Valid values: "Eastmarch", "Falkreath", "Haafingar", "Hjaalmarch", "The Pale", "The Reach", "The Rift", "Whiterun", "Winterhold", "Solstheim", "Other". "Other" can be used if your location doesn't belong to any of the default holds and you don't want to create a new one. Each location must have a hold assigned, whether it's through "sHold", "fHoldList" or by prefilling your hold formlist.

### fHoldList : form (optional)
If your location belong to an addon-added hold, this is its formlist record (the one specified in the "fHoldList" property of that hold). This can be used to add locations to holds added by other addons, as well as to the ones from your addon if you don't want to pre-fill the formlist (if you pre-fill it, you don't need to use this property). Each location must have a hold assigned, whether it's through "sHold", "fHoldList" or by prefilling your hold formlist.

### fQuest : form (optional)
(see Running Scripts section) The quest hosting the custom script.

### sParam : string (optional)
(see Running Scripts section) A custom string parameter passed as locationParam to custom scripts.

### sAutoLocalInhabitant : string (optional)
Sets how Local Inhabitant = Auto works for this location. This property can also be set for a location type, the location value overrides the location type one. Valid values: "Disabled", "Region", "Settlement". If not set, the location type value will be used (for vanilla location types: Player Home, Homeless Shelter, Faction Headquarters = "Settlement"; Bandit, Warlock, Vampire Lair = "Region").

### sForceLocation : string (optional)
When Local Inhabitant is enabled, to identify to which settlement your location belongs SUR checks in which location your marker is. By location i mean the technical location, the Location record set in the properties of the cell (or the worldspace if the cell doesn't have any location set). However if you place a marker in a mod-added interior that is not properly set or on the edge of a settlement, it's possible that your marker won't technically be in this settlement location. In such cases if you want the Local Inhabitant option to work with your location, you need to set sForceLocation. Valid values: "Dawnstar", "Falkreath", "Markarth", "Morthal", "Riften", "Solitude", "Whiterun", "Windhelm", "Winterhold", "Raven Rock", "Dragon Bridge", "Ivarstead", "Karthwasten", "Riverwood", "Rorikstead", "Shor's Stone".

### iAutoBounty : integer[] (optional)
Enables the Auto Bounty feature for this location type. Contains 3 elements: the minimum bounty, the maximum bounty and the chance of bounty in percents. You can set -1 as the minimum and/or maximum bounty to use default bounty (the one used for bandit camps). Overrides the same setting set on the location type. Example: 60% chance of bounty between 250 and 2500 septims - "iAutoBounty" : [ 250, 2500, 60 ]

### fAdditionalFriendFactions : form[] (optional)
Only for location types "Bandit Camp", "Warlock Lair" and "Vampire Lair". Allows to specify a list of additional enemy factions that must be made friends with the player when starting in this location, in addition to the vanilla factions that are already used by default. (see "Notes about default location types")

### fAdditionalFriendFactionsInteriorOnly : form[] (optional)
Same as fAdditionalFriendFactions, but NPCs in these factions will only be made friends if they're in an interior cell (useful for tamed animals).

### conditions : object (optional)
Adds conditions that restrict when this location is included into the randomization. See the same property in "locationTypes" for detals.

### sFlags : string[] (optional)
Flags here are strings in the array. To add a flag, add it to the array (at any position). Flags:

    "DisableNearbyPredators" : Enables the default auto predators disabler mechanism for this location. It automatically disables nearby predators in a certain radius from the player when the player is teleported. It only disables actors that have ActorTypeAnimal keyword and are in one of the factions: PredatorFaction, SkeeverFaction, TrollFaction. It's always automatically enabled for Wilderness locations, no need to add this flag to them.
    "AlwaysGiveLightIfRandom" : By default when the light (torch/lantern) is set to Random, SUR gives the player a light with 100% chance if the player spawns inside an interior whose parent location has LocTypeDungeon keyword, if the player is not a vampire, doesn't have Candlelight or Magelight spell. This flag allows to enable this feature for other locations