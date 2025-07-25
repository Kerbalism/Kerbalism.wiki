The settings for Kerbalism are stored in the GameData/KerbalismConfig folder and are in the Settings.cfg file.

These settings can be used to select a profile, enable/disable features, fine-tune the environment etc, and customize the UI.

| SETTING                          | DESCRIPTION                                                                                             | DEFAULT |
|----------------------------------|---------------------------------------------------------------------------------------------------------|---------|
| Profile                          | name of profile to use, if any                                                                          | blank   |
| Reliability                      | enable/disable component malfunctions and critical failures                                             | false   |
| Deploy                           | enable/disable the addition of EC cost to ExtendRetract modules                                         | false   |
| Science                          | enable/disable science data storage, transmission and analysis                                          | false   |
| SpaceWeather                     | enable/disable coronal mass ejections                                                                   | false   |
| Automation                       | enable/disable controlling vessel components using scripts                                              | false   |
| LifeSupportAtmoLoss              | amount of pod atmosphere lost on EVA                                                                    | 50      |
| LifeSupportSurvivalTemperature   | centre of survivable temperature range, in Kelvin                                                       | 295     |
| LifeSupportSurvivalRange         | survivable range is this many degrees + or -                                                            | 5       |
| ComfortLivingSpace               | Ideal living space per-capita in m^3                                                                    | 20.0    |
| ComfortFirmGround                | firm-ground comfort factor                                                                              | 0.4     |
| ComfortExercise                  | exercise comfort factor                                                                                 | 0.2     |
| ComfortNotAlone                  | not-alone comfort factor                                                                                | 0.1     |
| ComfortCallHome                  | call-home comfort factor                                                                                | 0.1     |
| ComfortPanorama                  | panorama comfort factor                                                                                 | 0.1     |
| ComfortPlants                    | Comfort from having some plants to tend to                                                              | 0.1     |
| PressureFactor                   | pressurized modifier value for vessels below the threshold                                              | 10.0    |
| PressureThreshold                | level of atmosphere resource that determine pressurized modifier status                                 | 0.9     |
| PoisoningFactor                  | poisoning modifier value for vessels below threshold                                                    | 0.0     |
| PoisoningThreshold               | level of waste atmosphere resource that determine poisoning modifier status                             | 0.02    |
| ShieldingEfficiency              | proportion of radiation blocked by shielding (at max amount)                                            | 0.9     |
| ShieldingEfficiencyEasyMult      | How much is shielding efficient multiplied by at "Easy" difficulty                                      | 1.1     |
| ShieldingEfficiencyModerateMult  | How much is shielding efficient multiplied by at "Moderate" difficulty                                  | 0.9     |
| ShieldingEfficiencyHardMult      | How much is shielding efficient multiplied by at "Hard" difficulty                                      | 0.8     |
| StormRadiation                   | radiation during a solar storm, in rad/h                                                                | 5.0     |
| ExternRadiation                  | radiation outside the heliopause, in rad/h                                                              | 0.04    |
| StormEjectionSpeed               | CME speed in light speed %                                                                              | 0.33    |
| StormFrequency                   | Modifier for the frequency of solar storms. Higher numbers = more storms                                | 0.4     |
| StormDurationHours               | Average duration of a sun storm in hours (1-200)                                                        | 2       |
| AsteroidSampleMassPerMB          | mass (in t) per MB (baseValue * dataScale) of asteroid sample. 0.00002 => 34 Kg in stock                | 0.00002 |
| QualityScale                     | scale applied to MTBF for high-quality components                                                       | 4.0     |
| EnforceCoherency                 | detect and avoid issues at high timewarp in external modules                                            | true    |
| HeadLampsCost                    | EC/s cost if Eva headlamps are on                                                                       | 0.002   |
| KerbalDeathReputationPenalty     | Reputation penalty when Kerbals die                                                                     | 100.0   |
| KerbalBreakdownReputationPenalty | Reputation removed when Kerbals loose their marbles in space                                            | 30.0    |
| LowQualityRendering              | use less particles to render the magnetic fields                                                        | false   |
| UnlinkedControl                  | available control for unlinked vessels: 'none', 'limited' or 'full'                                     | none    |
| UseSamplingSunFactor             | estimates what proportion of the orbit is in sunlight                                                   | false   |
| UseResourcePriority              | whether kerbalism processes should respect flow priority set on parts                                   | false   |
| DataRateMinimumBitsPerSecond     | as long as there is a control connection, the science data rate will never go below this.               | 1.0     |
| DataRateSurfaceExperiment        | transmission rate for surface experiments (Serenity DLC)                                                | 0.3     |
| TransmitterActiveEcFactor        | how much of the configured EC rate is used while transmitter is active                                  | 1.5     |
| TransmitterPassiveEcFactor       | how much of the configured EC rate is used while transmitter is passive                                 | 0.04    |
| TransmitterActiveEcFactorRT      | RemoteTech, how much of the configured EC rate is used while transmitter is active, (transmitting)      | 1.0     |
| TransmitterPassiveEcFactorRT     | RemoteTech, how much of the configured EC rate is used while transmitter is passive, (idle)             | 1.0     |
| DampingExponentOverride          | Kerbalism will calculate a damping exponent to achieve good data communication rates (see log file,     | 0.0     |
|                                  | search for DataRateDampingExponent). If the calculated value is not good for you, you can set your own. |         |
| LaboratoryCrewLevelBonus         | factor for laboratory rate speed gain per crew level above minimum                                      | 0.2     |
| MaxLaborartoryBonus              | max bonus to be gained by having skilled crew on a laboratory                                           | 2.0     |
| HarvesterCrewLevelBonus          | factor for harvester speed gain per engineer level above minimum                                        | 0.1     |
| MaxHarvesterBonus                | max bonus to be gained by having skilled engineers on a mining rig                                      | 2.0     |
| ScienceDialog                    | keep the stock science results dialog around                                                            | true    |
| UIScale                          | scale UI elements by this factor, relative to KSP scaling settings                                      | 1.0     |
| UIPanelWidthScale                | scale UI Panel Width by this factor, relative to KSP scaling settings                                   | 1.0     |
| RadiationInSievert               | If true, will display radiation in sieverts instead of rads                                             | false   |
| UseSIUnits                       | If true, uses stock KSP SI units for various UI elements                                                | false   |
| CheckForCRP                      | Setting to false will supress a check for Community Resource Pack, which is required for life support   | true    |
| VolumeAndSurfaceLogging          | enables extra debug logging for calculating the volume and surface of parts, for life support           | false   |