So you have a part module that does something and you want to have Background Resource Processing handle that in the background. This page is meant to walk you through what steps you need to take to get that to work.

<!-- Collected links go here -->
[`BackgroundResourceConverter`]: ./Background-Converters#BackgroundResourceConverter
[`BackgroundResourceHarvester`]: ./Background-Converters#BackgroundResourceHarvester
[`BackgroundAsteroidDrill`]: ./Background-Converters#BackgroundAsteroidDrill
[`BackgroundCometDrill`]: ./Background-Converters#BackgroundCometDrill
[`BackgroundGenericConverter`]: ./Background-Converters#BackgroundGenericConverter
[`BackgroundConstantConverter`]: ./Background-Converters#BackgroundConstantConverter
[`BackgroundResourceRelativeConverter`]: ./Background-Converters#BackgroundResourceRelativeConverter
[`SelectAll`]: ./Background-Converters#SelectAll
[`SelectFirst`]: ./Background-Converters#SelectFirst
[`INVENTORY_LINK`]: ./Background-Converters#INVENTORY_LINK-blocks
[`PRIORITY`]: ./Background-Converters#PRIORITY-blocks
[`BackgroundGenericInventory`]: ./Background-Inventories#BackgroundGenericInventory

## Getting Started
BRP determines the background behaviour for a part module by using what I call an adapter. This is a class that translates between a KSP `PartModule` and a representation that the background simulation can use. To declare a background adapter for a part module you declare a `BACKGROUND_CONVERTER` block that tells BRP which adapter to use. This looks roughly like this:
```c
BACKGROUND_CONVERTER
{
    name = YourPartModule
    adapter = SomeBackgroundConverterHere

    // You then add options for the adapter here
}
```

Then BRP will use that adapter for every module with type `YourPartModule`. This means that adapters need to be somewhat abstract, since they need to handle any configuration of `YourPartModule`. However, it also comes with the advantage that you do not need to write 100k module manager patches for every part that makes use of that module.

For more complicated cases you can also define `BACKGROUND_INVENTORY` nodes in much the same way, but we'll come back to that in a later section.

## Setup
Configuring adapters will generally involve inspecting the part module in some what. When writing configs and testing them you will likely want either:
- Access to the source code of the module you are adding behaviour for, or,
- some mod that lets you inspect the fields of part modules in-game such as [UnityExplorerKSP](https://github.com/KSPModdingLibs/UnityExplorerKSP).

## Easy Cases
The most straightforward cases are where the part module you want to add support for inherits from an existing stock module:
- `ModuleResourceConverter` (can be used for any `BaseConverter`): Use [`BackgroundResourceConverter`]. In most cases the defaults will do exactly what you want
   ```c
   BACKGROUND_CONVERTER
   {
       name = WBIOmniConverter
       adapter = BackgroundResourceConverter
   }
   ```
- `ModuleResourceHarvester`: Use [`BackgroundResourceHarvester`].
  ```c
  BACKGROUND_CONVERTER
  {
      name = ModuleSystemHeatHarvester
      adapter = BackgroundResourceHarvester
  }
  ```
- `ModuleAsteroidDrill`: Use [`BackgroundAsteroidDrill`].
  ```c
  BACKGROUND_CONVERTER
  {
      name = ModuleSystemHeatAsteroidHarvester
      adapter = BackgroundAsteroidDrill
  }
  ```
- `ModuleCometDrill`: Use [`BackgroundCometDrill`].
  ```c
  BACKGROUND_CONVERTER
  {
      name = ModuleSystemHeatCometDrill
      adapter = BackgroundCometDrill
  }
  ```
- `ModuleScienceConverter`: As long as your derived module doesn't really change the behaviour of the science lab then you can use ModuleManager to copy its configuration. If not, then continue on below so you can write your own config.
  ```c
  +BACKGROUND_CONVERTER[ScienceLab]
  {
      @name = MyCustomScienceLab
  }
  ```

## Modules that use `ModuleResourceHandler`
KSP provides `ModuleResourceHandler` as an easy way for parts to constantly consume or produce resources. If a part module takes advantage of it then [`BackgroundGenericConverter`] can easily used for it. To actually tell if your part module makes use of it check to see if it uses `resHandler` anywhere, or if it ends up having `RESOURCE` nodes within its `MODULE` node.

Here's what this looks like for `ModuleActiveRadiator`:
```c
BACKGROUND_CONVERTER
{
    name = ModuleActiveRadiator
    adapter = BackgroundGenericConverter

    ActiveCondition = %IsCooling
}
```

When active, a radiator consumes a small amount of resources (usually EC, but can be configured to be anything). We can tell if a radiator is active by looking at its `IsCooling` field so we use an expression to read it. This will come up a bunch as we get to more complicated converter configurations. See the documentation on [expressions](./Expressions) for reference docs on how to write them.

In more complicated cases you may want to multiply the rates under certain conditions. For example, probe cores use a fixed amount of EC unless they are hibernating, in which case they multiply their EC consumption by their `hibernationMultiplier` field. Putting this together, the adapter for `ModuleCommand` might like this:
```c
BACKGROUND_CONVERTER
{
    name = ModuleCommand
    adapter = BackgroundGenericConverter

    MULTIPLIER
    {
        Condition = %hibernation
        Value = %hibernationMultiplier
    }
}
```
Basically, if the core is currently hibernating (its `hibernation` field is true), then we multiply all the rates by the value of the `hibernationMultiplier` field.

> [!IMPORTANT]
> If the part module has behaviour that changes over time due to external factors (i.e. anything other than it running out of resources to consume or space to put resources) then `BackgroundGenericConverter` will _not_ work for it. It computes a set of rates when the vessel is unloaded and those are assumed to remain constant while the vessel is unloaded.
>
> Some examples of things that cannot be modelled using `BackgroundGenericConverter` are
> - Solar Panels
> - Decaying RTGs
> - Science Labs

## Constant Converters
[`BackgroundConstantConverter`] should generally be your next bet if one of the options above doesn't apply. It is intended to be general enough that you can use it for most part modules as long as the following applies:
- The part module has a constant maximum rate for its inputs and outputs that can be determined when the vessel is being unloaded.
- The part module has a fixed number of inputs and outputs, or it has lists of inputs and outputs that can be accessed.

These conditions here are intended to be fairly broad. The key thing is that you can use [expressions](./Expressions) for properties on inputs and outputs. See [Specifying Inputs, Outputs, and Requirements](./Specifying-Inputs,-Outputs,-and-Requirements) for the exact details on what you can do.

A fairly simple example is the [`FissionGenerator`](https://github.com/post-kerbin-mining-corporation/NearFutureElectrical/blob/master/Source/NearFutureElectrical/FissionGenerator.cs) module from Near Future Electrical. For our purposes we can ignore its heat system, so all it does is produce electricity at a fixed rate given by the `PowerGeneration` field. All we need to do, then, is to define an `OUTPUT_RESOURCE` node for EC that has its ratio set to `%PowerGeneration`.
```c
BACKGROUND_CONVERTER
{
    name = FissionGenerator
    adapter = BackgroundConstantConverter

    OUTPUT_RESOURCE
    {
        ResourceName = ElectricCharge
        Ratio = %PowerGeneration
    }
}
```
Now none of NFE's parts use `FissionGenerator` anymore, since it has been replaced by a module from SystemHeat, so this definition isn't very useful.

[`FusionReactor`](https://github.com/post-kerbin-mining-corporation/FarFutureTechnologies/blob/master/Source/FarFutureTechnologies/Modules/FusionReactor.cs) from Far Future Technologies is a decent example of a more complicated setup. It has a bunch of different modes and allows changing configurations between them. We need to get the current power generation, as well as the input and output resource lists be inspecting the current mode. Luckily, you can do that with expressions:
```c
BACKGROUND_CONVERTER
{
    name = FusionReactor
    adapter = BackgroundConstantConverter

    ActiveCondition = %Enabled
    // Read the inputs from the modes list
    InputList = %modes[%currentModeIndex].inputs
    OutputList = %modes[%currentModeIndex].outputs

    // EC is handled separately by the module so we also need to
    // define an extra output resource node to handle it.
    OUTPUT_RESOURCE
    {
        ResourceName = ElectricCharge
        Ratio = %modes[%currentModeIndex].powerGeneration
        FlowMode = ALL_VESSEL
    }
}
```

## SelectFirst: Selecting between multiple converters
Sometimes you have part modules that behave differently depending on how the user has configured them. Maybe you can explicitly configure the throttle, or your fancy warp drive has different conditions depending on whether it is currently charging or warping. In any case, you want to choose between multiple different converters depending on a condition.

This is exactly what [`SelectFirst`] is for. You define a top level `BACKGROUND_CONVERTER` node that has its `adapter` set to `SelectFirst`, then define a bunch more `BACKGROUND_CONVERTER` blocks within and it'll use the first one whose `condition` evaluates to true (or is just not present).

<details>
<summary>
As an example, here's the config for 
<a
  href="https://github.com/post-kerbin-mining-corporation/SystemHeat/blob/master/SystemHeat/SystemHeat/Modules/ModuleSystemHeatFissionReactor.cs"
><code>ModuleSystemHeatFissionReactor</code></a>.
</summary>

A SystemHeat fission reactor has two modes that we care about:
- Manual throttle control
- Automatic throttle control

When in manual mode we want the reactor to keep running at the configured rate as long as it has fuel to burn. However, when in automatic mode we want to let the background simulation take care of managing throttling appropriately.

The config we end up with looks like this:
```c
BACKGROUND_CONVERTER
{
    name = ModuleSystemHeatFissionReactor
    adapter = SelectFirst

    ActiveCondition = %Enabled

    // For manual control we pre-apply the throttle to all resource rates and
    // then set DumpExcess = True on the EC output so that the reactor always
    // runs at the designated throttle (unless it runs out of resources).
    BACKGROUND_CONVERTER
    {
        condition = %ManualControl
        adapter = BackgroundConstantConverter
        
        InputList = %inputs
        OutputList = %outputs

        LastUpdateField = LastUpdateTime

        OUTPUT_RESOURCE
        {
            condition = %GeneratesElectricity

            ResourceName = ElectricCharge
            // We multiply everything by %CurrentThrottle * 0.01 but we don't
            // want to apply that to electrical generation so we divide in advance.
            Ratio = %ElectricalGeneration.Evaluate(%CurrentThrottle) / (%CurrentThrottle * 0.01)
            DumpExcess = True
            FlowMode = ALL_VESSEL
        }

        MULTIPLIER
        {
            Value = %CurrentThrottle * 0.01
        }
    }

    BACKGROUND_CONVERTER
    {
        adapter = BackgroundConstantConverter

        InputList = %inputs
        OutputList = %outputs

        LastUpdateField = LastUpdateTime

        OUTPUT_RESOURCE
        {
            condition = %GeneratesElectricity

            ResourceName = ElectricCharge
            Ratio = %ElectricalGeneration.Evaluate(100)
            DumpExcess = False
            FlowMode = ALL_VESSEL
        }
    }
}
```

When the manual throttle is enabled we use a `MULTIPLIER` to scale everything by the throttle amount. However, when it is not enabled we can just configured ratios along with evaluating the `ElectricalGeneration` curve at full-throttle.

</details>

## Background Inventories: Handling things that are not KSP resources
At some point you will find that you want to manage things that are not KSP resources can be modelled as resources. Things like Science and Data in a Science Lab, the mass of an asteroid, or extraplanetary launchpad's "Work Hours". For this, BRP has the concept of _Background Inventories_. These are module adapters, but instead of producing converters, they instead produce one or more inventories that only exist within the background simulation. When the ship is loaded back in they can then (optionally) convert those inventory values back into whatever they were sourced from.

Declaring a background inventory looks like this:
```c
BACKGROUND_INVENTORY
{
    name = YourPartModule
    adapter = SomeBackgroundInventory

    // Configuration for the background inventory goes here
}
```

The usual pattern of using a background inventory goes something like this:
- You declare a new resource that will be used by the background simulation.
- You declare a `BACKGROUND_INVENTORY` block that maps between that resource and a part module.
- You then link background converters to the background inventory using [`INVENTORY_LINK`] blocks.

> [!NOTE]
> Connections between background inventories is much more manual than for regular part resources. BRP will connect regular part resources according to KSP's flow rules, but background inventories must be explicitly connected to the relevant converter.

The most common background inventory you will find yourself using is [`BackgroundGenericInventory`]. It allows you to map fields on the target part module into resources and also restore the inventory amount back to those fields.

<details>
<summary>
As an example, here's what the `BACKGROUND_INVENTORY` definition for `ModuleScienceLab` looks like
</summary>

BACKGROUND_INVENTORY
{
    name = ModuleScienceLab
    adapter = BackgroundGenericInventory

    RESOURCE
    {
        ResourceName = BRPScienceLabData
        MaxAmount = %dataStorage
        Field = dataStored
    }

    RESOURCE
    {
        ResourceName = BRPScience
        MaxAmount = %Converter.scienceCap ?? $Infinity
        Field = storedScience
    }
}

In this case we end up creating two resource inventories: one to hold the science data and one to hold the resulting science. The initial amount in each inventory is gotten by reading a field off the `ModuleScienceLab` (`dataStored` and `storedScience, respectively). Then there are other expressions for adjusting the other properties of the inventory.

> [!INFO]
> If you don't want to restore the value back into a field then you can just specify `Amount` with an [expression](./Expression) (e.g. `Amount = %dataStored`). You can even specify both to restore the amount to a different field then you are reading it from, though I have no idea why you might want to do this.

</details>

## Exponential Decay & Resource-Relative Rates
Up until this point all the converters we have looked at have had constant maximum rates. They might get throttled as part of the background simulation due to resource constraints, but their maximum rates do not change. This works for many things within KSP, but not all. One of the more common types of non-constant rates is one where the resource rate is proportional to the amount of some resource present.

A few examples of this type of thing are:
- Science Labs: data is produced and science is consumed at a rate proportional to how much data is stored in the lab.
- Cryo Tank Boiloff: the boiloff rate is proportional to the amount of cryogenic fuel stored in the tank.

For this you can use [`BackgroundResourceRelativeConverter`].

<details>
<summary>
As an example, here's how <code>ModuleScienceConverter</code>'s behaviour is defined.
</summary>

```c
BACKGROUND_CONVERTER
{
    name = ModuleScienceConverter
    adapter = BackgroundResourceRelativeConverter

    ActiveCondition = %IsActivated

    RelativeResource = BRPScienceLabData
    FlowMode = NO_FLOW

    MaxError = 0.1

    INPUT_RESOURCE
    {
        ResourceName = ElectricCharge
        Ratio = %powerRequirement
        FlowMode = ALL_VESSEL
        Fixed = true
    }

    INPUT_RESOURCE
    {
        ResourceName = BRPScienceLabData
        Ratio = %dataProcessingMultiplier * %.GetScientists() / $Math.Pow(10, %researchTime)
        FlowMode = NO_FLOW
    }

    OUTPUT_RESOURCE
    {
        ResourceName = BRPScience
        Ratio = %scienceMultiplier * %dataProcessingMultiplier * %.GetScientists() / $Math.Pow(10, %researchTime)
        FlowMode = NO_FLOW
        DumpExcess = false
    }

    INVENTORY_LINK
    {
        Relation = ALL
        Target = %Lab
    }
}
```

This also serves as a decent demonstration of more complicated expressions. Note the following:
- The EC consumed is not relative to the amount of data stored within the lab, so we set `Fixed = true` on that input.
- Both data and science are relative though, so they do not set `Fixed = true`.
- The inventories that are considered when computing the amount of `BRPScienceLabData` to use follow the same rules as when calculating which inventories count for `REQUIRED_RESOURCE` blocks: for regular part resources it is as if it were pulling from the part, for background inventories you need to have the `REQUIRED` flag set in the `Relation` field.

Also note that since `BRPScience` and `BRPScienceLabData` come from background inventories on the linked Science Lab we need to define a `INVENTORY_LINK` block that links the converter to it.

</details>

## Advanced Pattern: Consuming a resource to prevent the loss of another
This pattern tends to come up somewhat frequently: you've got a part that consumes a resource (usually EC), if there's not enough EC for it to use then it starts losing its contents. Examples of this pattern include CryoTanks, the antimatter tank from FFT, and the warp drive from KSPIe. You can't represent this with a single converter but you can make it work if you chain together multiple.

To do this we'll need a few different pieces:
- A resource to represent the "potential" loss.
- The [`SelectAll`] background converter so that we can link together multiple different converters.
- The use of [`PRIORITY`] blocks so that one converter gets preferred over the other.

In effect this allows us to write an if-statement that gets evaluated by the simulation solver.

Here's how this looks for `ModuleAntimatterTank` from Far Future Technologies:
```c

RESOURCE_DEFINITION
{
    name = BRPAntimatterDetonationPotential

    displayName = #LOC_BRP_AntimatterDetonationPotential_DisplayName
    abbreviation = #LOC_BRP_AntimatterDetonationPotential_Abbreviation

    density = 0
    unitCost = 0
    hsp = 1
    flowMode = NO_FLOW
    transfer = NONE
    isTweakable = False
    isVisible = False
    volume = 1
}

BACKGROUND_CONVERTER
{
    name = ModuleAntimatterTank
    adapter = SelectAll

    // This converter constantly creates antimatter detonation potential
    // as long as there is some antimatter in the tank.
    BACKGROUND_CONVERTER
    {
        adapter = BackgroundConstantConverter

        OUTPUT_RESOURCE
        {
            ResourceName = BRPAntimatterDetonationPotential
            Ratio = 1.0
            DumpExcess = true
            FlowMode = NO_FLOW
        }

        // It is not possible to create a constraint that represents
        // x > 0. Instead we pick some small value and use that, so we
        // get x >= 1e-5.
        REQUIRED_RESOURCE
        {
            ResourceName = %FuelName
            Amount = 1e-5
            FlowMode = NO_FLOW
            Constraint = AT_LEAST
        }
    }

    // This converter has a high priority and consumes EC and detonation
    // potential, which prevents the converter below from running.
    BACKGROUND_CONVERTER
    {
        condition = %ContainmentEnabled
        adapter = BackgroundConstantConverter

        INPUT_RESOURCE
        {
            ResourceName = BRPAntimatterDetonationPotential
            Ratio = 1.0
            FlowMode = NO_FLOW
        }

        INPUT_RESOURCE
        {
            ResourceName = ElectricCharge
            Ratio = %ContainmentCost
        }
    }

    // If there's no EC (or the converter above is otherwise disabled)
    // then this converter will remove antimatter from the tank.
    BACKGROUND_CONVERTER
    {
        adapter = BackgroundConstantConverter

        INPUT_RESOURCE
        {
            ResourceName = BRPAntimatterDetonationPotential
            Ratio = 1.0
            FlowMode = NO_FLOW
        }

        INPUT_RESOURCE
        {
            ResourceName = %FuelName
            Ratio = %DetonationRate * $Settings[FFT][FarFutureTechnologiesSettings_AntimatterContainment].detonationRate
            FlowMode = NO_FLOW
        }

        PRIORITY
        {
            Value = -10
        }
    }

    // We're using a size-zero background inventory to link these
    // all together, so we need to make sure all the converters here
    // are connected to it.
    INVENTORY_LINK
    {
        Relation = PUSH_AND_PULL
        Target = %
    }
}

BACKGROUND_INVENTORY
{
    name = ModuleAntimatterTank
    adapter = BackgroundEmptyInventory

    ResourceName = BRPAntimatterDetonationPotential
}
```

## Going Beyond: Writing custom background converters
If none of the options above work for your part module then it is likely you are going to have to write some custom code in order to implement it. That is not covered by this page but you can take a look at the existing mod integrations to see what this might look like.