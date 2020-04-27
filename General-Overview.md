I know, you opened this wiki to see what was in store and saw all of this **crap** thrown together. It's a lot to swallow, so I'll try and break it down here, while at the same time give an overview of the plugin and its features.

Page Setup:
- Features
- Breakdown

The plugin, internally, is built entirely with developers in mind, which is what I've banked on to keep such a uniqueness with it. Fortunately, I've added config support with Version 2.0. For more information on config configuration, view the [Last Request section of Config Support](https://github.com/Scags/TF2-Jailbreak-Redux/wiki). You can create last requests strictly from the config, or use the entire Jailbreak Redux arsenal of function hooks to create a completely unique one.


## Cool Stuff
- 13 spanking, ready-to-go last requests to use in your server. 
  - About half were in the original TF2Jail, the other half I just pulled out of my ass.
- More pristine ammo management. Might've fixed the age old DemoMan shield bug, don't ask me.
- No more Razorback freeday abuse, smacking those removes your freeday now
- More muting options controlled via cvar.
- Extra warden stuff, such as beacons and a laser pointer.
- Warday gamemodes are built into the plugin.
- Doubled the length of last request names.
- Grabbing ammo as a freeday can be a no-no if desired.
- Eureka Effect isn't disgustingly cheap to use on a Warday
- Muted players can't join blue team if desired.
- With update 1.1.4, a **lot** of new target filters:
  - @warden
  - @!warden
  - @freedays
  - @!freedays
  - @rebels
  - @!rebels
  - Use the below at your own risk:
  - @freedayloc
  - @!freedayloc
  - @wardayred
  - @!wardayred
  - @wardayblue
  - @!wardayblue
  - @wardayloc
  - @!wardayloc
  - @medic
  - @!medic

### [Installation Guide](https://github.com/Scags/TF2-Jailbreak-Redux/wiki/Installation-Guide)
- This is pretty straightforward. Goes over the files you need to make the plugin work. Doesn't get much more straightforward than that.

### [Config Design](https://github.com/Scags/TF2-Jailbreak-Redux/wiki/Config-Design)
- Say hello to *configuration*.
- If upgrading from TF2Jail, be sure to note differences other cfg such as map config and role renderer config, etc.

### [Commands](https://github.com/Scags/TF2-Jailbreak-Redux/wiki/Commands)
- In case you didn't catch it, these are commands. Every command that you could use in TF2Jail works in TF2JR, and there are more aliases to a few to shorten them, along with a few extras that you'll notice.

### [ConVars](https://github.com/Scags/TF2-Jailbreak-Redux/wiki/ConVars)
- Control the game without mucking around in the code.

### [Last Requests](https://github.com/Scags/TF2-Jailbreak-Redux/wiki/Last-Requests)
- Take the [high road](https://github.com/Scags/TF2-Jailbreak-Redux/wiki/Config-Design) or the [low road](https://github.com/Scags/TF2-Jailbreak-Redux/wiki/Last-Requests#step-by-step-last-requests)

If you aren't a developer, you don't need to read the remaining pages. But you can. I'm not going to stop you.

### [Player Methodmap](https://github.com/Scags/TF2-Jailbreak-Redux/wiki/Player-Methodmap)
- The first 3 sentences describe the nitty gritty details on how the methodmap works. That's all you need to read.
- I suck when it comes to updating the last 3 or so pages because of the consistent changing that I make in those files. Your best bet is to just look at `tf2jailredux/player.inc`.

### [GameMode Methodmap](https://github.com/Scags/TF2-Jailbreak-Redux/wiki/GameMode-Methodmap)
- See above.

### [LastRequest Methodmap](https://github.com/Scags/TF2-Jailbreak-Redux/wiki)
- The most fun part of Jailbreak.

### [Natives](https://github.com/Scags/TF2-Jailbreak-Redux/wiki/Natives)
- Player
  - Natives for players fall under the JBPlayer methodmap. That extra *mmph* of OOP makes things a bit cleaner.
- GameMode
  - Since you're more likely to use gamemode functions less often, JBGameMode, as it's called in the inc, supplies both methodmap'd and regular functions to use. It all comes down to preference.
- LastRequest
  - A loaded methodmap full of functions that help you craft the perfect last request!
- Hook
  - You wanna use a forward, huh? SDKHook it. Only instead of using SDKHook, use JB_Hook and the neat enum you see hanging around down there.

### [Forwards](https://github.com/Scags/TF2-Jailbreak-Redux/wiki/Forwards)
- Control *everything*.
- See the LR template for help, pretty straightforward.

***

#### Why TF2Jail Redux? ####
To be completely honest, I made TF2JR originally to show up some nerd that was talking shit behind my back. It's taken off quite well which has been great. 