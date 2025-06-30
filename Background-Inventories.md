Background inventories allow you to represent things that aren't KSP resources as resources during background processing. Background converters will specify which part modules they can be connected to for background inventories. As such, use of background inventories is usually tightly coupled with a specific converter module.

You can declare a background inventory using a `BACKGROUND_INVENTORY` block:
```c
BACKGROUND_INVENTORY
{
    // The type of the part module that this background inventory is
    // responsible for.
    //
    // There should only be one BACKGROUND_INVENTORY block for any
    // given module type.
    name = SomeModule

    // The background inventory module itself.
    adapter = MyBackgroundInventory

    // Add config fields for the adapter here.
}
```

# Background Inventories
## `BackgroundEmptyInventory`
An empty inventory. This is useful for linking together multiple converters when you don't want resources pop up in the VAB.

### Fields
- `ResourceName` - The resource that this inventory will hold. Can be specified multiple times to an inventory for each resource.

## `BackgroundScienceInventory`
An inventory representing the new `lastUpdateTime` time on a `ModuleScienceConverter`. Used together with a `BackgroundScienceConverter`.

### Fields
- `TimePassedResourceName` - The resource that this inventory will store to represent the amount of active time that has passed.

## `BackgroundSpaceObjectMass`
An inventory representing the amount of mass in an asteroid or comet that is available for use. This is automatically added for each `ModuleAsteroidInfo` or `ModuleCometInfo`. Unless you're creating custom types derived from `ModuleSpaceObjectInfo` you likely don't need this.

### Fields
- `ResourceName` - The resource to use to represent the mass of the asteroid. Defaults to `BRPSpaceObjectMass`.

## `ModuleAdapter`
BRP provides an `IBackgroundInventory` interface that you can implement on your part modules. If you do, then you can use this background inventory to defer to the `IBackgroundInventory` interface methods that you implemented.

### Fields
This inventory has no fields to configure.

### Example
```c
BACKGROUND_INVENTORY
{
    name = MyModule
    adapter = ModuleAdapter
}
```