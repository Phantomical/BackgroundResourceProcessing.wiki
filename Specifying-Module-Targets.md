Many of the background analogs to stock modules need to interact with another module on the same part for one reason or another. Whether that is reading out efficiency values, or updating a `lastUpdate` field to prevent existing catch-up code from running. Unfortunately, the only general way to uniquely refer to other modules on the same part is by the combination of module name and index. This page exists to document the relevant shared fields on the various `ModuleBackground*` modules along with some MM tricks to actually use them properly.

## Fields
All the modules which require selecting another module on the same part have the following fields:
- `TargetModule` (required) - The name of the module that is being targeted.
- `TargetIndex` (optional) - The index of the module within the list of all modules with the same name on this part. Defaults to 0.

In certain cases you can leave out `TargetIndex`, but in practice it's not to hard to just get things right when adding modules.

## Making this work in MM patches
It is not obvious how to actually determine the index of modules on a part but it is possible by putting together some somewhat obscure MM features. Here's an example:
```C
@PART[*]:HAS[@MODULE[ModuleAsteroidDrill]]
{
    // Initialize our counter at 0
    %brpModuleIndexCounter = 0

    @MODULE[ModuleAsteroidDrill],*
    {
        %brpModuleIndex = #$../brpModuleIndexCounter$
 
        // It is not well documented but MM allows you to modify entries outside
        // the current node. We take advantage of that to use it as a counter.
        @../brpModuleIndexCounter += 1
    }

    // This creates a new module for each instance of the original module.
    // We can then modify it to use the represent the background module.
    +MODULE[ModuleAsteroidDrill],*
    {
        %TargetModule = #$name$
        %TargetIndex = #$brpModuleIndex$

        @name = ModuleBackgroundAsteroidDrill

        // .. add more fields here, cleanup existing fields, etc.
    }
}
```

If you use the `brpModuleIndexCounter` and `brpModuleIndex` names then BackgroundResourceProcessing includes a pass that will clean them up. Otherwise you will likely want to delete them yourself in order to keep the module definitions somewhat clean.