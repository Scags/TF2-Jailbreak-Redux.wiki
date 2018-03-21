All of TF2Jail Redux's forwards are organized within a typeset. These function callbacks are what you use to hook local function calls into the callbacks from the core plugin (a lot like SDKHooks).

```c#
typeset JBHookCB 
{
	/*
		OnLRRoundActivate
		OnLRRoundEnd
		OnWardenGet
		OnRedThink
		OnBlueNotWardenThink
		OnAllBlueThink
		OnWardenThink
		OnPlayerPrepped
		OnClientInduction
		OnVariableReset
	*/
	function void (const JBPlayer Player);
	
	//	OnPlayerSpawned
	function void (const JBPlayer Player, Event event);

	/*
		OnClientTouch
		OnPlayerJarated
		OnUberDeployed	// Medic is Player, Patient is Victim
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
	function void (Menu &menu, ArrayList array);

	// 	OnManageRoundEnd
	function void (Event event);

	/* 
		OnPanelAdd
		OnWMenuAdd
	*/
	function void (Menu &menu);	

	// 	OnLRTextHud
	function void (char strHud[128]);

	// 	OnLRPicked
	function void (const JBPlayer Player, const int request, const int value, ArrayList &array);

	// 	OnHurtPlayer
	function void (const JBPlayer Victim, const JBPlayer Attacker, int damage, int custom, int weapon, Event event);

	// 	OnHookDamage
	function Action (const JBPlayer Victim, int &attacker, int &inflictor, float &damage, int &damagetype, int &weapon, float damageForce[3], float damagePosition[3], int damagecustom);

	//	OnWMenuSelect
	function void (const JBPlayer Player, const char[] index);

	// OnPlayMusic
	function Action (char song[PLATFORM_MAX_PATH], float &time);

	/*
		OnTimeEnd
		OnLastGuard		Return Handled to stop "One Guard Left" message. Return Stop to not fire OnCheckLivingPlayers
		OnLastPrisoner	Return Stop to not fire OnCheckLivingPlayers
	*/
	function Action ();
};
```