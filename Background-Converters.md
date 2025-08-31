Background converters are how BRP determines the behaviour of a part module when it is unloaded. They are responsible for translating the behaviour of part module into something that can be simulated and also, if necessary, updating state within the part module when the vessel is loaded back in.

You can declare which background converter is used for a specific part module by declaring a `BACKGROUND_CONVERTER` node:
```c
BACKGROUND_CONVERTER
{
    // The type of the part module that this background converter
    // is responsible for.
    //
    // There should only be one BACKGROUND_CONVERTER block for
    // any given module type.
    name = MyTargetModule

    // The background converter module itself
    adapter = BackgroundGenericConverter

    // Add config fields for the adapter here
}
```

<!-- List any common links up here -->
[ioreqs]: ./Specifying-Inputs,-Outputs,-and-Requirements
[condexpr]: ./Expressions
[expr]: ./Expressions
[`MULTIPLIER`]: #multiplier-blocks
[`INVENTORY_LINK`]: #inventory_link-blocks

# Common Config Fields
There are a number of cases where multiple background converters have similar functionality. In that case, they will also share similar configuration. Those common configuration parts are documented here.

## `MULTIPLIER` blocks
`MULTIPLIER` blocks allow you to specify a factor by which the recipe rates will be multiplied. They can be specified multiple times to combine together several different factors, possibly under different conditions.

### Fields
- `Condition` - An [expression][expr] that determines whether this multiplier block is active. Defaults to `true`.
- `Value` - An [expression][expr] that determines the amount by which to multiply. Defaults to `1.0`.

Each field is optional. If none are specified then the block is effectively a no-op.

<details>
<summary>

### Examples

</summary>

Multiply all resource rates by 0.01 if the `hibernation` field is set to true:
```c
MULTIPLIER
{
    Condition = %hibernation
    Value = 0.01
}
```

Multiply the resource rates by the `PowerConsumption` field on the target module:
```c
MULTIPLIER
{
    Value = %PowerConsumption
}
```

</details>

## `INVENTORY_LINK` blocks
When doing more advanced you may find yourself wanting to indicate that your converter is connected to some background inventory on a different part module (or, possibly, the same one). `INVENTORY_LINK` blocks allow you to indicate which blocks your converter is connected to.

### Fields
- `condition` - A [conditional expression][expr] that indicates whether this block is active. Defaults to `true`.
- `Relation` - Indicates how the current converter is connected to inventories on the target module. This field is required.
  - `PUSH` - This converter can push to those inventories.
  - `PULL` - This converter can pull from those inventories.
  - `REQUIRED` - Those inventories are used when determine whether the constraints on this converter are satisfied.
  - `PUSH_AND_PULL` - Both `PUSH` and `PULL`
  - `ALL` - `PUSH`, `PULL`, and `REQUIRED`.
- `Target` - A [field expression][expr] that evaluates to a `PartModule` that this converter should connect to.

<details>
<summary>

### Examples

</summary>

Push resources to inventories on the same part module. This takes advantage of the fact that `%` evaluates to the current part module.
```c
INVENTORY_LINK
{
    Relation = PUSH
    Target = %
}
```

Push and pull resources to the module referred to by `Lab` field on the target module. Used in `ModuleScienceConverter`.
```c
INVENTORY_LINK
{
    Relation = PUSH_AND_PULL
    Target = %Lab 
}
```

</details>

# Background Converters

## `SelectFirst`
Select the first internal `BACKGROUND_CONVERTER` block whose `condition` evaluates to `true`.

This can be used to select between multiple different converters under different conditions

This module does nothing on its own. Instead, it allows you to combine multiple background converters together and choose at runtime which one you want to use. If you're trying to model a more complicated converter or have a special case on an existing one then this is a useful middle ground before you resort to writing code.

If you want to combine multiple converters at the same time then take a look at `BackgroundCombinationConverter`.

### Fields
- `INVENTORY_LINK` - See [`INVENTORY_LINK`].
- `ActiveCondition` - A [conditional expression][expr] which determines whether this whole converter should be active.

Define additional `BACKGROUND_CONVERTER` blocks that contain nested converters. Those nested blocks have two differences from how you would normally write them:
- You do not include the `name` field.
- You can now add a `condition` field containing an [expression][expr] that determines when this sub-converter should be active.

Sub-converters are evaluated in the order they are declared. The first block to have its `condition` evaluate to `true` is the one that will be selected.

<details>
<summary>

### Examples

</summary>

We want to model converters using `BackgroundResourceConverter`, unless the converter name is `LF+Ox`, in which case we use a custom recipe.
```c
BACKGROUND_CONVERTER
{
    name = ModuleResourceConverter
    adapter = BackgroundSelectableConverter

    BACKGROUND_CONVERTER
    {
        condition = %ConverterName == "LF+Ox"
        adapter = BackgroundConstantConverter

        MULTIPLIER
        {
            Field = EfficiencyBonus
        }

        INPUT_RESOURCE
        {
            ResourceName = Ore
            Ratio = 1.0
        }

        OUTPUT_RESOURCE
        {
            ResourceName = LiquidFuel
            Ratio = 1.0
        }
        OUTPUT_RESOURCE
        {
            ResourceName = Oxidizer
            Ratio = 1.0
        }
    }

    BACKGROUND_CONVERTER
    {
        adapter = BackgroundResourceConverter
        UseReturnedRecipe = true
    }
}
```

</details>

## `SelectAny`
This converter allows you to combine the behaviours from multiple different background converters. All the internal `BACKGROUND_CONVERTER` blocks whose `condition` evaluates to true will be active at the same time.

If you want to activate only one converter at a time then checkout `SelectFirst`.

### Fields
- `INVENTORY_LINK` - See [`INVENTORY_LINK`]. Note that any inventory links within `BACKGROUND_CONVERTER` blocks within this one are merged together.
- `ActiveCondition` - A [conditional expression][expr] which determines whether this whole converter should be active.

Define additional `BACKGROUND_CONVERTER` blocks that contain nested converters. Those nested blocks have two differences from how you would normally write them:
- You do not include the `name` field.
- You can now add a `condition` field containing an [expression][expr] that determines when this sub-converter should be active.

Sub-converters are evaluated in the order they are declared. The first block to have its `condition` evaluate to `true` is the one that will be selected.


## `BackgroundConstantConverter`
This converter allows you to globally specify what inputs, outputs, and requirements there are for the target module. You can use [expressions][expr] within the resource nodes, which means that this module is fairly flexible in terms of what it can do.

### Fields
- `INPUT_RESOURCE`, `OUTPUT_RESOURCE`, and `REQUIRED_RESOURCE` - See [Specifying Inputs, Outputs, and Requirements][ioreqs].
- `MULTIPLIER` - See [`MULTIPLIER`].
- `INVENTORY_LINK` - See [`INVENTORY_LINK`].
- `ActiveCondition` - An [expression][expr] that controls whether the converter is active. If it evaluates to `false`, then nothing will be done by this converter in the background. If not specified then it defaults to `true`.
- `InputList` - An [expression][expr] that evaluates to a list of inputs to add to those specified in `INPUT_RESOURCE` blocks. This can be any expression that evaluates to an `IEnumerable<ResourceRatio>` or `IEnumerable<ModuleResource>`.
- `OutputList` - An [expression][expr] that evaluates to a list of outputs to add to those specified in `OUTPUT_RESOURCE` blocks. This can be any expression that evaluates to an `IEnumerable<ResourceRatio>` or `IEnumerable<ModuleResource>`.
- `ConvertByMass` - The resource rates are specified in terms of tons and will be converted to KSP units.
- `PushToLocalBackgroundInventory` - If true, this converter will allow output resources to be pushed to a `BackgroundInventory` on the same `PartModule`.
- `PullFromLocalBackgroundInventory` - If true, this converter will allow input resources to be pulled from a `BackgroundInventory` on the same `PartModule`.

<details>
<summary>

### Examples

</summary>

We can model the `FissionGenerator` module from Near Future Electrical.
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

As a more complicated example, the `FusionReactor` module from Far Future Technologies has multiple different modes and we need to select the `InputList` and `OutputList` that correspond to the active one.
```c
BACKGROUND_CONVERTER
{
    name = FusionReactor
    adapter = BackgroundConstantConverter

    ActiveCondition = %Enabled
    InputList = %modes[%currentModeIndex].inputs
    OutputList = %modes[%currentModeIndex].outputs

    OUTPUT_RESOURCE
    {
        ResourceName = ElectricCharge
        Ratio = %modes[%currentModeIndex].powerGeneration
        FlowMode = ALL_VESSEL
    }
}
```

</details>

## `BackgroundGenericConverter`
This converter works by reading the input and output rates out of the target module. It is flexible in how it does so, but by default it will read them out of the `ModuleResourceHandler` attached on the `PartModule`. Alternatively, you can provide the names of fields or properties that it will attempt to read a list out of.

The goal of this converter is for it to be the first one you try using when adding support for a new module.

### Fields
- `MULTIPLIER` - See [`MULTIPLIER`].
- `ActiveCondition` - An [expression][expr] that controls whether the converter is active. If it evaluates to `false`, then nothing will be done by this converter in the background. If not specified then it defaults to `true`.
- `LastUpdateField` - The name of a field on the target module to update with the value of `Planetarium.GetUniversalTime()` when the ship is loaded back in. This is useful for suppressing existing catch-up code in favour of BRP.
- `InputsField` - A field or property on the target module from which to read a list of inputs. If not specified then inputs will be read from the `ModuleResourceHandler` on the `PartModule`.
- `OutputsField` - A field or property on the target module from which to read a list of outputs. If not specified then inputs will be read from the `ModuleResourceHandler` on the `PartModule`.
- `RequirementsField` - A field on the target module from which to read a list of resource constraints from. The target field can have any type that implements `IEnumerable<ResourceRatio>`, `IEnumerable<ModuleResource>`, or `IEnumerable<ResourceConstraint>`. If not specified then no constraints will be applied.
- `OverrideFlowMode` - A `ResourceFlowMode` that will override the flow modes on all inputs and outputs. This is useful if `InputsField` or `OutputsField` refers to a string.

`InputsField` and `OutputsField` are flexible in what types the target field can have. Any of the following will work:
- Any type that implements `IEnumerable<ResourceRatio>`
- Any type that implements `IEnumerable<ModuleResource>`
- A `ResourceRatio`
- A `ModuleResource`
- A `string` containing the resource name. This will result in a single input/output with a rate of 1 and a `NULL` flow mode.

<details>
<summary>

### Examples

</summary>

`ModuleCommand` is a good fit for this:
```c
BACKGROUND_CONVERTER
{
    name = ModuleCommand
    adapter = BackgroundGenericConverter

    MULTIPLIER
    {
        Condition = %hibernateOnWarp || %hibernation
        Field = hibernationMultiplier
    }
}
```

An example where it is necessary to read the inputs and outputs from fields is [`ModuleSystemHeatFissionReactor`](https://github.com/post-kerbin-mining-corporation/SystemHeat/blob/master/SystemHeat/SystemHeat/Modules/ModuleSystemHeatFissionReactor.cs):
```c
BACKGROUND_CONVERTER
{
    name = ModuleSystemHeatFissionReactor
    adapter = ModuleGenericConverter

    ActiveCondition = %Enabled

    InputsField = inputs
    OutputsField = outputs

    LastUpdateField = LastUpdateTime
}
```

</details>

## `BackgroundResourceRelativeCoverter`
This converter allows you to create rates that are multiplied by the amount of resource that is present on the vessel. This is useful if you want to simulate processes that have exponential decay, such as science labs or resource boiloff.

The way that this converter works is that it determines how much of the resource specified by `RelativeResource` is available and then the rates are computed as `amount * Ratio`. If you have rates that should be fixed, then you can set `Fixed = true` within the `INPUT_RESOURCE` or `OUTPUT_RESOURCE` block.

### Fields
- `INPUT_RESOURCE` and `OUTPUT_RESOURCE` - See [Specifying Inputs, Outputs, and Requirements][ioreqs]. You can also add a boolean `Fixed` [conditional expression][expr] to indicate whether this input/output is a fixed rate and should not be multiplied by the resource amount.
- `REQUIRED_RESOURCE` - See [Specifying Inputs, Outputs, and Requirements][ioreqs].
- `MULTIPLIER` - See [`MULTIPLIER`].
- `INVENTORY_LINK` - See [`INVENTORY_LINK`].
- `ActiveCondition` - A [conditional expression][expr] that controls whether this converter is active. Defaults to `true`.
- `RelativeResource` - The name of the resource whose amount will be used. This field is required.
- `FlowMode` - The flow mode that will be used to determine which resource inventories are taken into account when computing the resource amount. Defaults to `NULL`.
- `MaxError` - The maximum amount of error to allow when computing the next changepoint. Defaults to `0.1`.
- `MinChangepointDelta` - The minimum amount of time that must pass between consecutive changepoints. This is necessary to avoid an extremely large number of changepoints if the resource is being used up. Defaults to 600 seconds.
- `PushToLocalBackgroundInventory` - If `true`, then this converter will be able to push to any background inventories on the same module.
- `PullFromLocalBackgroundInventory` - If `true`, then this converter will be able to pull from any background inventories on the same module.
- `LastUpdateField` - A field to overwrite with the current time while the vessel is being restored. Useful for suppressing existing catch-up code on the target module.

### Notes
- The relevant inventories for `RelativeResource` are determined using `REQUIRED` relations. For normal part resources this is just the set of resources that the converter can pull from, but any `INVENTORY_LINK`s you add need to have `REQUIRED` specified to count.
- Be careful setting `MinChangepointDelta` to anything lower than 600s. Changepoints are expensive and the combination of a regular converter and a resource relative converter both consuming resources from the same inventory will lead to a ton of changepoints.

<details>
<summary>

### Examples

</summary>

We can represent a stock science converter using `BackgroundResourceRelativeConverter`. The rate at which a science lab consumes data and produces science is proportional to the amount of data currently stored within the science lab on the same part.

```c
BACKGROUND_CONVERTER
{
    name = ModuleScienceConverter
    adapter = BackgroundResourceRelativeConverter

    ActiveCondition = %IsActivated

    RelativeResource = BRPScienceLabData
    FlowMode = NO_FLOW

    // EC usage is doesn't depend on the amount of data available so we
    // set Fixed = true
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

    // The resources themselves are stored in the ScienceLab on the same part,
    // so we need to link things together
    INVENTORY_LINK
    {
        Relation = ALL
        Target = %Lab
    }
}

// Since stored science and data are not actual resources, we need to create
// a background inventory that maps between their fields and actual resources.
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
```

</details>

## `BackgroundResourceConverter`
This is the converter for `ModuleResourceConverter`. If you have a module that is a subclass of `ModuleResourceConverter` then this class is a good place to start. Note that you can use it with anything that inherits from `BaseConverter`.

### Fields
- `MULTIPLIER` - See [`MULTIPLIER`].
- `ActiveCondition` - A [expression][expr] that specifies when this converter should be considered active. If not specified then a sane default for the specific converter module will be used.
- `UsePreparedRecipe` - A [expression][expr] that specifies whether the recipe returned by `PrepareRecipe` should be used. If `false` then the recipe will be extracted from the `Inputs`, `Outputs`, and `Required` fields. Defaults to `true`.
- `UseCurrentEfficiency` - A [expression][expr] that specifies whether the current efficiency of the converter should be used or whether we should instead compute the optimal efficiency and use that. Defaults to `false`.
- `OverrideEfficiency` - An override for the computed efficiency bonus. Useful if you want to compute a custom efficiency bonus using `MULTIPLIER` blocks.

<details>
<summary>

### Examples

</summary>

Extraplanetary Launchpad's `ELConverter` has it's own custom recipe framework but using `PrepareRecipe` works on that by default.
```c
BACKGROUND_CONVERTER
{
    name = ELConverter
    adapter = BackgroundResourceConverter
}
```

</details>

## `BackgroundResourceHarvester`
This is the converter for `ModuleResourceHarvester`. If you have custom modules that inherit from `ModuleResourceHarvester` then this is likely the converter you want.

### Fields
- See [`BackgroundResourceConverter`](#BackgroundResourceConverter)

## `BackgroundAsteroidDrill`
This is the converter for `ModuleAsteroidDrill`. If you have custom modules that inherit from `ModuleAsteroidDrill` then this is likely the converter you want.

### Fields 
- Everything available on [`BackgroundResourceConverter`](#BackgroundResourceConverter)
- `MassResourceName` - The resource to use to represent the mass of the asteroid that is being drilled. Defaults to `BRPSpaceObjectMass`.

### Inventories
This module connects to a background inventory on the asteroid it is drilling. The background inventory must contain the resource specified in `MassResourceName` or else no drilling will happen in the background. By default, a `BackgroundSpaceObjectMass` inventory is automatically added which will contain the `BRPSpaceObjectMass` resource.

## `BackgroundCometDrill`
This is the converter for `ModuleCometDrill`. If you have custom modules that inherit from `ModuleCometDrill` then this is likely the converter you want.

### Fields 
- Everything available on [`BackgroundResourceConverter`](#BackgroundResourceConverter)
- `MassResourceName` - The resource to use to represent the mass of the asteroid that is being drilled. Defaults to `BRPSpaceObjectMass`.

### Inventories
This module connects to a background inventory on the asteroid it is drilling. The background inventory must contain the resource specified in `MassResourceName` or else no drilling will happen in the background. By default, a `BackgroundSpaceObjectMass` inventory is automatically added which will contain the `BRPSpaceObjectMass` resource.

## `BackgroundSolarPanel`
A converter that models a `ModuleDeployableSolarPanel`.

### Fields
- `MaxError` - The maximum error that is permitted when determining when the power emitted by the panel needs to be recomputed. Defaults to `0.1`.

## `ModuleAdapter`
BRP provides an `IBackgroundConverter` interface that part modules can implement. If you do so on your own part module then you can use this converter module to forward to the interface methods on the part module.

### Fields
This module has no fields available.

### Examples
```c
BACKGROUND_CONVERTER
{
    name = MyModule
    adapter = ModuleAdapter
}
```