Some background converter modules need you to specify which resources the converter will consume, produce, and/or require. This page documents how to specify that in the config files.

[expr]: ./Expressions

### `INPUT_RESOURCE` and `OUTPUT_RESOURCE`
These specify the inputs and outputs of the converter.
- `ResourceName` (required) - The name of the resource that is being produced or consumed. This can be an [expression][expr] that evaluates to a string.
- `Ratio` (required) - How much resource should be consumed each second, in KSP units.
This can be an [expression][expr] that evaluates to a number.

- `DumpExcess` (optional) - If there is no room to store this output from will it block the converter or allow it to continue regardless. Generally you will want to ensure that at least one output from a converter has this disabled, otherwise you may get unintuitive behaviour. This can be an [expression][expr] that evaluates to a boolean.
- `FlowMode` (optional) - The flow rule to use when determine which resource inventories this converter is connected to. Options are:
  - `NULL` - Use the flow mode defined in the resource definition. This is the default.
  - `NO_FLOW` - This resource can only come from the current part.
  - `ALL_VESSEL`/`STAGE_PRIORITY_FLOW`/`ALL_VESSEL_BALANCE`/`STAGE_PRIORITY_FLOW_BALANCE` - This resource can come from anywhere on the vessel.
  - `STACK_PRIORITY_SEARCH`/`STAGE_STACK_FLOW`/`STAGE_STACK_FLOW_BALANCE` - This resource can come from connected parts according to stage rules.

  This can be an [expression][expr] that evaluates to a `ResourceFlowMode` or a string that can be parsed to the correct variant.
  
  Note that background processing ignores KSP's resource priority rules and will generally attempt to distribute/take resources evenly across all connected resource inventories.

These nodes are equivalent to the `INPUT_RESOURCE` and `OUTPUT_RESOURCE` nodes on `ModuleResourceConverter` so you can use MM patches to copy them to the background converter and things will work as expected.

### `REQUIRED_RESOURCE`
These specify requirements on when a converter is permitted to be active:
- `ResourceName` (required) - The name of the resource that is required. This can be an [expression][expr] that evaluates to a string.
- `Amount` (required) - At what resource amount does this requirement apply. This can be an [expression][expr] that evaluates to a number.
- `Constraint` - The specific constraint that is being applied. Options are:
  - `AT_LEAST` - This converter requires that there is _at least_ `Amount` of the resource for it to run.
  - `AT_MOST`  - This converter requires that there is _at most_ `Amount` of the resource for it to run.

  This can be an [expression][expr] that evaluates to a `Constraint` or a compatible string value.
- `FlowMode` - Determines which inventories are used when calculating the constraint. Searching for inventories works exactly the same as `FlowMode` on a `INPUT_RESOURCE`. Defaults to `ALL_VESSEL`. This can be an [expression][expr] that evaluates to a `ResourceFlowMode` or a compatible string.