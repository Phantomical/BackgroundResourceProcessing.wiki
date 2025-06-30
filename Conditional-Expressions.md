Frequently when creating a background configuration for a module there will be times where you'll need to do something conditionally. (e.g. if the probe core is hibernating then multiply its power consumption by 0.01). Since this is so common, BRP has a small expression language that it uses in these cases. This page documents how it works and how to use it.

## Conditional Expressions
Conditional expressions are meant to look (somewhat) similar to boolean expressions in C#. However, where they are different is reading values, where they provide a couple of different modes on how to actually get values.

#### Accessing values
- `%<field>` - Access a field named `<field>` on the target module. Results in `null` if the target field is not present. Otherwise, the field is converted to a string via `ToString()`.
- `@<field>` - Access a field named `<field>` on the current config node. This will error if there is no field with that name.
- `?<field>` - Access a field named `<field>` on the current config node. This evaluates to `null` if there is no field with that name.

#### Constants
- `true` - The constant string `True`. This is equivalent to `true.ToString()`.
- `false` - The constant string `False`. This is equivalent to `false.ToString()`
- `null` - A null value.

#### Operators
Operators are listed in order of precedence here.
- `!a` - Boolean not.
- `a == b` - Evaluates to `true` if `a` and `b` are equal.
- `a != b` - Evaluates to `true` if `a` and `b` are not equal.
- `a && b` - Boolean and.
- `a || b` - Boolean or. 

#### Brackets
You can wrap boolean expressions in brackets (`(` and `)`) in order to establish precedence.

#### Coercions
Field accesses always evaluate to a string (via `ToString()`). The same applies to config node fields. However, once you start evaluating boolean expressions (e.g. `&&`, `||`, `!`) then string values are coerced into booleans. The rules for this are:
- `false` (or any string that is equal to it when compared case-insensitively) - evaluates to false
- `null` (the literal null, not a string) - evaluates to false
- anything else evaluates to `true`

## Examples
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

Only activate if the `ConverterName` field on the target module is equal to `LF+Ox`
```c
filter = %ConverterName == @ConverterName
ConverterName = LF+Ox
```

Activate a generator if it is active, but not if it is throttle-controlled
```c
BACKGROUND_CONVERTER
{
    name = ModuleGenerator
    adapter = BackgroundGenericConverter

    ActiveCondition = !%isThrottleControlled && (%isAlwaysActive || %generatorIsActive)
}
```
