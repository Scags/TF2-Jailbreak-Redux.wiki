# JBGameMode #

### The Technical Stuff ###
JailGameMode is a methodmap that inherits from StringMap. (Almost) all of it's properties come from this StringMap. If you need to add a property to use, just use the other properties as a reference. Sub-plugins are able to latch onto the main gamemode Handle by constructing the Native methodmap JBGameMode. With this shared memory, you are able to get and set to every key in the core StringMap with ease.

All gamemode methods have a JBGameMode_* counterpart, so you don't need to construct a new instance.

This page may become outdated! You should always load up the file itself for the latest API reference.

### Properties ###

State of the gameplay round
```c
int iRoundState
```
```c
enum
{
	StateDisabled = -1,
	StateStarting = 0,
	StateRunning = 1,
	StateEnding = 2,
};
```

How many players are alive and playing
```c
int iPlaying
```

How much time is left for the round
```c
int iTimeLeft
```

How many rounds have been played this map
```c
int iRoundCount
```

Last request type to be used the next round
```c
int iLRPresetType
```

Last request type currently active
```c
int iLRType
```

Mute type for dead players
```c
int iMuteType
```

Mute type for living players
```c
int iLivingMuteType
```

Eligible, in-game voters
```c
int iVoters
```

Total votes
```c
int iVotes
```

Votes needed to fire Warden
```c
int iVotesNeeded
```

Total last requests
```c
int iLRs
```

If the map is set up with the proper config
```c
bool bIsMapCompatible
```

If freeday teleports are enabled through config
```c
bool bFreedayTeleportSet
```

If warday teleports are enabled for blue through config
```c
bool bWardayTeleportSetBlue
```

If warday teleports are enabled for red through config
```c
bool bWardayTeleportSetRed
```

If cell doors are currently open
```c
bool bCellsOpened
```

If the gamemode is in the first round freeday
```c
bool b1stRoundFreeday
```

If a last request has been selected for next round
```c
bool bIsLRInUse
```

If warden is locked
```c
bool bIsWardenLocked
```

If one guard is left alive
```c
bool bOneGuardLeft
```

If one prisoner is left alive
```c
bool bOnePrisonerLeft
```

If an admin has locked warden
```c
bool bAdminLockWarden
```

If an admin has locked last requests
```c
bool bAdminLockedLR
```

If criticals are disabled
```c
bool bDisableCriticals
```

If the round is a freeday round
```c
bool bIsFreedayRound
```

If a warden currently exists
```c
bool bWardenExists
```

Unused
```c
bool bAvoidTeamKills
```

If the cell doors have been opened at all during the round
```c
bool bFirstDoorOpening
```

If the current LR is a warday
```c
bool bIsWarday
```

If a warden marker exists
```c
bool bMarkerExists
```

If player owned buildings are allowed
```c
bool bAllowBuilding
```

When the warden is killed, there is no announcement
```c
bool bSilentWardenKills
```

If plugin muting is disabled
```c
bool bDisableMuting
```

If freekillers are ignored
```c
bool bDisableKillSpree
```

If killspree/freekiller notifications are on
```c
bool bDisableKillSpree
```

If a Warden marker exists.
```c
bool bMarkerExists
```

If weapon management is used.
```c
bool bAllowWeapons
```

If rebels are ignored
```c
bool bIgnoreRebels
```

If this round is an LR round
```c
bool bIsLRRound
```

Float in time for how long the current background song is + game time
```c
float flMusicTime
```

The current warden
```cs
JBPlayer iWarden
```

The warden menu
```cs
Menu hWardenMenu
```

StringMap of Last Request handles
```cs
StringMap hLRS
```

StringMap of target filter data
```cs
StringMap hTargetFilters
```

ArrayList of LR selection counts
```cs
ArrayList hLRCount
```

### Functions ###
```cs
/** 
 *	Find and terminate the current warden.
 *
 *	@param prevent 		Prevent the player from becoming warden again.
 * 	@param announce 	Display to all players that the warden was fired.
 *
 *	@noreturn
*/
public void FireWarden( bool prevent = true, bool announce = true );

/**
 *	Open all doors in a map.
 *
 *	@noreturn
*/
public void OpenAllDoors();

/**
 *	Enable/Disable the medic room in a map
 *
 *	@param status 		True to enable it, False otherwise
 *
 *	@noreturn
*/
public void ToggleMedic( const bool status );

/**
 *	Trigger muting on clients.
 *
 *	@param player 		JBPlayer instance of player to toggle muting for.
 *	@param forcedead 	Force the client to be treated as dead, even if they aren't.
 *	@param teamchange 	Force team-based muting onto the client, even if they aren't
 *						on that team.
 *
 *	@noreturn
*/
public void ToggleMuting(const JBPlayer player, bool forcedead = false, int teamchange = 0);

/**
 *	Reset the Warden-firing votes.
 *
 *	@noreturn
*/
public void ResetVotes();

/**
 *	Get the position of a certain teleportation location.
 *
 *	@param location  	Location index to get.
 *	@param array 		Vector to copy to.
 *
 *	@return 			True if the location property is valid.
*/
public bool GetTelePosition( const int location, float[] array );

/**
 *	Autobalance the teams in accordance with the cvars.
 *
 *	@param announce 		Tell the player that they've been autobalanced.
 *
 *	@noreturn
*/
public void AutobalanceTeams(bool announce = true);

/**
 *	Autobalance the teams as evenly as possible.
 *	@note 					Guardbanned players are handled automatically.
 *
 *	@param announce			Tell the player that they've been autobalanced.
 *	@param followimmun 		If true, follow autobalance immunity rules.
 *
 *	@noreturn
*/
public void EvenTeams(bool announce = true, bool followimmun = true);

/**
 *	Retrieve a Handle to the gamemode's current last request
 *	@note 					Last requests are only active when iRoundState is StateRunning
 *
 *	@return 				LastRequest Handle to current LR, or null if iLRType is -1
*/
public LastRequest GetCurrentLR();
```