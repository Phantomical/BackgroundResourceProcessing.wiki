Usually you want to implement support for a module globally. That way it automatically works for every instance of that module. Sometimes, however, it is easier to define background behaviour by just adding another module onto the part. That way you can use ModuleManager to adjust things more easily on per-part basis.

BRP provides some modules to address that use case.

# Part Modules
## `ModuleBackgroundConstantConverter`
This module converts resources as a constant rate in the background according to the inputs, outputs, and requirements as configured. Note that it only does anything when the ship is unloaded, not when it is active.

[specioreq]: ./Specifying-Inputs,-Outputs,-and-Requirements

### Fields
- See [Specifying Inputs, Outputs, and Requirements][specioreq].