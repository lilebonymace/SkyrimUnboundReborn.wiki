# SkyrimUnbound.json

**SkyrimUnbound.json** is a SUR configuration file located in **Data\SKSE\Plugins\SkyrimUnbound\SkyrimUnbound.json**. It stores the values of the **General Settings** from the MCM and also includes some additional settings.

**PapyrusUtil** ([LE](https://www.nexusmods.com/skyrim/mods/58705) | [SE](https://www.nexusmods.com/skyrimspecialedition/mods/13048)) is required for any changes in this json to be applied.

## Default contents:
```json
{
	"int" : 
	{
		"auto_open_mcm" : 0,
		"auto_open_mcm_delay" : 0,
		"auto_open_presets" : 0,
		"autosave" : 1,
		"black_screen" : 0,
		"clothes_in_starting_room" : 1,
		"hotkey" : 28,
		"intro_titles" : 1,
		"mcm_on_top" : 1,
		"preset_menu_hide_current_settings" : 0
	},
	"string" : 
	{
		"preset_menu_cancel_text" : "",
		"preset_menu_current_settings_text" : "",
		"preset_menu_header_text" : "",
		"preset_menu_random_text" : ""
	}
}
```
## Settings

### General Settings:
- **auto_open_mcm** - The value of the general setting **"Auto Open MCM"**. 0 - disabled, 1 - enabled.
- **auto_open_mcm_delay** - The value of the general setting **"Auto Open MCM - Delay"**. Must be an integer value.
- **auto_open_presets** - The value of the general setting **"Auto Open Presets"**. 0 - disabled, 1 - enabled.
- **autosave** - The value of the general setting **"Autosave"**. 0 - disabled, 1 - enabled.
- **black_screen** - The value of the general setting **"Black Screen"**. Must be an integer value.
- **clothes_in_starting_room** - The value of the general setting **"Clothes in Starting Room"**. 0 - disabled, 1 - enabled.
- **hotkey** - The value of the general setting **"Hotkey"**. This is a [keycode](https://ck.uesp.net/wiki/Input_Script#DXScanCodes) of the selected key.
- **intro_titles** - The value of the general setting **"Intro Titles"**. 0 - disabled, 1 - short titles, 2 - full titles.
- **mcm_on_top** - The value of the general setting **"MCM on Top"**. 0 - disabled, 1 - enabled.

### "Start with a Preset" Menu Settings:
- **preset_menu_hide_current_settings** - Whether the **"[Current Settings]"** option must be hidden from the **"Start with a Preset**" menu. 0 - don't hide, 1 - hide.
- **preset_menu_header_text** - Allows to override the text of the header of the **"Start with a Preset**" menu. An empty string means no override.
- **preset_menu_cancel_text** - Allows to override the text of the **"[Cancel]"** option from the **"Start with a Preset**" menu. An empty string means no override.
- **preset_menu_current_settings_text** - Allows to override the text of the **"[Current Settings]"** option from the **"Start with a Preset**" menu. An empty string means no override.
- **preset_menu_random_text** - Allows to override the text of the **"[Random Preset]"** option from the **"Start with a Preset**" menu. An empty string means no override.