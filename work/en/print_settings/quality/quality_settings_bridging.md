# Bridging

"Bridging" is a 3D printing technique that allows you to print structures across gaps or voids without direct support underneath. OrcaSlicer provides several parameters to optimize bridge quality, minimizing filament sag and improving the appearance of top layers.

{{T1}}

## Flow ratio

{{M1}}
This value governs the thickness of the bridge layer.

For external bridges, when material tends to sag, reducing the flow ratio can help improve appearance.  
For internal bridges, increasing the flow ratio can enhance strength and upper layer quality.

- Values above 1.0: Increase the amount of material while maintaining line spacing. This can improve line contact and strength.
- Values below 1.0: Reduce the amount of material while adjusting line spacing to maintain contact. This can reduce sagging.

The actual bridge flow used is calculated by multiplying this value with the [filament flow ratio]({{L1}}), and if set, the object's flow ratio.  
For internal bridges, the internal bridge flow ratio is also multiplied by the bridge flow ratio.

## Bridge density

{{M2}}
Controls the density (spacing) of external and internal bridge lines. Default is 100%.  
Theoretically, 100% means a solid bridge, but due to the tendency of bridge extrusions to sag, 100% may not be sufficient.

- Higher than 100% density (**Recommended**, max 125%):
    - Pros: Produces smoother bridge surfaces, as overlapping lines provide additional support during printing.
    - Cons: Can cause overextrusion, decreasing lower and upper surface quality.
- Lower than 100% density (min 10%):
    - Pros: Can create a string-like first layer. Faster and with better cooling, as there is more space for air to circulate around the extruded bridge.
    - Cons: May lead to sagging and poor surface finish.

The density changes the spacing between bridge lines, not the [flow ratio]({{L2}}) of each line.

## Bridge pattern

{{M3}}

> [!IMPORTANT]
> NEW FEATURE: **External bridge patterns, wave bridges, fill order and global fill**  
> Available in: [Nightly builds]({{L3}}).

Line pattern of the external bridges. Internal bridges always use straight lines.

| Rectilinear | Contour Concentric | Spiral Inset |
|---|---|---|
| {{I1}} | {{I2}} | {{I3}} |

- **Auto:** Rectilinear where the bridge is held from both sides, and [Wave]({{L4}}) for [cantilever bridges]({{L5}}) when supports are disabled. With [supports]({{L6}}) enabled, it uses Rectilinear everywhere, as the supports hold the bridge.
- **[Rectilinear]({{L7}}):** straight lines from support to support, in the [bridge infill direction]({{L8}}). This is the default, and the best choice for a gap between two supports.
- **One-way Rectilinear:** the same lines, but each one is printed on its own and all of them start on the same side. Every line has time to cool while the nozzle travels back, before the next one is laid beside it. It takes longer because of that travel.
- **[Contour Concentric]({{L9}}):** loops that follow the outer edge of the bridge and stop at its holes.
- **[Spiral Inset]({{L10}}):** loops that follow all the edges of the bridge, also those of its holes, joined into a spiral.
- **[Wave and Wave Zig Zag]({{L11}}):** lines that spread out from where the bridge rests on the layer below.

| Rectilinear, partly printed | One-way Rectilinear, partly printed |
|---|---|
| {{I4}} | {{I5}} |

With the two loop patterns, each loop holds on to the one printed before it. They suit bridges with walls all around, such as the roof of a round pocket. Over a gap that is open on two sides, the inner loops never reach the supports, so use Rectilinear there.

The loops follow the [bridge density]({{L12}}) like the straight lines do, but they ignore the bridge infill direction.

### Cantilever bridges

Straight lines need something to hold them at both ends. Some bridges don't have that: a ledge that reaches out from a wall, a cap on a post, or a bridge with a hole that nothing holds.

**Auto** detects these bridges and chooses their pattern automatically. When using another external bridge pattern, they have their own setting, **Cantilever bridge pattern**:

- **Same as external bridge pattern:** cantilever bridges print like all the others. This is the default.
- **Auto:** Uses Wave when supports are disabled, or the external bridge pattern when supports are enabled.
- **Wave:** Always uses the Wave pattern for cantilever bridges.
- **Any other pattern:** only for cantilever bridges.

| Ledge | Cap on a post | Ledge with a hole |
|---|---|---|
| {{I6}} | {{I7}} | {{I8}} |

The external bridge pattern is Rectilinear by default, so cantilever bridges also print as straight lines unless you change one of the two settings.

Counterbore holes are a common example. With [Bridge counterbore holes]({{L13}}) on None, nothing holds the walls of the hole in the first layer over the recess:

| Rectilinear | Auto |
|---|---|
| {{I9}} | {{I10}} |

- **Rectilinear:** the walls of the hole print first, in the air, and the straight lines end on them.
- **Auto:** waves close in from the edge of the recess, and the walls of the hole print last, beside the waves.

With Partially bridged or Sacrificial layer, the bridges are held from both sides, so Auto prints straight lines. This is how each pattern fills the strips of Partially bridged:

| Rectilinear | Contour Concentric | Wave |
|---|---|---|
| {{I11}} | {{I12}} | {{I13}} |

| One-way Rectilinear | Spiral Inset | Wave Zig Zag |
|---|---|---|
| {{I14}} | {{I15}} | {{I16}} |

Straight lines suit these strips best, as both ends of each line are held. The loops run along the open side of the strips and leave small gaps at their pointed ends, so OrcaSlicer shows a warning when you slice them. The waves are thicker and take about twice the material.

> [!NOTE]
> Only the part of an overhang inside the walls is a bridge. An overhang narrower than the walls prints as overhang walls, whatever the pattern.

### Waves

The lines start where the bridge rests on the layer below and spread out from there like waves, around corners and holes. Each line is laid close enough to the one before it to melt into it, so the bridge can reach out into the air from one side without support.

| Wave | Wave Zig Zag |
|---|---|
| {{I17}} | {{I18}} |

The pictures show a ledge with a hole partly printed.

- **Wave:** each line is printed on its own, all in the same direction.
- **Wave Zig Zag:** each line is joined to the next one at the end, so there is much less travel.

Wave lines are round and thicker than the layer, with or without [Thick bridges]({{L14}}), unless [Thick wave bridges]({{L15}}) is off. Their size follows the bridge [line width]({{L16}}), [flow ratio]({{L17}}) and [density]({{L18}}). They are printed before the walls around them, which then have something to hold on to.

To get good results:

- **Print slowly.** Each line has to cool before the next one holds on to it. The [wave bridge speed]({{L19}}) is 2 mm/s by default; lower it if the waves sag or curl.
- **Cool them fully** with the overhang and bridge fan speed.
- **Turn off supports**, or block them where the waves go. With Wave and Wave Zig Zag, supports are still generated below them.
- **Use the Inner/Outer [wall order]({{L20}}),** so each wall is printed beside the one before it.

> [!WARNING]
> Waves are experimental. Large overhangs can warp, because the layers printed on top pull them upwards. Try a small ledge first.

Wave overhangs were developed by Janis A. Andersons and build on the arc overhangs of Steven McCulloch. They came to OrcaSlicer from the [OrcaSlicer-WaveOverhangs]({{L21}}) fork by Dennis Klappe.

### Bridge fill order

Direction in which the loops of Contour Concentric and Spiral Inset are printed. Start from where the bridge is held:

- **Inward:** starts at the edge and ends at the center. For bridges held by the walls around them.
- **Outward:** starts at the center and ends at the edge. For bridges held in the middle, such as a cap on a post.
- **Default:** the same as Inward. On top and bottom surfaces, the default [Fill Order]({{L22}}) takes the shortest path instead. Over a gap, that could print a loop before the one that holds it.

| Inward | Outward |
|---|---|
| {{I19}} | {{I20}} |

The pictures show a bridge partly printed.

### Bridge global fill

Prints the lines of a bridge with holes in a single sweep, so every line goes next to the one before it. Without it, the areas around a hole are filled one after the other. It works like the [Global Fill]({{L23}}) of top and bottom surfaces, and takes a little longer for the same reason: the nozzle travels over the holes.

| Global fill off | Global fill on |
|---|---|
| {{I21}} | {{I22}} |

The pictures show a bridge partly printed.

It is available for Rectilinear, also where Auto picks it. One-way Rectilinear and Contour Concentric already print this way, and Spiral Inset goes around the holes.

## Thick bridges

{{M4}}

When enabled, bridge extrusion uses a line height equal to the nozzle diameter.  
{{I23}}  
This improves the strength and reliability of bridges, allowing you to span longer distances; however, it may produce a rougher surface finish.  
Disabling this option can improve bridge appearance, but it is recommended only for shorter spans or when using large nozzles.  
It's recommended to enable this option for internal bridges, as it increases their reliability when printed over sparse infill.

**Thick wave bridges** is for the [waves]({{L24}}). Enabled by default, their lines are round and thicker than the layer, laid closer than they are wide so that each one melts into the one before it. Disabled, waves use the same lines as the other external bridges, which follow Thick external bridges.

## Extra bridge layers

{{M5}}
This option enables the generation of an extra bridge layer over bridges.

Extra bridge layers help improve bridge appearance and reliability, as the solid infill is better supported. This is especially useful in fast printers, where the bridge and solid infill speeds vary greatly. The extra bridge layer results in reduced pillowing on top surfaces, as well as reduced separation of the external bridge layer from its surrounding perimeters.

It is generally recommended to set this to at least **External bridge only**, unless specific issues with the sliced model are found.

**Options:**

- **Disabled** - does not generate second bridge layers. This is the default and is set for compatibility purposes.
- **External bridge only** - generates second bridge layers for external-facing bridges only. Please note that small bridges that are shorter or narrower than the set number of perimeters will be skipped as they would not benefit from a second bridge layer. If generated, the second bridge layer will be extruded parallel to the first bridge layer to reinforce the bridge strength.
- **Internal bridge only** - generates second bridge layers for internal bridges over sparse infill only. Please note that the internal bridges count towards the top shell layer count of your model. The second internal bridge layer will be extruded as close to perpendicular to the first as possible. If multiple regions in the same island, with varying bridge angles are present, the last region of that island will be selected as the angle reference.
- **Apply to all** - generates second bridge layers for both internal and external-facing bridges.

## Filter out small internal bridges

{{M6}}
This option can help reduce pillowing on top surfaces in heavily slanted or curved models.

By default, small internal bridges are filtered out and the internal solid infill is printed directly over the sparse infill. This works well in most cases, speeding up printing without too much compromise on top surface quality.

However, in heavily slanted or curved models, especially where too low a sparse infill density is used, this may result in curling of the unsupported solid infill, causing pillowing.

Enabling limited filtering or no filtering will print an internal bridge layer over slightly unsupported internal solid infill. The options below control the sensitivity of the filtering, i.e. they control where internal bridges are created:

- **Filter:** enables this option. This is the default behavior and works well in most cases.
- **Limited filtering:** creates internal bridges on heavily slanted surfaces while avoiding unnecessary bridges. This works well for most difficult models.
- **No filtering:** creates internal bridges on every potential internal overhang. This option is useful for heavily slanted top surface models; however, in most cases, it creates too many unnecessary bridges.

## Bridge Counterbore hole

{{M7}}
When printing counterbore holes, the unsupported area can lead to sagging or poor surface quality. Also, the perimeters of the counterbore hole may not be printed correctly, leading to gaps or weak points in the structure.

This option creates bridges for counterbore holes, allowing them to be printed without support.  
Available modes include:

- **None:** No bridge is created.  
  {{I24}}
- **Partially bridged:** Only a part of the unsupported area will be bridged, creating a supporting layer for the next layer.  
  {{I25}}
- **Sacrificial layer:** A full sacrificial bridge layer is created. This will close the counterbore hole, allowing the next layer to be printed without sagging. The sacrificial layer must be broken through after printing.  
  {{I26}}
