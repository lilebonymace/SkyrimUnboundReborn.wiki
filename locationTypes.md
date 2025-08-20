# locationTypes : object[] (optional)

New location types. One element of this array is one location type (like **City** or **Inn**). New location types are included into the randomization, and you can also add randomization conditions.

## Properties

### fLocationTypeList : form (required)
You need to create a FormList record for your location type and specify it here. You can either pre-fill this formlist with all locations (those records that you specify in **fLocation** in the [locations](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/locations) array) that belong to this type or keep the formlist empty and make SUR fill it by setting this formlist in **fLocationTypeList** for each location that belongs to this type (not needed if you fill the formlist yourself).

### sName : string (required)
The name of this location type.

### sDescription : string (optional)
The description of this location type that is displayed at the bottom of the MCM when you highlight the MCM option.

### fQuest : form (optional)
If you need to run a custom script when teleporting the player to locations of this type, you can specify here your quest with the script. See [Locations with Scripts](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/Locations-with-Scripts).

### sParam : string (optional)
A custom string parameter passed as **locationTypeParam** to your location script. See [Locations with Scripts](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/Locations-with-Scripts).

### sAutoLocalInhabitant : string (optional)
Sets how **Local Inhabitant = Auto** works for locations of this type. Valid values: **"Region"**, **"Settlement"**. If not set, it's **"Disabled"**. This property can also be set for a specific location, the location value overrides the location type value. Also check [Local Inhabitant for mod-added settlements](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/locations#local-inhabitant-for-mod-added-settlements).

### iAutoBounty : integer[] (optional)
Enables the **Auto Bounty** feature for this location type. Contains 3 elements: the minimum bounty, the maximum bounty and the bounty chance in %. You can set -1 as the minimum and/or maximum bounty to use the default bounty (the one used for bandit camps). Example: 60% chance of a bounty between 250 and 2500 septims:
```json
"iAutoBounty" : [ 250, 2500, 60 ]
```

### conditions : object (optional)
Adds conditions that restrict when this location type is included into the randomization. All conditions have logical **AND** between them. All conditions are optional. If there are no locations with matching conditions in the location types and holds selected in the MCM, it ignores all conditions. Make sure that conditions don't contradict each other.

Conditions:
- **never : 1.** Never true.
- **raceIs : string[].** Checks if the player race is one of these. Valid values: **"Argonian"**, **"Breton"**, **"Dark Elf"**, **"Imperial"**, **"High Elf"**, **"Khajiit"**, **"Nord"**, **"Orc"**, **"Redguard"**, **"Wood Elf"**.
- **raceIsNot : string[].** Checks if the player race is not one of these.
- **hasSpells : 0/1.** Checks if the player has at least one spell.
- **hasWeapon : 0/1.** Checks if the player has at least one weapon. Doesn't count items from the **Inventory** tab as weapons.
- **hasWeaponOrSpells : 0/1.**
- **isInArmor : 0/1.** 0 = true if the player is in clothes. 1 = true if the player is in light or heavy armor.
- **isInRags : 0/1.** Check is the player is in the **Rags** armor set.
- **isVampire : 0/1.**
- **isWerewolf : 0/1.**
- **wealthIsOrLowerThan : 1-4.** 1 = **Beggar**, 2 = **Poor**, 3 = **Medium**, 4 = **Wealthy**.
- **wealthIsOrHigherThan : 1-4.**

An example for a location that is by some reason only fits noble breton or high elf spell warriors (but actually only use conditions when they are really needed):
```json
"conditions" : {
    "raceIs" : [ "Breton", "High Elf" ],
    "hasSpells": 1,
    "hasWeapon" : 1,
    "isInArmor" : 1,
    "wealthIsOrHigherThan" : 3
}
```

### sFlags : string[] (optional)
Flags here are strings in the array. To add a flag, add it to the array. Flags:
- **"DisableNearbyPredators"** - Enables the default auto predators disabler script for this location type. It automatically disables nearby predators in a certain radius from the player when the player is teleported. It only disables actors that have **ActorTypeAnimal** keyword and are in one of the following factions: **PredatorFaction**, **SkeeverFaction**, **TrollFaction**. It's always automatically enabled for **Wilderness** locations, you don't need to add this flag to them.
- **"AlwaysGiveLightIfRandom"** - By default when the light (torch/lantern) is set to **Random**, SUR gives the player a light with 100% chance if the player spawns inside an interior, the parent location of which has **LocTypeDungeon** keyword, if the player is not a vampire, doesn't have **Candlelight** or **Magelight** spell. This flag allows to enable this feature for other locations.

## Template

```json
"locationTypes" :
[
    {
        "fLocationTypeList" : "0x0|Plugin Name.esp",
        "sName" : "Location Type Name",
        "sDescription" : "Location type description.",
        "fQuest" : "0x0|Plugin Name.esp",
        "sParam" : "CustomParameter",
        "sAutoLocalInhabitant" : "Region/Settlement",
        "iAutoBounty" : [ 250, 2500, 1-100 ],
        "conditions" : {
            "never" : 1,
            "raceIs" : [ "Argonian", "Breton", "Dark Elf", "Imperial", "High Elf", "Khajiit", "Nord", "Orc", "Redguard", "Wood Elf" ],
            "raceIsNot" : [ "Argonian", "Breton", "Dark Elf", "Imperial", "High Elf", "Khajiit", "Nord", "Orc", "Redguard", "Wood Elf" ],
            "hasSpells": 0-1,
            "hasWeapon" : 0-1,
            "hasWeaponOrSpells" : 0-1,
            "isInArmor" : 0-1,
            "isInRags" : 0-1,
            "isVampire" : 0-1,
            "isWerewolf" : 0-1,
            "wealthIsOrHigherThan" : 1-4,
            "wealthIsOrHigherThan" : 1-4
        },
        "sFlags" : [ "DisableNearbyPredators", "AlwaysGiveLightIfRandom" ]
    }
]
```

## Examples

See the Orc Strongholds addon.