# SkyrimUnboundBalance.json

**SkyrimUnboundBalance.json** is a SUR configuration file located in **Data\SKSE\Plugins\SkyrimUnbound\SkyrimUnboundBalance.json**. It allows to change the balance of the randomization such as random counts of items.

**PapyrusUtil** ([LE](https://www.nexusmods.com/skyrim/mods/58705) | [SE](https://www.nexusmods.com/skyrimspecialedition/mods/13048)) is required for any changes in this json to be applied.

## Default contents:
```json
{
	"intList" : 
	{
		"gold1" : [ 0, 15 ],
		"gold2" : [ 50, 150 ],
		"gold3" : [ 150, 400 ],
		"gold4" : [ 400, 750 ],
		"food1" : [ 1, 1, 1 ],
		"food2" : [ 1, 2, 2 ],
		"food3" : [ 1, 3, 2 ],
		"food4" : [ 1, 3, 2 ],
		"drinks1" : [ 1, 1, 1 ],
		"drinks2" : [ 1, 2, 2 ],
		"drinks3" : [ 1, 3, 2 ],
		"drinks4" : [ 1, 3, 2 ],
		"potions2" : [ 1, 2, 2 ],
		"potions3" : [ 1, 3, 2 ],
		"potions4" : [ 1, 4, 2 ],
		"lockpicks1" : [ 1, 8, 4 ],
		"lockpicks2" : [ 1, 8, 4 ],
		"lockpicks3" : [ 1, 10, 4 ],
		"lockpicks4" : [ 1, 10, 4 ],
		"skooma1" : [ 1, 1, 1 ],
		"skooma2" : [ 1, 2, 1 ],
		"skooma3" : [ 1, 3, 1 ],
		"skooma4" : [ 1, 3, 1 ],
		"bounty" : [ 250, 2500, 60 ]
	}
}

```
## Settings

- **bounty** - The default auto bounty (for those locations that have a bounty chance). Contains 3 values: min bounty, max bounty and bounty chance in percents. The default settings give you a bounty between 250 and 2500 septims with 60% chance.

All other settings control the randomization of the count of starting items and follow the same logic:
- Each item group has 4 lines in the json, which represent the Wealth set selected by the player or randomly. 1 = Beggar, 2 = Poor, 3 = Medium, 4 =  Wealthy. There is no **potions1** because potions are disabled for the Beggar set.
- Each line contains an array of 2 or 3 values. The 1st one is the minimum number of items, the 2nd one is the maximum number of items, the 3rd one is the minimum number of items when that item is set to **Enabled** in the MCM by the player (in this case SUR increases the minimum number to better meet the player's expectations).
- The third value is optional and can be removed if you don't want to increase the number of items when these items are set to **Enabled**.