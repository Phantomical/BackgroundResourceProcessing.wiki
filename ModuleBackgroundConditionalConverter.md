This is a constant converter that inspects the fields of another module on the same part to determine whether it is enabled or not. It is a useful middle ground between using one of the background equivalents to a stock module and writing a fully custom module.

## Fields
- `priority` (optional) - The priority used when determining which converters to activate when resources are constrained. This can be any integer value, but is constrained to [-10, 10] internally. Defaults to 0.

These fields select the `PartModule` that this module will interact with
- `TargetModule` (required) - The `name` of another module on the same part that.
- `TargetIndex` (optional) - If there are multiple modules with the same name then this is the index within that list.

These fields control which fields will be read/written on the target module
- `Condition` (required) - The field to inspect on the target module to determine whether this converter should be enabled. This must be a boolean field or a readable boolean property on the module. It can be optionally prefixed with `!` in order to invert the condition.
- `LastUpdateField` (optional) - A field to overwrite with the current time when resuming. This is useful for suppressing existing catch-up code in the module.

## Nodes
- `INPUT_RESOURCE` - Specifies an input resource and the rate at which it should be consumed by this converter.
- `OUTPUT_RESOURCE` - Specifies an output resource and the rate at which it should be produced by this converter.

## Examples
### Selecting a Target Module
`ModuleBackgroundConditionalConverter` needs to select another module that it can read values from. The only unambiguous way to do this is by module name and index. Getting the module name is easy with MM but getting the module index is not really obvious.

Here's an example showing the easiest way to unambiguously make this work for all copies of a module on a part:
```c
@PART[*]:HAS[@MODULE[ModuleGenerator]]:FOR[ZZZ-BackgroundResourceProcessing] {
    %brpModuleIndexCounter = 0
    @MODULE[ModuleGenerator],* {
        %brpModuleIndex = #$../brpModuleIndexCounter$
        @../brpModuleIndexCounter += 1
    }

    +MODULE[ModuleGenerator],* {
        %TargetModule = #$name$
        %TargetIndex = #$brpModuleIndex$
        @name = ModuleBackgroundConditionalConverter

        %Condition = generatorIsActive
        !brpModuleIndex = delete

        // ... rest of patch
     }

     @MODULE[ModuleGenerator] { !brpModuleIndex = delete }
}

// We need to delete this node in a separate pass because MM processes
// keys before it handles any inner nodes.
@PART[*]:HAS[#brpModuleIndexCounter]:FOR[ZZZ-BackgroundResourceProcessing] {
    !brpModuleIndexCounter = delete
}
```

This uses a somewhat obscure MM feature to annotate the nodes with their index (namely, that you can modify keys outside the current node). It then copies the original node in order to create one `ModuleBackgroundConditionalConverter` for each `ModuleGenerator` on the part.

### Use with a modded module
This comes from the SystemHeat integration for BRP. [`ModuleSystemHeatFissionReactor`][SystemHeatReactor] has a `Enabled` field, indicating whether the reactor is enabled, and a `LastUpdateTime` field that gets used to determine how much catching up needs to be done on loading. We also need to synthesize an `ElectricCharge` output resource from the `ElectricalGeneration` float curve on the node.

This also uses the index counter trick from the example above.

```c
@PART[*]:HAS[@MODULE[ModuleSystemHeatFissionReactor]]:FOR[ZZZ-BackgroundResourceProcessing] {
    %brpModuleIndexCounter = 0
    @MODULE[ModuleSystemHeatFissionReactor],*
    {
        %brpModuleIndex = #$../brpModuleIndexCounter$
        @../brpModuleIndexCounter += 1
    }

    +MODULE[ModuleSystemHeatFissionReactor]:HAS[~GeneratesElectricity[?alse]]
    {
        %TargetModule = #$name$
        %TargetIndex = #$brpModuleIndex$
        @name = ModuleBackgroundConditionalConverter

        %Condition = Enabled
        %LastUpdateField = LastUpdateTime

        +OUTPUT_RESOURCE
        {
            ResourceName = ElectricCharge
            // It's not really possible to represent "get the max entry from this curve" in MM
            // so we hack it here by just taking the last entry in the float curve.
            Ratio = #$../ElectricalGeneration/key,-1[1, ]$
        }
    }

    @MODULE[ModuleSystemHeatFissionReactor] { !brpModuleIndex = delete }
    @MODULE[ModuleBackgroundConditionalConverter] { !brpModuleIndex = delete }
}

// We need to delete this node in a separate pass because MM processes
// keys before it handles any inner nodes.
@PART[*]:HAS[#brpModuleIndexCounter]:FOR[ZZZ-BackgroundResourceProcessing] {
    !brpModuleIndexCounter = delete
}
```

[SystemHeatReactor]: https://github.com/post-kerbin-mining-corporation/SystemHeat/blob/master/SystemHeat/SystemHeat/Modules/ModuleSystemHeatFissionReactor.cs