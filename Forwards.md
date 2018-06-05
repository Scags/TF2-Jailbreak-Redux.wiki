All of TF2Jail Redux's forwards are organized within a typeset. These function callbacks are what you use to hook local function calls into the callbacks from the core plugin (a lot like SDKHooks).

```c#
typeset JBHookCB
{
	/*
		OnManageRoundStartPlayer
		OnWardenGet
		OnRedThink
		OnBlueThink
		OnWardenThink
		OnPlayerPrepped
		OnClientInduction
		OnVariableReset
		OnFreedayGiven
		OnFreedayRemoved
	*/
	function void (const JBPlayer Player);
	
	/*
		OnPlayerSpawned
		OnManageRoundEndPlayer
	*/
	function void (const JBPlayer Player, Event event);

	/*
		OnClientTouch
		OnPlayerJarated
		OnUberDeployed		Medic is Player, Patient is Victim
	*/
	function void (const JBPlayer Player, const JBPlayer Victim);

	//	OnBuildingDestroyed
	function void (const JBPlayer Attacker, const int building, Event event);

	/*
		OnPlayerDied
		OnPlayerAirblasted
	*/
	function void (const JBPlayer Victim, const JBPlayer Attacker, Event event);

	/*
		OnDownloads
		OnManageRoundStart
		OnCheckLivingPlayers
	*/
	function void ();

	//	OnMenuAdd
	function void (const int index, int &max, char strName[32]);

	//	OnPanelAdd
	function void (const int index, char name[64]);

	//	OnManageRoundEnd
	function void (Event event);

	//	OnWMenuAdd
	function void (Menu &menu);	

	// 	OnLRTextHud
	function void (char strHud[128]);

	// 	OnLRPicked			Return anything but Continue to prevent setting the next iLRPresetType to index
	function Action (const JBPlayer Player, const int index, ArrayList array);

	// 	OnHurtPlayer
	function void (const JBPlayer Victim, const JBPlayer Attacker, Event event);

	// 	OnHookDamage
	function Action (const JBPlayer Victim, int &attacker, int &inflictor, float &damage, int &damagetype, int &weapon, float damageForce[3], float damagePosition[3], int damagecustom);

	//	OnWMenuSelect
	function void (const JBPlayer Player, const char[] index);

	//	OnPlayMusic
	function Action (char song[PLATFORM_MAX_PATH], float &time);

	/*
		OnTimeEnd			Return anything but Continue to override forcing Blue team to win
		OnLastGuard			Return Handled to stop "One Guard Left" message. Return Stop to not fire OnCheckLivingPlayers
		OnLastPrisoner		Return Stop to not fire OnCheckLivingPlayers
		OnDoorsOpen 		Return anything but Continue to not fire
		OnDoorsClose 		Return anything but Continue to not fire
		OnDoorsLock 		Return anything but Continue to not fire
		OnDoorsUnlock 		Return anything but Continue to not fire
	*/
	function Action ();

	//	OnWardenKilled		Return anything but Continue to stop "Warden has been killed" message
	function Action (const JBPlayer Victim, const JBPlayer Attacker, Event event);

	//	OnPreThink
	function void (const JBPlayer Player, int buttons);

	//	OnManageFFTimer
	function void (float &time);

	//	OnManageTimeLeft
	function void (int &time);
};
```