## Downloads and installation

#### Kerbalism is distributed in two packages/folders
- **Kerbalism** is the core plugin, always required.
- **KerbalismConfig** is the default configuration pack. It can be be replaced by other packs distributed elsewhere.

Both packages are available to **download on [Github releases]**

#### Requirements

- Multiple KSP versions are supported, see which ones on the releases page.
- [Module Manager](https://github.com/sarbian/ModuleManager/releases) : must be installed in GameData
- [CommunityResourcePack](https://github.com/BobPalmer/CommunityResourcePack/releases) : must be installed in GameData

#### Third-party configuration packs
Make sure to install exactly one configuration pack only, don't combine packs unless there is explicit instructions to do so.
- [ROKerbalism](https://github.com/Standecco/ROKerbalism) for Realism Overhaul / RP-1 by standecco
- [SIMPLEX Living](https://spacedock.info/mod/2067) by theJesuit

#### Summary : "GameData" folder required contents
- `CommunityResourcePack` (folder)\
- `Kerbalism` (folder)\
- `KerbalismConfig` (folder, can be replaced by a third-party config pack)\
- `ModuleManager.X.X.X.dll` (file)

## Documentation, help and bug-reporting

- **Tutorials and documentation** are available at the **[Github wiki]**

- Need **help** ?

  Ask on the **[official Discord]** or in the **[KSP forums thread]**

- You **found a bug** ?
  - Maybe it's related to another mod ? Check the [Mod Compatibility] page.
  - Maybe it's a known issue ? Check the [GitHub issues] and ask on the [official Discord].
  - Try to reproduce it consistently, take screenshots, save your KSP.log file after triggering the bug.

- You want to **report a bug** ?

  Report it on [Github issues] (preferred) or in the [KSP forums thread] (we don't go there often).\
  A good bug report contain all this :
  - Expected behavior : ...
  - What is happening : ...
  - Steps to reproduce : ...
  - Download link to my KSP.log and Screenshots

## Mod compatibility and support

Kerbalism does custom stuff. In some cases this break compatibility with other mods. For a lot of them, we provide support code and configuration files. However in some cases there is too much feature overlap or support is too complex to implement.

See the (WIP) **[mod compatibility]** list, and you can also check the Support folder.

#### Creating support configs for my part mod

If your part have crew capacity, resource converters, experiments or antennas, you will probably need to tweak some values and replace some PartModules with the Kerbalism ones.

Check the technical guide on the [Github wiki], especially the pages on the [profile](https://github.com/Kerbalism/Kerbalism/wiki/TechGuide-~-Profile) and on the [background simulation](https://github.com/Kerbalism/Kerbalism/wiki/TechGuide-~-Background-Simulation).

#### Using the Kerbalism API in my plugin

Have a look at the [System/API.cs] source code on GitHub. Raise an issue to request more functions.

## Disclaimer and licence

This mod is released under the [Unlicense], which mean it's in the public domain.

It also includes [MiniAVC]. If you opt-in, it will use the Internet to check whether there is a new version available. Data is only read from the Internet and no personal information is sent. For a more comprehensive version checking experience, please download the [KSP-AVC Plugin].

[Github releases]: https://github.com/Kerbalism/Kerbalism/releases
[Github wiki]: https://github.com/Kerbalism/Kerbalism/wiki
[GitHub issues]: https://github.com/Kerbalism/Kerbalism/issues
[Mod Compatibility]: https://github.com/Kerbalism/Kerbalism/wiki/Home-~-Mod-Support
[System/API.cs]: https://github.com/Kerbalism/Kerbalism/blob/master/src/System/API.cs
[KSP forums thread]: https://forum.kerbalspaceprogram.com/index.php?/topic/172400-131144-kerbalism-v171/
[official Discord]: https://discord.gg/3JAE2JE
[MiniAVC]: https://ksp.cybutek.net/miniavc/Documents/README.htm
[KSP-AVC Plugin]: https://forum.kerbalspaceprogram.com/index.php?/topic/72169-13-12-ksp-avc-add-on-version-checker-plugin-1162-miniavc-ksp-avc-online-2016-10-13/
[Unlicense]: https://github.com/Kerbalism/Kerbalism/blob/master/LICENSE