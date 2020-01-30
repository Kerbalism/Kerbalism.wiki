We have too many specialized partmodules for processes, life support, resources and habitat. Things that are either vessel-wide or tightly interdependant. 
From a player POV, this lead to : 
- Per part micromanagement of vessel wide systems 
- General quirkiness
- Lack of efficient information, planning and control tools 
It's mostly fine for early game but as you begin to make large/modular crafts or try to take advantage of ISRU / resource chains, the current tools simply don't work well enough.
For example, it's impossible to make a solar powered manned base that does ISRU. 
At high timwarp rates, you WILL run out of EC at some point and have your crew killed, no matter how much you try to configure things with automation.

From the coding POV, a huge portion of the codebase being dedicated to interfacing everything together. 
KSP partmodules are really not great when you need things to be interdependent, not to mention the whole "not available while unloaded" issue.

Some of the most problematic issues IMO :
- Processes can't be prioritized (ex : solar vs fuel cells)
- No way to manage resource priorities/availability (ex : can't isolate EC for ECLSS and high demanding ISRU)
- Process capacities can't be tweaked (both from an editor and in-flight perspective)
- Per part micromanagement of resources, processes, dump specs and reliability
- Forced vessel wide habitat, leading to all sort of limitations (docking, radiation shelters, airlocks...)
- General atmosphere/pressurization quirkiness

**KsmConfigurablePart PartModule concept:**
- A single "KsmPartConfig" PartModule replace the following modules : Habitat, GravityRing, Comfort, ProcessController, Configure (and possibly reliability)
- Used to config-define the part surface/volume and which processes/resources can be configured on the part
- Processes and resource tanks can be added as technical volume, substracting from habitat volume
- Parts configs can define a minimum/maximum technical volume, as a proportion of total volume
- Additionally, configs can define a maximum amount of different processes and tanks in the part
- Processes and tanks types can be assigned to "categories" in configs (ex : ECLSS, fuel cells, converters...)
- Configs can allow/ban specific categories, or specific types in the part
- Configs can force specific processes/tanks to be on the part
- Processes and tanks volume can be adjusted in the editor
- Processes and tanks availability can be conditioned to specific transforms being enabled on the part, meaning availability can be tied to stock part variants or a mesh switcher (B9PS...)
- Processes can reference a ModuleAnimationGroup that will be used for deploy/loop animations
Things that need some thinking :
- Configs can define the part habitat volume as "pressurizable" or not
- Comforts are defined per part ?
- Reliability handling ?

**Processes and resource tanks definitions :**
- Definitions for a minimum volume, a "base" mass/cost/capacity for that minimal volume and a "per m3" mass/cost/capacity 
- Technology node requirements
- For tanks, capacity is automatically derived from the resource density
- For processes, capacity is a multiplier for the input/output rates

**Rules overhaul :**
- Define a KerbalValue, a [0, x] scalar
- Max value can have per kerbal random variance and/or be affected by the Kerbal level / traits
- Every KerbalValue is assigned to every kerbal.
- They can have always active degeneration and regeneration rates
- Define effect(s) when the KerbalValue go below various thresholds (dies, breakdown, tourist...)
- A KerbalValue define two virtual resources : value_remove and value_add that can be used as output in processes
- They can be persistent (lifetime)
- Health : 
  - Passively regenerate
  - Removed by hunger, thirst, oxygen deprivation, co2 poisoning, loss of pressure, low/high temperatures, high level radiation
  - Added by sick bay
- Cancer :
  - Removed by square rooted radiation
  - Lifetime value, can't be regenerated
- Stress :
  - Passively degenerate
  - Added by comfort processes (gravity, comms, treadmills, tvs...)

**Vessel section system :**
- A collection of parts having a KsmPartConfig module
- All processes and resources on every KsmConfigurablePart in the section are aggregated, both from a UI and code standpoint
- Sections can be created in flight, and parts reassigned between sections
- Each section is managed in a section UI where you can :
- All processes on the section are controlled from a single "section controller" UI where you can :
  - Lock/unlock resources flow from / to other sections
  - Enable/disable dump valves for every resources
  - Tweak processes max output as a % of their capacity
  - Change processes priority
  - Visualize resource levels and rate of change, globally and for each process
- How to actually handle resources :
  - We can't completely abstract them if we want them to be available for non-kerbalism modules
  - The better option is probably have them all on a single "section controller" part (would allow to use stock flow handling)
  - Then manage mass distribution manually through IPartMassModifier on every KsmConfigurablePart

**Vessel habitat system :**
- A collection of parts having a KsmPartConfig module
- Independent from sections
- Have to be adjacent ? Do we go full CLS, with attachment node restrictions ?
- After the resource update, for each KerbalValue, distribute evenly value_remove and value_add on each Kerbal
- Habitats can be merged (hatch opened) if they have the same pressure (but they can have different composition)
- This allow the creation of hatches / airlocks
- You depressurize / pressurize an habitat by selecting a different atmosphere definition
- Would have 3 atmosphere definitions :
  - Pressurized : 1 atm target pressure, composition target : 22% O2, filler : N2
  - EVA suit : 0.6 atm pressure, 100% O2, volume derived from kerbal count

**Habitat definition :**
- Atmosphere definition
  - Define how the hardcoded atmosphere process in Habitat will behave
  - Define an "unwanted" resource with "poisonous" threshold: CO2@0.005
  - Define a "filler" resource : N2 or O2
  - Define an optional "composition target" resource, ex : O2@0.22
  - Define a target pressure
  - Define a leak rate per surface area at target pressure
  - Request O2/N2/CO2 inputs/outputs to match the target pressure and composition
  - Current pressure is derived from O+N+CO2 amounts and habitat volume
  - Define KerbalValue add/remove virtual resources outputs depending on O/N/CO2 amounts
  - Not sure how doable that is codewise :
    - High timewarp rates might make this whole thing quite unreliable every time a requested input/output is not available, since that will lead
    to huge amount changes immediately.
    - Maybe a solution is to :
      1. Request O2/CO2 inputs/outputs to match both composition and pressure, but request more N2, enough to match pressure target if the O2/CO2 request fails
      2. At the post resource sim update, add only the needed N2 to match pressure target, store the unconsumed N2 in a variable
      3. At next update, produce back the unconsumed N2
- Habitat processes definition :
  - habitat expose some process usable modifiers : kerbal count, pressure, poisoning, volume per capita, 
  - normal resources as inputs/outputs(food, water, waste...) and value_remove/value_add as outputs (hunger, thirst, etc), scaled by a kerbal count modifier
- Other :
  - Storage capacity for KerbalValues value_remove and value_add virtual resources
- EVA / unpressurized habitat handling : 
  - IsPressureSuit = true/false : enable/disable pressurization/depressurization requirement for EVA / merging
  - UseKerbalVolume = true/false : use the kerbal volume * number of kerbals instead of the habitat volume
- Atmospheric flight handling ?
  - Just disable the whole atmosphere process, have the composition target always fulfilled, and make the amounts adjusted to match the current atmospheric pressure ?

Note : adding temperature / humidity and their relation to pressure into the mix is out of question.
That would simply simply not work with the timestep duration variability we have to deal with due to timewarp.