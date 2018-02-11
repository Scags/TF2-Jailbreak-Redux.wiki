This page is for people with very little SourcePawn experience. If you know what you're doing, you can ignore this and go on making your sweet last request. On the other hand, if you have no SourcePawn experience at all, you may be better off using the original TF2Jail plugin.

Let's say you have a grand idea for a last request, but you aren't exactly sure how the TF2JR LR building works. Here are step-by-step tutorial as to how you can make your very own custom LR! You'll be guided with an arrow '->' so don't put that in your code.

We're going to use 'TinyRound', a last request that turns all players super small, to use as an example to help us.

All last request structure is in jailhandler.sp, so let's go there.

We have a sound for TinyRound, so we make our lives easier and `#define` it so it's easier to remember and type.
```c
#define TinySound		"vo/scout_sf12_badmagic28.mp3"
```

Move down the code a few lines. Here we see the `enum` which treats names/words as integers. Come up with a short and sweet name with no spaces in it and add it to the enum like shown. (And it can't start with an integer)

```c#
enum /** LRs **/
{
	Suicide = 0,	//
	Custom = 1,		// These 2 shouldn't register with gameplay orientation and are kept out of randlr, -1 is regular gameplay btw
	FreedaySelf = 2,
	FreedayOther = 3,
	FreedayAll = 4,
	GuardMelee = 5,
	HHHDay = 6, // DO NOT FORGET TO ADD A COMMA TO THE SECOND-TO-LAST LR IN THE ENUM
	->TinyRound = 7 // Here it is, LR number 7

...
```

Now we can use our last request integer to be used in all kinds of functions such as `switch` statements, `arrays`, and more. This is much better than memorizing what number our LR has

Right below the enum we see another define. This is the maximum integer that the last request number can go to. We have it set to TinyRound which is also 7, so in turn we have 7 maximum last requests. The define's main purpose is the "Random Last Request" being able to grab a random integer between "FreedaySelf" and your new LR.
```cpp
#define LRMAX		TinyRound + (g_hPluginsRegistered.Length) // Ignore g_hPluginsRegistered.Length. It has to do with sub-plugins
```

If you need to test your last request without allowing it to be selected by regular players, don't increase the maximum and don't add it to the menu or strLRNames[](which we'll get to later).

The arrLRs[] array manages the count and pick each time the last request is selected. Ignore it

Move straight to the next array, `strLRNames[]` then name your lr whatever you want it to be (within 128 characters).
```c#
...
	"Headless Horsemann Day", // Comma!
	->"Tiny Round" // Same as the previous action we've done, only this time its a string and not an integer
```

Below that is `ManageDownloads()` where downloads happen. If we wish to use a sound in SourceMod, we have to `Precache` it so it is prepared to use when we call it.
```c#
	PrecacheSound(TinySound, true);
```

Simple enough. Now there is `LRMapStartVariables()` which will turn all of the numbers in the  `arrLRs[]` array to zero, resetting our LR choose count to 0 when the map starts. Since it uses LRMAX, we can ignore this again.

The next two functions don't apply to TinyRound, so let's skip down to `AddLRToMenu()` IF and only if we want to change the maximum times that the last request can be chosen for the map.
```cpp
...
        for (int i = 0; i < sizeof(strLRNames); i++) // We loop through our entirety of LRs. < 'sizeof(strLRNames)` is "almost" equal to LRMAX, keep it as is
	{ // This is just in case you don't want your LR to be the default '5' maximum picks per map
		iMax = LR_DEFAULT;	// LR_DEFAULT is defined as 5
		->if (i == TinyRound)	// Do something like this
			->iMax = 3;
		Format(strName, sizeof(strName), "%s (%i/%i)", strLRNames[i][0], arrLRS[i], iMax); // Our iMax would be 3, placing that number as the max when seen on the LR menu
		IntToString(i, strID, sizeof(strID)); 
		menu.AddItem(strID, strName, arrLRS[i] >= iMax ? ITEMDRAW_DISABLED : ITEMDRAW_DEFAULT); // Disables the LR selection if the max is too high. Ignore it.
	}
...
```

Next we need to add a small description of our LR to the "!listlrs" command. This is under `AddLRToPanel()`.
```c
...
	panel.AddItem("6", "Headless Horsemann Day- Turns all players into the HHH");
	->panel.AddItem("7", "Tiny Round- Honey I shrunk the players");
...
```

Now we get to handle what happens when someone selects TinyRound for a last request. Do as the following:
```c
...
	->case TinyRound:
	{
		if (!CheckSet(client, value, LR_DEFAULT)) // CheckSet: Checks to see if the LR count for the map is above its maximum. 
		// It would be obvious to keep it the same number as the 'iMax' from earlier. 
		// This is for safety because yaknow, bugs happen
		// 'value' is the number of times the LR has been picked this map, handled in our ArrayList
			return; // If it's above the max, 'return' so we don't fire the code below this
		CPrintToChatAll("{red}[JailRedux]{tan} %N has chosen {default}Super Small{tan} for everyone.", client); // Now we print to everyone's chat box what LR they have selected
		gamemode.iLRPresetType = TinyRound; // Set the preset number to TinyRound. Then when the round resets, the 'gamemode.iLRType' which we switch every other function will become TinyRound, allowing us to fire all of those functions.
		arrLRS.Set( request, value+1 ); // ++ (+1) to the array count
		return; // Then return and delete the menu
	}
...
```

Next we have `ManageHUDText()`, which is obviously the HUD that is shown on your screen. We need to make it show up as our LR name.
```cpp
...
		->case TinyRound: Format(strHudName, sizeof(strHudName), "Tiny Round"); // If you don't want a HUD text, skip the function. The HUD will be blank
...
```

The next function is `OnLRActivate()` which obviously happens when the round starts but has every living client contained in it. We're introduced to a `switch` statement which only "fires" code when that certain LR integer is active for the next round. Our LR integer is 7, which is also TinyRound, keeping the enum handy. Add the "case" below all of the other cases for organization, but keep it above "default" statement always.
```cpp
...
		->case TinyRound:SetEntPropFloat(client, Prop_Send, "m_flModelScale", 0.3); // m_flModelScale is, obviously, the scale of a client's model. Thus we make it tiny
...
		default: {	} // Default is blank which fires no code, so if you don't need this function for your LR, skip the function in its entirety
...
```

Now we're going to go through the function that fires on round start again. This time there are no players so we don't do the set the same global or gamemode "property" a bunch of times for every player in the loop. We do another `switch` statement and we'll continue to do so for almost all of the remaining functions.
```cpp
...
	->case TinyRound:
	{
		EmitSoundToAll(TinySound); // We get to use our sound
		CPrintToChatAll("{red}[JailRedux]{tan} SuperSmall for everyone activated.");
		gamemode.bIsWardenLocked = true; // We don't need a warden for this sweet LR
	}
...
```

We now have `ManageRoundEnd()` which just handles the end of a round. We don't want people to magically because normal sized again, so we set a timer to delay that for a bit.
```cpp
...
	->case TinyRound:SetPawnTimer(ResetModelProps, 1.0, player.index); // SetPawnTimer() is just a simple, non-repeating timer stock function that we have in our arsenal. player.index is the client's index. 
	// The ResetModelProps() function just sets the model scale back to 1.0, easy stuff
...
```
We get to skip around and go back in time to `ManageFFTimer()` where the Friendly-Fire functionaly is, of course, managed. So we get to use the handy dandy SetPawnTimer() again to set a delay to turn on Friendly-Fire.
```cpp
...
		->case 
		HHHDay, // You can use more than one enum value per case statement, separate them with commas
		TinyRound
		:SetPawnTimer(EnableFFTimer, 10.0, gamemode.iRoundCount); // We have gamemode.iRoundCount as our value in this function in case the round ends prematurely, and FF could be turned on at the next round. 
...
```

The next function that we need is `ManageCells()` which is our door functionality on round start. You could have done this under `OnManageRoundStart()` but this is more organized per LR. You have the choice of OPEN, CLOSE, LOCK (which is not recommended as cell doors only become unlocked through admin commands or when the round restarts), or UNLOCK.
```cpp
...
                        case FreedayAll, // You can have your case stretch over multiple lines with multiple LRs doing the same thing. Like shown.
			->TinyRound, 
			HHHDay, 
			Warday
			:gamemode.DoorHandler(OPEN);
		default: {	}
...
```

That's it, our completed last request. 
There are several other functions included in jailhandler, all of which have a good grasp of gamemode functionality. These combined with the near countless other gameplay functions allow developers to create almost any last request imaginable. 