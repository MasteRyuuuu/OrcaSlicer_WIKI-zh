# Other layers speed

## Speed limitations

> [!IMPORTANT]
> Every speed setting is limited by several parameters like:
>
> - [Maximum Volumetric Speed]({{L1}})
> - [Max external volumetric speed]({{L2}}) on outer walls, external bridges, overhang walls and top surfaces that are not ironed
> - Machine / Motion ability
> - [Acceleration]({{L3}})
> - [Jerk settings]({{L4}})
> - [Filament layer cooling time]({{L5}})

{{T1}}

## Volumetric speeds

{{M1}}

> [!IMPORTANT]
> NEW FEATURE: **Volumetric speeds**  
> Available in: [Nightly builds]({{L6}}).

When enabled, the speed in mm/s of each feature is hidden and replaced by a volumetric speed: the flow of plastic, in mm³/s, that every line of the feature prints at.

- A value in mm³/s is the flow of every line of the feature.
- A percentage is calculated on the filament's [Max volumetric speed]({{L7}}). For example, 50% prints at 10 mm³/s with a filament limited to 20 mm³/s, and at 15 mm³/s with one limited to 30 mm³/s.

Each feature below has its volumetric speed next to its speed in mm/s, as do the [Initial layer speeds]({{L8}}) and the [Bridge speeds]({{L9}}).

### How the speed of each line is calculated

Each line is printed at its feature's volumetric speed divided by the line's cross section:

$$
\text{Speed (mm/s)} = \frac{\text{Volumetric speed (mm³/s)}}{\text{Line cross section (mm²)}}
$$

The cross section comes from the [line width]({{L10}}) and [layer height]({{L11}}), adjusted by the [flow ratio]({{L12}}). For example, with a volumetric speed of 12 mm³/s:

- A 0.45 mm wide wall on a 0.2 mm layer (about 0.081 mm²) prints at about 147 mm/s.
- A 0.5 mm wide wall on a 0.3 mm first layer (about 0.131 mm²) prints at about 92 mm/s.

Both extrude the same 12 mm³/s, so the hotend melts the same amount of plastic per second whatever the line width or layer height. The same goes for gap infill, for Arachne walls, whose width changes along the wall, and for [variable layer heights]({{L13}}).

The resulting speed is still limited by the filament's [Max volumetric speed]({{L14}}), and on the visible features by its [Max external volumetric speed]({{L15}}).

### Why use volumetric speeds

- **Faster prints with constant quality:** A speed in mm/s must be safe for the line that needs the most flow, such as a wide gap infill or a thick first layer, so most lines print below what the hotend can melt. With volumetric speeds every line of a feature gets the same flow: the print runs close to the hotend's limit, and each feature keeps the same melting, cooling and surface finish at any line width or layer height.
- **Multi-material prints:** A volumetric speed expressed as a percentage follows each filament's own [Max volumetric speed]({{L16}}). A fast-flowing filament is no longer held to speeds tuned for a slower one, and a slower filament is never pushed past its limit, all with the same process profile.
- **Surface finish:** Combined with the filament's [Max external volumetric speed]({{L17}}), the visible surfaces keep their gloss while inner walls, infill and support print at full flow.

### Speeds that are not replaced

These speeds have no volumetric version and apply over the resulting speeds:

- [Small perimeters]({{L18}}) and [Small tree support perimeters]({{L19}}): a percentage applies to the resulting outer wall or support speed, while an absolute value stays in mm/s.
- [Overhang speeds]({{L20}}) and [Scarf joint speed]({{L21}}): they slow down the resulting wall speed. With [Allow overhang speeds above wall speed]({{L22}}), overhang speeds can also raise it, up to the volumetric speed limits.
- [Ironing speed]({{L23}}): ironing extrudes a small fraction of a full line, so a flow target would give meaningless speeds.
- [Travel speed]({{L24}}) and [Skirt speed]({{L25}}): travel does not extrude, and the skirt speed overrides the feature speed.

> [!NOTE]
> Calibration prints ignore this option and use the speeds the calibration sets.

## Outer wall

{{M2}}
Speed of the outer wall, which is the outermost, visible wall. It is usually printed slower than the [inner wall]({{L26}}) to get better quality and good layer adhesion.
This setting is also limited by [Machine / Motion ability / Resonance avoidance speed settings]({{L27}}) and by the filament's [Max external volumetric speed]({{L28}}). [Resonance avoidance]({{L29}}) never raises it above that limit or the [Max volumetric speed]({{L30}}).  
It can be excluded from the [layer cooling slowdown]({{L31}}) with [Don't slow down outer walls]({{L32}}).  
With [Volumetric speeds]({{L33}}) enabled, it is set as a volumetric speed instead, 50% by default.

## Inner wall

{{M3}}
Speed of the inner walls, which are printed faster than the outer wall to reduce print time. Their flow is still recommended to stay well below the [maximum volumetric speed]({{L34}}) to ensure good layer adhesion and reduce internal stresses in the material.  
With [Volumetric speeds]({{L35}}) enabled, it is set as a volumetric speed instead, 100% by default.

## Small perimeters

{{M4}}
Speed of walls with a theoretical radius <= [small perimeters threshold]({{L36}}).
Any shape (not only circles) will be considered as a small perimeter.

If expressed as a percentage (for example: 80%), it will be calculated on the [outer wall speed]({{L37}}), which with [Volumetric speeds]({{L38}}) is the speed resulting from the outer wall volumetric speed.

> [!NOTE]
> The default is 50% of the [outer wall speed]({{L39}}).

### Small perimeters threshold

{{M5}}
**Radius** in millimeters below which the speed of perimeters will be reduced to the [small perimeters speed]({{L40}}).  
A perimeter is considered small when:

$$
\frac{\text{Perimeter Length}}{2\pi} \leq \text{Threshold}
$$

For example, if the threshold is set to 5 mm, then the perimeter length must be less than or equal to 31.4 mm `(2 * π * 5 mm)` to be considered a small perimeter.

- A Circle with a diameter of 10 mm will have a perimeter length of approximately 31.4 mm, which is equal to the threshold, so it will be considered a small perimeter.
- A Cube of 10mm x 10mm will have a perimeter length of 40 mm, which is greater than the threshold, so it will not be considered a small perimeter.
- A Cube of 5mm x 5mm will have a perimeter length of 20 mm, which is less than the threshold, so it will be considered a small perimeter.

> [!NOTE]
> Zero will disable [small perimeters speed]({{L41}}), and walls will use their regular speed, such as the [outer wall speed]({{L42}}).

## Sparse infill

{{M6}}
Speed of [sparse infill]({{L43}}) which is printed faster than solid infill to reduce print time.  
If you are using your [Infill Pattern]({{L44}}) as an aesthetic feature, you may want to set it closer to the [outer wall speed]({{L45}}) to get better quality.  
With [Volumetric speeds]({{L46}}) enabled, it is set as a volumetric speed instead, 100% by default.

## Internal solid infill

{{M7}}
Speed of internal solid infill, which fills the interior of the model with solid layers.  
This is typically set faster than the [top surface speed]({{L47}}) to optimize print time, while still ensuring adequate strength and layer adhesion. Adjusting this speed can help balance print quality and efficiency, especially for models requiring strong internal structures.  
Solid infill is also considered when [infill % is set to 100%]({{L48}}).  
With [Volumetric speeds]({{L49}}) enabled, it is set as a volumetric speed instead, 100% by default.

## Top surface

{{M8}}
Speed of the [topmost solid layers]({{L50}}) of the print. This is usually set similar to the [outer wall speed]({{L51}}) to achieve a smoother and higher-quality finish on visible surfaces. Lower speeds help minimize surface defects and improve the appearance of the final printed object.  
Unless the surface is [ironed]({{L52}}), it is also limited by the filament's [Max external volumetric speed]({{L53}}).  
With [Volumetric speeds]({{L54}}) enabled, it is set as a volumetric speed instead, 50% by default.

## Gap infill

{{M9}}
Speed of [gap infill]({{L55}}), which is used to fill small gaps or holes in the print.  
With [Volumetric speeds]({{L56}}) enabled, it is set as a volumetric speed instead, 50% by default.

## Ironing speed

{{M10}}
[Ironing]({{L57}}) and [Support Ironing]({{L58}}) speed, typically slower than the top surface speed to ensure a smooth finish.  
Each filament can replace this speed with its own Ironing speed in its [setting overrides]({{L59}}).

## Support

{{M11}}
Speed at which [support]({{L60}}) material is printed. Slower speeds help ensure that supports are stable and effective during the print process.  
With [Volumetric speeds]({{L61}}) enabled, it is set as a volumetric speed instead, 100% by default.

## Support interface

{{M12}}
Speed for the support interface layers, which are the layers directly contacting the model. This is usually set even slower than the main [support speed]({{L62}}) to maximize surface quality where the support meets the model and to make support removal easier.  
With [Volumetric speeds]({{L63}}) enabled, it is set as a volumetric speed instead, 50% by default.

## Small tree support perimeters

{{M13}}

Same as [Small perimeters]({{L64}}), but for supports.  
This separate setting affects the speed of support extrusions whose length is within the [small support perimeters threshold]({{L65}}).  
If expressed as a percentage (for example: 80%), it will be calculated on the [support]({{L66}}) or [support interface]({{L67}}) speed, which with [Volumetric speeds]({{L68}}) is the speed resulting from their volumetric speed.  
The default is 50% of the [support]({{L69}}) or [support interface]({{L70}}) speed.

### Small tree support perimeters threshold

{{M14}}
Sets the threshold below which the [small support perimeters]({{L71}}) speed is applied. Like the [small perimeters threshold]({{L72}}), it is a radius: a support extrusion is considered small when its length is <= 2π × threshold.  
The default threshold is 0 mm, which disables it.
