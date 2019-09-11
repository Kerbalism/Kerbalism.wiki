# Frequently Asked Questions

## Q: I get a warning another mod whenever I start the game. What can I do?

A: Kerbalism changes some fundamental things in KSP. There are some mods that cannot coexist with Kerbalism because they do the same or something quite similar. Obviously this list includes other life support mods, but also mods that deal with resource production and consumption, especially on unloaded vessels in background. 

Unfortunately there is nothing much that the other mods authors can do about that, so please don't request any updates from them. Further details are in [Mod Support](https://github.com/Kerbalism/Kerbalism/wiki/Home-~-Mod-Support).


## Q: Where can I get experimental builds?

A: Development builds can be downloaded from https://github.com/Kerbalism/DevBuilds/releases. They're bleeding edge, can contain save game breaking changes and are likely to contain untested and broken features.

Warranty void if used in any way.

## Q: Why do I constantly hear a noise when doing science?

A: Turn off the science transmission sound in chatterer.

## Q: How about support for [x] Science! and others?

A: Can't be done, sorry. Kerbalism replaces (almost) all of the science part modules with its own when the Kerbalism science feature is turned on (you can turn it off, see below), which means that those mods cannot function properly. However, some of the functionality of those mods already is implemented in Kerbalism, like automatic triggering of science instruments.

## Q: How can i turn off Kerbalisms science system?

A: You need to edit ``GameData/KerbalismConfig/Settings.cfg`` and find the line that says ``Science = true`` - change it to ``Science = false``.