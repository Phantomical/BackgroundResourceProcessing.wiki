So you have a part module that does something and you want to have Background Resource Processing handle that in the background. This page is meant to walk you through what steps you need to take to get that to work.

<!-- Collected links go here -->
[`BackgroundResourceConverter`]: ./Background-Converters#BackgroundResourceConverter
[`BackgroundResourceHarvester`]: ./Background-Converters#BackgroundResourceHarvester
[`BackgroundAsteroidDrill`]: ./Background-Converters#BackgroundAsteroidDrill
[`BackgroundCometDrill`]: ./Background-Converters#BackgroundCometDrill

## Getting Started
BRP determines the background behaviour for a part module by using what I call an adapter. This is a class that translates between a KSP `PartModule` and a representation that the background simulation can use. To declare a background adapter for a part module you declare a `BACKGROUND_CONVERTER` block that tells BRP which adapter to use. This looks roughly like this:
```c
BACKGROUND_CONVERTER
{
    name = YourPartModule
    adapter = SomeBackgroundConverterHere

    // You then add options for the adapter here
}
```

Then BRP will use that adapter for every module with type `YourPartModule`. This means that adapters need to be somewhat abstract, since they need to handle any configuration of `YourPartModule`. However, it also comes with the advantage that you do not need to write 100k module manager patches for every part that makes use of that module.

For more complicated cases you can also define `BACKGROUND_INVENTORY` nodes in much the same way, but we'll come back to that in a later section.

## Easy Cases
The most straightforward cases are where the part module you want to add support for inherits from an existing stock module:
- `ModuleResourceConverter` (can be used for any `BaseConverter`): Use [`BackgroundResourceConverter`]. In most cases the defaults will do exactly what you want
   ```c
   BACKGROUND_CONVERTER
   {
       name = WBIOmniConverter
       adapter = BackgroundResourceConverter
   }
   ```
- `ModuleResourceHarvester`: Use [`BackgroundResourceHarvester`].
  ```c
  BACKGROUND_CONVERTER
  {
      name = ModuleSystemHeatHarvester
      adapter = BackgroundResourceHarvester
  }
  ```
- `ModuleAsteroidDrill`: Use [`BackgroundAsteroidDrill`].
  ```c
  BACKGROUND_CONVERTER
  {
      name = ModuleSystemHeatAsteroidHarvester
      adapter = BackgroundAsteroidDrill
  }
  ```
- `ModuleCometDrill`: Use [`BackgroundCometDrill`].
  ```c
  BACKGROUND_CONVERTER
  {
      name = ModuleSystemHeatCometDrill
      adapter = BackgroundCometDrill
  }
  ```
- `ModuleScienceConverter`: As long as your derived module doesn't really change the behaviour of the science lab then you can use ModuleManager to copy its configuration. If not, then continue on below so you can write your own config below.
  ```c
  +BACKGROUND_CONVERTER[ScienceLab]
  {
      @name = MyCustomScienceLab
  }
  ```

## Modules that use 

Before jumping in you'll want to answer one question: can my module even be simulated by BRP? Fundamentally, BRP's simulation involves resources and 