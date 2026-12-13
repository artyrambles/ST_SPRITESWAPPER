<img width="57" height="56" alt="BULBASAUR" src="https://github.com/user-attachments/assets/408da02e-bfa9-44af-a0c6-37135d092c69" /><img width="57" height="56" alt="CHARMANDER" src="https://github.com/user-attachments/assets/b955be03-d300-4701-9e13-bca2753f2f17" /><img width="57" height="56" alt="SQUIRTLE" src="https://github.com/user-attachments/assets/3816604a-8d34-460b-9be3-bb86cf9316c1" /> **STAHL'S SPRITE SWAPPER MOD** <img width="56" height="56" alt="BULBASAUR" src="https://github.com/user-attachments/assets/efe6b083-9225-43c9-b7e7-f6a2f46a53b4" /><img width="56" height="56" alt="CHARMANDER" src="https://github.com/user-attachments/assets/bd39b000-842a-47c5-947a-d11b79d488b5" /><img width="56" height="56" alt="SQUIRTLE" src="https://github.com/user-attachments/assets/8ea6d0fe-a2f8-42c6-9d81-c9205291f186" />

This mod is meant to be installed alongside any number of compatible Sprite Pack mods and lets the player choose which of the installed Sprite Pack mods to use from the mod's options menu.

## Features
- Detects installed compatible Sprite Pack mods and adds them as an entry to its mod options menu.
- Can change the scale of the backsprites (restart required to apply the setting, only works for gen1 and gen2 for now).
- Works with gen1, gen2, and gen3.
- Sprite Pack mods can supply either full color or palette-based sprites. (gen3 only supports full color!)
- Static front and back sprites are supported for all gens, as well as animated party menu icons.
- new in v1.3.2: animated sprites are now supported in games that have them (namely Emerald and Crystal)! see guide below for how to add them to your sprite pack.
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
UNOWN ! and UNOWN ? (exclamation mark and question mark) need to have their sprites named UNOWN_EM and UNOWN_QM, respectively.
Spinda doesn't get any special handling from the Sprite Swapper at the moment, so if you include the Spinda sprites keep in mind that it will no longer have its dynamic spots feature. Same goes for Deoxys at the moment but I'll think of something in future versions probably.
After rezipping the customized Sprite Pack mod, it can be distributed and installed like any other mod.

### Animated Front Sprites: Gen3 Emerald
As of v1.3.2 of the Sprite Swapper, it now supports replacing the second frame of animated front sprites (both normal and shiny) in Emerald.
Examples of animated sprites for Dunsparce will Hoppip be included in the next version of the Example Sprite Pack, to demonstrate the two options you have available to add animated sprites to your sprite pack mods.
You have 2 options right now on how to include the second frame in your sprite packs:
- **Option 1:** if you want to have animated frames, add a new folder in your assets/pokemon folder that is named "front_anim" and then drop your second frame into a "normal" or "shiny" folder respectively, with the sprite having the exact same filename as the static first frame. so basically do the same as you did for the static sprites, but instead of inside "front" the folder the second frame is inside is called "front_anim"
- **Option 2:**  if you want to have animated frames but don't wanna fumble with identically named files in slightly differently named folders, drop the second frame's sprite into the same folder you put the static sprite in, but name the sprite "f2_SPECIES", so for example if your original static sprite was called DUNSPARCE.png, name the second frame f2_DUNSPARCE.png instead and have it sit right beside the other file in the same folder.

The Sprite Swapper will attempt to figure out which option you are using based on whether it can find the respective files or not. Try not to mix the two options please, you will confuse the poor thing.

### Animated Front Sprites: Gen2 Crystal
As of v1.3.2 of the Sprite Swapper, it now supports replacing the entire animation sheet of front sprites (both normal and shiny) in Crystal.
Examples of animated sprites will be included in the next version of the Example Sprite Pack.

**You only have 1 option for swapping these animations out at the moment:**
Include the static frame of the front sprite as you normally would, and name it the SPECIES name in all-caps like you would have before.
Include a second graphic in the same folder where you put the static sprite. This second graphic is a vertically stacked sprite sheet where each frame of the animation is the same square pixel size and name it "sheet_SPECIES.png", so if you wanted to replace Charizard's sprite and animation, you need "CHARIZARD.png" and right next to it you need "sheet_CHARIZARD.png" in the same folder.
The animation will play the exact same way as its vanilla sprite will, so if you have a different number of frames in your spritesheet, they may be skipped, it may look weird, or if you have fewer frames than the vanilla one has, you might even run into worse issues. The shortest animated vanilla sheet has 2 frames (Kakuna), and the longest (that I've seen) has 14 frames (Celebi). Make sure to at least match the number of frames of the vanilla sheet, no matter what you do.
In the future I will look into a way to allow you to redefine the amount of frames for the mon's animation, but right now it's not my highest priority.

Check [this guide](SPRITE_PACK_GUIDE.md) for more in-depth info and notes about how to create and customize Sprite Packs. An up-to-date version of that guide is included in the example sprite pack zip.
