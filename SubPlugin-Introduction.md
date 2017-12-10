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
	CheckJBHooks();	// Not needed but do this to make sure that you are hooked!
}
```

Congratulations, you can now use all of the fancy forwards that the plugin supplies.

Now let's say we want to make sure that we hooked properly onto the plugin. So move on down and call the function:
```c#
public void CheckJBHooks()
{
	if (!JB_HookEx(OnLRRoundActivate, fwdOnLRRoundActivate))
		LogError("Error Loading OnLRRoundActivate Forwards for JB VSH Sub-Plugin!");
	if (!JB_HookEx(OnManageRoundStart, fwdOnManageRoundStart))
		LogError("Error Loading OnManageRoundStart, Forwards for JB VSH Sub-Plugin!");
	if (!JB_HookEx(OnLRRoundEnd, fwdOnLRRoundEnd))
		LogError("Error Loading OnLRRoundEnd Forwards for JB VSH Sub-Plugin!");
	if (!JB_HookEx(OnManageRoundEnd, fwdOnManageRoundEnd))
		LogError("Error Loading OnManageRoundEnd Forwards for JB VSH Sub-Plugin!");
	if (!JB_HookEx(OnWeaponsKilled, fwdOnWeaponsKilled))
		LogError("Error Loading OnWeaponsKilled Forwards for JB VSH Sub-Plugin!");
	//if (!JB_HookEx(OnWardenGet, fwdOnWardenGet))
		//LogError("Error Loading OnWardenGet Forwards for JB VSH Sub-Plugin!");
	//if (!JB_HookEx(OnRedTouchBlue, fwdOnRedTouchBlue))
		//LogError("Error Loading OnRedTouchBlue Forwards for JB VSH Sub-Plugin!");
	//if (!JB_HookEx(OnBlueTouchRed, fwdOnBlueTouchRed))
		//LogError("Error Loading OnBlueTouchRed Forwards for JB VSH Sub-Plugin!");
	//if (!JB_HookEx(OnFFTimer, fwdOnFFTimer))
		//LogError("Error Loading OnFFTimer Forwards for JB VSH Sub-Plugin!");
	//if (!JB_HookEx(OnWeaponStatus, fwdOnWeaponStatus))
		//LogError("Error Loading OnWeaponStatus Forwards for JB VSH Sub-Plugin!");
	if (!JB_HookEx(OnRedThink, fwdOnRedThink))
		LogError("Error Loading OnRedThink Forwards for JB VSH Sub-Plugin!");
	//if (!JB_HookEx(OnBlueNotWardenThink, fwdOnBlueNotWardenThink))
		//LogError("Error Loading OnBlueNotWardenThink Forwards for JB VSH Sub-Plugin!");
	if (!JB_HookEx(OnAllBlueThink, fwdOnAllBlueThink))
		LogError("Error Loading OnAllBlueThink Forwards for JB VSH Sub-Plugin!");
	//if (!JB_HookEx(OnWardenThink, fwdOnWardenThink))
		//LogError("Error Loading OnWardenThink Forwards for JB VSH Sub-Plugin!");
	//if (!JB_HookEx(OnPlayerDied, fwdOnPlayerDied))
		//LogError("Error loading OnPlayerDied Forwards for JB VSH Sub-Plugin!");
	if (!JB_HookEx(OnBuildingDestroyed, fwdOnBuildingDestroyed))
		LogError("Error loading OnBuildingDestroyed Forwards for JB VSH Sub-Plugin!");
	if (!JB_HookEx(OnObjectDeflected, fwdOnObjectDeflected))
		LogError("Error loading OnObjectDeflected Forwards for JB VSH Sub-Plugin!");
	if (!JB_HookEx(OnPlayerJarated, fwdOnPlayerJarated))
		LogError("Error loading OnPlayerJarated Forwards for JB VSH Sub-Plugin!");
	if (!JB_HookEx(OnUberDeployed, fwdOnUberDeployed))
		LogError("Error loading OnUberDeployed Forwards for JB VSH Sub-Plugin!");
	if (!JB_HookEx(OnPlayerSpawned, fwdOnPlayerSpawned))
		LogError("Error loading OnPlayerSpawned Forwards for JB VSH Sub-Plugin!");
	if (!JB_HookEx(OnManageTimeLeft, fwdOnManageTimeLeft))
		LogError("Error loading OnManageTimeLeft Forwards for JB VSH Sub-Plugin!");
	//if (!JB_HookEx(OnMusicPlay, fwdOnMusicPlay))
		//LogError("Error loading OnMusicPlay Forwards for JB VSH Sub-Plugin!");
}
```

If we aren't hooked on plugin startup, we would get an error log message. The commented hooks aren't needed for the VSH sub-plugin, so there's no need to check them.

The last step in the sub-plugin is easy, we just do what we would normally do with any other function, but we're hooked onto to the forwards!

```c#
public void fwdOnLRRoundActivate(const JBPlayer player)
{ // OUR gamemode.iLRType IS 19! IF WE DON'T ADD THIS CHECK THEN THESE FUNCTIONS WILL ALWAYS FIRE WHEN THE FORWARD IS CALLED!!
	if (!bEnabled.BoolValue || JBGameMode_GetProperty("iLRType") != 19)
		return;
...
```

So you're done with your sub-plugin, but it won't work yet. We have to do some very minor things within jailhandler as the sub-plugin functionality is not 100% "solo-ifiable".

Now open jailhandler.sp...

Go here:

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
	RapidRocket = 7,
	TinyRound = 8,
	HotPrisoner = 9,
	Gravity = 10,
	RandomKill = 11,
	CrazyBoi = 12,
	PresWarden = 13,
	Warday = 14,
	PimpDay = 15,
	TankWarday = 16,
	SmellyWarden = 17,
	ClassWars = 18,
	->VSH = 19			// DO NOT SET ANY NEW LRS UNDER THESE NUMBERS UNLESS YOU DISABLE OR ADJUST THE SUB PLUGIN!
	//PH = 20,			// THEY WILL OVERLAP!
};
```

Set your LR as the last number in the enum. You shouldn't skip numbers unless you disable the 'random last request' feature.

Move down to `arrLRS[]` and change the number of the array to your lr name + 1.
```c#
int arrLRS[VSH + 1] = {	// Plus 1 to counterbalance the 0 in the enum
```

Then move to the bottom of the array and add another 0. (Don't add the '->')
```c#
... // This is our counter of how many times the LR has been selected this map
	0,
	->0
};
```

Now move to the bottom of `char strLRNames[][]` and add the lr name:
```c#
...
	"Class Wars",
	->"Versus Saxton Hale"
};
```

Unless you skipped anything that is called in the other jailhandler functions such as `ManageDownloads`, you can skip them all and move straight to `ManageHUDText` and go to the bottom of it:
```c#
...
		case ClassWars:Format(strHudName, sizeof(strHudName), "Class Warfare");
		->case VSH:Format(strHudName, sizeof(strHudName), "Versus Saxton Hale");
		default: {	}
```

Now the HUD that is shown on the round of our custom LR will show it's name.

Lastly we need to move to our menu, `ListLRsMenu` and the LR to the proper case selection:

```c#
				case (VSH+1): // Enum value is 19, menu value is 20
				{
					if (!CheckSet(base.index, arrLRS[VSH], 5)) // CheckSet(client, the array count of the LR, the max number of LRs allowed per map
						return;
					CPrintToChatAll("{red}[JailRedux]{tan} %N has chosen to have a round of {default}Versus Saxton Hale{tan}.", base.index);
					gamemode.iLRPresetType = VSH;
					arrLRS[VSH]++; // Add 1 to our LR array count
					return;
				}
```
Compile, upload both plugins, and then you're done.

Congratulations, you have successfully used TF2JR's natives and forwards to their ability!