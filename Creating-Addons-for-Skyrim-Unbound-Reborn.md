# Introduction

Skyrim Unbound Reborn provides an extension framework that allows users to create addons that extend the available starting options and add more locations, armors, weapons, items and spells. The extension framework allows to do that relatively easy and without editing any SUR scripts or records, which allows addons not to conflict with each other.

### Requirements for addons
- **PapyrusUtil** ([SE](https://www.nexusmods.com/skyrimspecialedition/mods/13048) | [LE](https://www.nexusmods.com/skyrim/mods/58705)) is required for addons.

### Addons installation
- A correctly packed addon is installed like a regular mod.  
- If the addon has an **.esp**, then of course you must enable it.  
- Addons are only read once, when you start a new game from the main menu. Therefore, if you added, removed, updated or edited an addon, you need to start a new game to see the changes.
- Other than that, you don't need to do anything to enable the addon in SUR.

### Addon files
An addon made using the SUR extension framework always has a **.json** file in **Data\SKSE\Plugins\SkyrimUnbound\Addons**. This is the main file of the addon that SUR reads and it can be the only file.

Addons can also have:
- **.esp**
- Papyrus scripts (**.pex** - the actual script, **.psc** - script source)
- **.txt** translation files in **Data\interface\translations**
- other types of files (rarely)



In most cases creating an addon requires using xEdit﻿ or Creation Kit (xEdit is enough for most things) and some basic mod editing/creation skills.