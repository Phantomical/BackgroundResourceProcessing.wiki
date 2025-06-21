Many of the background analogs to stock modules need to interact with another module on the same part for one reason or another. Whether that is reading out efficiency values, or updating a `lastUpdate` field to prevent existing catch-up code from running. Unfortunately, the only general way to uniquely refer to other modules on the same part is by the combination of module name and index. This page exists to document the relevant shared fields on the various `ModuleBackground*` modules along with some MM tricks to actually use them properly.

## Fields
All the modules which require selecting another module on the same part have the following fields:
- `TargetModule` (optional) - The name of the module that is being targeted.
- `TargetFilter` (optional) - A filter expression used to select which module should be targeted.
- `TargetIndex` (optional) - The index of the module within the list of all modules with the same name on this part.

## Filtering Modules
The `TargetFilter` field has a custom mini-language that allows you to filter off of any available field on a target module. While it is somewhat non-obvious, it does allow a lot of flexibility in filtering. A typical filter will look something like this
```
// Only select modules whose ConverterName field matches the ConverterName field on our config node
TargetFilter = @ConverterName == %ConverterName
```

You can read values from either the target module or the current config node. Here is how:
- `%<field>` - Read a field off of the target module. Note that this uses reflection to read the value out of the C# module class, so you can only use fields that are actually present on the class itself. Also note that any non-string fields will be converted to their string representation.
- `@<field>` - Read a field off the current config node. This will error if the config node has no such field.
- `?<field>` - Optionally read a field off the current config node. This will evaluate to null if the config node has no such field.
- `true` - The constant string "true". Useful for working with booleans.
- `false` - The constant string "false". Useful for working with booleans.
- `null` - A null value.

Once you have values, you can compare them using `==` and `!=` to get a boolean value. Finally, you can then use `&&` or `||` to combine multiple comparisons. You can use parentheses (`(` and `)`) to nest conditions (e.g. `(@a == %a || @b == %b) && @c == %c)`).

### Examples
Filter to only `ModuleResourceConverter`s that have the same `ConverterName` as we do. We use `?ConverterName` here to properly get `null` when it is not present.
```
TargetModule = ModuleResourceConverter
TargetFilter = @ConverterName == ?ConverterName
```

Filter to a `ModuleResourceConverter` or `ModuleSystemHeatResourceConverter` whose `ConverterName` field matches ours. Note that `%name` is special-cased to return the C# class name (which would be equivalent to the `name` field on the `MODULE` node).
```
// Note that we do not use TargetModule here, since we could potentially have modules of different types.

// There is no way to specify strings inline so we need to add values to our config node
ModuleResourceConverter = ModuleResourceConverter
ModuleSystemHeatResourceConverter = ModuleSystemHeatResourceConverter
TargetFilter = (%name == @ModuleResourceConverter || %name == @ModuleSystemHeatResourceConverter) && @ConverterName == ?ConverterName
```

## Filtering by Index
Sometimes there is no unique field that you can use to select a module. In this case it is necessary to filter by index. Note that this is brittle, since any MM patch that does
```c
@MODULE[MyModule]
{
  @name = SomeOtherModule
}
```
is liable to break the target index. It is usually better to use `TargetFilter` if possible.

If you do end up having to filter by index, the following MM patch will allow you to annotate each instance of a module with its index on a part.
```c
// Initialize our loop counter
@PART[*]:HAS[@MODULE[MyModule]]:LAST[MyMod]:NEEDS[BackgroundResourceProcessing]
{
    %brpModuleIndexCounter = -1
}

// Go through the modules one-by-one and assign them an index.
//
// Note the limitations here though. MM does not respect a `,0` if you
// use :HAS, so the only think you can filter on is `name`.
@PART[*]:HAS[@MODULE[MyModule]]:LAST[MyMod]:NEEDS[BackgroundResourceProcessing]
{
    @brpModuleIndexCounter += 1

    @MODULE[MyModule],0
    {
        %brpOldName = #$name$
        %brpModuleIndex = #$../brpModuleIndexCounter$
        @name = BRPTemporarilyRenamed
    }

    MM_PATCH_LOOP {}
}

// Now that we've added the index we go back and restore the module name
@PART[*]:HAS[@MODULE[BRPTemporarilyRenamed]]:LAST[MyMod]
{
    @MODULE[BRPTemporarilyRenamed]:HAS[#brpOldName]:NEEDS[BackgroundResourceProcessing]
    {
        @name = #$brpOldName$
        !brpOldName = delete
    }
}
```

Once you have that set up you can then copy the original node using MM to create the corresponding background module
```
@PART[*]:HAS[@MODULE[MyModule]]:LAST[MyMod]:NEEDS[BackgroundResourceProcessing]
{
    +MODULE[MyModule]:HAS[#brpModuleIndex],*
    {
        %TargetModule = #$name$
        %TargetIndex = #$brpModuleIndex$
        @name = ModuleBackgroundConditionalConverter
        %Condition = isActive

        // .. set input resources and output resources
    }
}
```
