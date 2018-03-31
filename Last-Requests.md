Last requests are basically the most crucial part of the Jailbreak plugin. Shown here are two ways that you can create last requests. Fortunately, hard-coding them with TF2Jail Redux has been as simplified as possible with the organization within jailhandler.sp. Alternatively, you can create your own sub-plugin and hook into forwards that you want and need that correspond to your last request.

# Already Included #
TF2Jail Redux already has some last requests built into them. They can be used as a reference when creating your own lr.
- **Random Last Request**: Exactly how it's stated, grabs a random lr from the entire list to use for next round.
- **Suicide**: End the suffering.
- **Custom**: Type in chat what type of custom last request you want.
- **Freeday for Yourself**: Give yourself a freeday.
- **Freeday for Others**: Give up to the cvar-dictated amount of players to receive a freeday.
- **Freeday for All**: Give the entire server a freeday.
- **Guards Melee Day**: Guards will be restricted to their melee weapons.
- **Headless Horsemann Day**: Turn the entire server into the HHHJr.
- **Tiny Round**: Mini-fy everybody.
- **Hot Prisoner**: Ignite all the prisoners.
- **Low Gravity**: Go to the Moon.
- **Sniper!**: Get a hired gun. (My favorite)
- **Warday**: Team deathmatch.
- **Class Wars**: Class restricted deathmatch.
- **Versus Saxton Hale**: If it's enabled, play a nice round of Saxton Hale.
- **Prophunt**: If it's enabled, play a nice round of Prophunt.

# Step By Step Last Requests #
This part is for people with very little SourcePawn experience. If you know what you're doing, you can ignore this and go on making your sweet last request. On the other hand, if you have no SourcePawn experience at all, you may be better off using the original TF2Jail plugin.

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
		max = LR_DEFAULT;	// LR_DEFAULT is defined as 5
		->if (i == TinyRound)	// Do something like this
			->max = 3;
		value = arrLRS.Get(i); // Get the proper count of the LR
		Format(strName, sizeof(strName), "%s (%i/%i)", strLRNames[i][0], value, max); // Our max would be 3, placing that number as the maximum when seen on the LR menu
		IntToString(i, strID, sizeof(strID)); 
		menu.AddItem(strID, strName, value >= max ? ITEMDRAW_DISABLED : ITEMDRAW_DEFAULT); // Disables the LR selection if the maximum is too high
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
		arrLRS.Set( request, value+1 ); // +1 to the array count
	}
...
```

Next we have `ManageHUDText()`, which is obviously the HUD that is shown on your screen. We need to make it show up as our LR name.
```cpp
...
		->case TinyRound: strcopy(strHudName, sizeof(strHudName), "Tiny Round"); // If you don't want a HUD text, skip the function. The HUD will be blank
...
```

The next function is `OnLRActivate()` which obviously happens when the round starts but has every living client contained in it. We're introduced to a `switch` statement which only "fires" code when that certain LR integer is active for the next round. Our LR integer is 7, which is also TinyRound, keeping the enum handy. Add the "case" below all of the other cases for organization, but keep it above "default" statement always.
```cpp
...
		->case TinyRound:SetEntPropFloat(client, Prop_Send, "m_flModelScale", 0.3); // m_flModelScale is, obviously, the scale of a client's model. Thus we make it tiny
...
```

Now we're going to go through the function that fires on round start again. This time there are no players so we don't do the set the same global or gamemode "property" a bunch of times for every player in the loop. We do another `switch` statement and we'll continue to do so for almost all of the remaining functions.
```cpp
...
	->case TinyRound:
	{
		EmitSoundToAll(TinySound); // We get to use our sound
		CPrintToChatAll("{tan} SuperSmall for everyone activated.");
		gamemode.bIsWardenLocked = true; // We don't need a warden for this sweet LR
	}
...
```

We now have `ManageRoundEnd()` which just handles the end of a round. We don't want people to magically because normal sized again, so we set a timer to delay that for a bit.
```cpp
...
	->case TinyRound:SetPawnTimer(ResetModelProps, 1.0, player.index); // SetPawnTimer() is just a simple, non-repeating timer function that we have in our arsenal. player.index is the client's index. 
	// The ResetModelProps() function just sets the model scale back to 1.0, easy stuff
...
```
We get to skip around and go back in time to `ManageFFTimer()` where the Friendly-Fire functionality is, of course, managed. So we get to use the handy dandy SetPawnTimer() again to set a delay to turn on Friendly-Fire.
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

# Sub Plugin Introduction #
So you've decided to create a last request, but you don't want to clunk up jailhandler.sp with all of the code that's involved with it. Introducing TF2Jail Redux's sub-plugin LR modules!

We'll be using code from the VSH sub-plugin to help you write your sweet new LR.

Hopefully you have at least some prior SourcePawn experience, otherwise you may have a tough time getting things to work.

First things first, include the TF2JR include file:

```c
#include <tf2jailredux>
```

This is entirely optional, but if you want to have your own methodmap that derives from JailFighter (but in the native's case, JBPlayer), set up your methodmap accordingly:

```c#
methodmap JailBoss < JBPlayer
{	// Here we inherit all of the properties and functions that we made as natives
	public JailBoss (const int q, bool userid=false)
	{ return view_as< JailBoss >( JBPlayer(q, userid) ); }

	property int iUberTarget 
	{
		public get() 				{ return this.GetProperty("iUberTarget"); }
		public set(const int i) 	{ this.SetProperty("iUberTarget", i); }
	}
	property int iHealth 
	{
		public get() 				{ return this.GetProperty("iHealth"); }
		public set(const int i) 	{ this.SetProperty("iHealth", i); }
	}
...
```

Fairly simple, all we're doing is getting and setting properties to the internal `hPlayerFields` stringmap.

Next, create a function called `OnAllPluginsLoaded()` and register your sub-plugin with TF2JR in order to allow it to use the hooking system:

```c#
/** Loading LR sub-plugins HAS TO HAPPEN OnAllPluginsLoaded() to assure that TF2Jail_Redux loads first **/
//int JBVSHIndex;	// TODO, add a Forwards check to make sure proper sub-plugin is being hooked; hence the JBVSHIndex int
public void OnAllPluginsLoaded()
{
	TF2JailRedux_RegisterPlugin("LRModule_VSH");
	CheckJBHooks();	// We need to make sure that we're hooked properly
}
```

Congratulations, you can now use all of the fancy forwards that the plugin supplies.

Now we want to make sure that we hooked properly onto the plugin. So move on down and call the function:
```c#
public void CheckJBHooks()
{
	if (!JB_HookEx(OnLRRoundActivate, fwdOnLRRoundActivate))
		LogError("Error Loading OnLRRoundActivate Forwards for JB VSH Sub-Plugin!");
	if (!JB_HookEx(OnManageRoundStart, fwdOnManageRoundStart))
		LogError("Error Loading OnManageRoundStart Forwards for JB VSH Sub-Plugin!");
	if (!JB_HookEx(OnLRRoundEnd, fwdOnLRRoundEnd))
		LogError("Error Loading OnLRRoundEnd Forwards for JB VSH Sub-Plugin!");
	// And of course do this for all of the forwards you need
...
```

The last step in the sub-plugin is easy, we just do what we would normally do with any other function, but we're hooked onto to the forwards!

```c#
public void fwdOnLRRoundActivate(const JBPlayer player)
{ // OUR gamemode.iLRType IS 13! IF WE DON'T ADD THIS CHECK THEN THESE FUNCTIONS WILL ALWAYS FIRE WHEN THE FORWARD IS CALLED!!
	if (!JBVSH[Enabled].BoolValue || JBGameMode_GetProperty("iLRType") != 13)
		return;
...
```

The global ArrayList `arrLRS` handles the count of each last request in the core plugin. But we have to add to it whenever our LR is selected. So under that forward do as below
```c#
public void fwdOnLRPicked(const JBPlayer player, const int selection, const int value, ArrayList & arrLRS)
{
	if (!JBVSH[Enabled].BoolValue || selection != 13) // Do our check as usual, but it's the index of 'selection'
		return;

	if (value >= JBVSH[PickCount].IntValue) // Shouldn't ever happen but we keep it just in case
	{
		CPrintToChat(player.index, "{red}[JailRedux]{tan} This LR has been picked the maximum amount of times for this map.");
		player.ListLRS(); // Use our native
		return;
	}
	CPrintToChatAll("{red}[JailRedux]{tan} %N has decided to play a round of {default}Versus Saxton Hale{tan}.", player.index);
	arrLRS.Set( selection, value+1 ); // We passed our ArrayList by ref so we can set it's values in the core plugin
}
```
Sub-plugins are just about solo-ifiable as their own plugin without having to touch the core plugin unless you want hyper specific exceptions and whatnot.

Congratulations, you have successfully used TF2JR's natives and forwards to their ability!