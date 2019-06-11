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
- **Stealy Wheely Automobiley**: Kartify everyone.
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
#define LRMAX		TinyRound + (gamemode.iLRs) // Ignore the latter. It has to do with sub-plugins
```

If you need to test your last request without allowing it to be selected by regular players, don't increase the maximum and don't add it to the menu or strLRNames[](which we'll get to later).

The 'arrLRs' ArrayList manages the count and pick each time the last request is selected. Ignore it.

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

Simple enough. In the next function, we state what is shown on the HUD during the round, switch statements make our lives easier.
```c#
...
	case HHHDay:		strcopy(strHudName, sizeof(strHudName), "Headless Horsemann Day");
	->case TinyRound:		strcopy(strHudName, sizeof(strHudName), "Tiny Round");
	// If you don't want any HUD to show, ignore the function and the HUD will not appear
...
```

The functions we'll be heading to next apply to gameplay. 
`ManageRoundStart()`
```c#
...
	case TinyRound:
	{
		EmitSoundToAll(TinySound);
		CPrintToChatAll("{burlywood} SuperSmall for everyone activated.");
		gamemode.bIsWardenLocked = true; // TinyRound is a free for all, so no warden needed
	}
...
```

`ManageRoundStartPlayer()`
```c#
	case TinyRound:SetEntPropFloat(client, Prop_Send, "m_flModelScale", 0.3);
```

`ManageRoundEnd()`
```c#
	case TinyRound:SetPawnTimer(ResetModelProps, 1.0, base.index);
	// SetPawnTimer is just a timer with a custom callback
```

`ManageCells()`
```c#
	case FreedayAll, 
		->TinyRound // You can add multiple lrs to the same case in a switch statement
		:gamemode.DoorHandler(OPEN); // OPEN the cells
```

`ManageFFTimer()`
```c#
	case 
		HHHDay, 
		->TinyRound
	:time = 10.0; // After 10 seconds, FF is turned on
```

We've finished gameplay management, now we can head down a good ways to some more backend functionality. To `AddLRToMenu()`

This is optional, but you can change the maximum pick count for an lr per map.
```c#
	for (i = 0; i <= len; i++)
	{
		max = def; // CVar value, which is default 5
		disabled = ITEMDRAW_DEFAULT;
		strValue[0] = '\0';
		strName[0] = '\0';
		// if (i == TinyRound)	// If you want a certain last request to have a different max, do something like this
			// max = 3;
		Call_OnMenuAdd(i, max, strName);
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
	case TinyRound:		CPrintToChatAll("{crimson}[TF2Jail]{burlywood} %N has chosen {default}Super Small{burlywood} for everyone.", client);
	// Everything else is handled. You can add other custom code obviously.
...
```

That's it, our completed last request. 
There are several other functions included in jailhandler, all of which have a good grasp of gamemode, warden, and backend functionality. These combined with the near countless other gameplay functions allow developers to create almost any last request imaginable. And that's just building from within the plugin itself.

# Sub Plugin Introduction #
So you've decided to create a last request, but you don't want to clunk up jailhandler.sp with all of the code that's involved with it. Introducing TF2Jail Redux's sub-plugin LR modules!

We'll be using code from the VSH sub-plugin to help you write your sweet new LR. However, there is a [sub-plugin template](https://github.com/Scags/TF2-Jailbreak-Redux/blob/master/sourcemod/scripting/LRModuleTemplate.sp) you can use that supplies functions and methods required in all sub-plugin LR creation.

Hopefully you have at least some prior SourcePawn experience, otherwise you may have a tough time getting things to work.

First things first, include the TF2JR include file:

```c
#include <tf2jailredux>
```

This is entirely optional, but if you want to have your own methodmap that derives from JailFighter (but in the native's case, JBPlayer), set up your methodmap accordingly:

```c#
methodmap JailBoss < JBPlayer
{	// Here we inherit all of the properties and functions that we made as natives
	public JailBoss( const int q )
	{
		return view_as< JailBoss >(JBPlayer(q));
	}
	public static JailBoss OfUserId( const int id )
	{
		return view_as< JailBoss >(JBPlayer.OfUserId(id));
	}
	public static JailBoss Of( const JBPlayer player )
	{
		return view_as< JailBoss >(player);
	}

	property int iUberTarget
	{	// And then add new ones that we need
		public get() 				{ return this.GetValue("iUberTarget"); }
		public set( const int i ) 	{ this.SetValue("iUberTarget", i); }
	}
	property int iHealth
	{
		public get() 				{ return this.GetValue("iHealth"); }
		public set( const int i ) 	{ this.SetValue("iHealth", i); }
	}
...
```

Fairly simple, all we're doing is getting and setting properties to the internal `hPlayerFields` stringmap. All of the properties found in the core plugin are wrapped in tf2jailredux.inc.

The core StringMap and Gamemode methodmap can be shared across sub-plugins. Constructing the `JBGameMode` methodmap allows you to access the core StringMap. Much like the `JBPlayer` methodmap, properties found in the core plugin are already preset, but if you need new properties or methods, you can make a derived methodmap, then construct from there.

```c#
methodmap MyGameMode < JBGameMode
{
	public MyGameMode()
	{	// Don't forget to use the 'new' keyword when constructing
		return view_as< MyGameMode >(new JBGameMode);
	}
	property int iMyInt
...
}
```

Next, register your sub-plugin via native, and hook into the forwards that you need. This happens `OnAllPluginsLoaded()` because it only needs to happen once per plugin lifetime, but after TF2Jail_Redux loads. Remember that if TF2Jail_Redux is reloaded, then you must reload all sub-plugins that come with it for those sub-plugins to work! But there is a way to detect this, check the bottom of this page to see.

```c#
JBGameMode gamemode;
public void OnAllPluginsLoaded()
{
	TF2JailRedux_RegisterPlugin();
	gamemode = new JBGameMode();
	CheckJBHooks();
}
```
```c#
public void CheckJBHooks()
{
	if (!JB_HookEx(OnDownloads, fwdOnDownloads))
		LogError("Failed to load OnDownloads forwards for JB VSH Sub-Plugin!");
	if (!JB_HookEx(OnRoundStartPlayer, fwdOnRoundStartPlayer))
		LogError("Failed to load OnRoundStartPlayer forwards for JB VSH Sub-Plugin!");
	if (!JB_HookEx(OnRoundStart, fwdOnRoundStart))
		LogError("Failed to load OnRoundStart forwards for JB VSH Sub-Plugin!");
	// And of course do this for all of the forwards you need
	// Simply using 'JB_Hook' would look nicer
...
```

Most importantly, you are assigned a last request index when you register. THIS IS NOT STATIC, and can change if/when another register plugin unloads (and unregisters). And you should ALWAYS check to make sure that the forward isn't calling for another last request index.
```c
#define NOTVSH 				( gamemode.iLRType != TF2JailRedux_LRIndex() )
// Macros make life easier, so hush it macro-haters
```

```c#
public void fwdOnRoundStartPlayer(const JBPlayer Player)
{
	if (NOTVSH) // If not our index, return
		return;
	// Code away!
...
```

Now you can do anything you want, but you're hooked onto to the forwards! Thus you already have an instance of JBPlayer passed as a parameter in most forwards, and we detect when certain events happen during gameplay.

There is also the "necessity" forward. Not using `OnMenuAdd` wouldn't even let the lr occur (naturally).

The global ArrayList `arrLRS` handles the count of each last request in the core plugin. So we don't have to do anything fancy. However if you DO want to do something fancy, it's passed as a parameter during LR menu selection.
```c#
public Action fwdOnLRPicked(const JBPlayer Player, const int selection, ArrayList arrLRS)
{
	if (selection == TF2JailRedux_LRIndex())
		CPrintToChatAll("{crimson}[TF2Jail]{burlywood} %N has decided to play a round of {default}Versus Saxton Hale{burlywood}.", Player.index);

	return Plugin_Continue; // Returning anything but Plugin_Continue will reject the LR selection
}
```
Sub-plugins are completely solo-ifiable as their own plugin without having to touch the core plugin unless you want hyper specific exceptions and whatnot.

#### The Technical Stuff ####

Late loading is hell for both core and sub-plugins, but there is a way to detect and circumvent errors and wacky bugs. The below code is used in both PH and VSH. It is useful for developers, but not required. **Note that late loading TF2Jail_Redux over a mapchange does all of this automatically.**

`TF2JailRedux_RegisterPlugin()` pushes the plugin handle to an ArrayList in the core plugin. That ArrayList is also stored in the JBGameMode/JailGameMode StringMap. So if you *really* wanna get fancy, go for it.

`TF2JailRedux_LRIndex()` returns the LR index attached to the plugin. This is safest to use because indices can change if another registered plugin successfully un-registers.

```c#
public void OnAllPluginsLoaded()
{
	TF2JailRedux_RegisterPlugin(); // Handle the plugin
	gamemode = new JBGameMode(); // Latch onto handle. Handle can become nulled if TF2JailRedux unloads, so be wary
	LoadJBHooks(); // Forward hook
}

public void OnPluginEnd()
{
	if (LibraryExists("TF2Jail_Redux")) // If TF2JailRedux is still loaded
		TF2JailRedux_UnRegisterPlugin(); // Unregister
}

public void OnLibraryRemoved(const char[] name)
{
	if (!strcmp(name, "TF2Jail_Redux", false))
	{	// If enabled, disable
		bDisabled = true; // The global isn't required
	}
}

public void OnLibraryAdded(const char[] name)
{
	if (!strcmp(name, "TF2Jail_Redux", false) && bDisabled) // Rinse and repeat
		OnAllPluginsLoaded();
}
```

Congratulations, you have successfully used TF2JR's natives and forwards to their ability!