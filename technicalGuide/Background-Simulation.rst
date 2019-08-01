.. _background_sim:

Background Simulation
=====================

Resources
---------

Kerbalism use it's own resource processing system to overcome the limitations of the stock system.
This allow constitent simulation of complex resource chains no matter if the vessel is loaded or not and no matter what the timewarp speed is.

For it to work correctly, this require explicit code support for all stock and other mods modules.
Using unsupported or partially supported resource producers/consumers in your game can have the following consequences :
- Producers and consumers of resources will not be simulated in the background.
- Consumers of resources may not work correctly if they use the stock post-facto simulation.
- Producers of resources will prevent loaded vessels from timewarping faster than 1000x. 

This last limitation can be disabled ("EnforceCoherency" in settings.cfg), not recommended unless you are sure that the unsupported producer is using a non-critical resource for the life support resource chain.

Here is the list of supported partmodules :

| PartModule                                           | From                             | Support | Back. sim. | 1000x warp limit | Kerbalism replacement module / remarks                                          |
|------------------------------------------------------|----------------------------------|---------|------------|------------------|---------------------------------------------------------------------------------|
| ModuleCommand                                        | Stock                            | Full    | Yes        | No               |                                                                                 |
| ModuleGenerator                                      | Stock                            | Partial | Yes        | Yes              | Replacement : Process / ProcessController                                       |
| ModuleResourceConverter                              | Stock                            | Partial | Yes        | Yes              | Replacement : Process / ProcessController                                       |
| ModuleResourceHarvester                              | Stock                            | Partial | Yes        | Yes              | Replacement : Harvester                                                         |
| ModuleAsteroidDrill                                  | Stock                            | Partial | Yes        | Yes              | No replacement                                                                  |
| ModuleScienceConverter                               | Stock                            | Full    | Partial    | No               | Replacement : Laboratory                                                        |
| ModuleLight                                          | Stock                            | Full    | Yes        | No               |                                                                                 |
| ModuleColoredLensLight, ModuleMultiPointSurfaceLight | Surface Mounted Lights           | Full    | Yes        | No               |                                                                                 |
| SCANsat, ModuleSCANresourceScanner                   | ScanSat                          | Full    | Yes        | No               |                                                                                 |
| FissionGenerator,  ModuleRadioisotopeGenerator       | Near Future Electrical / Atomics | Partial | Yes*       | Yes              | Background sim ignores the reactor temperature                                  |
| ModuleCryoTank                                       | Cryogenic Engines / Cryo Tanks   | Full    | Yes        | No               | Resource boiloff in the background                                              |
| ModuleKPBSConverter                                  | Planetary Base Systems           | Partial | Yes        | Yes              |                                                                                 |
| FNGenerator                                          | KSPIE                            | Partial | Yes        | Yes              | Basic support for EC background production, 1000x warp limit for loaded vessels |
| ModuleDeployableSolarPanel                           | Stock                            | Full    | Yes        | No               | Add a SolarPanelFixer module to the part for support                            |
| ModuleCurvedSolarPanel                               | Near Future Solar                | Full    | Yes        | No               | Add a SolarPanelFixer module to the part for support                            |
| SSTUSolarPanelStatic                                 | SSTU                             | Full    | Yes        | No               | Add a SolarPanelFixer module to the part for support                            |
| SSTUSolarPanelDeployable, SSTUModularPart            | SSTU                             | Full    | Yes        | No               | Add a SolarPanelFixer module to the part for support                            |
| KopernicusSolarPanel                                 | Kopernicus                       | No      | -          | -                | Incompatible, Kopernicus support provided by SolarPanelFixer                    |
| ModuleROSolarPanel                                   | Realism Overhaul                 | No      | -          | -                | Incompatible, timeEfficCurve support provided by SolarPanelFixer                |

----------

Solar panels
------------


We have a "patcher module", SolarPanelFixer that override the simulation of EC generation for all supported solar panels (stock, NFS, SSTU...). 
Solar panels on unloaded vessels will be considered in the same orientation as the last time they were loaded to simulate a sun-relative attitude keeping behavior.
This module also support Kopernicus-modified systems with multi-star tracking and selection.

----------

Algorithm details
-----------------
Dependency information is preserved in *recipes*, all the recipes are executed using an iterative algorithm that is order-less, works at arbitrary time steps and is not limited by storage capacity.
