# holds : object[] (optional)

New holds. One element of this array is one hold. Any mod-added worldspaces can be added as holds. New holds are included into the randomization.

## Properties

### fHoldList : form (required)
You need to create a **FormList** record for your hold and specify it here. You can either pre-fill this formlist with all locations (those records that you specify in **fLocation** in the [locations](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/locations) array) that belong to this hold or keep the formlist empty and make SUR fill it by setting this formlist in **fHoldList** for each location that belongs to this hold (not needed if you fill the formlist yourself).

### sName : string (required)
The name of this hold.

### fCrimeFaction : form (optional)
A **Faction** record, the **"Crime Faction"** of this hold (the faction reponsible for tracking crimes in this hold that should already exist in the mod that you're making the addon for). Specifying this property enables the **Bounty** option for this hold and automatically generates a **Jail** location for it.

### conditions : object (optional)

Conditions:
- **armorAddToRandom : form[].** Armor sets or FormLists with armor sets (nested formlists are not supported) that will be added to the armor randomization if the selected starting location is in this hold. Also read [Notes about armorIs/armorIsNot/armorAddToRandom](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/locations#notes-about-armorisarmorisnotarmoraddtorandom).

For the list of default conditions, see [Conditions on default locations, location types and holds](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/Conditions-on-default-locations,-location-types-and-holds).

## Template

```json
"holds" :
[
    {
        "fHoldList" : "0x0|Plugin Name.esp",
        "sName" : "Hold Name",
        "fCrimeFaction" : "0x0|Plugin Name.esp",
        "conditions" : {
            "armorAddToRandom" : [ "0x0|Plugin Name.esp", "0x0|Plugin Name.esp" ]
        },
    }
]
```

## Examples
See the **Bruma** addon.