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
- `ResourceName` - The resource that this inventory will hold. Can be specified multiple times to create an inventory for each resource.

## `BackgroundGenericInventory`
A flexible inventory for when your resource value can be pulled off a field in the target module. You configure it by specifying multiple `RESOURCE` config nodes within, one for each inventory you want to create. This module is flexible enough that you can avoid having to write code for a good number of cases where you would think you need to.

### `RESOURCE` fields
- `ResourceName` - The name of the resource that this inventory will store. Having multiple `RESOURCE` blocks with the same `ResourceName` will result in an error.
- `Amount` - A [field expression][expr] that returns the amount of resource currently stored in this inventory. Defaults to reading `Field` if specified, otherwise 0.
- `MaxAmount` - A [field expression][expr] that returns the maximum amount of resource currently stored in this inventory. This can be infinite and you can use the builtin `$Infinity` to set it to be infinite. Defaults to 0 if not specified.
- `Field` - The name of a field or property that should be updated with the amount stored in this inventory on restore.
- `UpdateConfigNode` - Whether to update the field on the config node during changepoints. Defaults to `true` if `Field` is a field with a `KSPField` annotation, and false otherwise.

### Examples
We can use `BackgroundGenericInventory` to create inventories that model the amount of science and data stored in a science lab.
```c
BACKGROUND_INVENTORY
{
    name = ModuleScienceLab
    adapter = BackgroundGenericInventory

    RESOURCE
    {
        ResourceName = BRPScienceLabData
        MaxAmount = %dataStorage
        Field = dataStored
    }

    RESOURCE
    {
        ResourceName = BRPScience
        // The science cap is actually stored on the linked science converter for some reason
        MaxAmount = %Converter.scienceCap
        Field = storedScience
    }
}
```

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

[expr]: ./Expressions