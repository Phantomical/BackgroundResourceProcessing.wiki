This is the most straightforward of the background processing modules. It unconditionally converts resources at the configured rates.

This is enough to configure many simple consumers and some producers.

## Fields
- `priority` (optional) - The priority used when determining which converters to activate when resources are constrained. This can be any integer value, but is constrained to [-10, 10] internally. Defaults to 0.

## Nodes
- `INPUT_RESOURCE` - Specifies an input resource and the rate at which it should be consumed by this converter.
- `OUTPUT_RESOURCE` - Specifies an output resource and the rate at which it should be produced by this converter.

## Examples
### Probe Cores / `ModuleCommand`
Probe cores consume a constant amount of EC in the background. We can model them as a background converter using MM like this:
```c
@PART[*]:HAS[@MODULE[ModuleCommand]:HAS[@RESOURCE]]:FOR[ZZZ-BackgroundResourceProcessing]
{
    +MODULE[ModuleCommand]:HAS[@RESOURCE]
    {
        @name = ModuleBackgroundConstantConverter

        @RESOURCE,*
        {
            |_ = INPUT_RESOURCE

            %ResourceName = #$name$
            %Ratio = #$rate$

            !name = delete
            !rate = delete
        }
    }
}
```

This converts the existing `RESOURCE` nodes to `INPUT_RESOURCE` nodes. Note that the actual patch used by BRP is somewhat more complicated because it also takes into account the hibernation multiplier and takes care to clean up config node fields that it doesn't use.