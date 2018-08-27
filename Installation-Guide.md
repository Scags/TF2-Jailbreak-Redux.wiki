This is the TF2Jail Redux installation guide. This first part covers installation of the core plugin and the core plugin only.
# Core Installation #
The plugin named TF2Jail_Redux.smx under the plugins/ folder is obviously required to run the gamemode, however every other plugin is optional, and we will get to those later. Extract the .smx to your plugins/ folder. 

Then extract the the configs/tf2jail/ folder to your server's configs/ folder. There are 3 config files in there, but weaponblocker.cfg will only operate if the TF2JailRedux_WeaponBlocker plugin is loaded into the server. If you need help editing either mapconfig.cfg or textnodes.cfg consult [this](https://github.com/Scags/TF2-Jailbreak-Redux/wiki/Config-Design).

The scripting/ folder and it's contents are unneeded by yourself unless you have plans to edit the plugin, but it is required to be distributed along with every released SourceMod plugin.


# Inclusive Installation #
This is to install the plugin in its entirety, inclusive to all sub-plugins.
To install, simply extract the sourcemod/ folder to your server's addons/ folder to place everything where it needs to be. However before the Versus Saxton Hale or Prophunt sub-plugin begin to operate, they REQUIRE server changes and additions such as sounds/models/textures/configs in order for them to operate completely.

First of all, each sub-plugin that is a last request has a cvar dictates its index or number id. The last number of last request ids located in the core plugin itself ends at 12. Therefore VSH and PH are 13 and 14, respectively.
So if you want to use the PH plugin and not VSH sub-plugin LR, you MUST change the _"sm_jbph_ilrtype"_ cvar to 13.


Now for plugin-specific installation


# VSH Sub-Plugin Installation #
The VSH sub-plugin obviously has custom sounds and models, they can be acquired [here](http://www.mediafire.com/file/i6e6breb0fuk9gb/vsh_resources.zip).

But the plugin ALSO supports the new Jungle Inferno model! If you don't have it, it can be found [here](https://www.dropbox.com/sh/cjek0r1axp18mo6/AABG9r9AFjWywd6plkxi9onra?dl=0).

First of all you have to know how to compile a plugin. If you don't, google it.

In order to use the new model, open TF2JailLRModule_VSH.sp, and go to line 13 and remove the 2 "//"s before `#define USE_NEW_HALE_MODEL`. The plugin does everything else for you. Simple, right? Then just recompile and you get the new model.


# PH Sub-Plugin Installation #
The Prophunt sub-plugin doesn't have as many dependencies as the VSH one, but still requires sounds and config data. Direct download to game sounds are found [here](https://github.com/powerlord/sourcemod-prophunt/releases/download/v3.2.1/PHSoundPack.zip). Only one data/ cfg is required, prop_common.cfg which is found in [this](https://forums.alliedmods.net/attachment.php?attachmentid=146505&d=1441898056) pack download.

# Teambans Installation #

In order to be able to use teambans, you must edit your databases.cfg, this can be found in the [Config Design](https://github.com/Scags/TF2-Jailbreak-Redux/wiki/Config-Design) subsection. Be sure to edit the CVars to set the proper database entry.

Reminder that this teambans plugin **is strictly SQL and does not use cookies**.