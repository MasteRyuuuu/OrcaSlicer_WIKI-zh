# Material Volumetric Speed Limitation

Each material profile includes a **maximum volumetric speed** setting, which limits your [print speed]({{L1}}) to prevent issues like nozzle clogs, under-extrusion, or poor layer adhesion.

> [!TIP]
> Calibrating the maximum volumetric speed for each filament you use is highly recommended. Refer to the [Max Volumetric Speed (FlowRate) Calibration]({{L2}}) guide for detailed instructions on how to perform this calibration.

## Adaptive volumetric speed

{{M1}}
> [!WARNING]
> Experimental and incomplete feature imported from BBS.  
> Functional for some profiles that already have the variable saved.

When enabled, the extrusion flow is limited by the smaller of the fitted value (calculated from line width and layer height) and the user-defined maximum flow. When disabled, only the user-defined maximum flow is applied.

## Max volumetric speed

{{M2}}
This setting is the volume of filament that can be melted and extruded per second. Printing speed is limited by max volumetric speed, in case of too high and unreasonable speed setting. This value cannot be zero.  
It is also the reference for [volumetric speeds]({{L3}}) expressed as a percentage.

## Max external volumetric speed

{{M3}}

> [!IMPORTANT]
> NEW FEATURE: **Max external volumetric speed**  
> Available in: [Nightly builds]({{L4}}) or Releases greater than **2.5.1**.

A lower volumetric speed limit for the visible external features, on top of the [Max volumetric speed]({{L5}}). It applies to:

- [Outer walls]({{L6}}).
- Everything printed at the external [bridge speed]({{L7}}): external bridges and overhang walls.
- [Top surfaces]({{L8}}) that are not [ironed]({{L9}}). An ironed top surface is smoothed afterwards, so it keeps the higher limit.

Inner walls, infill, internal bridges and support keep printing up to the [Max volumetric speed]({{L10}}). It works with speeds in mm/s and with [volumetric speeds]({{L11}}).

Many materials lose their gloss and turn matte when they are extruded too fast. Set this value to the highest flow at which the material still prints glossy, to keep the surface finish while the rest of the print runs at full flow.

> [!TIP]
> The [Max Volumetric Speed calibration]({{L12}}) prints at a flow that increases with height. Measure where its surface turns from glossy to matte, the same way you measure where it fails, to get a starting value.

> [!NOTE]
> 0 disables this limit. Calibration prints ignore it.
