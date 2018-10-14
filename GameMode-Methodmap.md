# JBGameMode #

### The Technical Stuff ###
JailGameMode is a methodmap that inherits from StringMap. (Almost) all of it's properties come from this StringMap. If you need to add a property to use, just use the other properties as a reference; but don't forget to initialize to a default in `JailGameMode.Init()`. Since JailGameMode is a Handle, it is a reference to memory, **and** it is exposed as a native (constructor). Sub-plugins are able to latch onto the JailGameMode Handle by constructing the Native methodmap JBGameMode exposed in tf2jailredux.inc. With this shared memory, you are able to get and set to every key in the core StringMap with ease.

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

Total last requests from registered plugins
```c
int iLRs
```

If SteamTools is being used
```c
bool bSteam
```

If SourceBans is being used (not used in core)
```c
bool bSB
```

If SourceComms is being used
```c
bool bSC
```

If VoiceAnnounce_Ex is being used (not used in core)
```c
bool bVA
```

If TF2Attributes is being used
```c
bool bTF2Attribs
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

If killspree/freekiller notifications are one
```c
bool bDisableKillSpree
```

If a Warden marker exists.
```c
bool bMarkerExists
```

Float in time for how long the current background song is + game time
```c
float flMusicTime
```

The current warden
```c
JailFighter iWarden
```

Registered sub-plugin handles
```c
ArrayList hPlugins
```

Registered sub-plugin LR pack handles
```c
ArrayList hPacks
```

The Warden menu
```c
Menu hWardenMenu
```

### Function ###

Initialize all JBGameMode properties
```c
void Init()
```

Find a random player to make as warden (not used in core)
```c
void FindRandomWarden()
```

Search to assure that a warden does or does not exist
```c
void WardenExists()
```

Cell door functionality
```c
void DoorHandler(const eDoorsMode status, bool announce = false, bool fromwarden = true, bool overridefwds = false)
```
```c
enum eDoorsMode
{
	OPEN = 0,
	CLOSE,
	LOCK,
	UNLOCK
};
```

Fire the current warden
```c
void FireWarden(bool prevent = true, bool announce = true)
```

Open all of the doors on a map
```c
void OpenAllDoors()
```

Enable/Disable the medic room in a map
```c
void ToggleMedic(const bool status)
```

Reset the Warden-firing votes
```c
void ResetVotes()
```

Toggle muting for a certain client
```c
void ToggleMuting(const JailFighter player, bool forcedead = false, int teamchange = 0)
```