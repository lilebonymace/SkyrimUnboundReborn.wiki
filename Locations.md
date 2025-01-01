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

### iAutoBounty : array of integers (optional)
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

### sFlags : string array (optional)
Flags here are strings in the array. To add a flag, add it to the array (at any position). Flags:
- "DisableNearbyPredators" : Enables the default auto predators disabler mechanism for this location. It automatically disables nearby predators in a certain radius from the player when the player is teleported. It only disables actors that have ActorTypeAnimal keyword and are in one of the factions: PredatorFaction, SkeeverFaction, TrollFaction. It's always automatically enabled for Wilderness locations, no need to add this flag to them.
- "AlwaysGiveLightIfRandom" : By default when the light (torch/lantern) is set to Random, SUR gives the player a light with 100% chance if the player spawns inside an interior whose parent location has LocTypeDungeon keyword, if the player is not a vampire, doesn't have Candlelight or Magelight spell. This flag allows to enable this feature for other locations