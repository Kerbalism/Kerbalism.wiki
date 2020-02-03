# Kerbalism 3.4

* Fixed a game crashing bug happening when the M700 scanner was configured with the GRAVMAX experiment.

# Kerbalism 3.3

* Science experiments in sandbox mode
* Fixed loading crashes, better handling of fatal errors (will display a message if something is bad)
* Some UI tweaks (compacted module infos, more tooltips in automation, habitat volume in part info and others)
* **Kerbalism knows chinese!** Tinygrox took on the herculanean task of localizing _all_ of Kerbalism, including parts of the user interface that previously were not localized. English and chinese localizations are complete, all others (german, spanish, russian, portugese) can be extended at any time. Contributions welcome!
* Bugfixes: Harvester automation (asazernik), drill parts with restock installed (eberkain), and antenna automation
* Updated support for: Beyond Home (radiation models), BDB (science configuration), RealAntennas, ROSolar, stock antenna configurations, Near Future Exploration (reflectors), US2 (rtg), SSPX (rotating gravity ring counterweights), ReStockPlus (the new nuclear engine now emits radiation)
* [API updates](https://github.com/Kerbalism/Kerbalism/wiki/TechGuide-~-C%23-API) and exensions (in preparation for RPR compatibility, and part modules that need to produce/consume vessel resources)
* Improved data transmitter module info, now includes effective data rates and EC consumption
* New formula to calculate the shadow period for elliptical orbits. And there is a new (experimental because potentially CPU hungry) method of estimating sun exposure during very fast time warping. Needs to be turned on in settings.
* The stock M700 survey scanner is now integrated in the science system: on data retrieval, unlocks the resource map for this body

# Kerbalism 3.2

Mostly a bug fixing update for Kerbalism 3.1, with some small additions. Most notably:

* Spanish localization (elbuglione)
* Improvements to engine reliability, failures and repair
* Experiments replaced by KIS now work as expected
* New supply container parts (some old ones are being phased out)

As well as some bug fixes. Please see the issues page on GitHub for details.


# Kerbalism 3.1

**Kopernicus support, radiation overhaul, science, improved reliability and more!**

[![New in Kerbalism 3.1](common_img/news/new_in_31.png)](https://www.youtube.com/watch?v=RenfJb_T8DU)


## Solar panels and Kopernicus

The simulation of the solar panels finally got the overhaul it deserved. Gone are the days of unpredictable electricity blackouts during **time warp** that killed half your crew. While unloaded, all solar panels will now assumed to be oriented at a constant angle to the sun, which means that you finally can time warp probes with fixed solar panels - without suddenly running out of electricity half a year later.

With this new implementation, Kerbalism now can support **Kopernicus** star systems with **multiple suns**, as well as a wide variety of different solar panels - including the ones provided by SSTU (Version 0.11.49.161 and above). The new system even supports features that are crucial to RealismOverhaul (RO), like decaying panel efficiency over time!

## Science

The science implementation got a good shake down that should improve the overall performance (read: frame rate) a bit. Also, some of the most often reported quirks should be fixed with this - and the UI now looks really great! The new science archive helps in planning and running all those experiments. Additionally, many little issues and oddities have been fixed.

## Radiation

<img src="common_img/rdr/belts-2.png" width="400" align="right">

The radiation model in Kerbalism was improved by a lot: **radiation belts** now can be **tilted** and no longer are fixed to be aligned with the planetary axis. There are **solar cycles** of activity that will affect frequency and intensity of coronal mass ejections, and celestial bodies can emit gamma radiation. In the case of the sun, the radiation levels will also be affected by the current solar activity.

**Shape and location of the radiation belts** around Kerbin **changed considerably**. The model is now a lot closer to the Van Allen Belts around earth. This means that the inner belt was moved closer to the surface, and the outer belt extends a lot farther out than it used to. So **check the orbits of your crewed vessels** after update, they now might be in a radiation field!

Radiation now also plays into **reliability**: some components are very sensitive and can fail sooner than expected if they're exposed to high radiation for too long.

In combination with the now extended outer radiation belt this means that you really should invest in high quality parts for stationary satellites, because the geostationary orbit now skims along the border of the outer radiation belt!

Kerbalism now looks closely at your vessel and **where you place radioactive parts**. If you build vessels with nuclear engines or reactors, make sure to put those components at the maximum possible distance from your habitats to minimize the amount of radiation to your crew. Also watch out on EVA missions: getting too close to a NERV engine will inflict considerable radiation on your kerbal!

There is more: during a coronal mass ejection (CME) event, you now can try to hide the crew from the sun by putting the bulk of your vessel between the sun and the habitat. Kerbalism uses raytracing to determine which parts are between your habitats and the sun, and you can use these as a passive shield against the ionized radiation from the sun. The bigger the parts, the greater the effect - but there is a caveat: because of the [bremsstrahlung effect](https://en.wikipedia.org/wiki/Bremsstrahlung), the parts that absorb ionized radiation will emit gamma radiation. The only way to protect your crew from gamma radiation is by keeping your distance from it. Keep that in mind when building your interplanetary ships!

Speaking of radiation shielding: Kerbalism now uses a high tech and light layered alloy composite as shielding material. It provides the same shielding effect while being three times lighter.


## Reliability

There now is a window dedicated to part failures. It gives a nice overview over busted parts, parts that still can be repaired and which parts need inspection and maintenance... yes, maintenance: you can do maintenance on EVA. Go to any part, inspect it for damages, and if something seems odd you can repair the part before it breaks down. Finally something useful to do on your EVA missions!

**Engine failures** are new, and no longer depend on MTBF. Many rocket motors cannot run for too long, some can be ignited only a limited number of times, and there is no guarantee that an igintion works every time. Planning for redundancy is highly recommended. The time will come when your main engine explodes 5 seconds after liftoff, so dust off your launch escape towers - you'll need them!


## Various other things

* Humidity is gone. There are no more humidity controllers, and there won't be any condense water that can cause issues.
* Tooltips in the monitor will now show which components / process use up or produce resources
* Kerbalism will now check for mods that are known to cause problems and give out a warning if one is detected. A the same time, it will display a warning if CommunityResourcePack (CRP) could not be found, or if there are multiple Kerbalism configurations installed at the same time.
* When transmitting data, the file with the highest scientific value is transmitted first
* Science summary UI in telemetry will tell you when your probe transmitted the last bit of science, and how much it did in total
* Show experiment result description in finished message and file manager tooltip #488
* General UI face lifting. You'll see for yourself.
* Tweakable hard drive capacity

## Bugfixes

Just the ones that stand out the most:

* **Breaking ground** sample return contracts are fixed
* Breaking ground rover arm experiments are doable
* Asteroid surface samples work again #458
* Gravity ring no longer disappears with Community Category Kit

The list of fixes is very long, I suggest to check out the issues page on GitHub.

## RemoteTech

We dropped support for **RemoteTech**. There are a few issues with it and unfortunately noone willing to look into them. Until that changes, we no longer recommend using it, and Kerbalism will display a warning message to tell the user about it.

## Other mods

Some effort went into supporting the following mods, by configuration or code changes:

* Sounding Rockets
* Universal Storage 2 fuel cells 
* Unkerballed start tech tree
* ReStock+ (new probe core, now it has storage)
* Kerbal Atomics engines now emit radiation
* SSTU solar panels (requires Version 0.11.49.161 and above)
* Tarsier Space Technology #486
* CommNet Constellation #439