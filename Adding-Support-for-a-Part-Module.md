So you have a part module that does something and you want to have Background Resource Processing handle that in the background. This page is meant to walk you through what steps you need to take to get that to work.

<!-- Collected links go here -->
[`BackgroundResourceConverter`]: ./Background-Converters#BackgroundResourceConverter
[`BackgroundResourceHarvester`]: ./Background-Converters#BackgroundResourceHarvester
[`BackgroundAsteroidDrill`]: ./Background-Converters#BackgroundAsteroidDrill
[`BackgroundCometDrill`]: ./Background-Converters#BackgroundCometDrill
[`BackgroundGenericConverter`]: ./Background-Converters#BackgroundGenericConverter
[`BackgroundConstantConverter`]: ./Background-Converters#BackgroundConstantConverter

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
- `ModuleScienceConverter`: As long as your derived module doesn't really change the behaviour of the science lab then you can use ModuleManager to copy its configuration. If not, then continue on below so you can write your own config below.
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
> If the part module has behaviour that changes over time due to external factors (not it running out of resources or places to put resources) then `BackgroundGenericConverter` will _not_ work for it. It computes a set of rates when the vessel is unloaded and those are assumed to remain constant while the vessel is unloaded.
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

[`FusionReactor`]
