# staffs : object (optional)

Allows to add new staffs to SUR or remove existing staffs. New staffs are included into the randomization.

## Properties

### remove : form[] (optional)
Staffs to remove from SUR. It can only remove vanilla staffs and staffs added by JSONs that are loaded before your addon (they're loaded in the alphabetical order). This can be used to make addons/patches for magic overhauls that change the level of spells that are novice in vanilla or for something like the **ApocalypseBalanceAdjustments.json** that applies the changes of **Balance Adjustments for Apocalypse** to the **Apocalypse** addon.

### alteration : form[] (optional)
### conjuration : form[] (optional)
### destruction : form[] (optional)
### illusion : form[] (optional)
### restoration : form[] (optional)
Staffs of the corresponding schools to add to SUR. Staff names are extracted automatically.

## Template
```json
"staffs" : 
{
    "remove" :
    [
        "0x0|Plugin Name.esp",
        "0x0|Plugin Name.esp"
    ],
    "alteration" : 
    [
        "0x0|Plugin Name.esp",
        "0x0|Plugin Name.esp"
    ],
    "conjuration" : 
    [
        "0x0|Plugin Name.esp",
        "0x0|Plugin Name.esp"
    ],
    "illusion" : 
    [
        "0x0|Plugin Name.esp",
        "0x0|Plugin Name.esp"
    ],
    "restoration" : 
    [
        "0x0|Plugin Name.esp",
        "0x0|Plugin Name.esp"
    ]
}
```

## Examples

From the **Mysticism** addon:
```json
"staffs" :
{
    "conjuration" : 
    [
        "0xE1FB5B|MysticismMagic.esp",
        "0xBE122|Skyrim.esm"
    ],
    "illusion" : 
    [
        "0xC62046|MysticismMagic.esp"
    ],
    "restoration" : 
    [
        "0xD2C9FB|MysticismMagic.esp",
        "0xD4B03C|MysticismMagic.esp",
        "0x29B94|Skyrim.esm"
    ]
}
```