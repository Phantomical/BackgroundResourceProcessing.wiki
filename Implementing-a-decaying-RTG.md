A decaying RTG produces power at a rate that constantly changes. However, BRP doesn't directly support that. This page will show how to implement a custom module that models a decaying RTG by periodically changing the rate at which it produces EC.

### A little bit of math
The power produced by an RTG at time $t$ is given by

$$P = P_0 e^{-t/h}$$

where $P_0$ is the initial power, and $h$ is the half-life of the RTG.

We are going to approximate the power emitted by the RTG as a bunch of constant-rate sections. This will look like a step function. We want these to be accurate to within some error, which we'll call $\epsilon$. We can plug this in to get the amount of power we can approximate things by. We just need to solve

$$P_0 (1-\epsilon) = P_0 2^{-t/h}$$

which gives us that

$$t = -h \log_2 (1 - \epsilon)$$

Here's what our stepwise approximation looks like for $h = 2$ and $\epsilon = 0.1$

![image](https://github.com/user-attachments/assets/9d5aec30-9b19-441b-901c-abd31a7440ac)


We can now use this to define a custom module and `ConverterBehaviour` that models what we want.

### Defining our own `ConverterBehaviour`
`ConverterBehaviour`s are what BRP uses to model the ship when it is not active. If we want custom behaviour then we will need to write one. Luckily, it is not too difficult. Here is what ours looks like

```cs
public class DecayingRTGBehaviour : ConverterBehaviour
{
    private static readonly double Ln2 = Math.Log(2.0);

    [KSPField(isPersistent = true)]
    public double Power;
    [KSPField(isPersistent = true)]
    public double HalfLife;
    [KSPField(isPersistent = true)]
    public double MaxError;
    [KSPField(isPersistent = true)]
    public double StartUT;

    // All behaviours need to include a default constructor so that they can be constructed
    // as part of deserialization.
    public DecayingRTGBehaviour() { }

    public DecayingRTGBehaviour(double power, double halfLife, double startUT, double maxError)
    {
        this.Power = power;
        this.HalfLife = halfLife;
        this.MaxError = maxError;
        this.StartUT = startUT;
    }

    public override ConverterResources GetResources(VesselState state)
    {
        double changeTime = -HalfLife * Math.Log(1.0 - MaxError) / Ln2;

        ConverterResources resources = new();
        resources.NextChangepoint = state.CurrentTime + changeTime;
        resources.Outputs = [
            new ResourceRatio() {
                ResourceName = "ElectricCharge",
                Ratio = Power * Math.Exp((state.CurrentTime - StartUT) / HalfLife * Ln2),
                DumpExcess = false,
                FlowMode = ResourceFlowMode.NULL
            }
        ];
        return resources;
    }
}
```

Some things to note here:
- We've annotated every field with `[KSPField(isPersistent = true)]` so that it gets saved. You can also override `OnLoad` and `OnSave` if you want to.
- We're setting the `NextChangepoint` field on the returned `ConverterResources`.

### Writing the Adapter
For this next part I'm going to assume that the RTG part module looks something like this
```cs
public class ModuleDecayingRTG : PartModule
{
    public double BasePower;
    public double HalfLife;
    public double LaunchUT;

    // ...
}
```

With that out of the way, defining our adapter here becomes pretty simple. We basically just need to forward the relevant fields to the behaviour and that's it.
```cs
public class BackgroundDecayingRTG : BackgroundConverter<ModuleDecayingRTG>
{
    [KSPField]
    public double MaxError = 0.1;

    public override ModuleBehaviour GetBehaviour(ModuleDecayingRTG module)
    {
        return new ModuleBehaviour(new DecayingRTGBehaviour(module.BasePower, module.HalfLife, module.LaunchUT, MaxError));
    }
}
```

The only thing of note here is that we use `BackgroundConverter<ModuleDecayingRTG>` instead of `BackgroundConverter`. It takes care of properly downcasting the part module to the type we actually want so that we don't have to.

## Wiring it up
All we need to do now to hook this up is declare the appropriate `BACKGROUND_CONVERTER` config node:
```c
BACKGROUND_CONVERTER
{
    name = ModuleDecayingRTG
    adapter = BackgroundDecayingRTG

    MaxError = 0.1
}
```