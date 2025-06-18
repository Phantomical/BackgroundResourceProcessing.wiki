Background resource processing provides a number of built-in modules that can be used to model background processes. By default, it will add background modules for many stock modules along with integrations for a number of mods.

When you are adding support for BRP to a new mod (whether as part of the mod itself or within the BRP repository) then you will want to start with the existing available modules before creating custom ones. This page serves to document what modules are available and what fields they have.

# Common Fields
## Specifying Inputs, Outputs, and Requirements
Almost all background converter modules need you to specify which resources they consume, produce, or otherwise require to operate. You specify these the same way no matter what module you are using.

### `INPUT_RESOURCE` and `OUTPUT_RESOURCE`
These specify the inputs and outputs of the converter.
- `ResourceName` (required) - The name of the resource that is being produced or consumed.
- `Ratio` (required) - How much resource should be consumed each second, in KSP units.
- `DumpExcess` (optional) - If there is no room to store this output from will it block the converter or allow it to continue regardless. Generally you will want to ensure that at least one output from a converter has this disabled, otherwise you may get unintuitive behaviour.
- `FlowMode` (optional) - The flow rule to use when determine which resource inventories this converter is connected to. Options are:
  - `NULL` - Use the flow mode defined in the resource definition. This is the default.
  - `NO_FLOW` - This resource can only come from the current part.
  - `ALL_VESSEL`/`STAGE_PRIORITY_FLOW`/`ALL_VESSEL_BALANCE`/`STAGE_PRIORITY_FLOW_BALANCE` - This resource can come from anywhere on the vessel.
  - `STACK_PRIORITY_SEARCH`/`STAGE_STACK_FLOW`/`STAGE_STACK_FLOW_BALANCE` - This resource can come from connected parts according to stage rules.
  
  Note that background processing ignores KSP's resource priority rules and will generally attempt to distribute/take resources evenly across all connected resource inventories.

These nodes are equivalent to the `INPUT_RESOURCE` and `OUTPUT_RESOURCE` nodes on `ModuleResourceConverter` so you can use MM patches to copy them to the background converter and things will work as expected.

### `REQUIRED_RESOURCE`
These specify requirements on when a converter is permitted to be active:
- `ResourceName` (required) - The name of the resource that is required.
- `Amount` (required) - At what resource amount does this requirement apply.
- `Ratio` - This is an alias for `Amount` so that you can copy `REQUIRED_RESOURCE` nodes using MM patches. If both are present then `Amount` will be used instead.
- `Constraint` - The specific constraint that is being applied. Options are:
  - `AT_LEAST` - This converter requires that there is _at least_ `Amount` of the resource for it to run. This is the default.
  - `AT_MOST`  - This converter requires that there is _at most_ `Amount` of the resource for it to run.

This is designed so that you can copy existing `REQUIRED_RESOURCE` nodes from KSP converters using MM and it'll just work.

## Specifying Module Targets
Quite a few modules, especially those that match a base KSP module, need to interact with another module on the same part in order to do their job. All these can be specified in the same fashion.

### Fields
- `TargetModule` (required) - The name of the module that is being targeted.
- `TargetIndex` (optional) - The index of the module within the list of modules whose name is `TargetModule`. Defaults to 0.

The combination of `TargetModule` and `TargetIndex` is enough to uniquely specify a specific module on a part, even if there are multiple instances of that module. Actually getting the correct `TargetIndex` for a module is not difficult, but does require some obscure module manager features. Here's an example showing how to do it correctly

```c
@PART[*]:HAS[@MODULE[ModuleAsteroidDrill]]
{
    // Initialize our counter at 0
    %brpModuleIndexCounter = 0

    @MODULE[ModuleAsteroidDrill],*
    {
        %brpModuleIndex = #$../brpModuleIndexCounter$
 
        // It is not well documented but MM allows you to modify entries outside
        // the current node. We take advantage of that to use it as a counter.
        @../brpModuleIndexCounter += 1
    }

    // This creates a new module for each instance of the original module.
    // We can then modify it to use the represent the background module.
    +MODULE[ModuleAsteroidDrill],*
    {
        %TargetModule = #$name$
        %TargetIndex = #$brpModuleIndex$

        @name = ModuleBackgroundAsteroidDrill

        // .. add more fields here, cleanup existing fields, etc.
    }
}
```

Note that if you use the same field names (`brpModuleIndexCounter` and `brpModuleIndex`) then background resource processing includes a MM patch that will clean them up during the `FINAL` pass.

# Modules
## ModuleBackgroundConverter
This is the most basic converter. It unconditionally converts input resources into output resources (assuming those resources are available and its requirements are met).

If you're trying to model something that consumes or produces at a known constant rate then this is likely to be the module you want.

### Fields
See [Specifying Inputs, Outputs, and Requirements](#specifying-inputs-outputs-and-requirements).

## ModuleBackgroundConditionalConverter
This is similar to `ModuleBackgroundConverter` except that it will interact with another existing module to determine whether it should be enabled and (optionally) to update the "last updated" time of that module. If you're trying to add background behaviour to a background module that can be enabled or disabled then this is likely what you want.

### Fields 
- See [Specifying Inputs, Outputs, and Requirements](#specifying-inputs-outputs-and-requirements).
- See [Specifying Module Targets](#specifying-module-targets).
- `Condition` (optional) - The field to inspect on the target module when determining whether this converter should be enabled. If not specified then this converter will always be enabled. This should be the name of a field or readable property on the target module. You can optionally prefix it with `!` to negate the condition (i.e. converter is disabled if module is enabled).
- `LastUpdateField` (optional) - A field on the target module to update to `Planetarium.GetUniversalTime()` when this converter is restored. This allows you to prevent existing catch-up code on the target module from running.

## ModuleBackgroundResourceConverter
This is the background equivalent of `ModuleResourceConverter`. It is automatically added for each `ModuleResourceConverter` present so you really only need to use it when adding compatibility for non-stock modules that derive from `ModuleResourceConverter`.

### Fields
- See [Specifying Inputs, Outputs, and Requirements](#specifying-inputs-outputs-and-requirements).
- See [Specifying Module Targets](#specifying-module-targets).
- `ConverterName` (optional) - A copy of the `ConverterName` field from the original converter. This is used to validate that the target converter module is the intended one.
- `FillAmount` (optional) - If specified, this converter will only be active when its output resources are below this fraction filled. As an example, fuel cells have `FillAmount = 0.95` which means that they are only active when electric charge is < 95% full.
- `TakeAmount` (optional) - If specified, this converter will only be active when its input resources are above this fraction filled. e.g. Specifying `TakeAmount = 0.05` would mean that the converter would only be active when there is at least 5% of total input resources present on the vessel.
- `OverrideEfficiencyBonus` (optional) - Overrides the optimal efficiency bonus calculated from the linked `BaseConverter`.
- `OverrideThermalEfficiency` (optional) - Overrides the optimal thermal efficiency calculated from the linked `BaseConverter`.
- `EfficiencyMultiplier` (optional) - An optional extra efficiency multiplier.
- `ConvertByMass` (optional) - If `true`, then this means that the input, output, and required are in units of mass (i.e. tons/s for rates and tons for required) instead of units.

[`ModuleBackgroundResourceConverter`]: #modulebackgroundresourceconverter

## ModuleBackgroundResourceHarvester
This is the background equivalent of `ModuleResourceHarvester`. It is automatically added to all existing instances of `ModuleResourceHarvester` so you only need to use it for custom modules derived from `ModuleResourceHarvester`.

### Fields
- All fields from [`ModuleBackgroundResourceConverter`].
- `ResourceName` (required) - The resource that is being harvested by this harvester.
- `HarvesterType` (optional) - The type of this harvester. Available types are:
  - `0` - Planetary. (e.g. drills). This is the default.
  - `1` - Oceanic.
  - `2` - Atmospheric.
  - `3` - Exospheric.
- `airSpeedStatic` (optional) - The effective airspeed rate to use when the vessel is still. Defaults to 40s. Since it is not possible for vessels to remain in the background when moving through an atmosphere (not for long, anyway) this is the airspeed that is always used when calculating the efficiency of atmospheric harvesters.
- `Efficiency` (optional) - A multiplier to the rate at which resources are gathered by this harvester. Note that this has no effect on resources specified via `INPUT_RESOURCE` or `OUTPUT_RESOURCE` entries. (use `EfficiencyMultiplier` for that).
- `FlowMode` (optional) - An explicit resource flow mode to use for the resource being mined.

## ModuleBackgroundScienceConverter
This is the background equivalent of `ModuleScienceConverter`. It is automatically added to all parts which have instances of `ModuleScienceConverter` so you only need to use it for custom modules derived from `ModuleScienceConverter`.

As an exponential decay cannot be directly represented as a constant rate this module instead converts electricity to a custom "time passed" resource. By default this is `BRPScienceLabTime`. 

### Fields
- All fields from [`ModuleBackgroundResourceConverter`].
- `TimePassedResourceName` (optional) - The resource that is used to determine how much time has passed.

## ModuleBackgroundAsteroidDrill and ModuleBackgroundCometDrill
These are the background equivalents of `ModuleAsteroidDrill` and `ModuleCometDrill`. They are automatically added to all parts which already have those modules.

These modules will inspect the asteroid/comet that this drill is drilling from for a linked `ModuleSpaceObjectResourceSynchronizer` which will act as the source for their mass.

### Fields
- All fields from [`ModuleBackgroundResourceConverter`].
- `MassResourceName` (optional) - The resource that is being used to represent the mass of a linked asteroid/comet. Defaults to `BRPSpaceObjectMass`.
