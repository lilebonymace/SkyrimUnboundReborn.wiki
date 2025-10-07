# Default armor lists

This is a list of all default FormLists with armor sets. You can add more armor sets to them via [fAddToLists](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/armors#faddtolists--form-optional) (nested formlists are not supported) or use them in location/location type/hold conditions.

**AddToRandom** lists for vanilla races. These armors are added to the randomization depending on the player race:
- **ArmorsArgonianRacialAddToRandom (0xD658A3)**
- **ArmorsBretonRacialAddToRandom (0xD658A4)**
- **ArmorsDarkElfRacialOrSolstheimAddToRandom (0xD658A5)** - The same list is used as an **addToRandom** list for Solstheim hold.
- **ArmorsHighElfRacialAddToRandom (0xD658A7)**
- **ArmorsImperialRacialAddToRandom (0xD658A6)**
- **ArmorsKhajiitRacialAddToRandom (0xD658A8)**
- **ArmorsNordRacialAddToRandom (0xD658A9)**
- **ArmorsOrcRacialOrOrcStrongholdAddToRandom (0xD658AA)** - The same list is used as an **addToRandom** list in the Orc Strongholds addon.
- **ArmorsRedguardRacialAddToRandom (0xD658AB)**
- **ArmorsWoodElfRacialAddToRandom (0xD658AC)**

Faction armors:
- **ArmorsImperialFaction (0xD5B6A1)** - Used in the **armorIs** condition for **Faction Headguarters > Imperial**.
- **ArmorsStormcloak (0xD5B6A2)** - Used in the **armorIs** condition for **Faction Headguarters > Stormcloak**.

Armor traits lists:
- **ArmorsMage (0x8045DB)** - Armor flag **MageOutfit** adds armor sets to this list.
- **ArmorsVampire (0xC90E80)** - Armor flag **VampireOutfit** adds armor sets to this list.
- **ArmorsRich (0xD4C39F)** - For these armors the chances of Beggar and Poor wealth sets are decreased and the chances for Medium and Wealthy sets are increased.
- **ArmorsWithReducedSteelWeaponsChance (0x8045D1)** - Armors in this list have a 1/3 chance of getting steel weapons when **Weapon Set** is Random, instead of a 1/2 chance.
