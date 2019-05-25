# Kerbalism 3.0: For Science!

These are some notes / thoughts about game balancing. Feel free to comment/edit.

[Tips + Tricks for new players](https://github.com/SirMortimer/Kerbalism/wiki/New-to-Kerbalism-3%3F-Tips---Tricks)

## Storage Capacity

In the beginning of the game, storage capacity should be just enough to do the first 1-2 experiments without transmitting, we want to avoid the first-impression of "ohmygod this is too much of a grind". The first Mk-1 pod on the launch pad should be able to hold a crew report and a EVA report, but not much more.

Capacity is supposed to be an issue throughout the game. As the game progresses, experiments will yield more scientific value, but also more data, and hard drive sizes have to grow accordingly. After the first flea jump it should no longer be possible to do more than one or two of the latest available experiments without having to transmit results.

## Communication Data Rates

Communication data rates should be somewhere in the ball park of reality. It's difficult to specify realistic data rates in bytes per second for very early flights, because back then they didn't measure in bytes. We'll use some this-feels-about-right values for early tree stuff.

**Early tech tree, DSN Level 1**:

* Communotron-8 LKO: 1-2kB/s, Mun: n/a
* Communotron-16/16S LKO 2-3kB/s, Mun: max. 3B/s, Minmus: n/a
* HG-5: LKO 5-10kB/s, Mun: 3-6kB/s, Minmus: Max. 3B/s

**Early tech tree, DSN Level 2**:

* Communotron-8 LKO: 1-2kB/s, Mun: max. 1kB/s, Minmus: max. 1B/s
* Communotron-16/16S LKO 2-3kB/s, Mun: max. 2kB/s, Minmus: max. 5B/s
* HG-5: LKO 5-10kB/s, Mun: 4-8kB/s, Minmus: 3-6kB/s

**Deep space** rates should be in the ballpark of current data rates to existing missions.
The best stock non-relay antenna (Communotron 88-88) and DSN Level 3:

* Duna: data rates from 500kb/s (62kB/s) to 4Mb/s (500kB/s)
* Jool: 38kb/s (4,75kB/s)
* Eeloo: 2000 b/s (250B/s)


**Reference**:

_Mars_: At its maximum distance from Earth of about 250 million miles, the orbiter sends data at a rate of at least 500 kilobits per second. At closer ranges, the signal strength is greater, making higher data rates possible. For several months when Mars Reconnaissance Orbiter is at its closest range of about 60 million miles, the orbiter sends data to Earth at 3 to 4 megabits per second. (https://mars.nasa.gov/mro/mission/communications/commxband)

_New Horizons_: During the Jupiter flyby in February 2007, New Horizons sent data home at about 38 kilobits per second (kbps). The average downlink rate after New Horizons passed Pluto (and sent the bulk of its encounter data back to Earth) was approximately 2,000 bits per second, a rate the spacecraft achieved by downlinking with both of its transmitters through NASA's largest antennas. Even then, it took until late 2016 to bring down all the encounter data stored on the spacecraft's recorders (http://pluto.jhuapl.edu/Mission/Spacecraft/Data-Collection.php)

## SCANsat

**First Scans**

The first probe core (Okto) with all the upgrades available in the tech tree at that point should be able to do a low-resolution altimetry scan of **Kerbin** with 2 or 3 Communotron-16 antennae. One antenna alone shouldn't be enough. Also, when in a 200-300km polar orbit for the scan, the probe is expected to loose comms at some points (poles, oceans), but will continue to scan. Storage capacity of the probe is supposed to be just enough to buffer some, but not all data during such a period. It's OK (and expected!) that there will be holes in the map after the first pass over a out-of-comms region.

Scanning Mun with Communotrons (at DSN level 1) should be next to impossible. You're supposed to bring a better antenna, one HG-5 should be OK. Scanning the far side of mun with early tech should require multiple passes, because you don't have comms there and the drive just can't hold all the data from one pass.

**Later in the game**

New Horizons downloaded image data for about a year, and this was just from one Pluto fly by. They don't have a full map. Scanning Eeloo should take years, even low resolution scans.
