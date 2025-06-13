This the background equivalent of `ModuleResourceConverter`. It gets automatically added to all parts that implement `ModuleResourceConverter` so normally you shouldn't have to use it directly. However, if you're adding support for a module that inherits from `ModuleResourceConverter` then this is probably a good place to start.

`ModuleBackgroundResourceConverter` inspects a linked `ModuleResourceConverter` (or derived class) for several properties in order to determine the efficiency of the converter along with whether it should be enabled.

## Fields
- `priority` (optional) - The priority used when determining which converters to activate when resources are constrained. This can be any integer value, but is constrained to [-10, 10] internally. Defaults to 0.
- `ConvertByMass` (optional) - Indicates that input and output rates are specified in units of tons/s instead of KSP units.

Target Module Selection
- `ConverterModule` (required) - The name of the target module that will be inspected to determine efficiency.
- `ConverterIndex` (optional) - The index of the converter in the list of all converters with the same name.
- `ConverterName` (optional) - The converter name field of the target module.

Collectively, `ConverterModule`, `ConverterIndex`, and `ConverterName` are used to uniquely identify a single module that is derived from `ModuleResourceConverter` on the same part. You should always specify at least one of `ConverterIndex` or `ConverterName`, but it is preferable to specify both.

Efficiency Multipliers
- `EfficiencyBonus` (optional) - Specify an efficiency bonus to use instead of using the one on the linked converter module.
- `MaximumThermalEfficiency` (optional) - Specify a maximum thermal efficiency instead of using the one on the linked converter module.
- `EfficiencyMultiplier` (optional) - An additional efficiency multiplier on top of other multipliers.

## Nodes
- `INPUT_RESOURCE` - Specifies an input resource and the rate at which it should be consumed by this converter.
- `OUTPUT_RESOURCE` - Specifies an output resource and the rate at which it should be produced by this converter.

