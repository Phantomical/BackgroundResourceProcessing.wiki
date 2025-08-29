When writing an adapter for a part module you will quite often find that you want to use a field on the target part module in some way. Expressions allow you to essentially write a small program snippet that will be evaluated. This page documents the syntax available in expressions.

## Constants
### Booleans
Boolean constants are case-insensitive, so any capitalization will also work (e.g. `True`, `TrUe`, `fALSe`)
- `true`
- `false`

### Numbers
You can write number literals just as you would in C#.

### Strings
There are two ways to specify strings:
- A quoted string, which works like it does in C#. (e.g. `"test"`, `"\"quoted\""`)
- A bare identifier. (e.g. `NO_FLOW`, `test`)

### Nulls
The constant `null` always evaluates to null.

## Accessing Values
### Field Accesses
- `%<field>`

This accesses a field or property named `<field>` on the target part module. If no such field exists then it will evaluate to null.

<details>
<summary>Examples</summary>

Activate this adapter only if the `IsActivated` field on the target module is `true`.
```c
ActiveCondition = %IsActivated
```

You can also directly use `%` to access the part module itself.
```c
ActiveCondition = typeof(%) == ModuleResourceConverter
```

</details>

### Config Access
- `@<name>`

This accesses a key named `<name>` on the same config node as this expression. If there is no such key then it evaluates to null. Config accesses always return a string, but coercions allow math expressions to work how you would expect them to work.

There is no way to access a config node other than the one this expression is defined in. Instead, you can use ModuleManager to copy a value from elsewhere to the current config node and use that in your expression.

<details>
<summary>Examples</summary>

```c
MULTIPLIER
{
    ConverterMult = 99
    Value = @ConverterMult * 5
}
```

</details>

### Nested Field Accesses
- `<expr>.<name>`

Once you have a value you can further access fields on that value by doing `.<name>`.

<details>
<summary>Examples</summary>

Get the length of a string field on the part module
```c
condition = %name.Length > 7
```

Activate this converter only if the current vessel is splashed
```c
ActiveCondition = %vessel.Splashed
```

</details>

### Indexing
- `<expr>[<index>]`

Index expressions allow you to index into anything that has an appropriate indexer declared. This includes lists, arrays, and dictionaries. If the index is a string and there is no indexer declared then it will instead attempt to access a field on the object.

<details>
<summary>Examples</summary>

Multiply rates by the value of the first control point in the `TemperatureEfficiency` curve on the target module.
```c
MULTIPLIER
{
    Value = %TemperatureEfficiency.Curve[0].value
}
```

</details>

### Function Calls
- `<func>(<args>*)`

You can also directly call functions on the target module, or nested objects within.

<details>
<summary>Examples</summary>

Multiply rates by the value of the `TemperatureEfficiency` curve evaluated at a specific value.
```c
MULTIPLIER
{
    Value = %TemperatureEfficiency.Evaluate(750)
}
```

</details>

## Builtins
- `$<builtin>`

Builtins allow you to access a limited number of other objects outside of the target module.

### `$Settings`
This allows accessing the difficulty settings stored by KSP. In order to use you will need to know the section name for the settings you want as well as the name of the concrete type, which you can use to index into the settings object.

<details>
<summary>Examples</summary>

Multiply rates by the configured detonation rate in the settings for Far Future Technologies.
```c
MULTIPLIER
{
    Value = $Settings[FFT][FarFutureTechnologiesSettings_AntimatterContainment].detonationRate
}
```

</details>

### `$Infinity`
An infinite double value. Equivalent to `double.PositiveInfinity` in C#. Useful for background inventories that don't have a defined max amount.

## Operators
Operators follow the same precedence rules as they would in C#. See the C# [operator precedence] for full precedence rules.

### `typeof(<expr>)`
This gives you the `Type` of the object that `expr` evaluates to. You can then compare the resulting type to another type or a string.

<details>
<summary>Examples</summary>

Check that the type of the current module is a `ModuleResourceConverter`
```c
condition = typeof(%) == ModuleResourceConverter
```

Check that the `a` and `b` fields have the same type
```c
condition = typeof(%a) == typeof(%b)
```

</details>

### Mathematical Operators
- `-<expr>`
- `+<expr>`
- `<a> * <b>`
- `<a> / <b>`
- `<a> % <b>`
- `<a> + <b>`
- `<a> - <b>`

All mathematical operators will first coerce the operands to doubles before performing the operation.

### Boolean Operators
- `!<expr>`
- `<a> ^ <b>`
- `<a> && <b>`
- `<a> || <b>`

All boolean operators will coerce their operands to booleans using the following rules:
- The strings `"true"` and `"false"` (case-insensitive) become `true` and `false`, respectively.
- Null values become `false`
- All other values become `true`.

### Comparison Expressions
- `<a> < <b>`
- `<a> <= <b>`
- `<a> > <b>`
- `<a> >= <b>`
- `<a> == <b>`
- `<a> != <b>`

### Null Coalescing
- `<a> ?? <b>`

This works as it would in C#. If `<a>` is null, then it evaluates to `<b>` but it otherwise evaluates to `<a>`.

# Examples
Multiply the resource consumption of this probe core by 0.01 if hibernation is enabled:
```c
BACKGROUND_CONVERTER
{
    name = ModuleCommand
    adapter = BackgroundGenericConverter

    // Enable the multiplier if either of the hibernateOnWarp or hibernation
    // fields are true on the ModuleCommand module instance.
    MultiplierCondition = %hibernateOnWarp || %hibernation
}
```

Simulate a generator in the background if it is active, but not if is throttle controlled.
```c
BACKGROUND_CONVERTER
{
    name = ModuleGenerator
    adapter = BackgroundGenericConverter

    ActiveCondition = !%isThrottleControlled && (%isAlwaysActive || %generatorIsActive)
}
```

Create a converter which consumes antimatter at a rate specified by combining a `DetonationRate` field on the target module along with using a configured multiplier in FFT's settings:
```c
BACKGROUND_CONVERTER
{
    name = ModuleAntimatterTank
    adapter = BackgroundConstantConverter

    INPUT_RESOURCE
    {
        ResourceName = %FuelName
        Ratio = %DetonationRate * $Settings[FFT][FarFutureTechnologiesSettings_AntimatterContainment].detonationRate
        FlowMode = NO_FLOW
    }
}
```