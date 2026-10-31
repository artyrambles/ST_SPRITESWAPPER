<img width="57" height="56" alt="BULBASAUR" src="https://github.com/user-attachments/assets/408da02e-bfa9-44af-a0c6-37135d092c69" /><img width="57" height="56" alt="CHARMANDER" src="https://github.com/user-attachments/assets/b955be03-d300-4701-9e13-bca2753f2f17" /><img width="57" height="56" alt="SQUIRTLE" src="https://github.com/user-attachments/assets/3816604a-8d34-460b-9be3-bb86cf9316c1" /> **STAHL'S SPRITE SWAPPER MOD** <img width="56" height="56" alt="BULBASAUR" src="https://github.com/user-attachments/assets/efe6b083-9225-43c9-b7e7-f6a2f46a53b4" /><img width="56" height="56" alt="CHARMANDER" src="https://github.com/user-attachments/assets/bd39b000-842a-47c5-947a-d11b79d488b5" /><img width="56" height="56" alt="SQUIRTLE" src="https://github.com/user-attachments/assets/8ea6d0fe-a2f8-42c6-9d81-c9205291f186" />

This mod is meant to be installed alongside any number of compatible Sprite Pack mods and lets the player choose which of the installed Sprite Pack mods to use from the mod's options menu.

## Features
- Detects installed compatible Sprite Pack mods and adds them as an entry to its mod options menu.
- Can change the scale of the backsprites (restart required to apply the setting, only works for gen1 and gen2 for now).
- Works with gen1, gen2, and gen3.
- Sprite Pack mods can supply either full color or palette-based sprites. (gen3 only supports full color!)
- Static front and back sprites are supported, as well as animated party menu icons.
- DV-based shinies are supported for gen1 (if provided by the Sprite Pack), with a mod options toggle to disable them if that is not wanted.
- Sprite-swapping DV- and IV-based shinies is supported for gen2 and gen3.
- Custom species added through mods are supported, though it is experimental
- New in 1.3.0: individual sprites for Unown and Castform are now supported. Each letter/form can have its own normal and shiny sprites.
- If a sprite isn't provided by the Sprite Pack mod, the normal ("vanilla") sprite will be used for that Pokemon.
- Players can rescale backsprites with a handy mod setting that can rescale all of them or leave gen1 alone, which solves the problem of backsprites having different scales across gens.
- new in v.1.3.1: exporting chosen sprite pack option for other mods to read the setting more easily

## Creating Sprite Pack Mods
An example Sprite Pack Mod can be found in the releases tab. It was made to be as easy to customize as possible, needing basically no coding knowledge. Its included guide describes exactly what changes need to be made to the included Config and manifest files in order to customize the Sprite Pack mod.

Then, the sprite image files can be added by simply naming them after their species (in CAPSLOCK), as png files, going into their respective folders.
For Pokemon with special forms, you have to format them like UNOWN_L for Unown letter L, UNOWN_X for Unown letter X, for example, and CASTFORM, CASTFORM_SUN, CASTFORM_RAIN, and CASTFORM_HAIL for the respective weather form of Castform. Deoxys forms aren't supported yet.
After rezipping the customized Sprite Pack mod, it can be distributed and installed like any other mod.

Check [this guide](SPRITE_PACK_GUIDE.md) for more in-depth info and notes about how to create and customize Sprite Packs. An up-to-date version of that guide is included in the example sprite pack zip.
