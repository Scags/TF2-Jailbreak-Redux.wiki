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