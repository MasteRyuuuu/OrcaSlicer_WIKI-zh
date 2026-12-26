# Patterns

Patterns determine how material is distributed within a print. Different patterns can affect strength, flexibility and print speed using the same density setting.  
The infill pattern also impacts the uniformity of the layer times, since the patterns may be constant, or present significant variations between adjacent layers.

There is no one-size-fits-all solution, as the best pattern depends on the specific print and its requirements.

Many patterns may look similar and have similar overall specifications, but they can behave very differently in practice.  
As with most settings in 3D printing, experience is the best way to determine which pattern works best for your specific needs.

> [!TIP]
> Quickly compare patterns with the [Patterns Quick Reference Table]({{L1}}).

## Analysis parameters

The ratings are the mean of a 100 mm cube, a 3DBenchy and the Stanford bunny, sliced on a Qidi Q2 with a 0.4 mm nozzle, the 0.20mm Standard profile and QIDI PLA Rapido at 5, 15, 30 and 50% sparse infill density, measuring only the sparse infill and the travel in the layers that print it, and compared with each other on the same model and density. The patterns that only print solid infill are measured on their internal solid infill at 100% and rated against the other solid infill patterns. See the [Patterns Quick Reference]({{L2}}) for how the analysis was made.

### Strength

- **X-Y Direction**: The strength of the print in the "Horizontal" X-Y plane. Affected by the pattern's connections between walls, contact between layers, and path.
- **Z Direction**: The strength of the print in the "Vertical" Z direction. Affected by contact between layers.

### Material Usage

Not all patterns use the same amount of material due to their **Density Calculations** and adjustments to the paths.  
This leads to patterns that do not use the specified percentage but rather variations of it.

### Print Time

Print time can vary significantly between patterns due to differences in their pathing and infill strategies.  
Some patterns may complete faster due to more efficient use of the print head's movement, while others may take longer due to more complex paths.

> [!NOTE]
> These are OrcaSlicer's own time estimates, the ones its preview shows.  
> A printer's real times can differ, especially with complex patterns.

### Layer Time Variability

Layer time variability refers to the differences in time it takes to print each layer of a pattern. Some patterns may have consistent layer times, while others may experience significant fluctuations. These variations can potentially impact the outer appearance of the print due to differences in cooling and material flow between layers.  
It is measured on the cube alone, whose layers all have the same shape, so that the changes come from the pattern and not from the model.

{{I1}}

### Slicing Time

How long OrcaSlicer takes to slice each run and write its G-code, from the command line and one run at a time. Patterns with more and shorter lines take longer to generate, order and write.  
It depends on the computer, so only the comparison between patterns applies.

### G-code Size

The size of each run's G-code file. Patterns made of many short moves give larger files, which take longer to send to the printer.

### Multiline

The patterns that support [Fill Multiline]({{L3}}) are also rated with 2 and 3 lines. **Print Time** is rated like the pattern's own, against the other patterns printed with one line, followed by how much faster or slower it is than the same pattern printed with one line on the same model and density.  
The patterns with a [Strategy]({{L4}}) are also rated with the strategies their default does not use: Non-Crossing with 1 line, and Crossing with 2 and 3 lines. All of them are compared with the default single line, which is Crossing.

## Monotonic

[Rectilinear]({{L5}}) in a uniform direction for a smoother visual surface.

- **Strength**
    - **Horizontal (X-Y):** Normal {{I2}}
    - **Vertical (Z):** Normal {{I3}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** Normal {{I4}}
    - **Print Time:** Low {{I5}}
        - **Material/Time (Higher better):** Normal-High {{I6}}
        - **Layer time Variability:** None
    - **Slicing Time:** Low {{I7}}
    - **G-code Size:** Extra-Low {{I8}}
- **Extra:**
    - **[Multiline]({{L6}}):** N/A
    - **[Symmetric infill Y axis]({{L7}}):** N/A
    - **[Smooth Factor]({{L8}}):** N/A
- **Applies to:**
    - **[Solid Infill]({{L9}})**
    - **[Surface]({{L10}})**

{{I9}}

## Monotonic line

[Monotonic]({{L11}}) but avoids overlapping with the perimeter, reducing excess material at joints. May introduce visible seams and increase print time.

- **Strength**
    - **Horizontal (X-Y):** Normal {{I10}}
    - **Vertical (Z):** Normal {{I11}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** Normal {{I12}}
    - **Print Time:** Normal-Low {{I13}}
        - **Material/Time (Higher better):** Normal-High {{I14}}
        - **Layer time Variability:** None
    - **Slicing Time:** Low {{I15}}
    - **G-code Size:** Extra-Low {{I16}}
- **Extra:**
    - **[Multiline]({{L12}}):** N/A
    - **[Symmetric infill Y axis]({{L13}}):** N/A
    - **[Smooth Factor]({{L14}}):** N/A
- **Applies to:**
    - **[Solid Infill]({{L15}})**
    - **[Surface]({{L16}})**

{{I17}}

## Rectilinear

Parallel lines spaced according to infill density. Each layer is printed perpendicular to the previous, resulting in low vertical bonding. Consider using [Zig Zag]({{L17}}) infill instead.

- **Strength**
    - **Horizontal (X-Y):** Normal-Low {{I18}}
    - **Vertical (Z):** Low {{I19}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** Normal {{I20}}
    - **Print Time:** Normal-Low {{I21}}
        - **Material/Time (Higher better):** Normal-High {{I22}}
        - **Layer time Variability:** None
    - **Slicing Time:** Normal-Low {{I23}}
    - **G-code Size:** Extra-Low {{I24}}
- **Extra:**
    - **[Multiline]({{L18}}):** [Classic]({{L19}})
        - **2 lines:** Print Time Normal-Low {{I25}} (4% Faster over single line)
        - **3 lines:** Print Time Normal-Low {{I26}} (6% Faster over single line)
    - **[Symmetric infill Y axis]({{L20}}):** No
    - **[Smooth Factor]({{L21}}):** No
- **Applies to:**
    - **[Sparse Infill]({{L22}})**
    - **[Solid Infill]({{L23}})**
    - **[Surface]({{L24}})**
    - **[Ironing]({{L25}})**
    - **[Support Base]({{L26}})**
    - **[Support Interface]({{L27}})**

{{I27}}

## Aligned Rectilinear

Parallel lines spaced by the infill spacing, each layer printed in the same direction as the previous layer. Good horizontal strength perpendicular to the lines, but very poor in the parallel direction.
Recommended with layer anchoring to improve non-perpendicular strength.

- **Strength**
    - **Horizontal (X-Y):** Normal-Low {{I28}}
    - **Vertical (Z):** Normal {{I29}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** Normal {{I30}}
    - **Print Time:** Normal-Low {{I31}}
        - **Material/Time (Higher better):** Normal-High {{I32}}
        - **Layer time Variability:** None
    - **Slicing Time:** Normal-Low {{I33}}
    - **G-code Size:** Extra-Low {{I34}}
- **Extra:**
    - **[Multiline]({{L28}}):** [Classic]({{L29}})
        - **2 lines:** Print Time Normal-Low {{I35}} (4% Faster over single line)
        - **3 lines:** Print Time Normal-Low {{I36}} (6% Faster over single line)
    - **[Symmetric infill Y axis]({{L30}}):** No
    - **[Smooth Factor]({{L31}}):** No
- **Applies to:**
    - **[Sparse Infill]({{L32}})**
    - **[Solid Infill]({{L33}})**
    - **[Surface]({{L34}})**

{{I37}}

## Zig Zag

Similar to [rectilinear]({{L35}}), with a consistent pattern between layers.

- **Strength**
    - **Horizontal (X-Y):** Normal-Low {{I38}}
    - **Vertical (Z):** Low {{I39}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** Normal {{I40}}
    - **Print Time:** Normal-Low {{I41}}
        - **Material/Time (Higher better):** Normal-High {{I42}}
        - **Layer time Variability:** None
    - **Slicing Time:** Normal-Low {{I43}}
    - **G-code Size:** Extra-Low {{I44}}
- **Extra:**
    - **[Multiline]({{L36}}):** No
    - **[Symmetric infill Y axis]({{L37}}):** Yes
    - **[Smooth Factor]({{L38}}):** No
- **Applies to:**
    - **[Sparse Infill]({{L39}})**

{{I45}}

## Cross Zag

{{M1}}
Similar to [Zig Zag]({{L40}}), but each layer is shifted by the **Infill shift step** parameter.

- **Strength**
    - **Horizontal (X-Y):** Normal {{I46}}
    - **Vertical (Z):** Low {{I47}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** Normal {{I48}}
    - **Print Time:** Normal-Low {{I49}}
        - **Material/Time (Higher better):** Normal-High {{I50}}
        - **Layer time Variability:** None
    - **Slicing Time:** Normal-Low {{I51}}
    - **G-code Size:** Extra-Low {{I52}}
- **Extra:**
    - **[Multiline]({{L41}}):** No
    - **[Symmetric infill Y axis]({{L42}}):** Yes
    - **[Smooth Factor]({{L43}}):** No
- **Applies to:**
    - **[Sparse Infill]({{L44}})**

{{I53}}

## Locked Zag

{{M2}}
Version of [Zig Zag]({{L45}}) that adds extra skin.
When using this fill, you can individually modify the density of the skeleton and skin, as well as the size of the skin and how much interconnection there is between the skin and the skeleton (a lock depth of 50% of the skin depth is recommended).  
**Skin line width** and **Skeleton line width** set the line width of the skin and skeleton paths. If expressed as a %, they are computed over the nozzle diameter.  
The **Infill shift step** of [Cross Zag]({{L46}}) also applies to Locked Zag, but it only shifts the skin. The skeleton is not shifted.

- **Strength**
    - **Horizontal (X-Y):** Normal-Low {{I54}}
    - **Vertical (Z):** Normal-Low {{I55}}
- **Density Calculation:** Similar to [Zig Zag]({{L47}}).
Skeleton density * (Infill area - Skin area + Lock depth area) + (Skin density * Skin area).
    - **Material Usage:** Ultra-High {{I56}}
    - **Print Time:** Extra-High {{I57}}
        - **Material/Time (Higher better):** Normal {{I58}}
        - **Layer time Variability:** None
    - **Slicing Time:** Normal {{I59}}
    - **G-code Size:** Normal-High {{I60}}
- **Extra:**
    - **[Multiline]({{L48}}):** No
    - **[Symmetric infill Y axis]({{L49}}):** Yes
    - **[Smooth Factor]({{L50}}):** No
- **Applies to:**
    - **[Sparse Infill]({{L51}})**

{{I61}}

## Line

Similar to [rectilinear]({{L52}}), but each line is slightly rotated to improve print speed.

- **Strength**
    - **Horizontal (X-Y):** Low {{I62}}
    - **Vertical (Z):** Low {{I63}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** Normal {{I64}}
    - **Print Time:** Normal-Low {{I65}}
        - **Material/Time (Higher better):** High {{I66}}
        - **Layer time Variability:** None
    - **Slicing Time:** Normal-Low {{I67}}
    - **G-code Size:** Extra-Low {{I68}}
- **Extra:**
    - **[Multiline]({{L53}}):** No
    - **[Symmetric infill Y axis]({{L54}}):** No
    - **[Smooth Factor]({{L55}}):** No
- **Applies to:**
    - **[Sparse Infill]({{L56}})**

{{I69}}

## Grid

Two sets of perpendicular lines on every layer, forming a grid. Overlapping points may cause noise or artifacts.

- **Strength**
    - **Horizontal (X-Y):** High {{I70}}
    - **Vertical (Z):** High {{I71}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** Normal {{I72}}
    - **Print Time:** Normal-Low {{I73}}
        - **Material/Time (Higher better):** Normal-High {{I74}}
        - **Layer time Variability:** None
    - **Slicing Time:** Normal-Low {{I75}}
    - **G-code Size:** Extra-Low {{I76}}
- **Extra:**
    - **[Multiline]({{L57}}):** [Crossing]({{L58}}) or [Non-Crossing]({{L59}}), by [Strategy]({{L60}})
        - **Crossing 2 lines:** Print Time Normal-Low {{I77}} (2% Slower over single Crossing line)
        - **Crossing 3 lines:** Print Time Normal-Low {{I78}} (Same as single Crossing line)
        - **Non-Crossing 1 line:** Print Time High {{I79}} (119% Slower over single Crossing line)
        - **Non-Crossing 2 lines:** Print Time High {{I80}} (78% Slower over single Crossing line)
        - **Non-Crossing 3 lines:** Print Time Normal-High {{I81}} (57% Slower over single Crossing line)
    - **[Symmetric infill Y axis]({{L61}}):** No
    - **[Smooth Factor]({{L62}}):** [Non-Crossing]({{L63}}) only
- **Applies to:**
    - **[Sparse Infill]({{L64}})**
    - **[Support Interface]({{L65}})**

{{I82}}

## Triangles

Triangle-based grid, offering strong X-Y strength but with triple overlaps at intersections.

- **Strength**
    - **Horizontal (X-Y):** High {{I83}}
    - **Vertical (Z):** Normal {{I84}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** Normal {{I85}}
    - **Print Time:** Normal-Low {{I86}}
        - **Material/Time (Higher better):** Normal-High {{I87}}
        - **Layer time Variability:** None
    - **Slicing Time:** Normal-Low {{I88}}
    - **G-code Size:** Extra-Low {{I89}}
- **Extra:**
    - **[Multiline]({{L66}}):** [Crossing]({{L67}}) or [Non-Crossing]({{L68}}), by [Strategy]({{L69}})
        - **Crossing 2 lines:** Print Time Normal-Low {{I90}} (Same as single Crossing line)
        - **Crossing 3 lines:** Print Time Normal-Low {{I91}} (1% Faster over single Crossing line)
        - **Non-Crossing 1 line:** Print Time Normal-High {{I92}} (55% Slower over single Crossing line)
        - **Non-Crossing 2 lines:** Print Time Normal {{I93}} (32% Slower over single Crossing line)
        - **Non-Crossing 3 lines:** Print Time Normal-Low {{I94}} (21% Slower over single Crossing line)
    - **[Symmetric infill Y axis]({{L70}}):** No
    - **[Smooth Factor]({{L71}}):** [Non-Crossing]({{L72}}) only
- **Applies to:**
    - **[Sparse Infill]({{L73}})**

{{I95}}

## Tri-hexagon

Similar to the [triangles]({{L74}}) pattern but offset to prevent triple overlaps at intersections. This design combines triangles and hexagons, providing excellent X-Y strength.

- **Strength**
    - **Horizontal (X-Y):** High {{I96}}
    - **Vertical (Z):** Normal-High {{I97}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** Normal {{I98}}
    - **Print Time:** Low {{I99}}
        - **Material/Time (Higher better):** Normal-High {{I100}}
        - **Layer time Variability:** None
    - **Slicing Time:** Normal-Low {{I101}}
    - **G-code Size:** Extra-Low {{I102}}
- **Extra:**
    - **[Multiline]({{L75}}):** [Crossing]({{L76}}) or [Non-Crossing]({{L77}}), by [Strategy]({{L78}})
        - **Crossing 2 lines:** Print Time Normal-Low {{I103}} (2% Slower over single Crossing line)
        - **Crossing 3 lines:** Print Time Low {{I104}} (2% Faster over single Crossing line)
        - **Non-Crossing 1 line:** Print Time High {{I105}} (131% Slower over single Crossing line)
        - **Non-Crossing 2 lines:** Print Time High {{I106}} (87% Slower over single Crossing line)
        - **Non-Crossing 3 lines:** Print Time Normal-High {{I107}} (61% Slower over single Crossing line)
    - **[Symmetric infill Y axis]({{L79}}):** No
    - **[Smooth Factor]({{L80}}):** [Non-Crossing]({{L81}}) only
- **Applies to:**
    - **[Sparse Infill]({{L82}})**

{{I108}}

## Cubic

3D cube pattern with corners facing down, distributing force in all directions. Triangles in the horizontal plane provide good X-Y strength.

- **Strength**
    - **Horizontal (X-Y):** High {{I109}}
    - **Vertical (Z):** High {{I110}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** Normal {{I111}}
    - **Print Time:** Normal-Low {{I112}}
        - **Material/Time (Higher better):** Normal-High {{I113}}
        - **Layer time Variability:** Unnoticeable
    - **Slicing Time:** Normal-Low {{I114}}
    - **G-code Size:** Extra-Low {{I115}}
- **Extra:**
    - **[Multiline]({{L83}}):** [Crossing]({{L84}}) or [Non-Crossing]({{L85}}), by [Strategy]({{L86}})
        - **Crossing 2 lines:** Print Time Normal-Low {{I116}} (Same as single Crossing line)
        - **Crossing 3 lines:** Print Time Low {{I117}} (2% Faster over single Crossing line)
        - **Non-Crossing 1 line:** Print Time High {{I118}} (107% Slower over single Crossing line)
        - **Non-Crossing 2 lines:** Print Time Normal-High {{I119}} (69% Slower over single Crossing line)
        - **Non-Crossing 3 lines:** Print Time Normal-High {{I120}} (51% Slower over single Crossing line)
    - **[Symmetric infill Y axis]({{L87}}):** No
    - **[Smooth Factor]({{L88}}):** [Non-Crossing]({{L89}}) only
- **Applies to:**
    - **[Sparse Infill]({{L90}})**

{{I121}}

## Adaptive Cubic

[Cubic]({{L91}}) pattern with adaptive density: denser near walls, sparser in the center. Saves material and time while maintaining strength, ideal for large prints.

- **Strength**
    - **Horizontal (X-Y):** Normal-High {{I122}}
    - **Vertical (Z):** Normal-High {{I123}}
- **Density Calculation:** Same as [Cubic]({{L92}}) but reduced in the center
    - **Material Usage:** Low {{I124}}
    - **Print Time:** Low {{I125}}
        - **Material/Time (Higher better):** Normal-Low {{I126}}
        - **Layer time Variability:** Possibly Noticeable
    - **Slicing Time:** Normal {{I127}}
    - **G-code Size:** Extra-Low {{I128}}
- **Extra:**
    - **[Multiline]({{L93}}):** [Crossing]({{L94}}) or [Non-Crossing]({{L95}}), by [Strategy]({{L96}})
        - **Crossing 2 lines:** Print Time Low {{I129}} (8% Slower over single Crossing line)
        - **Crossing 3 lines:** Print Time Low {{I130}} (7% Slower over single Crossing line)
        - **Non-Crossing 1 line:** Print Time Normal-Low {{I131}} (51% Slower over single Crossing line)
        - **Non-Crossing 2 lines:** Print Time Normal-Low {{I132}} (50% Slower over single Crossing line)
        - **Non-Crossing 3 lines:** Print Time Normal-Low {{I133}} (46% Slower over single Crossing line)
    - **[Symmetric infill Y axis]({{L97}}):** No
    - **[Smooth Factor]({{L98}}):** No
- **Applies to:**
    - **[Sparse Infill]({{L99}})**

{{I134}}

## Quarter Cubic

[Cubic]({{L100}}) pattern with extra internal divisions, improving X-Y strength.

- **Strength**
    - **Horizontal (X-Y):** High {{I135}}
    - **Vertical (Z):** High {{I136}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** Normal {{I137}}
    - **Print Time:** Normal-Low {{I138}}
        - **Material/Time (Higher better):** Normal-High {{I139}}
        - **Layer time Variability:** Unnoticeable
    - **Slicing Time:** Normal {{I140}}
    - **G-code Size:** Extra-Low {{I141}}
- **Extra:**
    - **[Multiline]({{L101}}):** [Crossing]({{L102}}) or [Non-Crossing]({{L103}}), by [Strategy]({{L104}})
        - **Crossing 2 lines:** Print Time Normal-Low {{I142}} (2% Slower over single Crossing line)
        - **Crossing 3 lines:** Print Time Normal-Low {{I143}} (2% Faster over single Crossing line)
        - **Non-Crossing 1 line:** Print Time High {{I144}} (102% Slower over single Crossing line)
        - **Non-Crossing 2 lines:** Print Time Normal-High {{I145}} (65% Slower over single Crossing line)
        - **Non-Crossing 3 lines:** Print Time Normal {{I146}} (45% Slower over single Crossing line)
    - **[Symmetric infill Y axis]({{L105}}):** No
    - **[Smooth Factor]({{L106}}):** [Non-Crossing]({{L107}}) only
- **Applies to:**
    - **[Sparse Infill]({{L108}})**

{{I147}}

## Support Cubic

Support Cubic is a variation of the [Cubic]({{L109}}) infill pattern that is specifically designed to support top layers. It uses more material than Lightning infill but provides better strength. Nevertheless, it is still a low-density infill pattern.

- **Strength**
    - **Horizontal (X-Y):** Low {{I148}}
    - **Vertical (Z):** Low {{I149}}
- **Density Calculation:** % of layer before top shell layers
    - **Material Usage:** Low {{I150}}
    - **Print Time:** Low {{I151}}
        - **Material/Time (Higher better):** Normal-Low {{I152}}
        - **Layer time Variability:** Likely Noticeable
    - **Slicing Time:** Normal-Low {{I153}}
    - **G-code Size:** Extra-Low {{I154}}
- **Extra:**
    - **[Multiline]({{L110}}):** [Crossing]({{L111}}) or [Non-Crossing]({{L112}}), by [Strategy]({{L113}})
        - **Crossing 2 lines:** Print Time Low {{I155}} (23% Slower over single Crossing line)
        - **Crossing 3 lines:** Print Time Low {{I156}} (35% Slower over single Crossing line)
        - **Non-Crossing 1 line:** Print Time Low {{I157}} (34% Slower over single Crossing line)
        - **Non-Crossing 2 lines:** Print Time Low {{I158}} (55% Slower over single Crossing line)
        - **Non-Crossing 3 lines:** Print Time Low {{I159}} (71% Slower over single Crossing line)
    - **[Symmetric infill Y axis]({{L114}}):** No
    - **[Smooth Factor]({{L115}}):** No
- **Applies to:**
    - **[Sparse Infill]({{L116}})**

{{I160}}

## Lightning

{{M3}}
Ultra-fast, ultra-low material infill. Designed for speed and efficiency, ideal for quick prints or non-structural prototypes.

### Overhang Angle

Similar to the [overhang]({{L117}}) angle used for support generation, but specifically for Lightning infill.  
It determines how far the infill can extend from walls before needing support.

### Prune Angle

Controls how aggressively short/unsupported branches of the Lightning infill are pruned.  
A higher angle will result in more pruning, while a lower angle will keep longer branches.

### Straightening Angle

Limits how far junctions in the Lightning infill can be moved to straighten lines.  
Using a low value will result in a low lateral distortion between layers, but may cause more pruning.  
A higher value will allow for more straightening, improving strength but increasing lateral distortion.

{{I161}}  
{{I162}}  
{{I163}}

- **Strength**
    - **Horizontal (X-Y):** Low {{I164}}
    - **Vertical (Z):** Low {{I165}}
- **Density Calculation:** % of layer before top shell layers
    - **Material Usage:** Ultra-Low {{I166}}
    - **Print Time:** Extra-Low {{I167}}
        - **Material/Time (Higher better):** Extra-Low {{I168}}
        - **Layer time Variability:** Likely Noticeable
    - **Slicing Time:** Normal {{I169}}
    - **G-code Size:** Extra-Low {{I170}}
- **Extra:**
    - **[Multiline]({{L118}}):** [Classic]({{L119}})
        - **2 lines:** Print Time Extra-Low {{I171}} (21% Faster over single line)
        - **3 lines:** Print Time Extra-Low {{I172}} (25% Faster over single line)
    - **[Symmetric infill Y axis]({{L120}}):** No
    - **[Smooth Factor]({{L121}}):** Yes
- **Applies to:**
    - **[Sparse Infill]({{L122}})**
    - **[Support Base]({{L123}})**

{{I173}}

## Honeycomb

Hexagonal pattern balancing strength and material use. Double walls in each hexagon increase material consumption.

- **Strength**
    - **Horizontal (X-Y):** High {{I174}}
    - **Vertical (Z):** High {{I175}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** Normal-High {{I176}}
    - **Print Time:** Ultra-High {{I177}}
        - **Material/Time (Higher better):** Low {{I178}}
        - **Layer time Variability:** None
    - **Slicing Time:** Normal-High {{I179}}
    - **G-code Size:** Extra-High {{I180}}
- **Extra:**
    - **[Multiline]({{L124}}):** [Classic]({{L125}})
        - **2 lines:** Print Time Extra-High {{I181}} (19% Faster over single line)
        - **3 lines:** Print Time High {{I182}} (30% Faster over single line)
    - **[Symmetric infill Y axis]({{L126}}):** No
    - **[Smooth Factor]({{L127}}):** Yes
- **Applies to:**
    - **[Sparse Infill]({{L128}})**
    - **[Support Base]({{L129}})**

{{I183}}

## 3D Honeycomb

This infill tries to generate a printable honeycomb structure by printing squares and octagons maintaining a vertical angle high enough to maintain contact with the previous layer.

### Fill pattern tops

{{M4}}

The square at the top of each cell is left open by default. This option covers those squares.

Whenever the pattern changes its print direction, extra lines are bridged across the squares of the previous layer. This is added on top of the normal pattern, which keeps its structural stability.

- **Disabled (default):** the squares are left open.
- **Enabled:** the squares are covered.

The option is only shown when the [Sparse infill pattern]({{L130}}) is **3D Honeycomb** and the [Sparse infill density]({{L131}}) is above 0%.

Useful for:

- **Functional parts**, for example keeping two channels (air and water) separate.
- **Artistic prints** where the upper surface of the pattern should be filled in.

> [!NOTE]
> It is disabled by default because the direction reversals and non-extrusion moves needed to cover the squares substantially slow down the print.

Behavior with other settings:

- **[Fill Multiline]({{L132}}):** the cover is not multiplied by the number of lines. It is printed as a single zigzag pass, built up over as many layers as there are lines and changing direction on every layer.
- **Density:** the squares get smaller as the density increases (and larger with more [Fill Multiline]({{L133}}) lines). When a square is too small to fit a cover line, none is generated, so the option has no effect at high densities.
- **Line spacing:** the cover lines are intentionally closer together than the line width, so the squares close without gaps.

> [!NOTE]
> The covers are bridges, and small pinholes can remain in them. Test your print if it must be airtight or watertight.

- **Strength**
    - **Horizontal (X-Y):** Normal-High {{I184}}
    - **Vertical (Z):** Normal-High {{I185}}
- **Density Calculation:** Unknown
    - **Material Usage:** Normal-Low {{I186}}
    - **Print Time:** Ultra-High {{I187}}
        - **Material/Time (Higher better):** Low {{I188}}
        - **Layer time Variability:** Unnoticeable
    - **Slicing Time:** Normal-High {{I189}}
    - **G-code Size:** Ultra-High {{I190}}
- **Extra:**
    - **[Multiline]({{L134}}):** [Non-Crossing]({{L135}})
        - **2 lines:** Print Time High {{I191}} (20% Faster over single line)
        - **3 lines:** Print Time High {{I192}} (30% Faster over single line)
    - **[Symmetric infill Y axis]({{L136}}):** No
    - **[Smooth Factor]({{L137}}):** Yes
- **Applies to:**
    - **[Sparse Infill]({{L138}})**

{{I193}}

## Lateral Honeycomb

{{M5}}
Vertical honeycomb pattern with acceptable torsional stiffness, developed for low-density structures like wings. An improvement over [Lateral Lattice]({{L139}}), it offers the same performance at lower densities. This infill includes an **Infill overhang angle** parameter to improve the contact between layers and reduce the risk of delamination.

- **Strength**
    - **Horizontal (X-Y):** Normal-Low {{I194}}
    - **Vertical (Z):** Normal-Low {{I195}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** Normal {{I196}}
    - **Print Time:** Normal-Low {{I197}}
        - **Material/Time (Higher better):** Normal-High {{I198}}
        - **Layer time Variability:** Possibly Noticeable
    - **Slicing Time:** Normal-Low {{I199}}
    - **G-code Size:** Extra-Low {{I200}}
- **Extra:**
    - **[Multiline]({{L140}}):** [Classic]({{L141}})
        - **2 lines:** Print Time Low {{I201}} (7% Faster over single line)
        - **3 lines:** Print Time Low {{I202}} (10% Faster over single line)
    - **[Symmetric infill Y axis]({{L142}}):** No
    - **[Smooth Factor]({{L143}}):** No
- **Applies to:**
    - **[Sparse Infill]({{L144}})**

{{I203}}

## Lateral Lattice

{{M6}}
Low-strength pattern with good flexibility. You can adjust **Angle 1** and **Angle 2** to optimize the infill for your specific model. Each angle sets the tilt in the Z direction of one of the two sets of lattice elements. 0° is vertical.

- **Strength**
    - **Horizontal (X-Y):** Normal-Low {{I204}}
    - **Vertical (Z):** Low {{I205}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** Normal {{I206}}
    - **Print Time:** Normal-Low {{I207}}
        - **Material/Time (Higher better):** Normal-High {{I208}}
        - **Layer time Variability:** Unnoticeable
    - **Slicing Time:** Normal-Low {{I209}}
    - **G-code Size:** Extra-Low {{I210}}
- **Extra:**
    - **[Multiline]({{L145}}):** [Classic]({{L146}})
        - **2 lines:** Print Time Low {{I211}} (8% Faster over single line)
        - **3 lines:** Print Time Low {{I212}} (10% Faster over single line)
    - **[Symmetric infill Y axis]({{L147}}):** No
    - **[Smooth Factor]({{L148}}):** No
- **Applies to:**
    - **[Sparse Infill]({{L149}})**

{{I213}}

## Cross Hatch

Similar to [Gyroid]({{L150}}) but with linear patterns, creating weak points at internal corners.
Easier to slice but consider using [TPMS-D]({{L151}}) or [Gyroid]({{L152}}) for better strength and flexibility.

- **Strength**
    - **Horizontal (X-Y):** Normal-High {{I214}}
    - **Vertical (Z):** Normal-High {{I215}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** Normal {{I216}}
    - **Print Time:** Normal-High {{I217}}
        - **Material/Time (Higher better):** Normal-Low {{I218}}
        - **Layer time Variability:** Likely Noticeable
    - **Slicing Time:** Normal {{I219}}
    - **G-code Size:** Normal {{I220}}
- **Extra:**
    - **[Multiline]({{L153}}):** [Classic]({{L154}})
        - **2 lines:** Print Time Normal {{I221}} (12% Faster over single line)
        - **3 lines:** Print Time Normal-Low {{I222}} (18% Faster over single line)
    - **[Symmetric infill Y axis]({{L155}}):** No
    - **[Smooth Factor]({{L156}}):** Yes
- **Applies to:**
    - **[Sparse Infill]({{L157}})**

{{I223}}

## TPMS-D

Triply Periodic Minimal Surface (Schwarz Diamond). Hybrid between [Cross Hatch]({{L158}}) and [Gyroid]({{L159}}), combining rigidity and smooth transitions. Isotropic and strong in all directions. This geometry is faster to slice than Gyroid, but slower than Cross Hatch.

- **Strength**
    - **Horizontal (X-Y):** High {{I224}}
    - **Vertical (Z):** High {{I225}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** Normal {{I226}}
    - **Print Time:** High {{I227}}
        - **Material/Time (Higher better):** Low {{I228}}
        - **Layer time Variability:** Possibly Noticeable
    - **Slicing Time:** High {{I229}}
    - **G-code Size:** Ultra-High {{I230}}
- **Extra:**
    - **[Multiline]({{L160}}):** [Classic]({{L161}})
        - **2 lines:** Print Time Normal-High {{I231}} (14% Faster over single line)
        - **3 lines:** Print Time Normal {{I232}} (22% Faster over single line)
    - **[Symmetric infill Y axis]({{L162}}):** No
    - **[Smooth Factor]({{L163}}):** No
    - **[Adaptive Density]({{L164}}):** Yes
- **Applies to:**
    - **[Sparse Infill]({{L165}})**

{{I233}}

## TPMS-FK

Triply Periodic Minimal Surface (Fischer–Koch S) pattern. Its smooth, continuous geometry resembles trabecular bone microstructure, offering a balance between rigidity and energy absorption. Compared to [TPMS-D]({{L166}}), it has more complex curvature, which can improve load distribution and shock absorption in functional parts.

- **Strength**
    - **Horizontal (X-Y):** Normal-High {{I234}}
    - **Vertical (Z):** Normal-High {{I235}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** Normal {{I236}}
    - **Print Time:** Extra-High {{I237}}
        - **Material/Time (Higher better):** Low {{I238}}
        - **Layer time Variability:** Possibly Noticeable
    - **Slicing Time:** High {{I239}}
    - **G-code Size:** Ultra-High {{I240}}
- **Extra:**
    - **[Multiline]({{L167}}):** [Classic]({{L168}})
        - **2 lines:** Print Time High {{I241}} (21% Faster over single line)
        - **3 lines:** Print Time Normal-High {{I242}} (31% Faster over single line)
    - **[Symmetric infill Y axis]({{L169}}):** No
    - **[Smooth Factor]({{L170}}):** No
    - **[Adaptive Density]({{L171}}):** Yes
- **Applies to:**
    - **[Sparse Infill]({{L172}})**

{{I243}}

## Adaptive TPMS

[Gyroid]({{L173}}), [TPMS-D]({{L174}}) and [TPMS-FK]({{L175}}) can grade their density inside the object: fine cells next to the walls and the top and bottom surfaces, where the infill supports the shells, growing continuously towards the center of the object, where they save material and print time.

### Adaptive Density

{{M7}}
Grades the Gyroid and TPMS infill inside the object: its cells grow from the surface of the object towards its center. The [Sparse infill density]({{L176}}) is used at the surface and the [Interior Density]({{L177}}) at the center.

| Mode | Follows | Use it for |
| --- | --- | --- |
| Disabled | Nothing: the regular pattern at the sparse infill density. | |
| Distance warp | The distance to the nearest surface, with one continuous pattern warped around the lobe centers. | A smooth, connected concentric grading; the pattern is sheared in plates and long parts, and long parts are graded partly along their length. |
| Smooth blend | The distance to the nearest surface, with the patterns of neighboring densities blended into each other. | A concentric grading without steps; small loops where the densities blend. |
| Stepped shells | The distance to the nearest surface, including the top and bottom, like concentric shells: each shell gets the regular pattern at its density, about 1.5 times apart, with its lines joined along the shell. | A concentric grading with an undistorted pattern; the density changes in steps. |
| Lobes | The whole 3D shape of the object, including its top and bottom: every lobe, a part joined to the rest by a narrower neck, towards its own center. | Most objects. |
| Normal Z | Each section of the object normal to Z, so the density does not change with the height. | Profiles extruded along Z, like tall prisms and tubes. |
| Normal Y, Normal X | Each section of the object normal to that axis, so the density does not change along it. | Profiles extruded along X or Y, like beams and bars lying on the bed. |

- The object is measured from its slices, so holes, negative parts and the union of overlapping parts are taken into account.
- Every separate body of the object, and every lobe of a body joined to the rest by a neck, like two united spheres, is graded towards its own center, its deepest point. The neck between two lobes is graded halfway. With Lobes, the center of a tall object is at its middle height, so the infill is sparsest there and not along its whole height.
- The lines stay continuous: the pattern is scaled around the center, with round cells at the center and cells flattened along the surface near it.
- The parts that the center cannot reach in a straight line, like the far side of the hole of a ring, keep the sparse infill density.
- In Distance warp, Smooth blend and Stepped shells the interior density is at the point farthest from the surface, so a tall object keeps its whole core sparse and a plate is graded through its thickness. On spheres and cubes, Distance warp is the same as Lobes.
- Smooth blend and Stepped shells print more lines than their target where their densities meet, along the shells or where the patterns blend, so they save less material than Lobes for the same densities.
- In the Normal modes every section is graded the same way within its own outline. Along the axis, the cells keep the interior density, so near the surface they are stretched along the axis. With Normal X or Y, the layers next to the sides stay at the sparse infill density.
- The Gyroid [Z-buckling bias optimization]({{L178}}) does not apply to adaptive infill.
- At a [Sparse infill density]({{L179}}) of 100% the sparse infill is printed solid, so the adaptive options are hidden.
- Objects made only of parts thinner than the field grid cells (0.5 mm, up to a few mm for very large objects) use the regular pattern.

### Interior Density

{{M8}}
Density of the adaptive infill at the center of the object.  
It can also be higher than the sparse infill density, to make the core denser than the surface.

### Adaptive Gradient

{{M9}}
How the density changes from the surface (depth `0`) to the center of the object (depth `1`), where `S` is the sparse infill density and `I` the interior density:

| Gradient | Density at depth `t` | Behavior |
| --- | --- | --- |
| Linear | `S + (I - S) × t` | Changes at a constant rate. |
| Quadratic | `S + (I - S) × t²` | Stays close to the sparse infill density near the surface and changes faster towards the center. Uses the most material when the surface is denser. |
| Exponential | `S × (I / S)ᵗ` | Changes quickly just below the surface and levels off towards the center. Uses the least material when the surface is denser. |

## Gyroid

Mathematical, isotropic surface providing equal strength in all directions. Excellent for strong, flexible prints and resin filling due to its interconnected structure. Since it does not contain straight lines over long stretches, it helps reduce warping, as the material's contraction is distributed along its curved lines. This pattern may require more time to slice because of all the points needed to generate each curve. If your model has complex geometry, consider using a simpler infill pattern like [TPMS-D]({{L180}}) or [Cross Hatch]({{L181}}).

### Gyroid Optimized

{{M10}}

Tightens the gyroid wave along the Z (vertical) axis at low infill density to shorten the effective vertical column length and improve Z-axis compression buckling resistance. Filament use is preserved. No effect at ~30% sparse infill density and above. Only applies when Sparse infill pattern is set to Gyroid.

- **Strength**
    - **Horizontal (X-Y):** High {{I244}}
    - **Vertical (Z):** High {{I245}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** Normal-Low {{I246}}
    - **Print Time:** Extra-High {{I247}}
        - **Material/Time (Higher better):** Low {{I248}}
        - **Layer time Variability:** Unnoticeable
    - **Slicing Time:** High {{I249}}
    - **G-code Size:** Ultra-High {{I250}}
- **Extra:**
    - **[Multiline]({{L182}}):** [Classic]({{L183}})
        - **2 lines:** Print Time High {{I251}} (17% Faster over single line)
        - **3 lines:** Print Time Normal-High {{I252}} (29% Faster over single line)
    - **[Symmetric infill Y axis]({{L184}}):** No
    - **[Smooth Factor]({{L185}}):** No
    - **[Adaptive Density]({{L186}}):** Yes
- **Applies to:**
    - **[Sparse Infill]({{L187}})**

{{I253}}

## Concentric

Fills the area with progressively smaller versions of the outer contour, creating a concentric pattern. Ideal for 100% infill or flexible prints.

> [!IMPORTANT]
> NEW FEATURE: **Square corners and loops that follow the hole on solid surfaces**  
> Available in: [Nightly builds]({{L188}}).

On solid surfaces, the loops follow the shape of the surface: square inner corners, like those of a frame, stay square, and on most surfaces with one hole the loops blend from the shape of the edge into that of the hole. Elsewhere they use variable line widths, as in the [Arachne]({{L189}}) wall generator, to fill the gaps that fixed-width loops would leave.

- **Strength**
    - **Horizontal (X-Y):** Low {{I254}}
    - **Vertical (Z):** Normal {{I255}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** High {{I256}}
    - **Print Time:** Normal {{I257}}
        - **Material/Time (Higher better):** High {{I258}}
        - **Layer time Variability:** None
    - **Slicing Time:** Normal-Low {{I259}}
    - **G-code Size:** High {{I260}}
- **Extra:**
    - **[Multiline]({{L190}}):** [Classic]({{L191}})
        - **2 lines:** Print Time Normal-High {{I261}} (18% Slower over single line)
        - **3 lines:** Print Time High {{I262}} (25% Slower over single line)
    - **[Symmetric infill Y axis]({{L192}}):** No
    - **[Smooth Factor]({{L193}}):** Yes
- **Applies to:**
    - **[Sparse Infill]({{L194}})**
    - **[Solid Infill]({{L195}})**
    - **[Surface]({{L196}})**
    - **[Ironing]({{L197}})**
    - **[Support Interface]({{L198}})**

{{I263}}

## Contour Concentric

> [!IMPORTANT]
> NEW FEATURE: **Contour Concentric**  
> Available in: [Nightly builds]({{L199}}).

Version of [Concentric]({{L200}}) that follows only the outer contour of the surface. Its loops keep the shape of the outside: they stop at a hole and continue on its other side, instead of bending around it.  
On a surface without holes, it prints the same as Concentric.

On top and bottom surfaces, the order of the loops is set by [Fill Order]({{L201}}) and [Global Fill]({{L202}}).

> [!NOTE]
> Where the edge of a hole runs parallel to the loops, a gap narrower than one line can remain. [Apply gap fill]({{L203}}) closes it.

- **Strength**
    - **Horizontal (X-Y):** Low {{I264}}
    - **Vertical (Z):** Normal {{I265}}
- **Density Calculation:** Same as [Concentric]({{L204}}).
    - **Material Usage:** Normal {{I266}}
    - **Print Time:** Normal-Low {{I267}}
        - **Material/Time (Higher better):** Normal {{I268}}
        - **Layer time Variability:** None
    - **Slicing Time:** Normal-Low {{I269}}
    - **G-code Size:** Normal {{I270}}
- **Extra:**
    - **[Multiline]({{L205}}):** N/A
    - **[Symmetric infill Y axis]({{L206}}):** N/A
    - **[Smooth Factor]({{L207}}):** N/A
- **Applies to:**
    - **[Solid Infill]({{L208}})**
    - **[Surface]({{L209}})**
    - **[External Bridges]({{L210}})**

| [Concentric]({{L211}}) | Contour Concentric |
|---|---|
| {{I271}} | {{I272}} |

## Spiral Inset

Version of [Concentric]({{L212}}) that joins its loops into one continuous spiral: each loop is cut short and runs straight into the next loop inside it, instead of being printed as a separate closed loop.

The outer end of the spiral is at a convex corner of the outer loop, preferably one close to a right angle, and each loop inside it continues from the point nearest to the end of the loop outside it.  
The step from one loop to the next is extruded, not traveled. When the next loop cannot be reached with a short step inside the surface (it belongs to another island, is more than four loop spacings away, or the step would cross a hole or a notch), the spiral ends and a new one starts.

On solid top and bottom surfaces, the loops use variable line widths, as in the [Arachne]({{L213}}) wall generator, to fill the gaps that fixed-width loops would leave. A surface with square inner corners, like a frame, keeps them square, and a surface with one hole gets loops that blend from the shape of its edge into that of the hole, so either can print as one spiral.  
Internal solid infill, support interfaces and surfaces below 100% density use fixed-width loops, and a short line into the center fills the small hole the innermost loop can leave there.  
On top and bottom surfaces, the direction of the spiral is set by [Fill Order]({{L214}}).

- **Strength**
    - **Horizontal (X-Y):** Low {{I273}}
    - **Vertical (Z):** Normal {{I274}}
- **Density Calculation:** Same as [Concentric]({{L215}}).
    - **Material Usage:** Normal {{I275}}
    - **Print Time:** Normal-Low {{I276}}
        - **Material/Time (Higher better):** Normal {{I277}}
        - **Layer time Variability:** None
    - **Slicing Time:** Low {{I278}}
    - **G-code Size:** Normal-Low {{I279}}
- **Extra:**
    - **[Multiline]({{L216}}):** N/A
    - **[Symmetric infill Y axis]({{L217}}):** N/A
    - **[Smooth Factor]({{L218}}):** N/A
- **Applies to:**
    - **[Solid Infill]({{L219}})**
    - **[Surface]({{L220}})**
    - **[External Bridges]({{L221}})**
    - **[Support Interface]({{L222}})**

## Hilbert Curve

Hilbert Curve is a space-filling curve that can be used to create a continuous infill pattern. It is known for its aesthetic appeal and ability to fill space efficiently.
Print speed is very low due to the complexity of the path, which can lead to longer print times. It is not recommended for structural parts but can be used for aesthetic purposes.

- **Strength**
    - **Horizontal (X-Y):** Low {{I280}}
    - **Vertical (Z):** Normal {{I281}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** Normal {{I282}}
    - **Print Time:** Extra-High {{I283}}
        - **Material/Time (Higher better):** Low {{I284}}
        - **Layer time Variability:** None
    - **Slicing Time:** Normal-High {{I285}}
    - **G-code Size:** High {{I286}}
- **Extra:**
    - **[Multiline]({{L223}}):** [Classic]({{L224}})
        - **2 lines:** Print Time High {{I287}} (20% Faster over single line)
        - **3 lines:** Print Time Normal-High {{I288}} (31% Faster over single line)
    - **[Symmetric infill Y axis]({{L225}}):** No
    - **[Smooth Factor]({{L226}}):** Yes
- **Applies to:**
    - **[Sparse Infill]({{L227}})**
    - **[Solid Infill]({{L228}})**
    - **[Surface]({{L229}})**

{{I289}}

## Archimedean Chords

Spiral pattern that fills the area with concentric arcs, creating a smooth and continuous infill. Can be filled with resin thanks to its interconnected hollow structure, which allows the resin to flow through it and cure properly.

- **Strength**
    - **Horizontal (X-Y):** Low {{I290}}
    - **Vertical (Z):** Normal {{I291}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** Normal {{I292}}
    - **Print Time:** Normal-Low {{I293}}
        - **Material/Time (Higher better):** Normal-High {{I294}}
        - **Layer time Variability:** None
    - **Slicing Time:** Normal-High {{I295}}
    - **G-code Size:** Extra-High {{I296}}
- **Extra:**
    - **[Multiline]({{L230}}):** [Classic]({{L231}})
        - **2 lines:** Print Time Low {{I297}} (3% Faster over single line)
        - **3 lines:** Print Time Low {{I298}} (7% Faster over single line)
    - **[Symmetric infill Y axis]({{L232}}):** No
    - **[Smooth Factor]({{L233}}):** No
- **Applies to:**
    - **[Sparse Infill]({{L234}})**
    - **[Solid Infill]({{L235}})**
    - **[Surface]({{L236}})**

{{I299}}

## Octagram Spiral

Aesthetic pattern with low strength and high print time.

- **Strength**
    - **Horizontal (X-Y):** Low {{I300}}
    - **Vertical (Z):** Normal {{I301}}
- **Density Calculation:**  % of  total infill volume
    - **Material Usage:** Normal {{I302}}
    - **Print Time:** Normal {{I303}}
        - **Material/Time (Higher better):** Normal-Low {{I304}}
        - **Layer time Variability:** None
    - **Slicing Time:** Normal {{I305}}
    - **G-code Size:** Low {{I306}}
- **Extra:**
    - **[Multiline]({{L237}}):** [Classic]({{L238}})
        - **2 lines:** Print Time Normal {{I307}} (4% Faster over single line)
        - **3 lines:** Print Time Normal-Low {{I308}} (9% Faster over single line)
    - **[Symmetric infill Y axis]({{L239}}):** No
    - **[Smooth Factor]({{L240}}):** Yes
- **Applies to:**
    - **[Sparse Infill]({{L241}})**
    - **[Solid Infill]({{L242}})**
    - **[Surface]({{L243}})**

{{I309}}
