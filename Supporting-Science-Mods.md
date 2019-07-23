Making a science mod work with Kerbalism needs a bit of configuration, because there are some numbers that you'll have to come up with. Like how much EC a sensor uses, how much data it generates, how long its going to take, the stuff that stock science doesn't have. It's not too hard, but it's a bit of work to do.

## Supported mods

The configuration files for supported mods are in `GameData/KerbalismConfig/System/ScienceRework/ModSupport`. 

Currently, these mods are supported (in no particular order):
* CommunityTechTree
* ProbesBeforeCrew
* UnkerballedStart
* SCANSat
* SSPX
* SoundingRockets
* UniversalStorage2
* DMagicOrbitalScience
* NearFutureTech
* RestockPlus
* SampleReturnCapsule
* StationScience

## Adding a new mod

If you would like to add support for another mod to Kerbalism, or maybe want to add Kerbalism configurations to your own mod, I suggest you copy one of the files in `GameData/KerbalismConfig/System/ScienceRework/ModSupport` and start from there. `StationScience.cfg` looks like it's a good start. Please try to follow the configuration principle in those files, they're there for a reason.

Near the top of the file, define the desired behaviour of the individual experiments like this:

```
@KERBALISM_EXPERIMENT_VALUES:NEEDS[YourMod,FeatureScience]
{
        YourMod
        {
                yourExperiment
                {
                        ECCost = 3 // ec per second
                        size = 0.5 // size in Mb
                        value = 40 // science value
                        duration = 3888000 // duration in seconds, this is 180 days
                        requirements = Body:Kerbin,Microgravity // additional requirements, see docs
                }
                yourReturnSample
                {
                        ECCost = 3 // ec per second
                        size = 0.5 // size in slots
                        value = 40 // science value
                        duration = 3888000 // duration in seconds, this is 180 days
                        requirements = Body:Kerbin,Microgravity // additional requirements, see docs
                        SampleMass = 4 // mass in Kg
                }
        }
}
```

`KERBALISM_EXPERIMENT_VALUES` is only there to hold values that define attributes like scientific value, EC costs etc. for the individual experiments. They are not used at runtime, it's just helping with configuration to keep everything nicely in one place. If you don't do this you'll end up pulling your hair because it gets confusing very fast (been there, done that). Also, this makes it very easy to tweak any number (science points, duration, EC usage etc.) at a later time without having to look through the entire file.

In the next step, those values need to be applied in two different places, with two slightly different semantics (which is what can make this so confusing): first, it needs to be applied to the `EXPERIMENT_DEFINITION` (that's what defines the experiment to KSP), and it needs to be applied to the parts the experiments run on. Kerbalism replaces the stock `ModuleScienceExperiment` part modules with its own `Experiment`.

```
// ============================================================================
// Replace existing experiments with our own
// ============================================================================
@PART[*]:HAS[@MODULE:HAS[#experimentID[yourExperimentID]]]:NEEDS[YourMod,FeatureScience]
{
        !MODULE:HAS[#experimentID[yourExperimentID]]  {}
        MODULE
        {
                name = Experiment
                experiment_id = yourExperimentID
                ec_rate = #$@KERBALISM_EXPERIMENT_VALUES/yourMod/yourExperiment/ECCost$
                requires = #$@KERBALISM_EXPERIMENT_VALUES/yourMod/yourExperiment/requirements$
                data_rate = #$@KERBALISM_EXPERIMENT_VALUES/yourMod/yourExperiment/size$
                @data_rate /= #$@KERBALISM_EXPERIMENT_VALUES/yourMod/yourExperiment/duration$
        }
}

@PART[*]:HAS[@MODULE:HAS[#experimentID[yourReturnSampleID]]]:NEEDS[YourMod,FeatureScience]
{
        !MODULE:HAS[#experimentID[yourReturnSampleID]]  {}
        MODULE
        {
                name = Experiment
                experiment_id = yourReturnSampleID
                ec_rate = #$@KERBALISM_EXPERIMENT_VALUES/yourMod/yourReturnSample/ECCost$
                requires = #$@KERBALISM_EXPERIMENT_VALUES/yourMod/yourReturnSample/requirements$
                data_rate = #$@KERBALISM_EXPERIMENT_VALUES/yourMod/yourReturnSample/size$
                @data_rate /= #$@KERBALISM_EXPERIMENT_VALUES/yourMod/yourReturnSample/duration$
                sample_mass = #$@KERBALISM_EXPERIMENT_VALUES/yourMod/yourReturnSample/SampleMass$
                sample_reservoir = #$sample_mass$
        }
}

@EXPERIMENT_DEFINITION:HAS[#id[yourExperimentID]]:NEEDS[YourMod,FeatureScience]
{
        @baseValue = #$@KERBALISM_EXPERIMENT_VALUES/yourMod/yourExperiment/value$
        @dataScale = #$@KERBALISM_EXPERIMENT_VALUES/yourMod/yourExperiment/size$
        @dataScale /= #$baseValue$
}

@EXPERIMENT_DEFINITION:HAS[#id[yourReturnSample]]:NEEDS[YourMod,FeatureScience]
{
        @baseValue = #$@KERBALISM_EXPERIMENT_VALUES/yourMod/yourExperiment/value$
        @dataScale = #$@KERBALISM_EXPERIMENT_VALUES/yourMod/yourExperiment/size$
        @dataScale /= #$baseValue$
}
```

Once you're done please let us know and we'll add it to the list above.