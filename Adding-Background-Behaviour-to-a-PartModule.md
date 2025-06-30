So you've got a `PartModule` that you want to work in the background. Unfortunately, you can't change the code of the module for whatever reason. That's OK! It's a common situation. This page is meant to describe how you can add background support for that module without having to write any new code.

The main things you need to consider for this are:
- How does this module determine what resources it is consuming or producing are and the rates at which it does so?
- Does the module do any catch-up when it is loaded?
- Does this module interact with other modules on wake-up and will that behaviour need to be modelled?

In general, the further away you get from a resource converter, constant consumer, or constant producer the more likely it is that you'll need to write custom code to actually do what you want.

However, most module types tend to be pretty close to that template so often you can make things work.

## Checklist
1. Does the module inherit from one of the following stock modules?
   - `ModuleResourceConverter`: Try [`BackgroundResourceConverter`](./Background-Converters#BackgroundResourceConverter).
   - `ModuleResourceHarvester`: Try [`BackgroundResourceHarvester`](./Background-Converters#BackgroundResourceHarvester).
   - `ModuleAsteroidDrill`: Try [`BackgroundAsteroidDrill`](./Background-Converters#BackgroundAsteroidDrill).
   - `ModuleCometDrill`: Try [`BackgroundCometDrill`](./Background-Converters#BackgroundCometDrill).
   - `ModuleDeployableSolarPanel`: Try [`BackgroundSolarPanel`](./Background-Converters#BackgroundSolarPanel).
   - Otherwise, or if the existing module doesn't meet your needs, continue on to 2.
2. Does the module always consume, produce, or convert the same resource. Possibly with different rates?
   - Use `BackgroundConstantConverter`. See [Using `BackgroundConstantConverter`](#Using-BackgroundConstantConverter).
3. Does the module have an easily available list of inputs and outputs, or does it use `ModuleResourceHandler` to do resource handling? 
   - If the module uses `RESOURCE` blocks to specify its inputs/outputs then there is a good chance it is using `ModuleResourceHandler`.
   - Use `BackgroundGenericConverter`. See [Using `BackgroundGenericConverter`](#Using-BackgroundGenericConverter).
4. Can the module be represented by some combination of the above modules under different conditions?
   - Try [`ModuleMultiConverter`](./Background-Converters#ModuleMultiConverter) to combine together multiple different converters.
5. You'll need to write some code.

## Using [`BackgroundConstantConverter`](./Background-Converters#BackgroundConstantConverter)
So you've got a module that
- Produces/consumes/converts a known resource or a set of known resources in a constant ratio.
- At a configurable rate. Possibly with multiple factors contributing to that rate.
- Is potentially toggleable (e.g. can be enabled/disabled).

In that case you might be able to use `BackgroundConstantConverter`!

### Examples
`FissionGenerator` from Near Future Electrical can be modelled this way.

Some things to note here:
- The module uses `PowerGeneration` to specify the maximum available power and we use a [`MULTIPLIER`](./Background-Converters#multiplier-blocks) block to read it.
- The only purpose of the `OUTPUT_RESOURCE` block here is to specify which output resource we are producing.

```c
BACKGROUND_CONVERTER
{
   name = FissionGenerator
   adapter = BackgroundConstantConverter

   MULTIPLIER
   {
       Field = PowerGeneration
   }

   OUTPUT_RESOURCE
   {
      ResourceName = ElectricCharge
      Ratio = 1.0
   }
}
```

## Using [`BackgroundGenericConverter`](./Background-Converters#BackgroundGenericConverter)
This converter will work for you if:
- The module uses the `ModuleResourceHandler` on the `PartModule` to handle resources **OR** it has lists of input and output resources available via a field or property, and,
- The only thing that needs to be done on restore is updating a `lastUpdate` field, or similar.

Like with `BackgroundConstantConverter`, you can use [`MULTIPLIER`](./Background-Converters#multiplier-blocks) blocks to model different factors affecting power consumption, such as hibernation.
