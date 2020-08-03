Most commands in TF2Jail Redux are basically the same as the original TF2Jail's. A few are shortened and a few extra are added to the plugin.

## Regular Commands ##

Display a menu containing the major commands.

`sm_jhelp`, `sm_jailhelp`


Become the Warden.

`sm_w`, `sm_warden`


Remove yourself from Warden.

`sm_uw`, `sm_unwarden`


Call the Warden Menu if you're Warden.

`sm_wm`,
`sm_wmenu`,
`sm_wardenmenu`


Open the cell doors.

`sm_open`


Close the cell doors.

`sm_close`


Warden toggling of collisions.

`sm_wcc`


Warden toggling of Friendly-Fire.

`sm_wff`


Give a last request to a Prisoner as Warden.

`sm_glr`,
`sm_givelr`,
`sm_givelastrequest`


Remove a last request from a Prisoner as Warden.

`sm_rlr`,
`sm_removelr`,
`sm_removelastrequest`


Display a list of last requests available.

`sm_listlr`,
`sm_lrlist`,
`sm_lrslist`,
`sm_lrs`,
`sm_lastrequestlist`


Display the name of the current Warden.

`sm_cw`,
`sm_currentwarden`


Client cookie that disables LR background music (if it exists). **Plugin must be compiled with Clientprefs**.

`sm_jbmusic`,
`sm_jailmusic`


Allows the warden to create a marker that players can see/hear. (Must be enabled by CVar).

`sm_wmarker`,
`sm_wmk`


Allows the Warden to use a laser pointer by holding Reload.

`sm_wlaser`,
`sm_wl`


Allows the Warden to toggle the medic room.

`sm_wtm`,
`sm_wtmedic`,
`sm_wtogglemedic`

Vote for Warden to be fired.

`sm_fire`,
`sm_firewarden`

Allows the Warden to invite players to the Guards team.

`sm_winv`,
`sm_wardeninv`

Allows the Warden to toggle plugin muting.

`sm_wmute`,
`sm_wardenmute`

Allows the Warden to reset the health of prisoners.

`sm_wardenhp`,
`sm_whp`,
`sm_whealth`

## Admin Commands ##

All admin commands require the Generic Admin Flag except for the noted, debugging commands, which are root.


Remove the currently active Warden.

`sm_rw`,
`sm_removewarden`


Deny any currently queued last requests.

`sm_dlr`,
`sm_denylr`,
`sm_denylastrequest`


Open the cell doors if closed.

`sm_oc`,
`sm_opencells`


Close the cell doors if open.

`sm_cc`,
`sm_closecells`


Lock the cell doors if unlocked.

`sm_lc`,
`sm_lockcells`


Unlock the cell doors if locked.

`sm_ulc`,
`sm_unlockcells`


Force a client to become Warden.

`sm_fw`,
`sm_forcewarden`


Force a last request to either administrator or another, living client.

`sm_flr`,
`sm_forcelr`


Check if the current map is compatible with the plug-in.

`sm_compatible`,
`sm_compat`,


Give a client on the server a Free day.

`sm_gf`,
`sm_givefreeday`


Remove a client's Free day status if they have one.

`sm_rf`,
`sm_removefreeday`


Lock Warden from being taken by clients publicly.

`sm_lw`,
`sm_lockwarden`


Unlock Warden from being taken by clients publicly.

`sm_ulw`,
`sm_unlockwarden`


Teleport all prisoners to their warday teleport location.

`sm_wardayred`,
`sm_wred`


Teleport all guards to their warday teleport location.

`sm_wardayblue`,
`sm_wblue`


Teleport all players to their warday teleport location.

`sm_startwarday`,
`sm_sw`


Toggle the medic room.

`sm_tm`,
`sm_tmedic`,
`sm_togglemedic`

Reload TF2Jail Redux's config file.

`sm_reloadjailcfg`

Set the jail round time

`sm_jtime`, 
`sm_jt`

### Debugging Commands ###

Set gamemode.iLRPresetType.

`sm_setpreset`


Retrieve gamemode.iLRType.

`sm_itype`


Retrieve gamemode.iLRPresetType.

`sm_ipreset`


Retrieve a gamemode property value.

`sm_getprop`


Retrieve a base player property value.

`sm_getpprop`


g_hPluginsRegistered.Length.

`sm_len`


arrLRS.Length.

`sm_lrlen`


Reset all plug-in global variables. (ROOT)

`sm_jailreset`
