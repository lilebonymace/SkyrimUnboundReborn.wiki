# weaponTypes : object[] (optional)

New weapon types. One element of this array is one weapon type option. New weapon types can be included into the randomization by adding **AddToRandom** flag.

Staffs can be added via [staffs](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/staffs).

## Properties

### fWeaponTypeList : form (required)
You need to create a **FormList** record for your weapon type and specify it here. You can either pre-fill this formlist with all weapons that belong to this type, or keep the formlist empty and make SUR fill it by setting this formlist in **fWeaponTypeList** for each weapon that belongs to this type (not needed if you fill the formlist yourself).

### sName : string (required)
The name of this weapon type.

### sCategory : string (required)
The category of this weapon type. Valid values: **"1H"**, **"2H"**, **"Ranged"**.

### sFlags : string[] (optional)
Flags here are strings in the array. To add a flag, add it to the array. Flags:
- **"AddToRandom"** - Includes this weapon type into the randomization (new weapon types are not included in the randomization without this flag). Not supported for ranged weapons.

## Template

```json
"weaponTypes" : 
[
    {
        "fWeaponTypeList" : "0x0|Plugin Name.esp",
        "sName" : "Weapon Set Name",
        "sCategory" : "1H/2H/Ranged",
        "sFlags" : [ "AddToRandom" ]
    }
]
```