# Records you can edit to customize the mod

## ObjectReferences

- **SkyrimUnboundMarkerCharGen (0x1C9814)** - Sets the exact position in the starting room that the player starts at. Can be safely moved to a different cell.

## GlobalVariables

- **MQ103LevelRequirement** - Allows to add a level requirement for the Bleak Falls Barrow quest that the player can take from Balgruuf by saying "I'm looking for work". Default: 0.

- **AdventurerCommentsLocsDiscoveredReq** - If you're a local inhabitant at some settlement, this is the number of locations that the player must discover for the people of this settlement to call you an adventurer. Default: 11.

## LeveledItems

- **ArmorSets_..., ArmorSet_..., ArmorPart_...** - Leveled lists for armors that the player can get. The default armor lists are structured in the following way: the main list is ArmorSets_..., it includes one or multiple ArmorSet_... lists for each armor set, each of which contains ArmorPart_... lists for each armor part that the armor set contains. This structure is not technically required, it's choosen because it allows to easily add more armor parts and armor sets. Armor leveled lists include the default headgear (the one that's given if Headgear="Default" in the MCM, it won't be given if a different option is selected). Armor leveled lists also include shields, if the armor has a matching shield (it won't be given if a shield wasn't selected). Shield_DefaultClothes / Shield_DefaultLightArmor / Shield_DefaultHeavyArmor are the default shields that are given if the armor leveled list doesn't include any shield.

- **Shield_...** - Leveled lists for shields that the player can get. To set a specific shield or list of shields for a specific armor, add it to the armor leveled list (it won't be given if a shield wasn't selected). Shield_DefaultClothes / Shield_DefaultLightArmor / Shield_DefaultHeavyArmor are the default shields that are given if the armor leveled list doesn't include any shield.

- **SkyrimUnboundFoodBeggar / SkyrimUnboundFoodCheap / SkyrimUnboundFoodCommon / SkyrimUnboundFoodNoble** - The possible foods that the player can get depending on their Wealth (Beggar/Poor/Medium/Wealthy respectively). The number of food that the player can get can be changed in [SkyrimUnboundBalance.json](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/SkyrimUnboundBalance.json). 

- **SkyrimUnboundDrinksCheap / SkyrimUnboundDrinksCommon / SkyrimUnboundDrinksNoble** - The possible drinks that the player can get depending on their Wealth (Beggar+Poor/Medium/Wealthy respectively). The number of drinks that the player can get can be changed in [SkyrimUnboundBalance.json](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/SkyrimUnboundBalance.json). 

- **SkyrimUnboundPotionsCommon + SkyrimUnboundPotionsCommonMagic / SkyrimUnboundPotionsNoble + SkyrimUnboundPotionsNobleMagic** - The possible potions that the player can get depending on their Wealth (Poor+Medium/Wealthy respectively; with the Beggar wealth set potions are not available). Potions for mages must be added to the "Magic" lists and the rest must be added to the normal lists. The number of potions that the player can get can be changed in [SkyrimUnboundBalance.json](https://github.com/lilebonymace/SkyrimUnboundReborn/wiki/SkyrimUnboundBalance.json). 

- **SkyrimUnboundGems** - The possible gems that the player can get. The gems are added with count 2 if the Wealth is "Wealthy", this is hardcoded.

- **SkyrimUnboundLantern** - The possible lanterns that the player can get. If this list has at least 1 item, a "Lantern" item option appears in the MCM. The lanterns from lantern mods that SUR supports are added to this list via a script.



 



