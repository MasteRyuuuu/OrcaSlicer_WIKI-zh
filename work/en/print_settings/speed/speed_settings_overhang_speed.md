# Overhang Speed

{{T1}}

## Slow down for overhang

{{M1}}
Enable this option to slow printing down for different overhang degrees.
This can help improve print quality and reduce issues like sagging.

### Slow down for curled perimeters

{{M2}}
Enable this option to slow down printing in areas where perimeters may have curled upwards.  
For example, additional slowdown will be applied when printing overhangs on sharp corners like the front of the Benchy hull, reducing curling which compounds over multiple layers.

{{I1}}

It is generally recommended to have this option switched on unless your printer cooling is powerful enough or the print speed is slow enough that perimeter curling does not happen.  
If printing with a high external perimeter speed, this parameter may introduce wall artifacts when slowing down, due to the potentially large variance in print speeds causing the extruder to be unable to keep up with the requested flow change.  
Root cause of these artifacts is most likely PA tuning being slightly off, especially when combined with a high PA smooth time.

> [!TIP]
> When enabling this option:
>
> 1. For Klipper machines: Reduce Pressure Advance smooth time to 0.015 - 0.02 so the extruder reacts quickly to the speed changes.
> 2. Increase the minimum print speeds to limit the magnitude of the slowdown and reduce the variance between fast and slow segments.
> 3. If artifacts still appear, enable [Extrusion rate smoothing]({{L1}}) to further smooth the flow transitions.

> [!NOTE]
> When this option is enabled, overhang perimeters are treated like overhangs, meaning the overhang speed is applied even if the overhanging perimeter is part of a bridge.  
> For example, when the perimeters are 100% overhanging, with no wall supporting them from underneath, the 75-87% [overhang speed]({{L2}}) will be applied, capped at the external [bridge speed]({{L3}}).

### Speed

{{M3}}
These are the speeds for walls that overhang the layer below, by how much of their [line width]({{L4}}) overhangs.  
Each field is labelled with an overhang range. Across that range, the speed blends linearly from the speed before it, and the field's speed is reached at the top of the range:

| Field | Blends from | Reached at |
| --- | --- | --- |
| 10-25% | the wall speed, at 10% | 25% |
| 25-50% | the 10-25% speed | 50% |
| 50-75% | the 25-50% speed | 75% |
| 75-87% | the 50-75% speed | 87% |

Walls that overhang less than 10% print at the wall speed.  
Above 87%, the 75-87% speed holds up to 100% while [Slow down for curled perimeters]({{L5}}) is enabled. Otherwise, the speed blends into the external [bridge speed]({{L6}}) at 100%.

If expressed as a percentage, the speed is calculated from the [outer wall speed]({{L7}}) for outer walls and from the [inner wall speed]({{L8}}) for inner walls.

> [!NOTE]
> A speed of 0 keeps the wall speed at that point, so the speed blends toward the wall speed there instead of slowing down.  
> Earlier versions label these fields 10%, 25%, 50% and 75%, the start of each range.

## Bridge speed

{{M4}}
Set speed for external and internal bridges.  
It's usually recommended to increase internal bridge speed to reduce print time, while external bridge speed should be reduced to improve print quality.  
The internal bridge speed can be set in mm/s or as a percentage of the external bridge speed (default 150%).  
With [Volumetric speeds]({{L9}}) enabled, both are set as volumetric speeds instead, 25% for external and 40% for internal bridges by default.  
The external bridge speed is also limited by the filament's [Max external volumetric speed]({{L10}}).

When [Slow down for overhang]({{L11}}) is enabled and [Slow down for curled perimeters]({{L12}}) is disabled, the external bridge speed also applies to overhang walls supported by less than 13% of their line width: their speed blends from the 75-87% [overhang speed]({{L13}}) to the external bridge speed as the support drops to 0%.
