
# Quest Stages

The SkyrimUnbound quest has the following stages that you can check:
* **10** - The player closed the character creation menu and got controls.
* **20** - The player clicked "Let's Go" or "Preview Mode" or used the "Start with a Preset" menu, SUR started doing all the required preparations.
* **30** - The preview mode is enabled. This stage is skipped when not using the preview mode.
* **90** - SUR started doing final preparations before teleporting the player to the starting location.
* **100** - The player is teleported to the starting location, the start is completed, the controls are enabled.

The original Skyrim Unbound only had stages 10 (after the intro titles) and 100.  

To avoid adding Skyrim Unbound.esp as a master, you can use **Game.GetFormFromFile(0xD62, "Skyrim Unbound.esp")**.

# Mod Events

Available SKSE Mod Events:
* **SkyrimUnbound_OnAddonsLoaded**
* **SkyrimUnbound_OnControlsEnabled** - Sent after the player closes the character creation menu and gets controls. 
* **SkyrimUnbound_OnRaceMenuClosed** - Sent each time after the player closes the character creation menu opened via SUR, i.e. the same as **SkyrimUnbound_OnControlsEnabled** + each time the player closes the character creation menu opened in the Preview Mode via the hotkey menu.
* **SkyrimUnbound_OnPlayerTeleported** - Sent after the player is teleported to the starting location.
* **SkyrimUnbound_OnAdventureBegun** - Sent after the player is teleported to the starting location, all final preparations after it are done and the start is completed.

**Usage example:**
```Papyrus
Event OnInit()
    RegisterForModEvent("SkyrimUnbound_OnAdventureBegun", "OnAdventureBegun") ; the second parameter is your callback function name
endEvent

Event OnPlayerLoadGame() ; only works on a ReferenceAlias filled with the Player NPC
    RegisterForModEvent("SkyrimUnbound_OnAdventureBegun", "OnAdventureBegun")
endEvent

Event OnAdventureBegun() ; your callback function, can be named how you want
    ; ... your code ...
    UnregisterForModEvent("SkyrimUnbound_OnAdventureBegun") ; if you no longer need to track this event
endEvent
```