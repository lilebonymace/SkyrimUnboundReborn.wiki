# spells : object (optional)

Allows to add new spells to SUR or remove existing spells.

## Properties:

### remove : form[] (optional)
Spells to remove from SUR. It can only remove vanilla spells and spells added by JSONs that are loaded before your addon (they're loaded in the alphabetical order). This can be used to make addons/patches for magic overhauls that change the level of spells that are novice in vanilla or for something like the **ApocalypseBalanceAdjustments.json** that applies the changes of **Balance Adjustments for Apocalypse** to the **Apocalypse** addon.

### alteration : form[] (optional)
### conjuration : form[] (optional)
### destruction : form[] (optional)
### illusion : form[] (optional)
### restoration : form[] (optional)
Spells of the corresponding schools to add to SUR. Spell names are extracted automatically.