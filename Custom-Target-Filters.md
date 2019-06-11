--**_New with V1.4_**--

# Custom Target Filters #

With update 1.4, map config has been extended to support custom target filters. You know these: '@aim', '@me', '@all', etc. Let's go through quick rundown of what they are and what you can do. Otherwise, if you know exactly what these are and are wetting yourself with excitement, grab a bottle and scroll down to [Setup](https://github.com/Scags/TF2-Jailbreak-Redux/wiki/Custom-Target-Filters#setup).

# Rundown #
Target filters or command filters, are strings/words that you can use with generic commands to target a certain set of players. A couple of examples are '@red', '@blue', AND even the [extra ones](https://github.com/Scags/TF2-Jailbreak-Redux/wiki/General-Overview#cool-stuff) included in TF2JR. Now, this ability is expanded to practically whatever you please.

Now, why do you need these? Well, you'll be able to access players that are in a certain location on a map. For example, you might have a minigame that people can exploit and get stuck in or something (look at you *insert overplayed jailbreak map here*). So instead of having to go into spectate and fly over and slay all those cucks in there, you can just "/slay @loserslocation" and voila, you game-ended a bunch of exploiters without having to press too move your mouse.

# [The Rules](https://www.youtube.com/watch?v=cd6unpM_5YA) #
Rule #1 is to be practical. You probably don't need 28 different filters on a single map unless you have the utmost confidence in your coordinate-getting abilities. Secondly, you can't make a filter with spaces in it... I think. You can't make a filter that already exists (medic, wardayloc, etc). This is *strictly* locational, and you have no control over a client's variables such as if they're warden or freeday or whatnot. Now that you've agreed to these terms of service, let's get started.

# Setup #
Open up your handy-dandy map config file (sourcemod/configs/tf2jail/mapconfig.cfg) and pick a map, any map.
```
	"ba_hopjb_v8"
	{
		"CellNames"			"cell_door"
		"CellsButton"		"open_cells"
		"FFButton"			"ff_toggle"
		
		//...
		"Target Filters"
		{
			"someminigame"	// One word!
			{
				"Description_All"		"that mini-game area"	// Responds something like "You slayed that mini-game area"
				"Description_None"		"all but that mini-game area"	// Same thing
				"Description_ML"		"0"	// If the phrase is multilingual, don't use this unless you know what you're doing
				"Coordinate_X"			"-2442.2"
				"Coordinate_Y"			"122.8"
				"Coordinate_Z"			"75.03"
				"Distance"			"500"	// Distance to reach from that exact point above
			}
		}
	}
```

Note the key words, they all serve a purpose in the creation of the target filter.
 - "Description_All":	Response when performing "@someminigame"
 - "Description_None":	Response when performing "@!someminigame"
 - "Description_ML":	1 If the response is multi-lingual, 0 otherwise. You should know what you're doing if you use this.
 - "Coordinate_(X/Y/Z)":	Straightforward, the location this filter exists upon.
 - "Distance":		How far (hu) this filter reaches from its coordinates. If you don't want a circle, use a damn [zones](https://forums.alliedmods.net/showthread.php?p=2023591) plugin.

Whenever a filter is created, it automatically gets its positive ("@") and its negative ("@!"). You guessed it, the one with the exclamation point does the opposite of the former. Therefore you don't need to supply it.

And if you want more, just add it below the former one, simple as that:
```
			"someminigame"
			{
				"Description_All"		"that mini-game area"
				"Description_None"		"all but that mini-game area"
				"Description_ML"		"0"
				"Coordinate_X"			"-2442.2"
				"Coordinate_Y"			"122.8"
				"Coordinate_Z"			"75.03"
				"Distance"			"500"
			}
			"someotherminigame"
			{
				"Description_All"		"that other mini-game area"
				"Description_None"		"all but that other mini-game area"
				"Description_ML"		"0"
				"Coordinate_X"			"-22.2"
				"Coordinate_Y"			"1022.8"
				"Coordinate_Z"			"75.03"
				"Distance"			"800"
			}
```

And that's that.