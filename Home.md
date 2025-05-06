This wiki contains documentation for the extension framework of **Skyrim Unbound Reborn**:
- SE https://www.nexusmods.com/skyrimspecialedition/mods/27962
- LE https://www.nexusmods.com/skyrim/mods/98850

# Introduction

Skyrim Unbound Reborn provides an extension framework that allows users to create addons that extend the available starting options and add more locations, armors, weapons, items and spells. The extension framework allows to do that relatively easy and without editing any SUR scripts or records, which allows addons not to conflict with each other.

Feel free to ask me for help or suggest new features (i don't promise to add everything people ask, though).

## Options that can be added by addons
- **Locations** - to existing or new location types and holds. Optionally, SUR can run your Papyrus script when teleporting the player to your location, which allows you to do anything you want in addition to teleporting the player: add items, enable/disable objects, complete/advance/start quests, add the player to a faction, etc.
- **Armors**
- **Weapons** - to existing or new weapon types and weapon sets
- **Spells**
- **Items**

## Requirements for addons
- **PapyrusUtil** ([LE](https://www.nexusmods.com/skyrim/mods/58705) | [SE](https://www.nexusmods.com/skyrimspecialedition/mods/13048)) is required for addons.

## Installation of addons
- A correctly packed addon is installed like a regular mod. Install the addon archive via your mod manager, start a new game - and the SUR MCM will have all the options from your addon.  
- Addons are only read once, when you start a new game from the main menu. Therefore, if you added, removed, updated or edited an addon, you need to start a new game to see the changes.

## What addons consist of
An addon made using the SUR extension framework always has a **.json** file (or multiple files) in **Data\SKSE\Plugins\SkyrimUnbound\Addons**. It defines all the new options that the addon adds, it's the main file of the addon and it can be the only file. If you publish your addon, please include the required folders into your archive, so that users can install your mod with a mod-manager without putting the .json into the correct folder manually.

Addons can also have (depending on what the addon does):
- **.esp** plugin. The naming scheme for official addons is **Skyrim Unbound Addon - \<Addon Name\>.esp**, but the name of the .esp doesn't really matter.
- Papyrus scripts (**.pex** - the actual script, **.psc** - script source)
- **.txt** translation files in **Data\interface\translations** named in the **\<.esp plugin name\>_\<language\>.txt** format that allow easier translation of the names and descriptions of the added options to other languages
- other types of files (rarely)

## Examples

At the end of the [Compatibility](https://www.nexusmods.com/skyrimspecialedition/articles/1470) article there's a list with most of the existing SUR addons:
- SUR comes with some addons that are always installed. You can find them in **Data\SKSE\Plugins\SkyrimUnbound\Addons**.
- SUR has some addons available in the installer. If you want to see their files separately, you can extract the SUR archive - they are in the **addons** folder.
- There are also some third-party addons.

## Tools and skills required to create an addon

### xEdit and CK

In most cases creating an addon requires using [xEdit](https://www.nexusmods.com/skyrimspecialedition/mods/164)﻿ or **Creation Kit** (xEdit is enough for most things) and some basic mod editing/creation skills.

### JSONs

JSON files can be created or edited in any text editor, even the Windows Notepad, though a code editor like **VS Code**, **Sublime Text** or **Notepad++** would be better. If you don't know what JSON is, it's basically a special format of a text file, for example:

```json
{
    "requirements" : 
    {
        "required" : [ "ccBGSSSE001-Fish.esm" ]
    },
    "items" :
    [
        {
            "fItem" : "0x84F|ccBGSSSE001-Fish.esm"
        }
    ],
    "armors" :
    [
        {
            "fArmorSet" : "0xB76|ccBGSSSE001-Fish.esm",
            "sName" : "$SU_FishingClothes",
            "sType" : "Clothes"
        }
    ]
}
```
Everything in commas here is specific to SUR addons and is described in this wiki. The rules of how all JSON files are structed are called **JSON syntax**. It's recommended to get a basic understanding of JSON syntax (google it), though just looking at some examples may be enough since it's very simple, and SUR will let you know if your JSON has invalid syntax.

# Addon JSONs

Your addon must have a **.json** file (or multiple files, if you want) in **Data\SKSE\Plugins\SkyrimUnbound\Addons**. It's the main file of the addon that defines all the new options that your addon adds.

General notes:
- JSON names don't matter and only affect the order in which they are loaded.
- If a JSON has JSON invalid syntax or errors, such as missing required properties, incorrect types, unknown properties, etc., SUR will let you know by showing an error in a messagebox when loading addons (when you start a new game).
- Due to Papyrus and PapyrusUtil limitations, all names of JSON properties are case-sensitive, but at the same time SUR can't automatically find incorrect case errors for values that are optional, so be careful with this and use the capitalization exactly like in the documentation.
- Property **__comment** is reserved for comments in JSONs, if you want to add any.
- String values such as option names and descriptions allow both regular strings (e.g. "Musical Instrument") and SkyUI translation strings (e.g. "$SU_MusicalInstrument", strings that get replaced with regular strings specified in **Data\interface\translations\\<.esp plugin name\>_\<language\>.txt** files that you can create if your addon has an .esp). The latter are better since it simplifies translations of your addon to other languages.

## Referencing forms (records) in JSON

Game forms (records) are referenced in JSONs using a string in a special format. For example:
```
"0x801|Dawnguard.esm"
```
- **Dawnguard.esm** - the name of the plugin (with the extension) that the record is defined in.
- **801** - the FormID of the record without the load order prefix (the load order prefix is the first 2 digits of the FormID, or the first 5 digits (FExxx) if the plugin is .esl or ESL-flagged). The leading zeros can be removed. In this example: the full FormID - 04000801, after removing the load order prefix - 000801, after removing leading zeros - 801.
- **0x** - a mandatory prefix (technically it says that the number 801 is hexadecimal and not decimal).

Alternatively you can specify the FormID in a decimal form, without the **0x** prefix. To convert FormIDs to decimal form you can use an online converter (hexadecimal number to decimal), which there are plenty of. For example the example above in decimal form will look like:
```
"2049|Dawnguard.esm"
```
<ins>**This is the only format supported on LE**</ins>, since the LE version of PapyrusUtil is outdated and doesn't support the hexadecimal format.

## Structure

JSONs can contain the following top-level blocks (objects and arrays of objects):

- [requirements](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/requirements)
- [locationTypes](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/locationTypes)
- [holds](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/holds)
- [locations](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/locations)
- [armors](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/armors)
- [weaponSets](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/weaponSets)
- [weaponTypes](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/weaponTypes)
- [weapons](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/weapons)
- [spells](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/spells)
- [staffs](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/staffs)
- [items](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/items)

All of them are optional (only add the ones you need). The order of these blocks and elements inside them doesn't matter, SUR reads them in a predefined order.

The number of elements inside each block will be the number of options of that type that you want to add. For each element (option) there are properties (parameters) that you must ("required") or can ("optional") specify.

These wiki pages have the following main sections:
- **Properties** - All the parameters that you must or can specify for each element
- **Template** - JSON code with all properties that's easy to copy into your JSON and customize (remove unnecessary properties and change values)
- **Examples**

## How to create an addon
1. Read this wiki page.
2. Create an empty .json for your addon:
```json
{

}
```
3. **(Not required but recommended)** Add a [requirements](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/requirements) block if it's applicable.
4. Add the blocks from the list above for the types of options that you want to add, according to the correposing wiki pages. If necessary, create an .esp, Papyrus scripts or other files.

You can also start with this template (remove everything you don't need):

```json
{
    "requirements" : 
    {
        "required" : [ "Plugin Name 1.esp", "Plugin Name 2.esp" ],
        "requiredAny" : [ "Plugin Name 3.esp", "Plugin Name 4.esp" ],
        "incompatible" : [ "Plugin Name 5.esp", "Plugin Name 6.esp" ]
    },
    "locationTypes" :
    [

    ],
    "holds" :
    [

    ],
    "locations" :
    [

    ],
    "armors" :
    [

    ],
    "weaponSets" :
    [

    ],
    "weaponTypes" :
    [

    ],
    "weapons" :
    [

    ],
    "spells" :
    {

    },
    "staffs" :
    {

    },
    "items" :
    [

    ]
}
```