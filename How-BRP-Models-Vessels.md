One of the core design goals of BRP was to be able to model vessels without having to do computations every frame (or every N frames). Actually doing this imposes some constraints on what can be directly modelled. The goal of this page is to show how BRP models vessels along with where that model is limited compared to KSP.

First, we need our building blocks.

## Inventories
An inventory is a container for a single resource. An example would be a tank storing liquid fuel. It's not 1-to-1 though, a part that stores multiple different resources would have a separate inventory for each resource. Generally, inventories are pretty simple. They have a single resource, an amount, and a maximum amount they can store.

Any "resource" you want to model in BRP will have to be represented by an inventory. Usually, you can use a real KSP part resource and that will be handled for you but for other cases it is possible to define a custom adapter for this.

## Converters
A converter is anything that consumes or produces resources. Some examples of things that would be considered converters are:
- the Ore->LF+Ox converter module within a Convert-O-Tron,
- a solar panel,
- an RTG,
- fuel cells.

One important thing to note for converters is that they interact with inventories, not other converters. If you have a solar panel but no batteries then none of the other things that want to use EC are going to be able to get any of it. These inventories don't have to actually have any resources (size-0 inventories are valid and useful) but they do have to exist.

The main things that define a converter are:
- a list of input resources and the rates at which they are consumed,
- a list of output resources and the rates at which they are produced, and,
- a list of extra resource constraints that the converter needs to operate.

When a converter is constrained (e.g. no inputs available or no room to store outputs) then its activation rate will be scaled down to compensate, possibly all the way to 0.

The key restriction that BRP imposes on converters is that their maximum input and output rates must be constant. If you want to model a part whose maximum rates change over time then that is still possible but requires custom code. See the [`ConverterBehaviour`] for more.

## Putting it Together
Once we've collected the list of inventories and converters from a ship we then put them all together and compute the net rate of change for every inventory involved. We can then determine the amount of resource in each inventory at time `T + t` by adding `rate * t` resources.

[`ConverterBehaviour`]: https://github.com/Phantomical/BackgroundResourceProcessing/blob/main/src/BackgroundResourceProcessing/Behaviour/ConverterBehaviour.cs

