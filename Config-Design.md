Properly preparing your configs for TF2Jail is one of the most important parts of managing your Jailbreak server. 


# Text Node (textnodes.cfg) #
The text node from the original TF2Jail is used in the exact same way in this plugin, if you are shifting from the original plugin to this one, you can simply recycle it. The comments in the config file should be self explanatory. Essentially, this config edits the HUD text that you see during different parts of the game such as the Round Timer, Warden Notification, LR Names, and First Round Timer.

Do **NOT** delete or comment out any entries of the config or change the order of the config, you will break everything.


# Map Config (mapconfig.cfg) #
Like the text node, the map config is almost exactly alike the original config, albeit some additions.

To add a map, add it's name in entirety to a new subsection, a large swath of them are already added (thank you [Salamon and Mr. Panica](https://github.com/Scags/TF2-Jailbreak-Redux/issues/53)).

There are names assigned to map entities. These names are to essentially signify to the plugin that they're special. For example, doors with the assigned name are the cell doors and buttons are either the friendly-fire button or the cell open button. Map makers should have these provided in their GameBanana post or something. If not you can use [Stripper](https://forums.alliedmods.net/showthread.php?t=39439) to dump the map and look for the names yourself. The most common names for cell names, cell buttons, and FF buttons are "cell_door", "open_cells", and "ff_toggle" respectively.

Along with special names, there are teleport locations for the subset modes. When a player receives a freeday, they are teleported to the freeday assigned by the config. The warday config setup is the same as freeday, and is team based. Failure to provide any of these entries will result in no teleportation effect when called.

##### Warday ##### 
Warday teleport locations for both teams are built into the config. For those that don't know what a warday is, it's a minigame where it's basically a team deathmatch and the prisoners receive their weapons. Failing to set up a proper warday config upon the usage of the last request would still work but prisoners would spawn in their cells while the guards would remain in armory (which is the the common spawn area for guards).

##### Target Filters #####
**_New with V1.4_**
Target filters are those things you use every day but never pay attention to (@me, @all, @red, etc). This gives you the ability to create one in a certain location with a certain reach. More details on this is found in the [Custom Target Filters](https://github.com/Scags/TF2-Jailbreak-Redux/wiki/Custom-Target-Filters) section.

In order to get coordinates for a certain map, consult [this](https://forums.alliedmods.net/showthread.php?t=249606) plugin. And when you do get your coordinates, and you round your numbers, **round up** on your Z axis else you run the chance that your server gets teleported into the floor which would be catastrophic :^).



# Warden Menu (wardenmenu.cfg) #
The warden menu is set up the same way as the original TF2Jail, but it does contain the updated commands that I've added. If you've disabled one or more of the commands, you can simply delete or comment-out the line and it won't show up on the warden menu.

The way it's set up, is that the entry on the left is the command that is executed when the menu entry is selected by the warden. You can basically add your own command to the warden menu, like "say Hello" or something. The entry on the right is what shows up on the warden menu. These can be changed obviously.

# Role Renderers (rolerenderers.cfg) #
Once again, setup the exact same as TF2Jail.

The "Color" entry is for changing the player's color when they receive the role, in RGBA values. "Particle" is the particle effect name that can be added to a player when they receive a role. Lastly the "Offset" entry is to adjust the particle position on a player to your liking. Attachments are also supported with the "Attachment" entry.

# Weapon Blocker (weaponblocker.cfg) #
If you are using the [weaponblocker](https://github.com/Scags/TF2JailRedux-WeaponBlocker), you have access to three separate sub-gamemodes for weapon control: normal gameplay, freedays, and wardays. The "All" key adds the weapon check to every gamemode. If you are trying to block a weapon for both teams, you must insert its definition index for both teams.

It should be noted that weapon checks only happen when someone spawns or is regenerated. The plugin does has no understanding of what a round's type is supposed to be until it activates. For example, the included warday LRs will regenerate the red team, triggering the weapon blocker for those players. A freeday (at least the one provided) does not regenerate players, so the only weapon management will be under "Normal" when players first spawn into the game. In short, the sub-gamemode entries merely exist for heightened customizable control and have no understanding of what the round *will* be.
```cs
"TF2JailRedux_WeaponBlocker"
{
	// Number on the right: Item definition index of what you want to block.
	// https://wiki.alliedmods.net/Team_Fortress_2_Item_Definition_Indexes

	// Number on the left: Doesn't matter what you put there, it's there for sanity.

	// To block a weapon for both teams, you must put it under both teams shown below!
	// "All" adds the indexes to each of the gamemodes. So the weapon(s) are completely blocked.

	// Example setup:
//	"Normal"
//	{
//		"Red"
//		{
//			"0"		"46"		// Bonk! Atomic Punch
//			"1" 	"1145"		// Festive Bonk
//		}
//		"Blue"
//		{
//			"0" 	"237"		// Rocket Jumper
//		}
//	}
	"Normal"
	{
		"Red"
		{
		}
		"Blue"
		{
		}
	}
	"Freeday"
	{
		"Red"
		{
		}
		"Blue"
		{
		}
	}
	"Warday"
	{
		"Red"
		{
		}
		"Blue"
		{
		}
	}
	"All"
	{
		"Red"
		{
		}
		"Blue"
		{
		}
	}
}
```

# Teambans (databases.cfg) #

In order to use teambans, you have to set-up/own a database, and then edit databases.cfg:
```
	"teambans" // Or whatever you want to call it
	{
		"driver"			"default"
		"host"				"123.45.678"
		"database"			"my_db"
		"user"				"yourusername"
		"pass"				"yourpassword"
	}
```

Whatever you name the entry **MUST** be the same entry used in the CVar 'sm_jbans_sqldriver'.

# Last Requests (lastrequests.cfg) #
This is the big ticket, and things are slightly different than the original TF2Jail setup. There's a custom entry in lastrequests.cfg, so you can go there to follow along. (Note that the custom entry will not show up since it is disabled. Note that comments will disappear once VSH or PH are loaded for the first time!)

LRs do *not* have to be within a config in order to work. If you wish to go about creating last requests internally, head to [this section](https://github.com/Scags/TF2-Jailbreak-Redux/wiki/Last-Requests)

```cs
	// This is the name that the plugin will use to sign this LR into memory
	// DO NOT CHANGE THE PROVIDED NAMES. If you wish to change an LR's name (for translations)
	// Just change the "Name" entry
	"My Last Request"
	{
		// Most of these entries are optional
		// You can look at the other LR config entries to see how they work
		// with the optional entries

		// Name that will show up on the menu and HUD, you are free to change any of the provided names from BaseLRs
		"name"		"My Custom LR"

		// Description seen in the !listlrs command
		"description"		"I made this!"

		// No longer used, unfortunately (There is no need to have this entry anymore)
		"Handler"		":("

		// The message printed when this LR is selected. {colors} are supported
		// {NAME} is replaced with the name of the player who selected this LR
		"Queue_Announce"		"{default}{NAME}{burlywood} has picked this awesome LR"

		// When this LR activated (when the round starts), this message is printed
		// Also supports {colors}
		"Activated"		"This custom last request has been activated!"

		// No longer used, unfortunately
		"WeaponsConfig"		":("


		// ALL parameter entries are optional
		// You can create an LR without even having this key
		// DEF -> default value
		"Parameters"
		{
			// Are we disabled? If so, we won't even show up in memory
			// DEF 0
			"disabled"		"1"

			// Freeday round type
			// 0; Regular round
			// 1; LR selector receives a freeday next round
			// 2; LR selector receives a menu to select players for freeday
			// 3; Next round is freeday for all round
			// DEF 0
			"IsFreedayType"		"3"

			// If 1, LR activates when it is selected, rather than when the next round starts
			// DEF 0
			"ActiveRound"		"0"

			// If 1, Cell doors open on activate
			// DEF 0
			"OpenCells"		"0"

			// If 1, Freekillers are ignored
			// DEF 0
			"VoidFreekills"		"0"

			// If 1, Only VIPs can select this LR
			// DEF 0
			"IsVIPOnly"		"0"

			// If 0, Round timer is disabled
			// DEF 1
			"TimerStatus"		"1"

			// If 1, warden is locked
			// DEF 0
			"LockWarden"		"0"

			// If 0, Criticals are disabled
			// DEF 1
			"EnableCriticals"		"1"


			// If 1, weapons are killed for the role
			// ALL DEF 0
			"KillWeapons"
			{
				"Red"		"0"
				"Blue"		"0"
				"Warden"		"0"
				"Melee"		"0"
			}
			"FriendlyFire"
			{
				// If 1, Friendly fire will enable after "timer" seconds
				// DEF 0
				"Status"		"0"
				"timer"		"10.000000"
			}

			// Uses this LR has each map
			// DEF 3
			"UsesPerMap"		"3"

			// If TimerStatus is 1, how long should the round time be, in seconds
			// DEF 0
			"TimerTime"		"0"

			// If 1, teams will be balanced as evenly as possible
			// DEF 0
			"BalanceTeams"		"0"

			// If 1, the round is a warday round, and players are teleported to their warday positions
			// DEF 0
			"IsWarday"		"0"

			// If 1, players are not muted during this LR
			// DEF 0
			"NoMuting"		"0"

			// If 1, the Medic room is disabled
			// DEF 0
			"DisableMedic"		"0"

			// If 1, players are allowed to build
			// DEF 0
			"AllowBuilding"		"0"

			// If 1, red players are regenerated and receive their weapons
			// DEF 0
			"RegenerateReds"		"0"

			// If 1, reds are allowed to receive weapons through plugin means
			// DEF 0
			"AllowWeapons"		"0"

			// If 1, Rebels are ignored and will not be flagged as rebels
			// DEF 0
			"IgnoreRebels" 		"0"

			// Hud name for the LR
			// DEF "" (uses "Name" entry
			"HudName" 		"Epic LR"

			// Developers can also create custom keys in config!
			// This is similar to how ConVars are created, since they can be exported back into lastrequests.cfg
			"MyCustomKey"		"100"
		}

		// Gamemode properties!
		// Alternatively, LRs can set internal gamemode properties through this manner
		// This is mainly geared towards developers who need to change something special
		// Most properties are binded to a previous command above, so you shouldn't need to worry about this in most cases
		// Note that KeyValues entries can change cases. e.g. "Name" -> "name", so it's recommended, 
		// if you're creating custom gamemode properties, to follow the internal naming conventions
		"Properties"
		{
			"bIgnoreRebels"		"0"
		}

		// Music!
		// All LRs have music support
		// Only 1 song is supported for now...
		"Music"
		{
			// 1 to enable
			"Status"		"0"

			// File path to the sound file
			"file"		"sound/my_custom_music.mp3"

			// Time length, in seconds, of the song
			"time"		"120"
		}
	}
```

# VSH and PropHunt #

These 2 aren't included in your lastrequests.cfg until you load them into your server. Mentioned above, last request sub-plugins can created and export custom config entries into the config (Note that this will remove any comments in the config!). This behavior is similar to how ConVars are created.

There are 2 reason why VSH and PH do this: 1 is to showcase how it works for developers, the other reason is because there are a lot of custom config entries. These entries replaced the ConVars from before, so if you still have those files you can delete them as they aren't used anymore.

I'll explain the prophunt config first:
```cs
	"PropHunt"
	{
		"name"		"PropHunt"
		"description"		"Play a nice round of PropHunt"
		"Queue_Announce"		"{NAME} has selected {default}PropHunt{burlywood} as their last request."
		"Parameters"
		{
			"disabled"		"0"
			"OpenCells"		"1"
			"TimerStatus"		"1"
			"TimerTime"		"330"
			"LockWarden"		"1"
			"UsesPerMap"		"3"
			"NoMuting"		"1"
			"DisableMedic"		"1"
			"AllowBuilding"		"1"
			"EnableCriticals"		"0"
			"VoidFreekills"		"1"
			"IgnoreRebels"		"1"
			// You should know these by now :)



			// Like all parameters, these are optional
			"PropReroll"		"1"				// Allow players to !propreroll. Number of times allowed
			"PropRerollTime"		"15.000000"	// Time after round starts to allow prop rerolling
			"DamageBlocksReroll"		"1"		// Damage and harmful effects prevent !propreroll
			"StaticPropInfo"		"1"			// If player's have r_staticpropinfo enabled, kick them
			"PropNameOnGive"		"1"			// Tell players what prop they are on give
			"ForceBluePyro"		"1"				// Force blue team as pyro
			"FreezeTime"		"30"			// Freeze time at start, in seconds
			"TeleportBehavior"		"1"			// 0: Disabed, 1: BLU to Warday, 2: BLU to Freeday, 3: RED to Warday, 4: RED to Freeday, 5: BOTH to Warday
			"LeechDamage"		"1"				// Damage dealt to props comes back as health
			"FallDamage"		"1"				// Disable fall damage. (0 = none, 1 = all players, 2 = blue only, 3 = red only)

			// The *actual* activation message. {TIME} is replaced with "FreezeTime"
			// Supports {colors}
			"ActivationMessage"		"Hunters will be released in {default}{TIME}{burlywood} seconds."

			// When the hunters are released, this message is printed
			// Supports {colors}
			"HuntersReleasedMessage"		"Ready or not, here they come!"
		}
	}
```

Next is VSH

```cs
	"Versus Saxton Hale"
	{
		"name"		"Versus Saxton Hale"
		"description"		"Play a nice round of VSH"
		"Queue_Announce"		"{default}{NAME}{burlywood} has selected {default}Versus Saxton Hale{burlywood} as their last request."
		"Parameters"
		{
			"disabled"		"0"
			"OpenCells"		"1"
			"TimerStatus"		"1"
			"TimerTime"		"600"
			"LockWarden"		"1"
			"UsesPerMap"		"3"
			"IsWarday"		"1"
			"NoMuting"		"1"
			"DisableMedic"		"1"
			"AllowBuilding"		"1"
			"RegenerateReds"		"0"
			"EnableCriticals"		"0"
			"IgnoreRebels"		"1"
			"VoidFreekills"		"1"
			"AllowWeapons"		"1"
			// You should know these by now :)


			"DamagePoints"		"600"			// Damage for points on the scoreboard
			"MedigunReset"		"0.310000"		// Medigun reset % (scalar of 1)
			"StopTickleTime"		"3.000000"		// Time after landing a mitten smack to reset laugh taunt
			"AirStrikeDamage"		"200"		// Airstrike damage per kill gained
			"AirblastRage"		"8.000000"		// Rage given when Hale is airblasted
			"JarateRage"		"8.000000"		// Rage removed when Hale is jarated
			"FanoWarRage"		"5.000000"		// Rage removed when Hale is FanoWar'd
			"EngieBuildings"		"1"		// Engie building behavior on death, 0 = nothing; 1 = sentry dies; 2 = all buildings die
			"PermOverheal"		"0"		// Allow permanent overheal
			"DemoShieldCrits"		"1"		// Demo shield crit behavior, 0 = no crits; 1 = minicrits; 2 = full crits; 3 = scales with charge
			"Anchoring"		"1"			// Allow Hale anchoring
			"AmmoSpawn"		"4"			// Number of ammopacks to spawn on round start
			"HealthSpawn"		"4"			// Number of healthpacks to spawn on round start
			"HealthBar"		"1"			// Enable the boss health bar (Doesn't work atm)
		}
		"Properties"
		{
			"bOneGuardLeft"		"1"
		}
	}
```