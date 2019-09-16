
# Kerbalism 3.1

**Kopernicus support, radiation overhaul, improved reliability and more!**

[![New in Kerbalism 3.1](common_img/news/new_in_31.png)](https://www.youtube.com/watch?v=RenfJb_T8DU)


## Solar panels and multiple suns

The simulation of the solar panels finally got the overhaul it deserved. Gone are the days of unpredictable electricity blackouts during **time warp** that killed half your crew. While unloaded, all solar panels will now assumed to be oriented at a constant angle to the sun, which means that you finally can time warp probes with fixed solar panels - without suddenly running out of electricity half a year later.

With this new implementation, Kerbalism finally supports **Kopernicus** star systems with **multiple suns**, as well as a wide variety of different solar panels - including the ones provided by SSTU. The new system even supports features that are crucial to RealismOverhaul (RO), like decaying panel efficiency over time!


## Radiation

The radiation model in Kerbalism was improved by a lot: **radiation belts** now can be **tilted** and no longer are fixed to bealigned with the planetary axis, there are **solar cycles** of activity that will affect frequency and intensity of coronal mass ejections, and celestial bodies can emit gamma radiation. In the case of the sun, the radiation levels will also be affected by the current solar activity.

Radiation now also plays into **reliability**: some components are very sensitive and can fail sooner than expected if they're exposed to high radiation for too long.

Kerbalism now looks closely at your vessel and **where you place radioactive parts**. If you build vessels with nuclear engines or reactors, make sure to put those components at the maximum possible distance from your habitats to minimize the amount of radiation to your crew. Also watch out on EVA missions: getting too close to a NERV engine will inflict considerable radiation on your kerbal!

There is more: during a coronal mass ejection (CME) event, you now can try to hide the crew from the sun by putting the bulk of your vessel between the sun and the habitat. Kerbalism uses raytracing to determine which parts are between your habitats and the sun. This means that you can now use the body of your vessel as a passive shield against the ionized radiation from the sun. The bigger the parts, the greater the effect - but there is a caveat: because of the [bremsstrahlung effect](https://en.wikipedia.org/wiki/Bremsstrahlung), the parts that absorbe the ionized radiation will emit gamma radiation. The only way to protect your crew from gamma radiation is by keeping your distance from it. Keep that in mind when building your interplanetary ships!

Speaking of radiation shielding: Kerbalism now uses a high tech and light layered alloy composite as shielding material. It provides the same shielding effect while being three times lighter.


## Reliability

reliability UI, engine ignition limit + burn limit
engines can fail on or shortly after launch, always build with a LES!

* Broken antennas / data transmitters will no longer transmit data 
* engine failures depending on ignitions and burn duration
* radiation damage to solar panels, transmitters and reaction wheels


## Misc

* Warn users about incompatible mods or missing CommunityResourcePack
* Implemented resource rate per consumer/producer information tooltip in the Supply section of the vessel telemetry panel
* When transmitting data, prioritize the file with the highest value
* Science summary UI in telemetry
* Show experiment result description in finished message and file manager tooltip #488
* Tweakable hard drive capacity

## Bugfixes

* Breaking ground contracts, rovers
* Asteroid surface sample #458
* gravity ring disappearing with Community Category Kit 


## Other mods

* Kopernicus multi-star support
* Sounding Rockets
* Presisted rotation and background simulation
* Universal Storage 2 fuel cells 
* Unkerballed start tech tree
* ReStock+ adds a new probe core, now it has storage
* Kerbal Atomics engines now emit radiation
* SSTU solar panels (Version 0.11.49.161 and above)
* Tarsier Space Technology #486
* CommNet Constellation #439