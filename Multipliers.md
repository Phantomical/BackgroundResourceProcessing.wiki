
## `MULTIPLIER` blocks
`MULTIPLIER` blocks allow you to specify a factor by which the recipe rates will be multiplied. They can be specified multiple times to combine together several different factors, possibly under different conditions.

### Fields
- `Condition` - An [expression][expr] that determines whether this multiplier block is active. Defaults to `true`.
- `Value` - An [expression][expr] that determines the amount by which to multiply. Defaults to `1.0`.

Each field is optional. If none are specified then the block is effectively a no-op.

### Examples
Multiply all resource rates by 0.01 if the `hibernation` field is set to true:
```c
MULTIPLIER
{
    Condition = %hibernation
    Value = 0.01
}
```

Multiply the resource rates by the `PowerConsumption` field on the target module:
```c
MULTIPLIER
{
    Value = %PowerConsumption
}
```

</details>
