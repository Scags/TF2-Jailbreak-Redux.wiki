I know, you opened this wiki to see what was in store and saw all of this **crap** thrown together. It's a lot to swallow, so I'll try and break it down here, while at the same time give an overview of the plugin and its features.

Page Setup:
- Features
- Shitty FAQ
- Breakdown
- History Lesson

## Cool Stuff
- 13 spanking, ready-to-go last requests to use in your server. 
  - About half were in the original TF2Jail, the other half I just pulled out of my ass.
  - The random last request is also an addition, because who doesn't love a good bit of RNG?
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

***

### Frequently asked questions that aren't really asked but I'm assuming might be asked one day to where I will point to *HERE*

##### I don't know SourcePawn, but I want to try this super awesome plugin. What do I do?
- Give it a shot I guess. This may be your calling to learn some SP and craft some cool stuff. Otherwise, the plugin running on vanilla is pretty fun anyways.

##### When I get a freeday, I get teleported into the floor!
- That's not a question but I'll answer it anyway. You don't have the proper map config set up under that map name. Or you missed a digit or something when you edited it. OR you misspelled the map name. Check your error logs.

##### What do I do if I have a plugin request?
- Make an issue. And sound *really* persuasive. I like it when people try to do that.

##### How do I disable an LR that I don't like?
- Get those hands dirty and chug through that code!

##### I want to learn SourcePawn. Can you teach me?
- No I'm dyselxic.

##### I have a question concerning how to do ***[insert SourceMod function here]***.
- google.com
- "sourcemod *[insert SourceMod function here]*"
- OR
- "alliedmods *[insert SourceMod function here]*"

***

### [Installation Guide](https://github.com/Scags/TF2-Jailbreak-Redux/wiki/Installation-Guide)
- This is pretty straightforward. Goes over the files you need to make the plugin work. Doesn't get much more in-depth from there.

### [Config Design](https://github.com/Scags/TF2-Jailbreak-Redux/wiki/Config-Design)
- Hello to 5 config files to *enhance* the game.
- If upgrading from TF2Jail, be sure to note differences other cfg such as map config and role renderer config

### [Commands](https://github.com/Scags/TF2-Jailbreak-Redux/wiki/Commands)
- In case you didn't catch it, these are commands. Every command that you could use in TF2Jail works in TF2JR, and there are more aliases to a few to shorten them, along with a few extras that you'll notice.

### [ConVars](https://github.com/Scags/TF2-Jailbreak-Redux/wiki/ConVars)
- Control the game without mucking around in the code. Although you are limited to what can be done, especially with last requests.

### [Last Requests](https://github.com/Ragenewb/TF2-Jailbreak-Redux/wiki/Last-Requests)
- If you don't know SourcePawn, just read the first section to get a grasp of the last requests before your server players start complaining about ~~Sniper~~ Stealy Wheely Automobiley.
- Otherwise, go fucking wild.

If you aren't a developer, you don't need to read the remaining pages. But you can. I'm not going to stop you.

### [Player Methodmap](https://github.com/Ragenewb/TF2-Jailbreak-Redux/wiki/Player-Methodmap)
- The first 3 sentences describe the nitty gritty details on how the methodmap works. That's all you need to read.
- I suck when it comes to updating the last 3 or so pages because of the consistent changing that I make in those files. Your best bet is to just look at jailbase.sp.

### [GameMode Methodmap](https://github.com/Ragenewb/TF2-Jailbreak-Redux/wiki/GameMode-Methodmap)
- See above.

### [Natives](https://github.com/Ragenewb/TF2-Jailbreak-Redux/wiki/Natives)
- Player
  - Natives are essentially clones of JailFighter methods and properties, but they fall under a new methodmap called JBPlayer. 
  - I've thought about just trashing both JailFighter and JailGameMode and just making a singleton in the inc whilst native'ing my way to victory, but it would look far too ugly.
- GameMode
  - Since you're more likely to use gamemode functions less often, JBGameMode, as it's called in the inc, supplies both methodmap'd and regular functions to use. It all comes down to preference
- Functional
  - Sub-plugins can be used as their own last request index, see the Last Request page.
  - You wanna use a forward huh? SDKHook it. Only instead of using SDKHook, use JBHook and the neat enum you see hanging around down there.

### [Forwards](https://github.com/Ragenewb/TF2-Jailbreak-Redux/wiki/Forwards)
- Control *everything*.
- See the LR template for help, pretty straightforward.

***

__*Lots of reading ahead*__

The plugin, internally, is built entirely with developers in mind, which is what I've banked on to keep such a uniqueness with it. This is the Achilles' heel, however. Most server owners (I'm assuming) have limited knowledge of SourcePawn, so working with the absolute latest features on such a raw-dogged, memory-driven level is overwhelming. This is near polar opposite of TF2Jail where you could slap some server commands on a config file and let fly with a new last request. But it could be worse; it could be FF2. At the moment, I currently have no desire to add config file support.

#### Why TF2Jail Redux? ####
Honestly I prefer VSH over Jailbreak. My forked version of [VSH2](https://forums.alliedmods.net/showthread.php?t=286701) was my baby and a major inspiration for this plugin (structurally). I helped run the VSH server for a community that, at the time, had the most popular Jailbreak server in TF2. (Unbiased, I swear). So TF2JR was pretty much a bet that I took on around September, 2017, just to prove that I can write a plugin for a gamemode that I knew nothing about. Game on. Needless to say, the JB server went from #3 to somewhere behind the shed to be put down. I take no blame. But I digress. (But the [VSH](https://www.gametracker.com/server_info/64.94.238.63:27019/) server is top of the line, and I take FULL credit for that).

I never really fully enveloped myself into the development of the plugin for several months. It was pretty much a week on, week off project that I had little interest in actually completing. Then I randomly went balls in and started working on embedding entire gamemodes as last requests, just to see how far I could get. I had a crappy version of VSH uploaded, but I was too busy copying and pasting code to realize I was doing it horrifically wrong. That was fixed up, so I decided to make a to-do list for stuff to take care of eventually. At the time, I didn't really think anyone would find the plugin that I just threw on GitHub so I wouldn't lose it. Someone did, and they helped and gave great feedback. It was difficult to test and stabilize an entire gamemode when it's just you and some bots, and it still is 😡. So I glorified any feedback I got.

I then got to working with teambans, which was an unstoppable force (my desire for uniqueness) vs an immovable object (backwards compatibility). I settled for warden banning, which I don't know if anyone will ever use. After that I thought I was ready for releasing version 1.0.0, the first actual stable version of the plugin. 29 commits later, I feel quite silly for thinking that way at the time. The internet is cool, and word of mouth is cooler, now here we are.