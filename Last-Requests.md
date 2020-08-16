For last requests, you have to option of creating them via config, creating them via plugin, or creating them via plugin with config support. It's advised to create them using the latter method. This is what will be explained below. Fortunately, hard-coding them within TF2Jail Redux has been made as simple as possible with the extended API it provides.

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
This part is for people with very little SourcePawn experience. If you know what you're doing, you can ignore this and go off with the API. On the other hand, if you have no SourcePawn experience at all, you may be better off using messing around with the config.

Let's say you have a grand idea for a last request, but you aren't exactly sure how the TF2JR LR building works. Here is a step-by-step tutorial as to how you can make your very own custom LR!

Make a new .sp file, obviously. Use LRModuleTemplate.sp as a guide!

Easy stuff, `#include <tf2jailredux>`

This gives you access to all of the api that TF2JR has to offer. For reference on the api, consult the associated wiki page or open up the associated file.

The proper time to create a last request is when TF2Jail_Redux loads. The best time is `OnLibraryAdded()`. `OnLibraryAdded()` only calls at the exact proper time for every instance. If TF2Jail_Redux loads at a later time, then it will fire, and you get to load your LR and hooks again. If your sub-plugin is reloaded, this fires automatically, which once again loads up your LR and hooks. TLDR, use `OnLibraryAdded()`.

```cs
LastRequest g_LR;	// This is the LR handle
// You don't have to cache this globally, but it is highly advised that you do
public void OnLibraryAdded(const char[] name)
{
	if (!strcmp(name, "TF2Jail_Redux", false))
	{
		InitSubPlugin();	// Startup
	}
}

public void InitSubPlugin()
{
	// This initial function creates an LR if and only if it exists in the config
	// Last requests don't *require* a config entry, and if you don't need one, then use LastRequest.Create()
	g_LR = LastRequest.CreateFromConfig("My Custom LR");

	// If this LR is not in the config, create a new one, then export it to the config
	if (g_LR == null)
	{
		g_LR = LastRequest.Create("My Custom LR");
		g_LR.SetDescription("I made this all by myself");
		g_LR.SetAnnounceMessage("{default}{NAME}{burlywood} has selected {default}A Cool Last Request{burlywood} as their last request.");

		// Now you can set whatever parameters or other variables you need within the LastRequest handle
		// Note that you can create custom ones that can be received later
		g_LR.SetParameterNum("TimerTime", 540);
		// Most preexisting config entries have a wrapper function in lastrequest.inc

		// This will export as "My Custom LR" but this is case insensitive!
		// This creates a new section in lastrequests.cfg and all of the data is sent to that section
		// Note that this will remove any comments that you have in your lastrequests.cfg file
		// This will ONLY create a new entry if there was not one to begin with, see @createonly
		g_LR.ExportToConfig(.create = true, .createonly = true);
	}
	LoadHooks()
}
```

Now that the last request is created, nothing is unique about it, yet. Everything that you've done now can be done strictly with config.

Now let's go over function hooks.

You saw `LoadHooks()`, right? This is where `g_LR` is going to hook into the functions that we want. Consult hooks.inc for a list of all of the functions that you can hook into.

For this one, lets hook into whenever the LR activates, when it activates for every player, and when the round ends for every player.

```cs
public void LoadJBHooks()
{
	// The first parameter is the name of the function that you want to hook (in the enum)
	// The second parameter is the function that will be called when the function dictated in the first param fires
	// For setting up the functions, consult the typeset in hooks.inc so it's created properly
	// For example, OnLRActivate is 'function void (LastRequest lr)'
	g_LR.AddHook(OnLRActivate, MyLR_OnLRActivate);
	g_LR.AddHook(OnLRActivatePlayer, MyLR_OnLRActivatePlayer);
	g_LR.AddHook(OnRoundEndPlayer, MyLR_OnRoundEndPlayer);

	// Along with LastRequest.AddHook, there is global hooking, JB_Hook()
	// The process is the same, but with doing LastRequest.AddHook, the first parameter of the
	// a LastRequest.AddHook function signature is ALWAYS a LastRequest!
	// Pay attention to what the comments in hooks.inc say!
	JB_Hook(OnDownloads, MyLR_OnDownloads);
}
```

Now the functions that you hook will be setup like so.

```cs
public void MyLR_OnDownloads()
{
	PrecacheSound("some/random/sound.wav", true);
}
// lr is the same as g_LR, it's included just in case you didn't save the LR globally
public void MyLR_OnRoundStartPlayer(LastRequest lr, const JBPlayer player)
{
	SetEntPropFloat(player.index, Prop_Send, "m_flTorsoScale", 3.0);
}

public void MyLR_OnRoundStart(LastRequest lr)
{
	EmitSoundToAll("some/random/sound.wav");
}

public void MyLR_OnRoundEndPlayer(LastRequest lr, const JBPlayer player, Event event)
{
	SetEntPropFloat(player.index, Prop_Send, "m_flTorsoScale", 1.0);
}
```

It's advised to clean up your last request. When the plugin that uses an LR's logic is unloaded, it becomes a "dead" or logic-less LR. That's why there is `LastRequest.Destroy()`. Also, do NOT `delete` an LR handle, you must use `Destroy()`. SourceMod does not allow plugins to free handles that they do not own. Technically, TF2Jail_Redux owns your Last Request handle(s), so you HAVE to use `Destroy()` in order to get rid of it.

LR destruction should happen both `OnPluginEnd()` and `OnLibraryRemoved()`. Don't forget to set the handle to null, too, since `Destroy()` doesn't set the reference.

```cs
public void OnLibraryRemoved(const char[] name)
{
	if (!strcmp(name, "TF2Jail_Redux", true))
	{
		g_LR.Destroy();		// You don't *have* to destroy when TF2JR unloads, but it's good practice
		g_LR = null;
	}
}

public void OnPluginEnd()
{
	g_LR.Destroy();
	g_LR = null;
}
```

That's all there is to it. That is a completed last request. There's so much more that you can do, though. There are several other functions included in the include files, all of which have a good grasp of gamemode, last request, warden, and backend functionality. These combined with the near countless other gameplay functions allow developers to create almost any last request imaginable.