Most modules and existing mods for background processing work by periodically doing a chunk of work. This may happen every frame (e.g. for ISRU) or it may happen periodically in the background (e.g. every 10s). However, BackgroundResourceProcessing doesn't work that way. This page is meant to explain how BRP models things, and how you can work within that if you want to model more complicated resource flows.

If you're just trying to make existing `ModuleResourceConverter`s (or, really, anything that consumes/produces resources at a constant rate) then you can ignore everything on this page. BackgroundResourceProcessing is designed to work exactly with your use case and everything should work as you would expect, outside of a few edge cases. If you're trying to model something non-linear or you want to understand how things work under the hood, then read on!

## Modelling Resources
The fundamental assumption this mod makes is that every resource converter will either:
- resource converters consume/produce resources at a fixed rate or are acceptably modelled by a piecewise combination of fixed rates over time, and,
- converters that are missing inputs or have no room for outputs run will throttle themselves.

This is generally a pretty good model for KSP:
- A Convert-O-Tron is pretty much exactly this.
- Probe cores and RTGs are good examples of producers or consumers that have fixed rates.

This model is also really convenient for modelling:
- We can calculate the net rate at which each resource on the ship is being produced or consumed.
- Once we have that rate then the amount of resource at time `t + 1h` is just `x + rate * 1h`.

Of course, this isn't quite true. Tanks on the ship will fill up or empty out. However, we can figure how when that is going to happen. Once it has, we can then recompute the rates and keep on going.

If we ignore things like nighttime then this actually works quite well. There are a few quick updates over first second where tanks are topped off or empties out. Then, if the ship is doing ISRU there are some more updates over the next few hours while everything fills up. After that, things usually hit a steady state where no more updates need to happen.

But what if we want to model things that change over time? Solar panels are a good example here. Going into a planet's shadow means that they produce no power. Moving towards or away from the sun changes the amount of power they produce. In this case we'll have to make do with approximations.