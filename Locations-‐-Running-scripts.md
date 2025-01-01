# Locations - Running scripts

It's possible to attach custom Papyrus scripts to locations, which allows you to perform any actions in addition to teleporting the player to the starting locations: adding items, enabling/disabling objects, completing/advancing/starting quests, adding the player to a faction, etc.

## Examples

See the Orc Strongholds addon.

## Steps

1. Create (in CK or xEdit) a new **Quest** that will host your script. You don't need to create an actual quest, just an empty invisible quest to attach your script to (this kind of quests are used in most mods that need to run Papyrus scripts that are not attached to specific ingame objects). Though, if your idea includes an actual quest, you can use the same quest (or you can start a different quest from this one).

2. Attach a new script to the created quest. The script must extend **SkyrimUnboundLocationAddonScript**. For that you can replace **"Quest"** in the **"Extends:"** field with **"SkyrimUnboundLocationAddonScript"** when adding a new script in CK or in the first line of an already created script. The first line of your script must look like this (replace YourScriptName with your script name):
```papyrus
Scriptname YourScriptName extends SkyrimUnboundLocationAddonScript
```
3. Add **PrepareStart** function to your script. SUR will call this function before teleporting the player to the starting location.
```papyrus
function PrepareStart(ObjectReference teleportMarker, string locationTypeParam, string locationParam)
endFunction
```

4. Specify the created quest in your JSON in the **fQuest** property. You can set it either on a specific location or on a location type. A single quest can be used for multiple locations or/and location types (but you can use as many quests with their own scripts as you want). If for some location **fQuest** is set both on this location and its location type, only the quest on the location will be used.

5. Now you can write any code you want in your script. 

## SkyrimUnboundLocationAddonScript Specification

Your location script must extend this script.
```papyrus
Scriptname YourScriptName extends SkyrimUnboundLocationAddonScript
```

### function PrepareStart
```papyrus
function PrepareStart(ObjectReference teleportMarker, string locationTypeParam, string locationParam)
endFunction
```
You can implement this function in your script. SUR calls this function before teleporting the player to the selected strarting location.

If this script is used for multiple locations or/and location types, you can use the parameters of this function to identify which location was selected this time.

**Parameters:**
- **ObjectReference teleportMarker**. This is the reference (the marker) that the player is being teleported to.
- **string locationTypeParam.** A custom string parameter for location types. If **sParam** is specified on the location type in its JSON, SUR will pass that value in this parameter. If it's not specified, this parameter will be an empty string. If you use a location type from another addon, its location type **sParam** will be passed to your function.
- **string locationParam.** A custom string parameter for specific locations. If **sParam** is specified on the specific location in its JSON, SUR will pass that value in this parameter. If it's not specified, this parameter will be an empty string.






One of the ways to identify the selected location is to check teleportMarker, for example:
```papyrus
ObjectReference Property MyMarker1 Auto 
ObjectReference Property MyMarker2 Auto 
FormList Property MyLocTypeList1 Auto

function PrepareStart(ObjectReference teleportMarker, string locationTypeParam, string locationParam)
    if teleportMarker == MyMarker1
        ;do stuff needed for MyMarker1 
    elseif teleportMarker == MyMarker2
        ;do stuff needed for MyMarker2
    elseif MyLocTypeList1.HasForm(teleportMarker)
        ;do stuff needed for all locations in MyLocTypeList1
    endif
    ;do stuff needed for all locations that this quest is used for
endFunction
```

```papyrus
function PrepareStart(ObjectReference teleportMarker, string locationTypeParam, string locationParam)
    if locationTypeParam == "MyType1" ;as set on the location type in the .json
        if locationParam == "1" ;as set on the location in the .json
            ;do stuff for location 1 of type 1
        elseif locationParam == "2"
            ;do stuff for location 2 of type 1
        endif
    elseif locationTypeParam == "MyType2"
        ;do stuff needed for all locations of type 2
    endif
endFunction
```


### When your code runs and how to control that
The PrepareStart function is run before teleporting the player to the strarting location. The player doesn't get teleported unless one of two things happen:
1) Your PrepareStart function returned (ended)
2) Your script called TeleportPlayer() function
TeleportPlayer() allows teleportation and waits until the player is teleported, and can be used if you need to run some code after teleportation. If you don't need that, you don't need to use this function.
I.e. there are two options:
```papyrus
function PrepareStart(ObjectReference teleportMarker, string locationTypeParam, string locationParam)
    ; code that runs before teleportation
endFunction
```
```papyrus
function PrepareStart(ObjectReference teleportMarker, string locationTypeParam, string locationParam)
    ; code that runs before teleportation
    TeleportPlayer()
    ; code that runs after teleportation
endFunction
```
If you have some code that runs after teleportation, SUR doesn't wait for the PrepareStart() function to return - both scripts run in in parallel and SUR enables controls and advances the SkryimUnbound quest stage regardless of whether your function already returned or not. This is the desired behavior in most cases, but not if you want to show some messagebox or other menu to the player in your location addon script, because then if the player has other mods that add menus that pop up after the game start (like class selection), these menus will interfere with yours. For such cases there's AfterTeleportationSync() function.
AfterTeleportationSync() is another function that you can use in addition to PrepareStart(). It's called after the player is teleported to the starting location and (which is the difference from code after you call TeleportPlayer() in PrepareStart()) SUR waits for this function to return before enabling player controls and advancing the SkyrimUnbound quest stage. It means that mod-added menus that pop-up after the game start and check these things to determine when to pop up will be delayed until this function returns.
```papyrus
function AfterTeleportationSync(ObjectReference teleportMarker, string locationTypeParam, string locationParam)
endFunction
```
Notes

Starting and stopping your quest
When creating a new quest in CK the "Start Game Enabled" flag is set. It's recommended to uncheck it, SUR will start your quest if it isn't started yet. It's also recommended to stop your quest once everything is done, unless you need it to be running. To do this, call Stop() in the last line of the PrepareStart function. This way your quest and script will only work when they're needed.