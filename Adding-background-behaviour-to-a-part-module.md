So you have a part module of some type and you would BRP to handle it in the background. There are a number of different ways to do this. This page is meant show you those ways and help you pick one.

# Configuring behaviours in BRP
BRP determines background behaviours by matching `PartModule` classes to adapter classes. Adapter classes serves as the boundary between background processing and the "real world". They take the part module and summarize it into something that can be simulated in the background.

In order to declare a background behaviour for a part module we declare a `BACKGROUND_CONVERTER` block:
```c
BACKGROUND_CONVERTER
{
    // The part module that we are targetting
    name = MyPartModule

    // The adapter class that will translate between the part module and background behaviours
    adapter = SomeBackgroundConverter

    // .. configuration for the adapter class goes here
}
```

These are normal config nodes and you can edit them with ModuleManager just the same as you would with any other config node.

# Choosing an adapter to use with a part module

Cases:
- Module inherits from ModuleResourceConverter, ModuleResourceHarvester, ModuleAsteroidDrill, or ModuleCometDrill
- 

