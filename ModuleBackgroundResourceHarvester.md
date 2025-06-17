This is the equivalent of KSP's `ModuleResourceHarvester`. It expects to interact with a module that is derived from `ModuleResourceHarvester`. A module instance is automatically added for all instances of `ModuleResourceHarvester`. However, if you have a modded module that is derived from `ModuleResourceHarvester` then this is likely where you want to start.

## Fields
- `priority` (optional) - The priority used when determining which converters to activate when resources are constrained. This can be any integer value, but is constrained to [-10, 10] internally. Defaults to 0.
- `ConvertByMass` (optional) - Indicates that input and output rates are specified in units of tons/s instead of KSP units.

Harvester Details
- `ResourceName` (required) - The resource that is being harvested.
- `HarvesterType` (optional) - The type of this harvester. Options are:
  - `0` - Planetary harvesters (e.g. drills). This is the default.
  - `1` - Oceanic harvesters
  - `2` - Atmospheric harvesters
  - `3` - Exospheric harvesters
- `airSpeedStatic` (optional) - For atmospheric harvesters this is a multiplier on the intake collection amount.
- `Efficiency` (optional) - A multiplier on the amount of resource extracted by this harvester.

Target Module Selection
- `ConverterModule` (required) - The name of the target module that will be inspected to determine efficiency.
- `ConverterIndex` (optional) - The index of the converter in the list of all converters with the same name.
- `ConverterName` (optional) - The converter name field of the target module.

Collectively, `ConverterModule`, `ConverterIndex`, and `ConverterName` are used to uniquely identify a single module that is derived from `ModuleResourceConverter` on the same part. You should always specify at least one of `ConverterIndex` or `ConverterName`, but it is preferable to specify both.

Efficiency Multipliers
- `EfficiencyBonus` (optional) - Specify an efficiency bonus to use instead of using the one on the linked converter module.
- `MaximumThermalEfficiency` (optional) - Specify a maximum thermal efficiency instead of using the one on the linked converter module.
- `EfficiencyMultiplier` (optional) - An additional efficiency multiplier on top of other multipliers. This one doesn't override anything, so you can use it if you have additional behaviour to add.

## Nodes
See [Specifying Inputs, Outputs, and Requirements](./Specifying-Inputs,-Outputs,-and-Requirements).



