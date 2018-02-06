# Natives #

Register a sub-plugin to use TF2Jail Redux's forwards
```c#
native int TF2JailRedux_RegisterPlugin(const char plugin_name[64]);
```

Hook a sub-plugin to a function
```c#
native void JB_Hook(const int callbacktype, JBHookCB callback);
```

Determine if a plugin is being hooked by TF2JR's forwards
```c#
native bool JB_HookEx(const int callbacktype, JBHookCB callback);
```

Unhook a sub-plugin to a function
```c#
native void JB_Unhook(const int callbacktype, JBHookCB callback);
```

Determine if a plugin is not being hooked by TF2JR's forwards
```c#
native bool JB_UnhookEx(const int callbacktype, JBHookCB callback);
```
### JBPlayer methodmap ###
Initialize a player into the JBPlayer instance
```c#
native JBPlayer(const int index, bool userid=false);
```

Hook a player's userid
```c#
native get();
```

Hook a player's index
```c#
native get();
```

Get a player's stringmap property
```c#
native any GetProperty(const char prop_name[64]);
```

Set a player's stringmap property
```c#
native void SetProperty(const char prop_name[64], any value);
```

Spawn a weapon to a player
```c#
native int SpawnWeapon(char[] name, const int index, const int level, const int qual, char[] att);
```

Force change a player's team
```c#
native void ForceTeamChange(const int team, bool spawn = false);
```

Teleport a player to a spawn
```c#
native void TeleToSpawn(int team = 0)
```

Teleport a player either to a warday or freeday teleport
```c#
native void TeleportToPosition(const int iLocation);
```

List the LR menu to a player
```c#
native void ListLRS();
```

Strip a player from all of their items
```c#
native void PreEquip();
```

Set a player's ammo table
```c#
native void SetAmmotable(const int wepslot, const int val);
```

Set a player's clip table
```c#
native void SetCliptable(const int wepslot, const int val);
```

Teleport a player to a certain spawn room
```c#
native void TeleToSpawn(int team = 0);
```

Spawn a small health pack directly at a player
```c#
native void SpawnSmallHealthPack(int ownerteam = 0);
```

Mute the player through the plugin
```c#
native void MutePlayer();
```

Give the player a freeday
```c#
native void GiveFreeday();
```

Remove a player's freeday
```c#
native void RemoveFreeday();
```

Remove all weaponslots from a certain player other than their melee
```c#
native void StripToMelee();
```

Empty a player's clips and reserve ammo
```c#
native void EmptyWeaponSlots();
```

Unmute a player through the plugin
```c#
native void UnmutePlayer();
```

Initialize a player as the warden
```c#
native void WardenSet();
```

"De"nitialize a player as the warden
```c#
native void WardenUnset();
```

Make a player the HHH Jr
```c#
native void MakeHorsemann();
```


### JBGameMode functions ###
Get a stringmap property of JBGameMode
```c#
native any JBGameMode_GetProperty(const char prop_name[64]);
```

Set a stringmap property of JBGameMode
```c#
native void JBGameMode_SetProperty(const char prop_name[64], any value);
```

Find a random player to make warden
```c#
native void JBGameMode_FindRandomWarden();
```

Cell door functionality
```c#
native void JBGameMode_ManageCells(const eDoorsMode status);
```
# Forwards #

OnLRRoundActivate,
OnLRRoundEnd,
OnWardenGet,
OnRedThink,
OnBlueNotWardenThink,
OnAllBlueThink,
OnWardenThink,
OnPlayerPrepped
```c#
function void (const JBPlayer Player);
```

OnPlayerSpawned
```c#
function void (const JBPlayer Player, Event event);
```

OnClientTouch,
OnPlayerJarated,
OnUberDeployed
```c#
function void (const JBPlayer Player, const JBPlayer Victim);
```

OnBuildingDestroyed
```c#
function void (const JBPlayer Attacker, const int building, Event event);
```

OnPlayerDied,
OnPlayerAirblasted
```c#
function void (const JBPlayer Attacker, const JBPlayer Victim, Event event);
```

OnManageRoundStart
```c#
function void ();
```

OnManageRoundEnd
```c#
function void (Event event);
```

OnMenuAdd
```c#
function void (Menu & menu);
```

OnPanelAdd
```c#
function void (Panel & panel);	
```

OnLRTextHud
```c#
function void (char strHud[128]);
```

OnLRPicked
```c#
function void (const JailFighter Player, const int request);
```