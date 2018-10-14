# JailFighter #

### The Technical Stuff ###
Every client index is assigned a StringMap `OnClientPutInServer()`. Every property in the methodmap gets and sets to this individual StringMap, which happens to be exposed as a Native (`JBPlayer.hMap`). Every key set to the StringMap is accessible by any plugin that #includes TF2Jail Redux.

### Properties ###

Constructor
```c
JailFighter(const int ind)
```

Static constructor for User ids
```c
static JailFighter OfUserId(const int userid)
```

Static constructor for the `any` tag
```c
static JailFighter Of(const any thing)
```

Player as a client

```c
int index
```

Player userid
```c
int userid
```

Player's StringMap
```c
StringMap hMap
```

If a player is able to type out their custom LR
```c
int iCustom
```

Player kill count
```c
int iKillCount
```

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

If a player is rocket/sticky jumping
```c
bool bInJump
```

If a player can teleport with the Eureka Effect
```c
bool bUnableToTeleport
```

If a player is currently using the warden's laser pointer
```c
bool bLasering
```

*Cookie*; If a player has their background music toggled off (not used in core)
```c
bool bNoMusic
```

If the player has voted to fire the current Warden
```c
bool bVoted
```

Player's speed (not used in core)
```c
float flSpeed
```

Player Killing spree timer
```c
float flKillingSpree
```

### Function ###
###### All functions are natives ######
Create and spawn a weapon to a player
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

Teleport a player to either a warday or freeday position
```c
void TeleportToPosition(const int location)
```

Give a player the last request menu
```c
void ListLRS()
```

Set a player's custom model
```c
void SetCustomModel(const char[] model)
```

Give a player the warden menu
```c
void WardenMenu()
```

Do a wall climb
```c
void ClimbWall(const int weapon, const float upwardvel, const float health, const bool attackdelay)
```

Vote to fire the Warden
```c
void AttemptFireWarden()
```