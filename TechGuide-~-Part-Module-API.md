# Part Module API

This page is for modders who wish to make their part modules compatible with Kerbalism.

The goal is to add Kerbalism compatibility without adding a dependency to Kerablism itself. So a mod will be able to run without Kerbalism installed, but will also work properly when it is there.


## Consuming resources at a fixed rate

In many cases, it is not necessary to write any code to make mods Kerbalism aware, a lot of it can be done with configuration files. For instance, consuming resources at a constant rate, or at a rate depending on an [environment condition Kerbalism knows about](TechGuide-~-Profile), can be done by writing a ModuleManager config file that adds a [ProcessController](TechGuide-~-PartModules-~-ProcessController) part module to the part.

## Producing resources

Part modules that generate resources will possibly inhibit time warping at high speeds - unless the resource is generated using the kerbalism resource system. The reason is that KSP handles resources poorly at high time warp, and with a little bit of bad luck this could quickly result in unexpected (and unwarranted) death of kerbals. This is why we implemented a separate resource system that works for time warp - and, most importantly, works on unloaded vessels, too.

## consuming resources at dynamic rates

If you need to be dynamic with resource consumption, like using resources at rates that depend on a setting in your part module, you will need to write a bit of code.

## Planner support

Kerbalism comes with a planner that displays estimated resource consumption and production rates. For that to work, it will look at all part modules on the vessel in the editor and sum up all resource production and consumption rates.

If you add the following function, the Kerbalism planner will call it via reflection every time it updates the planner window. Expect to be called a few times every time the vessel changes in the editor, or after `GameEvents.onEditorShipModified` was triggered.

Add this method to your part module:

```
public string PlannerUpdate(List<KeyValuePair<string, double>> resources,
      CelestialBody body, Dictionary<string, double> environment)
{
    if (running) {
        // consume EC while running
        resources.Add(new KeyValuePair<string, double>("ElectricCharge", -0.5));
    }
    return "UHF transponder";
}
```

`List<KeyValuePair<string, double>> resources` will be empty, your module should add every resource consumed or produced. Entries in the list are pairs of internal resource names and a flow rate in unts per second. Production rates are postivie, consumption rates are negative (f.i. `resources.Add(new KeyValuePair<string, double>("ElectricCharge", -0.1));`)

`CelestialBody body` will be the body currently selected in the planner

`Dictionary<string, double> environment` is a key-value pair, filled with environment variables that are estimated based on the currently selected situation. Currently, we have:
* altitude: 0 if landed
* orbital_period: duration of a full circular equitorial orbit at the given altitude. If altitude is 0, this will be the body rotation period.
* shadow_period: duration of orbital_period that will be spent on the night side
* shadow_time: proportion of orbit that is in shadow
* albedo_flux: solar flux reflected from the body
* solar_flux: flux received from the sun (considering atmospheric absorption)
* sun_dist: distance from the sun
* temperature: vessel temperature
* total_flux: total flux at vessel position
* sunlight: 1 when in sunlight, 0 when in shadow

`return` a short string that indicates what the resource is used for. Something like "comms" or "terraformer", will appear in the planner tooltip when you hover the mouse over the resource.

## Background simulation

While your vessel is unloaded, Kerbalism will continue to simulate all processes that are happening on that vessel. However, since unloaded vessels are treated very differently by KSP (namely: not at all), most of what you normally could access from within a part module won't be available at runtime. This starts with the part module itself.

During background simulation, Kebalism will call a static function on part modules of unloaded vessels.

The method must have exactly this signature:

```
public static void BackgroundUpdate(Vessel vessel,
    ProtoPartSnapshot proto_part, ProtoPartModuleSnapshot proto_module,
    PartModule part_module, Part part, double elapsed_s)
{
    // replicate part module behavior here
}
```

`vessel` will always be unloaded.

`proto_part` and `proto_module` are _proto snapshots_ of your part and your part module. Proto snapshots contain the persisted state, which means all variables that are declared with `[KSPField(isPersistant = true)]`. You can read and write those values using `Proto.GetBool` and `Proto.Set` methods from the helper class (see below).

`part_module` and `part` are _prototypes_ of your part and your part module. You can read all values that are declared with `[KSPField]` - and _only those_, not the persisted values (see above). Other members will not be initialized as your part module will not have gone through a full life cycle. The prototype _part_ has gone through an `Awake()` and an `OnLoad()` call during the LOADING game phase, and you can reference non-KSPField values IF you initialized them at that time. However, all values are from the LOADING scene and may have no bearing on the current scene/environment/settings.

`elapsed_s` is the number of game-time seconds that passed since the last time the vessel was updated. Kerbalism will update only one unloaded vessel per update, so depending on the amount of vessels and especially the current time warp speed, this can be a very long time. You have to expect to be called only once every couple of days of game-time.

During background update, the stock resource interface for that vessel does not exist because the vessel will remain unloaded. To manipulate resources on the vessel, you absolutely must use the Kerbalism interface to do so. There is a helper class implementation available that contains the code needed to access the Kerbalism API without introducing a dependency, you can [get the latest version from here](https://github.com/Kerbalism/KerbalismContracts/blob/master/src/KerbalismContracts/Modules/KerbalismUtils.cs).

Example implementation using KerbalismUtils:

```
public static void BackgroundUpdate(Vessel vessel,
  ProtoPartSnapshot proto_part, ProtoPartModuleSnapshot proto_module,
  PartModule pm, Part p, double elapsed_s)
{
  MyModuleType module = pm as MyModuleType;
  bool running = Proto.GetBool(proto_module, "running", false);
  if (running) {
    double rate = new KerbalismResourceBroker()
      .Consume("ElectricCharge", 0.1)
//    .Produce("ElectricCharge", 0.1)
      .Execute(vessel, "UHF transmitter", elapsed_s);

    // rate will be < 1 if the process did not have enough
    // input resources to run for the entire duration.
    // set running to false if that happens.
    if (rate < 0.99) Proto.Set(proto_module, "running", false);
  }
}
```

## Example

The following example works with and without Kerbalism. It uses `KerbalismUtils.cs` from above:

```
using System;
using System.Collections.Generic;
using UnityEngine;

namespace Kerbalism.Contracts
{
	public class KerbalismContractEquipment: PartModule, IResourceConsumer
	{
		[KSPField] public string id;                    // id of associated experiment definition
		[KSPField] public string title = string.Empty;  // PAW compatible name
		[KSPField] public double data_rate;             // min. data_rate to operate

		[KSPField] public string resourceName = "ElectricCharge";
		[KSPField] public double resourceRate;

		[KSPField(isPersistant = true)] public bool running = false;

		private KerbalismResourceHandler resourceHandler;

		public override void OnLoad(ConfigNode node)
		{
			if (resourceHandler == null)
				resourceHandler = new KerbalismResourceHandler(this, title);
			
			resourceHandler.AddInputResource(resourceName, resourceRate);

			if (running)
				EquipmentStateTracker.Update(vessel, id, true);
		}

		public virtual void Update()
		{
			Events["ToggleEvent"].guiName = title + ": " + (running ? "running" : "disabled");
		}

		public override void OnAwake()
		{
			if (resourceHandler == null)
				resourceHandler = new KerbalismResourceHandler(this, title);

			resourceHandler.OnAwake();
		}

		public void FixedUpdate()
		{
			if (HighLogic.LoadedSceneIsFlight)
			{
				if (running)
				{
					string status = string.Empty;
					var result = resourceHandler.FixedUpdate(ref status);
				}
			}
		}

		/// <summary>
		/// This will be called by Kerbalism in flight while the vessel is unloaded. The Method must have exactly this name, must be static and must accept these parameters.
		/// </summary>
		public static void BackgroundUpdate(Vessel vessel, ProtoPartSnapshot proto_part, ProtoPartModuleSnapshot proto_module, PartModule pm, Part p, double elapsed_s)
		{
			KerbalismContractEquipment module = pm as KerbalismContractEquipment;

			bool running = Proto.GetBool(proto_module, "running", false);
			if (running)
			{
				double rate = new KerbalismResourceBroker()
					.Consume(module.resourceName, module.resourceRate)
					.Execute(vessel, module.title, elapsed_s);

				// rate will be < 1 if the process did not have enough input resources to run for the entire duration
        if(rate < 0.99) Proto.Set(proto_module, "running", false);
			}
		}

		/// <summary>
		/// This will be called by Kerbalism in the editor (VAB/SPH), possibly several times after a change to the vessel.
    /// </summary>
		public string PlannerUpdate(List<KeyValuePair<string, double>> resources, CelestialBody body, Dictionary<string, double> environment)
		{
			if (running)
			{
				// consume the resource if running
				resources.Add(new KeyValuePair<string, double>(resourceName, -resourceRate));
			}
			return title;
		}
    
		[KSPEvent(guiActiveUnfocused = true, guiActive = true, guiActiveEditor = true, guiName = "_", active = true, groupName = "Equipment", groupDisplayName = "Equipment")]
		public void ToggleEvent()
		{
			running = !running;

			// refresh VAB/SPH ui
			if (HighLogic.LoadedSceneIsEditor) GameEvents.onEditorShipModified.Fire(EditorLogic.fetch.ship);
		}

		public List<PartResourceDefinition> GetConsumedResources()
		{
			return resourceHandler.GetConsumedResources();
		}
	}
}
```
