# JailFighter #

### int ###

Player as a client

```c
int index
```


Player userid
```c
int userid
```

If a player is able to type out their custom LR
```c
int iCustom
```

Player kill count
```c
int iKillCount
```

### bool ###

If player is muted by plugin
```c
bool bIsMuted
```

If a player is queued for freeday next round
```c
bool bIsQueuedFreeday
```

If a player is a current freeday
```c
bool bIsFreeday
```

If a player is VIP (reserve flag)
```c
bool bIsVIP
```

If a player is an admin (generic flag)
```c
bool bIsAdmin
```

If a player is currently the Horseless Headless Horsemann
```c
bool bIsHHH
```

*Cookie*; If a player has their background music toggled off (not used in core)
```c
bool bNoMusic
```

If a player can teleport with the Eureka Effect
```c
bool bUnableToTeleport
```

### float ###

Player's speed (not used in core)
```c
float flSpeed
```

Player Killing spree timer
```c
float flKillSpree
```

### Function ###

Create and spawn a weapon to a player (**Native**)
```c
int SpawnWeapon(char[] name, const int index, const int level, const int qual, char[] att)
```

Find a weapon's total ammo capacity (not used in core)
```c
int getAmmotable(const int wepslot)
```

Set a weapon's total ammo capacity (not used in core)
```c
void setAmmotable(const int wepslot, const int val)
```

Get a weapon's total clip capacity (not used in core)
```c
int getCliptable(const int wepslot)
```

Set a weapon's total clip capacity (not used in core)
```c
void setCliptable(const int wepslot, const int val)
```

Get a player's item index from their weapon slot (**Native**) (not used in core)
```c
int GetWeaponSlotIndex(const int slot)
```

Set a weapon's transparency value (**Native**) (not used in core)
```c
void SetWepInvis(const int alpha)
```

Teleport a player to their spawn location (**Native**)
```c
void TeleToSpawn(int team = 0)
```

Spawn a small health pack at the player (not used in core)
```c
void SpawnSmallHealthPack(int ownerteam = 0)
```

Force a player to another team and respawn them if needed (**Native**)
```c
void ForceTeamChange(const int team, bool spawn = true)
```

Mute a player (excludes admins)
```c
void MutePlayer()
```

Give a player a freeday
```c
void GiveFreeday()
```

Remove a player's freeday
```c
void RemoveFreeday()
```

Strip a player to melee only
```c
void StripToMelee()
```

Empty a players weapon slots
```c
void EmptyWeaponSlots()
```

Unmute a player
```c
void UnmutePlayer()
```

Initialize a player as the warden
```c
void WardenSet()
```

Terminate a player from warden
```c
void WardenUnset()
```

Completely strip a player from all items
```c
void PreEquip()
```

Initialize a player as the HHHJr
```c
void MakeHorsemann()
```

Terminate a player from being the HHHJr
```c
void UnHorsemann()
```

Equip a player as a member from Red team
```c
void RedEquip()
```

Equip a player as a member from Blue team
```c
void BlueEquip()
```

Initialize a player and reset their JailFighter attributes
```c
void Init_JB()
```

Teleport a player to either a warday or freeday position (**Native**)
```c
void TeleportToPosition(const int iLocation)
```

Give a player the last request menu (**Native**)
```c
void ListLRS()
```

### Transitional Helpers ###
Props to VoIDeD!

Gets a player's TFTeam
```c
TFTeam Team
```

Gets a player's TFClass
```c
TFClassType Class
```

Set a player's TFClass
```c
void SetClass(TFClassType class, bool persistent = true)
```

Set a player's custom model
```c
void SetCustomModel(const char[] model)
```

Change a player's TFTeam
```c
void ChangeTeam(TFTeam team)
```

Regenerate a player
```c
void Regenerate()
```

Respawn a player
```c
void Respawn()
```