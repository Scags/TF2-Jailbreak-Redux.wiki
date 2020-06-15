### The Technical Stuff ###
Every client index is assigned a StringMap `OnClientConnected()`. Every property in the methodmap gets and sets to this individual StringMap, which happens to be exposed as a Native property (`JBPlayer.hMap`). Every key set to the StringMap is accessible by any plugin that #includes TF2Jail Redux.

This page may become outdated! You should always load up the file itself for the latest API reference.

### Properties ###

Constructor
```c
JBPlayer(const int ind)
```

Static constructor for User ids
```c
static JBPlayer OfUserId(const int userid)
```

Static constructor for the `any` tag
```c
static JBPlayer Of(const any thing)
```

Player client index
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

Entity reference to the rebel particle
```c
int iRebelParticle
```

Entity reference to the warden particle
```c
int iWardenParticle
```

Entity reference to the freeday particle
```c
int iFreedayParticle
```

Adjusteable health (unused)
```c
int iHealth
```

Is the warden
```c
bool bIsWarden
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

If a player is VIP
```c
bool bIsVIP
```

If a player is an admin
```c
bool bIsAdmin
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

Locked from becoming warden
```c
bool bLockedFromWarden
```

*Cookie*; If a player has their background music toggled off
```c
bool bNoMusic
```

If the player has voted to fire the current Warden
```c
bool bVoted
```

Is a rebel
```c
bool bIsRebel
```

Skip getting ammo removed
```c
bool bSkipPrep
```

Player's speed (not used in core)
```c
float flSpeed
```

Player Killing spree timer
```c
float flKillingSpree
```

Amount of time this player, while freeday, has healed another player
```c
float flHealTime
```

### Function ###
###### All functions are natives ######
```cs
/**
 *	Creates and spawns a weapon to a player.
 *
 *	@param name 		Entity name of the weapon being spawned (Cannot be a wearable).
 *	@param index 		Item index of the weapon.
 *	@param level		Item level of the weapon.
 *	@param qual			Item quality of the weapon.
 *	@param att 			Item attributes separated by " ; ".
 *
 *	@return				The weapon spawned to the client.
*/
public native int SpawnWeapon( char[] name, const int index, const int level, const int qual, char[] att );

/**
 *	Retrieve an item definition index of a player's weaponslot.
 *
 *	@param slot 		Slot to grab the item index from.
 *
 *	@return 			Index of the valid, equipped weapon.
*/
public native int GetWeaponSlotIndex( const int slot );

/**
 *	Set the alpha magnitude a player's weapons.
 *
 *	@param alpha 		Number from 0 to 255 to set on the weapon.
 *
 *	@noreturn
*/
public native void SetWepInvis( const int alpha );

/**
 *	Silently switch a player's team.
 *
 *	@param team 		Team to switch to.
 *	@param spawn 		Determine whether or not to respawn the client.
 *
 *	@noreturn
*/
public native void ForceTeamChange( const int team, bool spawn = true );

/**
 *	Teleport a player either to a freeday or warday location.
 *	@note 				If gamemode teleport properties for the location are not true, 
 * 						teleportation will fail.
 *
 *	@param location 	Location to teleport the client.
 *
 *	@return 			True on success, false otherwise.
*/
public native bool TeleportToPosition( const int location );

/**
 *	List the last request menu to the player.
 *
 *	@noreturn
*/
public native void ListLRS();

/**
 *	Remove all weapons, disguises, and wearables from a client.
 *
 *	@noreturn
*/
public native void PreEquip( bool weps = true );

/**
 *	Teleport a player to the appropriate spawn location.
 *
 *	@param team 		Team spawn to teleport the client to.
 *
 *	@noreturn
*/
public native void TeleToSpawn( int team = 0 );

/**
 *	Spawn a small healthpack at the client's origin.
 *
 *	@param ownerteam 	Team to give the healthpack.
 *
 *	@noreturn
*/
public native void SpawnSmallHealthPack( int ownerteam = 0 );

/**
 *	Mute a client through the plugin.
 *	@note 				Players that are deemed as admins will never be muted.
 *
 *	@noreturn
*/
public native void MutePlayer();

/**
 *	Initialize a player as a freeday.
 *	@note 				Does not teleport them to the freeday location.
 *
 *	@noreturn
*/
public native void GiveFreeday();

/**
 *	Terminate a player as a freeday.
 *
 *	@noreturn
*/
public native void RemoveFreeday();

/**
 *	Remove all player weapons that are not their melee.
 *
 *	@noreturn
*/
public native void StripToMelee();

/**
 *	Strip a player of all of their ammo.
 *
 *	@noreturn
*/
public native void EmptyWeaponSlots();

/**
 *	Unmute a player through the plugin.
 *
 *	@noreturn
*/
public native void UnmutePlayer();

/**
 *	Initialize a player as the warden.
 *	@note 				This automatically gives the player the warden menu
 *
 *	@noreturn
*/
public native void WardenSet();

/**
 *	Terminate a player as the warden.
 *
 *	@noreturn
*/
public native void WardenUnset();

/**
 *	Give a player the warden menu.
 *
 *	@noreturn
*/
public native void WardenMenu();

/**
 *	Allow a player to climb walls upon hitting them.
 *
 *	@param weapon 		Weapon the client is using to attack.
 *	@param upwardvel	Velocity to send the client (in hammer units).
 *	@param health 		Health to take from the client.
 *	@param attackdelay 	Delay the player's next attack.
 *
 *	@noreturn
*/
public native void ClimbWall( const int weapon, const float upwardvel, const float health, const bool attackdelay );

/**
 *	Have the player vote to fire the Current Warden.
 *
 *	@noreturn
*/
public native void AttemptFireWarden();

/**
 *	Mark a player as a rebel.
 *
 *	@noreturn
*/
public native void MarkRebel();

/**
 *	Clear a player's rebel status.
 *
 *	@noreturn
*/
public native void ClearRebel();
```