# Frequently Asked Questions

## Q: I get a warning about ResearchBodies.

A: The current release version of ResearchBodies includes a broken configuration file that leads to very high EC consumption. See [here](#q-my-probes-use-12-ecs-for-comms-and-die-within-seconds).

## Q: I get a warning about RemoteTech.

A: RemoteTech is no longer officially supported. Please see [near the end of this FAQ](#q-why-dont-you-support-remotetech-any-more).

## Q: I get a warning about BackgroundResources.

A: This plugin is packaged alongside some JPLRepo mods : DeepFreeze and TAC-LS. DeepFreeze is compatible and supported by Kerbalism, but you need to delete the `GameData\REPOSoftTech\BackgroundResources` folder to use it with Kerbalism.

You can also disable a specific notification globally for all new vessels from the Kerbalism section in KSP difficulty settings.

## Q: I get a warning about another mod whenever I start the game.

A: Kerbalism changes some fundamental things in KSP. There are some mods that cannot coexist with Kerbalism because they offer similar features, or something quite similar. Obviously this list includes other life support mods, but also mods that deal with resource production and consumption, especially on unloaded vessels in the background. 

Unfortunately there is nothing much that the authors of other mods can do about that, so please don't request any updates from them. Further details are in [Mod Support](https://github.com/Kerbalism/Kerbalism/wiki/Home-~-Mod-Support).

## Q: How to disable timewarp stopping notifications

A: In the Kerbalism vessel UI, go to the "cfg" tab to disable notifications for a specific vessel.

## Q: My probes use 12 EC/s for comms and die within seconds!

A: You probably have ResearchBodies installed. **Delete this file:**

`GameData/REPOSoftTech/ResearchBodies/ResearchBodiesMMRemoteTech.cfg`

[See here](https://github.com/JPLRepo/ResearchBodies/issues/48) for additional info.

Once you have deleted that file, you can disable this warning by adding the following line to the `Settings.cfg` file in your Kerbalism folder:

```
ModsWarning = none
```

## Q: I can't transfer samples from one part to another, why?

A: Samples are physical things, you need a Kerbal to transfer them between parts (EVA or crew on board). However, there is a difficulty setting to _Always allow sample transfers_ even on uncrewed vessels.

## Q: How about support for [x]Science! and others?

A: Most of the features those mods provide are implemented in Kerbalism, like automatic triggering of science instruments and information about what science subjects are available in the game. Supporting those mods can't be done as the Kerbalism science system differ too much from stock.

## Q: How can I turn off Kerbalism's science system? (or Failures or Radiation)

A: You need to edit ``GameData/KerbalismConfig/Settings.cfg`` and find the line that says ``Science = true`` - change it to ``Science = false``.

Same for Radiation and failures: to disable Radiation, set ``SpaceWeather = false``, to disable Failures, set ``Reliability = false``.

## Q: Can I use the Kerbalism science system without all the rest, such as life support, failures and radiation?

A: There is a configuration for a science-only Kerbalism: https://github.com/Kerbalism/KerbalismScienceOnly/releases

## Q: Why is there no pressure in my MK1 pod?

A: The MK1 pod is not designed to be pressurised. Ever. Your challenge is to keep those Kerbals alive and comfortable until you unlock bigger and better Pods. 

## Q: Where can I get experimental builds?

A: Development builds can be downloaded from https://github.com/Kerbalism/DevBuilds/releases. They're bleeding edge, can contain save game breaking changes and are likely to contain untested and broken features.

Warranty void if used in any way.

## Q: Why don't you support RemoteTech any more?

A: We discontinued support for RemoteTech. It still has support code in Kerbalism, and it works to a degree, but you will get a warning message if you have RemoteTech installed.

The main reason for this is that none of the active contributors had been using RT for a while, so it is not being looked after. On top of that, the folks at RealismOverhaul have RealAntennas as an alternative to RT, which works well with Kerbalism. There are issues regarding RT but noone will be working on resolving those, so we let players know up front that they're using something that might not work very well. It is better to letting them know beforehand instead of having them find out the hard way, late in their career game.

If you still want to use RemoteTech and want to disable the warning, add the following line to the `Settings.cfg` file in your Kerbalism folder:

```
ModsWarning = none
```


## Q: The warnings about incoming solar storms prevent me from time warping all the time. How can I turn them off?

A: Kerbalism will display a warning about solar storms when the affected planetary system contains at least one vessel with the "space weather" warning turned on. If you turn that warning off for _all_ vessels within a planetary system (including _all the vessels at all moons_), the warning will no longer appear and time warp won't be stopped any more.

##  Q: My fuel cells don't produce electricity, what can I do? 

A: Try these:

* Make sure you have enough space for the water produced
* Set the option to "dump water" 
* Switch them on and off again

## Q: What happens if the stress level goes above 100%? Can Kerbals die of stress? 

At 100% (I think? might be lower), a random bad thing happens, then stress goes back 
down a good chunk and starts ticking up again. Reported examples of random bad things: 

* accidentally dumping parts of a random resource (water, food, oxygen)
* the deletion of the science data
* the destruction of a part in a rage
