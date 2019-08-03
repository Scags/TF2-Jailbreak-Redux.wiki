Properly preparing your configs for TF2Jail is one of the most important parts of managing your Jailbreak server. 

There are only 4 or 5 files depending on if you are using the Weapon Blocker plugin or not, one of which controls the entire map management of the mod. They are named mapconfig.cfg, textnodes.cfg, wardenmenu.cfg, rolerenderers.cfg.


# Text Node #
The text node from the original TF2Jail is used in the exact same way in this plugin, if you are shifting from the original plugin to this one, you can simply recycle it. 


# Map Config #
Like the text node, the map config is almost exactly alike the original config, albeit some additions.

##### Warday ##### 
Warday teleport locations for both teams are built into the config. For those that don't know what a warday is, it's a minigame where it's basically a team deathmatch and the prisoners receive their weapons. Failing to set up a proper warday config upon the usage of the last request would still work but prisoners would spawn in their cells while the guards would remain in armory (which is the the common spawn area for guards).

##### Target Filters #####
**_New with V1.4_**
Target filters are those things you use every day but never pay attention to (@me, @all, @red, etc). This gives you the ability to create one in a certain location with a certain reach. More details on this is found in the [Custom Target Filters](https://github.com/Scags/TF2-Jailbreak-Redux/wiki/Custom-Target-Filters) section.

In order to get coordinates for a certain map, consult [this](https://forums.alliedmods.net/showthread.php?t=249606) plugin. And when you do get your coordinates, and you round your numbers, **round up** on your Z axis else you run the chance that your server gets teleported into the floor which would be catastrophic :^).

# Warden Menu #
The warden menu is set up the same way as the original TF2Jail, but it does contain the updated commands that I've added. If you've disabled one or more of the commands, you can simply delete or comment-out the line and it won't show up on the warden menu.

# Role Renderers #
Once again, setup the exact same as TF2Jail. However, there is no "Freekillers" role. (PRs welcome 🙂).

# Weapon Blocker #
If you are using the [weaponblocker](https://github.com/Scags/TF2JailRedux-WeaponBlocker), note that you must insert weapon id's for both teams (if you are blocking weapons for both teams). When adding weapons, increment the preceding number as you go along, like such:
```
"TF2JailRedux_WeaponBlocker"
{
	// These REQUIRE indexes found in https://wiki.alliedmods.net/Team_Fortress_2_Item_Definition_Indexes
	"Red Team"
	{
		"0"	"44"	// Sandman
		"1"	"1101"	// BASE Jumper
	}
	// Unfortunately, if you need to block weapons for both teams, you have to place it under both. Them's the rules
	"Blue Team"
	{
		"0"	"44"
		"1"	"1101"
	}
}
```

# Teambans #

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