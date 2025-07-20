There are quite a few cases where getting the right behaviour requires inspecting a module in some way. If you had to write code for every single different module then there would be way too many adapter modules to be practical. Instead, you can write conditional expressions. These are small program snippets which evaluate to a boolean. This page describes how to write them.

# Conditional Expressions
Conditional expressions are meant to look (somewhat) similar to boolean expressions in C#. Operators and their precedence should be familiar, but accessing field values looks rather different.

## Accessing values
- `%<field>` - Access a field named `<field>` on the target module. If the target module doesn't have a field with that name then this will evaluate to null.
- `@<field>` - Access a field named `<field>` on the current config node. This evaluates to `null` if there is no field with that name and the string value of the field otherwise.

Once you have a field value, you can access fields and properties on it by doing
- `.field` - For example, `%ResourceName.Length`.
- `[<number>]` - This will attempt to index the value as a list, if it has a indexed getter.
- `[<string>]` - This will attempt to index the value as a dictionary, if it has an indexed getter. If not it will try and find a field with the requested name.

If needed, you can also access the part module itself using `%` (e.g. `%["name"]`).

## Constants
- `true` - The constant string `True`. This is equivalent to `true.ToString()`.
- `false` - The constant string `False`. This is equivalent to `false.ToString()`
- `null` - A null value.
- Any valid C# double literal (e.g. `0`, `0.1`, `10e20`).
- Any valid C# string literal (e.g. `"test"`, `"blah\"etc\""`).
- `typeof(<expr>)` - The type that `<expr>` evaluated to.

## Operators
Operators have the same precedence as they would in C#. See the C# [operator precedence] for full precedence rules. The list here is also in order of precedence.

1. Base Expressions
   - `%<field>`
   - `@<field>`
   - `typeof(<expr>)`
   - `(<expr>)`
2. Nested Access and Indexing
   - `<expr>.<field>`
   - `<expr>[<index>]`
3. Unary Operators
   - `-<expr>`
   - `+<expr>`
   - `!<expr>`
4. Multiplicative Operators
   - `<a> * <b>`
   - `<a> / <b>`
   - `<a> % <b>` (double modulus)
5. Additive Operators
   - `<a> + <b>`
   - `<a> - <b>`
6. Xor
   - `<a> ^ <b>`
7. Relational Operators
   - `<a> < <b>`
   - `<a> <= <b>`
   - `<a> > <b>`
   - `<a> >= <b>`
8. Equality Operators
   - `<a> == <b>`
   - `<a> != <b>`
9. Boolean And
   - `<a> && <b>`
10. Boolean Or
    - `<a> || <b>`
11. Null Coalescing
    - `<a> ?? <b>`

[operator precedence]: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/#operator-precedence

## Coercions
By default, values retain their type. However, various operators will perform coercions.

- Arithmetic Operators (`+`, `-`, `*`, `/`, `%`)
  - These will promote any integer value to a `double` and then perform the operation on that double. Any other type will cause an error.
  - The one exception is that `+` will also concatenate strings.
- Boolean Operators (`!`, `^`, `&&`, `||`)
  - These will coerce an arbitrary non-boolean value to a boolean by mapping `null` to `false` and any other value to `true`.
- Indexing (`a[<index>]`)
  - If there is an indexer that matches the type exactly then no coercion is done.
  - If there is an indexer that takes an `int` then any numeric type will be coerced to an int.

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

Only activate if the `ConverterName` field on the target module is equal to `LF+Ox`
```c
filter = %ConverterName == "LF+Ox"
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

Multiply the converter rate by 2 if the vessel is splashed
```c
MULTIPLIER
{
    Condition = %vessel.Splashed
    Value = 2
}
```