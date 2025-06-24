Almost all background converter modules needs you to specify which resources the converter will consume, produce, and/or require. This page documents how to specify that in the config files.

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
  - `AT_LEAST` - This converter requires that there is _at least_ `Amount` of the resource for it to run.
  - `AT_MOST`  - This converter requires that there is _at most_ `Amount` of the resource for it to run.
- `FlowMode` - Determines which inventories are used when calculating the constraint. This defaults to `ALL_VESSEL`, which means that the constraint is based on the total amount of available resources.

Background requirements apply against the total amount of resources on the vessel, which differs from how KSP handles it.

](https://github.com/Phantomical/BackgroundResourceProcessing/wiki/Specifying-Inputs,-Outputs,-and-Requirements)