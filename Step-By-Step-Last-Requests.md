This page is for people with very little SourcePawn experience. If you know what you're doing, you can ignore this and go on making your sweet last request. On the other hand, if you have no SourcePawn experience at all, you may be better off using the original TF2Jail plugin.

Let's say you have a grand idea for a last request, but you aren't exactly sure how the TF2JR LR building works. Here are step-by-step tutorial as to how you can make your very own custom LR! You'll be guided with an arrow '->' so don't put that in your code.

We're going to use 'Warday', a minigame that has been built into the plugin, to use as an example to help us.

All last request structure is in jailhandler.sp, so let's go there.

We have sound in this certain LR so let's do ourselves a favor by defining it's path so it's easier for us to use it later
```cpp
#define WardaySound		"tf2jailredux/warday.mp3"
```

Move down the code a few lines. Here we see the `enum` which treats names/words as integers. Come up with a short and sweet name with no spaces in it and add it to the enum like shown.

```c#
enum /** LRs **/
{
	Suicide = 0,	//
	Custom = 1,		// These 2 shouldn't register with gameplay orientation and are kept out of randlr, -1 is regular gameplay btw
	FreedaySelf = 2,
	FreedayOther = 3,
	FreedayAll = 4,
	GuardMelee = 5,
	HHHDay = 6,
	TinyRound = 7,
	HotPrisoner = 8,
	Gravity = 9,
	RandomKill = 10, // DON'T FORGET TO ADD A COMMA HERE AND DON'T SKIP NUMBERS
	->Warday = 11, // Here it is, LR number 11
...
```

Now we can use our last request integer to be used in all kinds of functions such as `switch` statements, `arrays`, and more. This is much better than memorizing what number our LR has

Right below the enum we see another define. This is the maximum integer that the last request number can go to. We have it set to Warday which is also 11. The define's main purpose is the "Random Last Request" being able to grab a random integer between "FreedaySelf" and your new LR.
```cpp
#define LRMAX		Warday// + (g_hPluginsRegistered.Length) // Ignore the commented code
```

If you need to test your last request without allowing it to be selected by regular players, don't increase the maximum and don't add it to the menu or strLRNames[](which we'll get to later).

Move down to the `arrLRS[]` array, then move to the bottom of it.
```c#
...
	0,
	->0 // Add another zero, once again don't forget the comma above it
};
```

Move straight to the next array, `strLRNames[]` then name your lr whatever you want it to be (within 128 characters).
```c#
...
	"Sniper!",
	->"Warday" // Same as the previous action we've done, only this time its a string and not an integer
```

The next function is `ManageDownloads()` which precaches and adds files to be downloaded for us. Since Warday has a sound with it, let's use our very useful stock function and 'Prepare' it.
```c#
...
	PrepareSound(WardaySound); // We defined this earlier, so we don't have to type the entire file path here
}
```

Below that is `LRMapStartVariables()` which will turn all of the numbers in the  `arrLRs[]` array to zero, resetting our LR choose count to 0 when the map starts. Since it uses LRMAX, we can ignore this.

The next two functions don't apply to Warday, so let's skip down to `AddLRToMenu()` IF and only if we want to change the maximum times that the last request can be chosen for the map.
```cpp
...
        for (int i = 0; i < sizeof(strLRNames); i++) // We loop through our entirety of LRs. < 'sizeof(strLRNames)` is equal to LRMAX, it's just another way of showing it
	{ // This is just in case you don't want your LR to be the default '5' maximum picks per map
		iMax = LR_DEFAULT;	// LR_DEFAULT is defined as 5
		->if (i == Warday)	// Do something like this
			->iMax = 3;
		Format(strName, sizeof(strName), "%s (%i/%i)", strLRNames[i][0], arrLRS[i], iMax); // Our iMax would be 3, placing that number as the max when seen on the LR menu
		Format(strID, sizeof(strID), "%i", i+1, arrLRS[i] >= iMax ? ITEMDRAW_DISABLED : ITEMDRAW_DEFAULT); // Disables the LR selection if the max is too high
	// Random LR is 0 within the menu, so we have to move everything in our LR enum up 1 integer to account for it. Don't touch this
		menu.AddItem(strID, strName);
	}
...
```

Next we need to add a small description of our LR to the "!listlrs" command. This is under `AddLRToPanel()`.
```c
...
	panel.DrawItem("Sniper- A hired gun to take out some folks");
	->panel.DrawItem("Warday- Team Deathmatch"); // listlr is a panel instead of a menu, so it's a different function
...
```

Next we have `ManageHUDText()`, which is obviously the HUD that is shown on your screen. We need to make it show up as our LR name.
```cpp
...
		->case Warday:Format(strHudName, sizeof(strHudName), "Warday"); // If you don't want a HUD text, skip the function. The HUD will be blank
		default: {	}
...
```

The next part of our LR creation is the "Menu Handler" which controls what happens when someone picks the last request from the !givelr menu. Do the following:
```c
				->case (Warday+1): // Like before, we add +1 because of the random lr being 0. (Warday + 1 = 12)
				{
					if (!CheckSet(client, arrLRS[Warday], LR_DEFAULT)) // CheckSet: Checks to see if the LR count for the map is above its maximum. It would be obvious to keep it the same number as the 'iMax' from earlier
						return; // If it's above the max, 'return' so we don't fire the code below this
					CPrintToChatAll("{red}[JailRedux]{tan} %N has chosen to do a {default}Warday{tan}.", client); // Now we print to everyone's chat box what LR they have selected
					gamemode.iLRPresetType = Warday; // Set the preset number to Warday. Then when the round resets, the 'gamemode.iLRType' which we've been switching so often will become Warday, allowing us to fire all of those functions.
					arrLRS[Warday]++; // ++ (+1) to the array count
					return; // Then return and delete the menu
				}
```


The next function is `OnLRActivate()` which obviously happens when the round starts but has every living client contained in it. We're introduced to a `switch` statement which only "fires" code when that certain LR integer is active for the next round. Our LR integer is 11, which is also Warday, keeping the enum handy. Add the "case" below all of the other cases for organization, but keep it above "default" statement always.
```cpp
...
		->case Warday:ResetPlayer(client); // ResetPlayer() is a function that treats a player as if they hit a resupply locker and also sets their health to full
		default: {	} // Default is blank which fires no code, so if you don't need this function for your LR, skip the function in its entirety
...
```

Now we're going to go through the function that fires on round start again. This time there are no players so we don't do the set the same global or gamemode "property" a bunch of times for every player in the loop. We do another `switch` statement and we'll continue to do so for almost all of the remaining functions.
```cpp
...
                ->case Warday:
		{
			gamemode.bIsWarday = true; // bIsWarday; self-explanatory. Certain gamemode aspects correspond to the variable such as specific weapon stats and teleportation to Warday locations so we want to set this as 'true'
			gamemode.bIsWardenLocked = true; // bIsWardenLocked; self-explanatory again. We don't want people to be warden while everyone is killing each other right?
			EmitSoundToAll(WardaySound); // Once again the define comes in handy, we play our sound to all players
		}
...
```

We get to skip `ManageRoundEnd()`, `ManageOnRoundEnd()`, `IsFreedayLR()`, and `CriticalEnable()` which are all self explanatory. If they're needed just do what you want to do using what you've just learned. 

The next function that we need is `ManageCells()` which is our door functionality on round start. You could have done this under `OnManageRoundStart()` but this is more organized per LR. You have the choice of OPEN, CLOSE, LOCK (which is not recommended as cell doors only become unlocked through admin commands or when the round restarts), or UNLOCK.
```cpp
...
                        case FreedayAll, // You can have your case stretch over multiple lines with multiple LRs doing the same thing. Like shown.
			TinyRound, 
			HHHDay, 
			->Warday
			:gamemode.DoorHandler(OPEN);
		default: {	}
...
```

That's it, our completed last request. 
There are several other functions included in jailhandler, all of which have a good grasp of gamemode functionality. These combined with the near countless other gameplay functions allow developers to create almost any last request imaginable. 