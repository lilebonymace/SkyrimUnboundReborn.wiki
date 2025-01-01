### How to check where the player started in conditions on dialogues, etc.? How to implement conditions on dialogues, etc. when implementing **Local Inhabitant** for non-vanilla settlements?

There is a reference **StartingLocationMarker** placed by SUR at the position where the player starts. You can then check its location using one of the following [condition functions](https://ck.uesp.net/wiki/Condition_Functions): **GetInCurrentLoc**, **GetInCurrentLocFormList**, **GetInCell**, **GetInSameCell**, **IsInSameCurrentLocAsRef**, **GetDistance**.
Alternatively, you can create a custom quest for your location and set a custom **Global Variable**, which you can then check via **GetGlobalValue**.

To check the value of the **Local Inhabitant** option, check global variables **PlayerIsLocalInhabitantOfSettlement**/**PlayerIsLocalInhabitantOfRegion** (**"Disabled"** = 0/0, **"Region"** = 0/1, **"Settlement"** = 1/1).

If you need to check if the player started as a **Local Inhabitant** in a specific settlement, you need to combine the checks for **StartingLocationMarker** and **PlayerIsLocalInhabitantOfSettlement**/**PlayerIsLocalInhabitantOfRegion**.

Example for dialogues that must be disabled if the player is a local inhabitant in a specific settlement:
```
Any.GetGlobalValue(PlayerIsLocalInhabitantOfSettlement) = 0 OR
StartingLocationMarker.GetInCurrentLoc(the settlement location) = 0
```

Example for dialogues that must be enabled only if the player is a local inhabitant in a specific settlement:
```
Any.GetGlobalValue(PlayerIsLocalInhabitantOfSettlement) = 1 AND
StartingLocationMarker.GetInCurrentLoc(the settlement location) = 1
```