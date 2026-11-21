## Patterns Quick Reference

| - | Pattern | Strength | Material Usage | Print Time | Layer time Variability | Multiline | Multiline 2 / 3 lines<br>Material, Time |
|---|---|---|---|---|---|---|---|
| {{I1}} | [Monotonic]({{L1}}) | X-Y: {{I30}}<br> Z: {{I31}} | {{I32}} | {{I33}} | {{I34}} | N/A | - |
| {{I2}} | [Monotonic line]({{L2}}) | X-Y: {{I35}}<br> Z: {{I36}} | {{I37}} | {{I38}} | {{I39}} | N/A | - |
| {{I3}} | [Rectilinear]({{L3}}) | X-Y: {{I40}}<br> Z: {{I41}} | {{I42}} | {{I43}} | {{I44}} | [Classic]({{L4}}) | 2: {{I45}} {{I46}}<br> 3: {{I47}} {{I48}} |
| {{I4}} | [Aligned Rectilinear]({{L5}}) | X-Y: {{I49}}<br> Z: {{I50}} | {{I51}} | {{I52}} | {{I53}} | [Classic]({{L6}}) | 2: {{I54}} {{I55}}<br> 3: {{I56}} {{I57}} |
| {{I5}} | [Zig Zag]({{L7}}) | X-Y: {{I58}}<br> Z: {{I59}} | {{I60}} | {{I61}} | {{I62}} | No | - |
| {{I6}} | [Cross Zag]({{L8}}) | X-Y: {{I63}}<br> Z: {{I64}} | {{I65}} | {{I66}} | {{I67}} | No | - |
| {{I7}} | [Locked Zag]({{L9}}) | X-Y: {{I68}}<br> Z: {{I69}} | {{I70}} | {{I71}} | {{I72}} | No | - |
| {{I8}} | [Line]({{L10}}) | X-Y: {{I73}}<br> Z: {{I74}} | {{I75}} | {{I76}} | {{I77}} | No | - |
| {{I9}} | [Grid]({{L11}}) | X-Y: {{I78}}<br> Z: {{I79}} | {{I80}} | {{I81}} | {{I82}} | [Crossing]({{L12}})<br>[Non-Crossing]({{L13}}) | Crossing 2: {{I83}} {{I84}}<br> Crossing 3: {{I85}} {{I86}}<br> Non-Crossing 2: {{I87}} {{I88}}<br> Non-Crossing 3: {{I89}} {{I90}} |
| {{I10}} | [Triangles]({{L14}}) | X-Y: {{I91}}<br> Z: {{I92}} | {{I93}} | {{I94}} | {{I95}} | [Crossing]({{L15}})<br>[Non-Crossing]({{L16}}) | Crossing 2: {{I96}} {{I97}}<br> Crossing 3: {{I98}} {{I99}}<br> Non-Crossing 2: {{I100}} {{I101}}<br> Non-Crossing 3: {{I102}} {{I103}} |
| {{I11}} | [Tri-hexagon]({{L17}}) | X-Y: {{I104}}<br> Z: {{I105}} | {{I106}} | {{I107}} | {{I108}} | [Crossing]({{L18}})<br>[Non-Crossing]({{L19}}) | Crossing 2: {{I109}} {{I110}}<br> Crossing 3: {{I111}} {{I112}}<br> Non-Crossing 2: {{I113}} {{I114}}<br> Non-Crossing 3: {{I115}} {{I116}} |
| {{I12}} | [Cubic]({{L20}}) | X-Y: {{I117}}<br> Z: {{I118}} | {{I119}} | {{I120}} | {{I121}} | [Crossing]({{L21}})<br>[Non-Crossing]({{L22}}) | Crossing 2: {{I122}} {{I123}}<br> Crossing 3: {{I124}} {{I125}}<br> Non-Crossing 2: {{I126}} {{I127}}<br> Non-Crossing 3: {{I128}} {{I129}} |
| {{I13}} | [Adaptive Cubic]({{L23}}) | X-Y: {{I130}}<br> Z: {{I131}} | {{I132}} | {{I133}} | {{I134}} | [Crossing]({{L24}})<br>[Non-Crossing]({{L25}}) | Crossing 2: {{I135}} {{I136}}<br> Crossing 3: {{I137}} {{I138}}<br> Non-Crossing 2: {{I139}} {{I140}}<br> Non-Crossing 3: {{I141}} {{I142}} |
| {{I14}} | [Quarter Cubic]({{L26}}) | X-Y: {{I143}}<br> Z: {{I144}} | {{I145}} | {{I146}} | {{I147}} | [Crossing]({{L27}})<br>[Non-Crossing]({{L28}}) | Crossing 2: {{I148}} {{I149}}<br> Crossing 3: {{I150}} {{I151}}<br> Non-Crossing 2: {{I152}} {{I153}}<br> Non-Crossing 3: {{I154}} {{I155}} |
| {{I15}} | [Support Cubic]({{L29}}) | X-Y: {{I156}}<br> Z: {{I157}} | {{I158}} | {{I159}} | {{I160}} | [Crossing]({{L30}})<br>[Non-Crossing]({{L31}}) | Crossing 2: {{I161}} {{I162}}<br> Crossing 3: {{I163}} {{I164}}<br> Non-Crossing 2: {{I165}} {{I166}}<br> Non-Crossing 3: {{I167}} {{I168}} |
| {{I16}} | [Lightning]({{L32}}) | X-Y: {{I169}}<br> Z: {{I170}} | {{I171}} | {{I172}} | {{I173}} | [Classic]({{L33}}) | 2: {{I174}} {{I175}}<br> 3: {{I176}} {{I177}} |
| {{I17}} | [Honeycomb]({{L34}}) | X-Y: {{I178}}<br> Z: {{I179}} | {{I180}} | {{I181}} | {{I182}} | [Classic]({{L35}}) | 2: {{I183}} {{I184}}<br> 3: {{I185}} {{I186}} |
| {{I18}} | [3D Honeycomb]({{L36}}) | X-Y: {{I187}}<br> Z: {{I188}} | {{I189}} | {{I190}} | {{I191}} | [Non-Crossing]({{L37}}) | 2: {{I192}} {{I193}}<br> 3: {{I194}} {{I195}} |
| {{I19}} | [Lateral Honeycomb]({{L38}}) | X-Y: {{I196}}<br> Z: {{I197}} | {{I198}} | {{I199}} | {{I200}} | [Classic]({{L39}}) | 2: {{I201}} {{I202}}<br> 3: {{I203}} {{I204}} |
| {{I20}} | [Lateral Lattice]({{L40}}) | X-Y: {{I205}}<br> Z: {{I206}} | {{I207}} | {{I208}} | {{I209}} | [Classic]({{L41}}) | 2: {{I210}} {{I211}}<br> 3: {{I212}} {{I213}} |
| {{I21}} | [Cross Hatch]({{L42}}) | X-Y: {{I214}}<br> Z: {{I215}} | {{I216}} | {{I217}} | {{I218}} | [Classic]({{L43}}) | 2: {{I219}} {{I220}}<br> 3: {{I221}} {{I222}} |
| {{I22}} | [TPMS-D]({{L44}}) | X-Y: {{I223}}<br> Z: {{I224}} | {{I225}} | {{I226}} | {{I227}} | [Classic]({{L45}}) | 2: {{I228}} {{I229}}<br> 3: {{I230}} {{I231}} |
| {{I23}} | [TPMS-FK]({{L46}}) | X-Y: {{I232}}<br> Z: {{I233}} | {{I234}} | {{I235}} | {{I236}} | [Classic]({{L47}}) | 2: {{I237}} {{I238}}<br> 3: {{I239}} {{I240}} |
| {{I24}} | [Gyroid]({{L48}}) | X-Y: {{I241}}<br> Z: {{I242}} | {{I243}} | {{I244}} | {{I245}} | [Classic]({{L49}}) | 2: {{I246}} {{I247}}<br> 3: {{I248}} {{I249}} |
| {{I25}} | [Concentric]({{L50}}) | X-Y: {{I250}}<br> Z: {{I251}} | {{I252}} | {{I253}} | {{I254}} | [Classic]({{L51}}) | 2: {{I255}} {{I256}}<br> 3: {{I257}} {{I258}} |
| {{I26}} | [Spiral Inset]({{L52}}) | X-Y: {{I259}}<br> Z: {{I260}} | {{I261}} | {{I262}} | {{I263}} | N/A | - |
| {{I27}} | [Hilbert Curve]({{L53}}) | X-Y: {{I264}}<br> Z: {{I265}} | {{I266}} | {{I267}} | {{I268}} | [Classic]({{L54}}) | 2: {{I269}} {{I270}}<br> 3: {{I271}} {{I272}} |
| {{I28}} | [Archimedean Chords]({{L55}}) | X-Y: {{I273}}<br> Z: {{I274}} | {{I275}} | {{I276}} | {{I277}} | [Classic]({{L56}}) | 2: {{I278}} {{I279}}<br> 3: {{I280}} {{I281}} |
| {{I29}} | [Octagram Spiral]({{L57}}) | X-Y: {{I282}}<br> Z: {{I283}} | {{I284}} | {{I285}} | {{I286}} | [Classic]({{L58}}) | 2: {{I287}} {{I288}}<br> 3: {{I289}} {{I290}} |

> [!NOTE]
> These estimates are the mean of a 100 mm cube, a 3DBenchy and the Stanford bunny, sliced on a Qidi Q2 with a 0.4 mm nozzle, the 0.20mm Standard profile and QIDI PLA Rapido at 5, 15, 30 and 50% sparse infill density, measuring only the sparse infill and the travel in the layers that print it. The patterns that only print solid infill are measured at 100% on their internal solid infill and compared with the other patterns used as solid infill. Layer time variability comes from the cube alone.  
> They **WILL NOT** be the same for all models and only serve as a standard guideline.

> [!TIP]
> You can see how this analysis was made in [infill-analysis]({{L59}}) folder:
>
> - [infill_analysis.py]({{L60}}) slices a 100 mm cube and OrcaSlicer's 3DBenchy and Stanford bunny with every pattern and density with the OrcaSlicer CLI, changing the profile settings listed in it, and rates the material usage, print time and layer time variability above from its [statistics]({{L61}}).
> - [infill_patterns.csv]({{L62}}) holds the strength ratings, which are set by hand.
> - [infill_analysis_results.csv]({{L63}}) holds the measured values, and [infill_analysis_runs.csv]({{L64}}) those of every slice.
