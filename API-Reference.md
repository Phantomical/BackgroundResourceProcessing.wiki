This page is meant to document the C# API of BRP. When you want to implement a mod that builds on top of it then these are the APIs that you will need to interact with.

Note that only a subset of the API is documented here. To see the full set of available methods you will need to look at the source code.

# [`BackgroundConverter`]
An adapter that translates an existing part module into something that the background simulation is able to understand. Generally, this involves returning one or more converters within a [`ModuleBehaviour`]. There are two variants of `BackgroundConverter`. The one you will usually want to use is the generic version which takes care of downcasting the part module to the one you want to work with.

The main interface methods for `BackgroundConverter` are
```cs
namespace BackgroundResourceProcessing.Converter;

class BackgroundConverter<T>
    where T : PartModule
{
    // The one method you _need_ to implement.
    //
    // This returns a ModuleBehaviour that actually describes the background
    // behaviour of this PartModule.
    public abstract ModuleBehaviour GetBehaviour(T module);

    // Override this to add custom priorities for this module.
    //
    // The base implementation interprets the PRIORITY config nodes within the
    // BACKGROUND_CONVERTER declaration for this module.
    public virtual int GetModulePriority(T module);

    // Override this to run custom code during vessel load.
    //
    // This is useful for suppressing existing catch-up logic within part
    // modules, but can also be used for any other thing you want to do during
    // module restore.
    public virtual void OnRestore(T module, ResourceConverter converter);

    // Override this to add custom load behaviour.
    //
    // Make sure to call through to base.OnLoad if you override this.
    public virtual void OnLoad(ConfigNode node);
}
```

# [`ConverterBehaviour`]
This is how the background simulation actually models converters. It allows you to specify two main things:
- The current inputs and output rates for this converter, along with any requirements it may have.
- The next universal time at which those rates might change.

It also provides a callback method that allows you to update the next changepoint after looking at the current rate of change in inventories.

The combination of those 3 behaviours allows you to model the vast majority of part modules within KSP. The methods you can override within `ConverterBehaviour` are:
```cs
namespace BackgroundResourceProcessing.Behaviour;

public abstract class ConverterBehaviour
{
    // The vessel that this behaviour belongs to.
    //
    // This gets initialized before OnLoad is called, so you can assume it
    // is set anywhere other than the class constructor.
    public Vessel Vessel;

    // An explicit priority for this behaviour.
    //
    // If you don't set this then the result of calling GetModulePriority
    // on the BackgroundConverter will be used as the priority.
    public int? Priority;

    // Get the current resource rates and requirements for this converter.
    //
    // This is the core method that you need to implement for any behaviour.
    // Make sure to set the NextChangepoint field on the returned resources
    // to the UT at which your rates will next change. This method will not
    // be called again until that time point passes unless something happens
    // that drastically changes the vessel situation (e.g. changing SOIs).
    //
    // VesselState has some useful data that you can use to determine the
    // next changepoint, such as the current time and data about the star
    // that is currently shining the brightest upon the vessel.
    public abstract ConverterResources GetResources(VesselState state);

    public struct RateCalculatedEvent
    {
        public double CurrentTime;
    }

    // Override this to add behaviour that runs when rates are computed.
    //
    // If your next changepoint is rate-dependent (e.g. because you are
    // implementing resource-dependent exponential decay) then you can
    // use this to determine the next changepoint once you know the change
    // in rates.
    public virtual void OnRatesComputed(
        BackgroundResourceProcessor processor,
        Core.ResourceConverter converter,
        RateCalculatedEvent evt
    );

    // Add custom deserialization behaviour here.
    //
    // Make sure to call base.OnLoad if you override this.
    public virtual void OnLoad(ConfigNode node);
}
```

Some additional notes to take into account when implementing behaviours:
- The class name of the behaviour must be globally unique or otherwise BRP will not be able to determine the correct behaviour to deserialize at runtime.
- The class _must_ have a no-parameter constructor in order to be deserialized.
- You can use `[KSPField]` attributes in order to serialize fields but you must set `isPersistent = true` as otherwise the fields values will not be saved. Unlike with part modules, there is extant configuration to load initial field values from.

# [`BackgroundInventory`]
Background inventories allow you to treat things that are not KSP resources as resources for the purposes of background simulation. Examples of things that fit in this category are asteroid mass and science lab data. Background inventories are also useful for glueing together combinations of converters that share a hidden internal resource (e.g. cryogenic boiloff).

Fro most cases you can get away with using either [`BackgroundEmptyInventory`] or [`BackgroundGenericInventory`] but for cases where that is not enough then you can write your own.

The interface of `BackgroundInventory` is:
```cs
namespace BackgroundResourceProcessing.Inventory;

public class BackgroundInventory<T>
    where T : PartModule
{
    // Get a list of resources that are present within this part module.
    // This creates a new inventory for each resource returned.
    public abstract List<FakePartResource> GetResources(T module);

    // Sync the resource amount back to its corresponding state on the
    // module.
    //
    // This method will be called once for every resource inventory that
    // was returned by GetResources.
    public abstract void UpdateResource(T module, Core.ResourceInventory inventory);

    // Add custom deserialization behaviour here.
    //
    // Make sure to call base.OnLoad if you override this.
    public virtual void OnLoad(ConfigNode node);
}
```

Some additional things to take into account when writing background inventories:
- While BRP will automatically connect converters to regular KSP inventories according to flow rules, it will **not** do so for background inventories. You need to manually specify the modules a converter is connected to in its `GetBehaviour` implementation.

# [`BackgroundResourceProcessor`]
This is the main vessel module that contains the background simulation and all associated behaviours. If you want to interact directly with the background simulation then this is the type you'll need to use to do so.

The interface it provides is:
```cs
namespace BackgroundResourceProcessing;

public sealed class BackgroundResourceProcessor : VesselModule
{
    // An event that is fired when a changepoint occurs.
    //
    // Changepoints happen for a variety of reasons: an inventory has filled up or emptied out,
    // a converter has reached a constraint, or a behaviour has reached its changepoint. It can
    // also happen if an external consumer directly interacts with the BackgroundResourceProcessor.
    //
    // This event is fired after rates are computed for inventories but before the next
    // changepoint is computed. This gives you the freedom to adjust inventory amounts
    // or behaviour changepoints and those changes will be accounted for when computing
    // the next changepoint.
    public static readonly EventData<BackgroundResourceProcessor, ChangepointEvent> onVesselChangepoint;

    // This event is fired just after a vessel is recorded.
    //
    // If you have custom converters that don't correspond to any specific part modules
    // then you can use this event to register them with the processor.
    public static readonly EventData<BackgroundResourceProcessor> onVesselRecord;

    // This event is fired just after a vessel is restored.
    //
    // Often this event will fire before unity gets around to calling Start methods on
    // Monobehaviours. Subscribe to it in Awake instead.
    public static readonly EventData<BackgroundResourceProcessor> onVesselRestore;


    // A read-only accessor to the inventories within this processor.
    //
    // This still allows you to modify the inventories themselves. You just cannot
    // add new inventories using this list.
    public ReadOnlyList<Core.ResourceInventory> Inventories { get; }

    // A read-only accessor to the converters within this processor.
    //
    // This still allows you to modify the converters themselves. You just cannot
    // add new converters using this list.
    public ReadOnlyList<Core.ResourceConverter> Converters { get; }

    // The time at which the next changepoint for this processor will occur.
    public double NextChangepoint { get; }

    // The time at which this processor was last updated.
    public double LastChangepoint { get; }

    
    // A bunch of methods. See the source for details. Some notable ones are included here.

    // Get a simulator that can be used to model the resources in this vessel
    // into the future.
    public ResourceSimulator GetSimulator();
}
```
# [`ResourceSimulator`]
Sometimes you will want to know the time at which some condition will occur in the future. Examples might be:
- When will the ship next run out of EC?
- At what time will the kerbals on this ship run out of Oxygen?
- When will this ship fill up on ore?

`ResourceSimulator` allows you to answer these questions. It simulates the vessel using the current conditions of the vessel. Basically, this looks like ignoring all the existing changepoints on `ConverterBehaviour`s and assuming their rates will stay constant from this point forward. This is meant to be used for showing estimates to users (e.g. for a life support mod). Do not use it to estimate when to schedule callbacks. Instead, listen for changepoints and check for matching conditions.

`ResourceSimulator` provides the following interface:
```cs
namespace BackgroundResourceProcessing;

public sealed class ResourceSimulator
{
    // A default limit to the maximum number of steps that can be taken
    // before the simulator will bail.
    //
    // Most ships should reach a steady state far before this number of
    // iterations. However, it is present configurable as a safeguard
    // against infinite loops.
    public int IterationLimit = 100;

    public double LastUpdate { get; }
    public double NextChangepoint { get; }

    public ReadOnlyList<Core.ResourceInventory> Inventories { get; }
    public ReadOnlyList<Core.ResourceConverter> Converters { get; }

    // Walk through the individual changepoints for this vessel. This will
    // update the simulation as each step occurs.
    public IEnumerable<double> Steps();
}
```

Some notes on safely using the simulator:
- The rates, bitsets, and other collections on each converter are shared with the original `BackgroundResourceProcessor`. Do not modify these. If you do need to change them, clone them and the update the converter with the cloned version of the collection.
- You can otherwise freely modify on the simulator as you see fit. Though note that this will prevent the simulation from accurately representing the vessel it was created from.

Creating and evaluating simulations is expensive and not something you want to perform every frame for every vessel. To help with this, BRP provides a [`SimulationCache`] that is tailored towards the needs of a status panel that needs the simulation results. It will cache results for background vessels until their next changepoint changes and loaded vessels will be cached for a configurable real-time amount (1s by default). See the documentations on the linked type for details on how to use it.

<!-- Links -->
[`BackgroundConverter`]: https://github.com/Phantomical/BackgroundResourceProcessing/blob/main/src/BackgroundResourceProcessing/Converter/BackgroundConverter.cs#L127
[`BackgroundInventory`]: https://github.com/Phantomical/BackgroundResourceProcessing/blob/main/src/BackgroundResourceProcessing/Inventory/BackgroundInventory.cs#L13
[`BackgroundResourceProcessor`]: https://github.com/Phantomical/BackgroundResourceProcessing/blob/main/src/BackgroundResourceProcessing/BackgroundResourceProcessor.cs#L22
[`ModuleBehaviour`]: https://github.com/Phantomical/BackgroundResourceProcessing/blob/main/src/BackgroundResourceProcessing/Converter/BackgroundConverter.cs#L19
[`ConverterBehaviour`]: https://github.com/Phantomical/BackgroundResourceProcessing/blob/main/src/BackgroundResourceProcessing/Converter/BackgroundConverter.cs#L19
[`ConstantConverter`]: https://github.com/Phantomical/BackgroundResourceProcessing/blob/main/src/BackgroundResourceProcessing/Behaviour/ConstantConverter.cs#L9
[`BackgroundEmptyInventory`]: ./Background-Inventories#BackgroundEmptyInventory
[`BackgroundGenericInventory`]: ./Background-Inventories#BackgroundGenericInventory
[`ResourceSimulator`]: https://github.com/Phantomical/BackgroundResourceProcessing/blob/main/src/BackgroundResourceProcessing/ResourceSimulator.cs#L21
[`SimulationCache`]: https://github.com/Phantomical/BackgroundResourceProcessing/blob/main/src/BackgroundResourceProcessing/Collections/SimulationCache.cs#L27