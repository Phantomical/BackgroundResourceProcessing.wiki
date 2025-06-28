A decaying RTG produces power at a rate that constantly changes. However, BRP doesn't directly support that. This page will show how to implement a custom module that models a decaying RTG by periodically change the rate at which it produces EC.

### A little bit of math
The power produced by an RTG at time $t$ is given by

$$P = P_0 e^{-t/h}$$

where $P_0$ is the initial power, and $h$ is the half-life of the RTG.

We are going to approximate the power emitted by the RTG as a bunch of constant-rate sections. This will look like a step function. We want these to be accurate to within some error, which we'll call $\alpha$. We can plug this in to get the amount of power we can approximate things by. We just need to solve

$$P_0 (1-\alpha) = P_0 2^{-t/h}$$

which gives us that

$$t = -h \ln_2 (1 - \alpha)$$

Here's what our stepwise approximation looks like for $h = 2$ and $\alpha = 0.1$

![image](https://github.com/user-attachments/assets/9d5aec30-9b19-441b-901c-abd31a7440ac)


We can now use this to define a custom module and `ConverterBehaviour` that models what we want.

### Defining our own `ConverterBehaviour`
`ConverterBehaviour`s are what BRP uses to model the ship when it is not active. If we want custom behaviour then we will need to write one. Luckily, it is not too difficult. Here is what ours looks like

```cs
public class DecayingRTGBehaviour(double power, double halfLife, double startTime, double maxError) : ConverterBehaviour
{
    private static double Ln2 = Math.Log(2);

    public double Power = power;
    public double HalfLife = halfLife;
    public double MaxError = maxError;
    public double StartTime = startTime;

    public override ConverterResources GetResources(VesselState state)
    {
        ConverterResources resources = new();
        resources.Outputs.Add(new ResourceRatio() {
            ResourceName = "ElectricCharge",
            Ratio = Power * Math.Log((state.CurrentTime - state.StartTime) / HalfLife * Ln2),
        });
        return resources;
    }

    public override double GetNextChangepoint(VesselState state)
    {
        if (MaxError >= 1.0)
            return double.PositiveInfinity;

        return -HalfLife * Math.Log((1 - MaxError) * Ln2);
    }
}
```

### Writing the Module
TBD