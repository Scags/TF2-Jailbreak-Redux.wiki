## Functional ##
```c#
/**
 *	Registers a sub-plugin to be added to the last request handle.
 *	@note 					The purpose of this native is to register last-request subplugins, 
 * 							you don't need to register plugins to use forwards, 
 *							simply hook what forward you need.
 *							You MUST register a Last Request sub-plugin in order for it to work.
 *
 *	@return					True on success, false if plugin was already registered.
 */
native bool TF2JailRedux_RegisterPlugin();
```

```c#
/**
 *	Un-registers a plugin from the last request handle.
 *	@note 					This is optional, however doing this will prevent breakage when unloading
 *							or reloading sub-plugins mid-game.
 *							Obviously, you must use the name plugin_name as you did when you registered
 *							the plugin originally.
 *							This is best suited to be used OnPluginEnd() but it's return can be used to
 *							your advantage (see @return).
 *
 *	@return 				Returns true if the plugin is unregistered. Just because a plugin is unregistered
 *							does not mean that it is unloaded. Therefore you can use a global bool (or native
 *							TF2JailRedux_LRIndex) to determine if you should continue with your 
 *							forward-hooked code. See the VSH or PH sub-plugin for usage.
*/
native bool TF2JailRedux_UnRegisterPlugin();
```

```c#
/**
 *	Retrieve the calling plugin's LR index
 *
 *	@return 				LR index of this plugin if it is registered. 0 otherwise.
*/
native int TF2JailRedux_LRIndex();
```

```c#
/**
 *	Hook function from the core plugin and use them within another plugin
 *
 *	@param callbacktype 	Enum type to hook into
 *	@param callback 		Function to call when the forward is called
 *	
 *	@noreturn
*/
native void JB_Hook(const int callbacktype, JBHookCB callback);
```

```c#
/**
 *	Determine if this function is hooked into forward calls.
 *	@NOTE 					This automatically hooks functions into forwards if it wasn't already (if possible).
 *
 *	@param callbacktype 	Enum type to hook into.
 *	@param callback 		Function to call when the forward is called.
 *
 *	@return 				True on success or if the function was already hooked.
*/	
native bool JB_HookEx(const int callbacktype, JBHookCB callback);
```

```c#
/**
 *	Unhook a function from forward calls.
 *
 *	@param callbacktype 	Enum type to unhook from.
 *	@param callback 		Function to unhook calls from.
 *
 *	@noreturn
*/
native void JB_Unhook(const int callbacktype, JBHookCB callback);
```

```c#
/**
 *	Determine if a function is unhooked from forward calls.
 *	@NOTE 					This automatically unhooks functions from forwards if they weren't already (if possible).
 *	
 *	@param callbacktype 	Enum type to unhook from.
 *	@param callback 		Function to hunhook calls from.
 *
 *	@return 				True on successful unhook, false otherwise or if function wasn't hooked.
*/
native bool JB_UnhookEx(const int callbacktype, JBHookCB callback);
```
## Player ##

```c#
/**
 * Constructs an instance of the JailFighter internal methodmap.
 *	 
 * @param index			Index (or the userid) of a player.
 * @param userid		If using userid instead of player index, set this param to true.
 *
 * @return				A player instance of the JBPlayer methodmap.
*/
public native JBPlayer(const int index, bool userid = false);
```

```c#
/**
 * Gets the userid of the JB player instance.
 *
 * @return				The bare player userid integer.
*/
property int userid 
{
	public native get();
}
```

```c#
/**
 * Gets the index of the JB player instance.
 *
 * @return				The bare player index integer.
*/
property int index 
{
	public native get();
}
```

```c#
/**
 * Gets the property of the internal JailFighter methodmap.
 *
 * @param key		Name of property you want to access data from.
 * @param item			Reference to use of the variable to overwrite with data from the property.
 *
 * @return				Property value called if it was valid
*/
public native any GetValue(const char key[64]);
```

```c#
/**
 * Sets the property of the internal JB methodmap.
 * NOTE: You can use this to create new properties which GetValue can access!
 *
 * @param key		Name of the property you want to override data from (works like StringMap).
 * @param value			Data you want the property to hold.
 *
 * @noreturn
*/
public native void SetValue(const char key[64], any value);
```

```c#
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
public native int SpawnWeapon(char[] name, const int index, const int level, const int qual, char[] att);
```

```c#
/**
 *	Retrieve an item definition index of a player's weaponslot.
 *
 *	@param slot 		Slot to grab the item index from.
 *
 *	@return 			Index of the valid, equipped weapon.
*/
public native int GetWeaponSlotIndex(const int slot);
```

```c#
/**
 *	Set the alpha magnitude a player's weapons.
 *
 *	@param alpha 		Number from 0 to 255 to set on the weapon.
 *
 *	@noreturn
*/
public native void SetWepInvis(const int alpha);
```

```c#
/**
 *	Silently switch a player's team.
 *
 *	@param team 		Team to switch to.
 *	@param spawn 		Determine whether or not to respawn the client.
 *
 *	@noreturn
*/
public native void ForceTeamChange(const int team, bool spawn = true);
```

```c#
/**
 *	Teleport a player either to a freeday or warday location.
 *	@NOTE 				If gamemode teleport properties are not true, player will be teleported to map's origin
 *
 *	@param location 	Location to teleport the client.
 *
 *	@noreturn
*/
public native void TeleportToPosition(const int location);
```

```c#
/**
 *	List the last request menu to the player.
 *
 *	@noreturn
*/
public native void ListLRS();
```

```c#
/**
 *	Remove all weapons, disguises, and wearables from a client.
 *
 *	@noreturn
*/
public native void PreEquip();
```

```c#
/**
 *	Teleport a player to the appropriate spawn location.
 *
 *	@param team 		Team spawn to teleport the client to.
 *
 *	@noreturn
*/
public native void TeleToSpawn(int team = 0);
```

```c#
/**
 *	Spawn a small healthpack at the client's origin.
 *
 *	@param ownerteam 	Team to give the healthpack.
 *
 *	@noreturn
*/
public native void SpawnSmallHealthPack(int ownerteam = 0);
```

```c#
/**
 *	Mute a client through the plugin.
 *	@NOTE 				Players that are deemed as admins will never be muted
 *
 *	@noreturn
*/
public native void MutePlayer();
```

```c#
/**
 *	Initialize a player as a freeday
 *	@NOTE 				Does not teleport them to the freeday location
 *
 *	@noreturn
*/
public native void GiveFreeday();
```

```c#
/**
 *	Terminate a player as a freeday.
 *
 *	@noreturn
*/
public native void RemoveFreeday();
```

```c#
/**
 *	Remove all player weapons that are not their melee.
 *
 *	@noreturn
*/
public native void StripToMelee();
```

```c#
/**
 *	Strip a player of all of their ammo.
 *
 *	@noreturn
*/
public native void EmptyWeaponSlots();
```

```c#
/**
 *	Unmute a player through the plugin.
 *
 *	@noreturn
*/
public native void UnmutePlayer();
```

```c#
/**
 *	Initialize a player as the warden.
 *	@NOTE 				This automatically gives the player the warden menu
 *
 *	@noreturn
*/
public native void WardenSet();
```

```c#
/**
 *	Terminate a player as the warden.
 *
 *	@noreturn
*/
public native void WardenUnset();
```

```c#
/**
 *	Convert a player into the Horseless Headless Horsemann.
 *
 *	@noreturn
*/
public native void MakeHorsemann();
```

```c#
/**
 *	Give a player the warden menu.
 *
 *	@noreturn
*/
public native void WardenMenu();
```

```c#
/**
 *	Allow a player to climb walls upon hitting them.
 *
 *	@param weapon 		Weapon the client is using to attack.
 *	@param upwardvel	Velocity to send the client (in hammer units).
 *	@param health 		Health to take from the client.
 *	@param attackdelay 	Length in seconds to delay the player in attacking again.
 *
 *	@noreturn
*/
public native void ClimbWall(const int weapon, const float upwardvel, const float health, const bool attackdelay);
```

## GameMode ##

```c#
/**
 *	Get a property value from the JailGameMode internal methodmap (works like StringMap)
 *
 *	@param prop_name 		Property key to call from
 *
 *	@return 				Value received from called key
*/
native any JBGameMode_GetProperty(const char prop_name[64]);
```

```c#
/**
 *	Set a property to the JailGameMode internal methodmap.
 *	@NOTE 					This can set properties that GetProperty can access!
 *
 *	@param prop_name 		Property key to set into the StringMap
 *	@param value 			Value to set to it.
 *
 *	@noreturn
*/
native void JBGameMode_SetProperty(const char prop_name[64], any value);
```

```c#
/**
 *	Retrieve the amount of living/playing players in the server.
 *
 *	@return 				The number of players currently alive.
*/
native int JBGameMode_Playing();
```

```c#
/**
 *	Find and Initialize a random player as the warden.
 *
 *	@noreturn
*/
native void JBGameMode_FindRandomWarden();
```

```c#
/**
 *	Handle the cell doors.
 *
 *	@param status 			Type of cell door usage found in the eDoorsMode enum.
 *
 *	@noreturn
*/
native void JBGameMode_ManageCells(const eDoorsMode status);
```

```c#
/**
 *	Find the current warden if one exists.
 *
 *	@return 				The current warden.
 *
*/
native JBPlayer JBGameMode_Warden();
```

```c#
/** 
 *	Find and terminate the current warden.
 *
 *	@param prevent 			Prevent the player from becoming warden again.
 * 	@param announce 		Display to all players that the warden was fired.
 *
 *	@noreturn
*/
native void JBGameMode_FireWarden(bool prevent = true, bool announce = true);
```

```c#
/**
 *	Open all of the doors on a map
 *	@note 					This ignores all name checks and opens every door possible.
 *
 *	@noreturn
*/
native void JBGameMode_OpenAllDoors();
```

```c#
/**
 *	Enable/Disable the medic room in a map
 *
 *	@param status 			True to enable it, False otherwise
 *
 *	@noreturn
*/
native void JBGameMode_ToggleMedic(const bool status);
```

```c#
/**
 *	Trigger muting on clients.
 *
 *	@param player 			JBPlayer instance of player to toggle muting for.
 *	@param forcedead 		Force the client to be treated as dead, even if they aren't.
 *	@param teamchange 		Force team-based muting onto the client, even if they aren't
 *							on that team.
 *
 *	@noreturn
*/
native void JBGameMode_ToggleMuting(const JBPlayer player, bool forcedead = false, int teamchange = 0);
```

```c#
/**
 *	Reset the Warden-firing votes.
 *
 *	@noreturn
*/
native void JBGameMode_ResetVotes();
```