This is the background equivalent of `ModuleScienceConverter`. It is automatically added to existing parts that have `ModuleScienceConverter` on them. If you have a custom science lab module then this is likely to be a good match.

`ModuleBackgroundScienceConverter` is somewhat unique in that it doesn't directly calculate the amount of science available. Instead it figures out how much time the science lab was active for and updates the `lastUpdate` field of the `ModuleScienceConverter` accordingly.

## Fields
- `priority` (optional) - The priority used when determining which converters to activate when resources are constrained. This can be any integer value, but is constrained to [-10, 10] internally. Defaults to 0.
- `TimePassedResourceName` (optional) - The resource to use to represent how much time has passed. This defaults to `BRPScienceLabTime`.

Target Module Selection
- `TargetModule` (required) - The name of the target module that will be inspected to determine efficiency.
- `TargetIndex` (optional) - The index of the converter in the list of all converters with the same module name.
- `ConverterName` (optional) - The converter name field of the target module.

Collectively, `TargetModule`, `TargetIndex`, and `ConverterName` are used to uniquely identify a single module that is derived from `ModuleResourceConverter` on the same part. You should always specify at least one of `TargetIndex` or `ConverterName`, but it is preferable to specify both.

Efficiency Multipliers
- `EfficiencyBonus` (optional) - Specify an efficiency bonus to use instead of using the one on the linked converter module.
- `MaximumThermalEfficiency` (optional) - Specify a maximum thermal efficiency instead of using the one on the linked converter module.
- `EfficiencyMultiplier` (optional) - An additional efficiency multiplier on top of other multipliers. This one doesn't override anything, so you can use it if you have additional behaviour to add.

