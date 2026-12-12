## Patterns Quick Reference

| - | Pattern | Strength | Material Usage | Print Time | Layer time Variability | Multiline | Multiline 2 / 3 lines<br>Material, Time |
|---|---|---|---|---|---|---|---|
| {{I1}} | [Monotonic]({{L1}}) | X-Y: {{I31}}<br> Z: {{I32}} | {{I33}} | {{I34}} | {{I35}} | N/A | - |
| {{I2}} | [Monotonic line]({{L2}}) | X-Y: {{I36}}<br> Z: {{I37}} | {{I38}} | {{I39}} | {{I40}} | N/A | - |
| {{I3}} | [Rectilinear]({{L3}}) | X-Y: {{I41}}<br> Z: {{I42}} | {{I43}} | {{I44}} | {{I45}} | [Classic]({{L4}}) | 2: {{I46}} {{I47}}<br> 3: {{I48}} {{I49}} |
| {{I4}} | [Aligned Rectilinear]({{L5}}) | X-Y: {{I50}}<br> Z: {{I51}} | {{I52}} | {{I53}} | {{I54}} | [Classic]({{L6}}) | 2: {{I55}} {{I56}}<br> 3: {{I57}} {{I58}} |
| {{I5}} | [Zig Zag]({{L7}}) | X-Y: {{I59}}<br> Z: {{I60}} | {{I61}} | {{I62}} | {{I63}} | No | - |
| {{I6}} | [Cross Zag]({{L8}}) | X-Y: {{I64}}<br> Z: {{I65}} | {{I66}} | {{I67}} | {{I68}} | No | - |
| {{I7}} | [Locked Zag]({{L9}}) | X-Y: {{I69}}<br> Z: {{I70}} | {{I71}} | {{I72}} | {{I73}} | No | - |
| {{I8}} | [Line]({{L10}}) | X-Y: {{I74}}<br> Z: {{I75}} | {{I76}} | {{I77}} | {{I78}} | No | - |
| {{I9}} | [Grid]({{L11}}) | X-Y: {{I79}}<br> Z: {{I80}} | {{I81}} | {{I82}} | {{I83}} | [Crossing]({{L12}})<br>[Non-Crossing]({{L13}}) | Crossing 2: {{I84}} {{I85}}<br> Crossing 3: {{I86}} {{I87}}<br> Non-Crossing 2: {{I88}} {{I89}}<br> Non-Crossing 3: {{I90}} {{I91}} |
| {{I10}} | [Triangles]({{L14}}) | X-Y: {{I92}}<br> Z: {{I93}} | {{I94}} | {{I95}} | {{I96}} | [Crossing]({{L15}})<br>[Non-Crossing]({{L16}}) | Crossing 2: {{I97}} {{I98}}<br> Crossing 3: {{I99}} {{I100}}<br> Non-Crossing 2: {{I101}} {{I102}}<br> Non-Crossing 3: {{I103}} {{I104}} |
| {{I11}} | [Tri-hexagon]({{L17}}) | X-Y: {{I105}}<br> Z: {{I106}} | {{I107}} | {{I108}} | {{I109}} | [Crossing]({{L18}})<br>[Non-Crossing]({{L19}}) | Crossing 2: {{I110}} {{I111}}<br> Crossing 3: {{I112}} {{I113}}<br> Non-Crossing 2: {{I114}} {{I115}}<br> Non-Crossing 3: {{I116}} {{I117}} |
| {{I12}} | [Cubic]({{L20}}) | X-Y: {{I118}}<br> Z: {{I119}} | {{I120}} | {{I121}} | {{I122}} | [Crossing]({{L21}})<br>[Non-Crossing]({{L22}}) | Crossing 2: {{I123}} {{I124}}<br> Crossing 3: {{I125}} {{I126}}<br> Non-Crossing 2: {{I127}} {{I128}}<br> Non-Crossing 3: {{I129}} {{I130}} |
| {{I13}} | [Adaptive Cubic]({{L23}}) | X-Y: {{I131}}<br> Z: {{I132}} | {{I133}} | {{I134}} | {{I135}} | [Crossing]({{L24}})<br>[Non-Crossing]({{L25}}) | Crossing 2: {{I136}} {{I137}}<br> Crossing 3: {{I138}} {{I139}}<br> Non-Crossing 2: {{I140}} {{I141}}<br> Non-Crossing 3: {{I142}} {{I143}} |
| {{I14}} | [Quarter Cubic]({{L26}}) | X-Y: {{I144}}<br> Z: {{I145}} | {{I146}} | {{I147}} | {{I148}} | [Crossing]({{L27}})<br>[Non-Crossing]({{L28}}) | Crossing 2: {{I149}} {{I150}}<br> Crossing 3: {{I151}} {{I152}}<br> Non-Crossing 2: {{I153}} {{I154}}<br> Non-Crossing 3: {{I155}} {{I156}} |
| {{I15}} | [Support Cubic]({{L29}}) | X-Y: {{I157}}<br> Z: {{I158}} | {{I159}} | {{I160}} | {{I161}} | [Crossing]({{L30}})<br>[Non-Crossing]({{L31}}) | Crossing 2: {{I162}} {{I163}}<br> Crossing 3: {{I164}} {{I165}}<br> Non-Crossing 2: {{I166}} {{I167}}<br> Non-Crossing 3: {{I168}} {{I169}} |
| {{I16}} | [Lightning]({{L32}}) | X-Y: {{I170}}<br> Z: {{I171}} | {{I172}} | {{I173}} | {{I174}} | [Classic]({{L33}}) | 2: {{I175}} {{I176}}<br> 3: {{I177}} {{I178}} |
| {{I17}} | [Honeycomb]({{L34}}) | X-Y: {{I179}}<br> Z: {{I180}} | {{I181}} | {{I182}} | {{I183}} | [Classic]({{L35}}) | 2: {{I184}} {{I185}}<br> 3: {{I186}} {{I187}} |
| {{I18}} | [3D Honeycomb]({{L36}}) | X-Y: {{I188}}<br> Z: {{I189}} | {{I190}} | {{I191}} | {{I192}} | [Non-Crossing]({{L37}}) | 2: {{I193}} {{I194}}<br> 3: {{I195}} {{I196}} |
| {{I19}} | [Lateral Honeycomb]({{L38}}) | X-Y: {{I197}}<br> Z: {{I198}} | {{I199}} | {{I200}} | {{I201}} | [Classic]({{L39}}) | 2: {{I202}} {{I203}}<br> 3: {{I204}} {{I205}} |
| {{I20}} | [Lateral Lattice]({{L40}}) | X-Y: {{I206}}<br> Z: {{I207}} | {{I208}} | {{I209}} | {{I210}} | [Classic]({{L41}}) | 2: {{I211}} {{I212}}<br> 3: {{I213}} {{I214}} |
| {{I21}} | [Cross Hatch]({{L42}}) | X-Y: {{I215}}<br> Z: {{I216}} | {{I217}} | {{I218}} | {{I219}} | [Classic]({{L43}}) | 2: {{I220}} {{I221}}<br> 3: {{I222}} {{I223}} |
| {{I22}} | [TPMS-D]({{L44}}) | X-Y: {{I224}}<br> Z: {{I225}} | {{I226}} | {{I227}} | {{I228}} | [Classic]({{L45}}) | 2: {{I229}} {{I230}}<br> 3: {{I231}} {{I232}} |
| {{I23}} | [TPMS-FK]({{L46}}) | X-Y: {{I233}}<br> Z: {{I234}} | {{I235}} | {{I236}} | {{I237}} | [Classic]({{L47}}) | 2: {{I238}} {{I239}}<br> 3: {{I240}} {{I241}} |
| {{I24}} | [Gyroid]({{L48}}) | X-Y: {{I242}}<br> Z: {{I243}} | {{I244}} | {{I245}} | {{I246}} | [Classic]({{L49}}) | 2: {{I247}} {{I248}}<br> 3: {{I249}} {{I250}} |
| {{I25}} | [Concentric]({{L50}}) | X-Y: {{I251}}<br> Z: {{I252}} | {{I253}} | {{I254}} | {{I255}} | [Classic]({{L51}}) | 2: {{I256}} {{I257}}<br> 3: {{I258}} {{I259}} |
| {{I26}} | [Contour Concentric]({{L52}}) | X-Y: {{I260}}<br> Z: {{I261}} | {{I262}} | {{I263}} | {{I264}} | N/A | - |
| {{I27}} | [Spiral Inset]({{L53}}) | X-Y: {{I265}}<br> Z: {{I266}} | {{I267}} | {{I268}} | {{I269}} | N/A | - |
| {{I28}} | [Hilbert Curve]({{L54}}) | X-Y: {{I270}}<br> Z: {{I271}} | {{I272}} | {{I273}} | {{I274}} | [Classic]({{L55}}) | 2: {{I275}} {{I276}}<br> 3: {{I277}} {{I278}} |
| {{I29}} | [Archimedean Chords]({{L56}}) | X-Y: {{I279}}<br> Z: {{I280}} | {{I281}} | {{I282}} | {{I283}} | [Classic]({{L57}}) | 2: {{I284}} {{I285}}<br> 3: {{I286}} {{I287}} |
| {{I30}} | [Octagram Spiral]({{L58}}) | X-Y: {{I288}}<br> Z: {{I289}} | {{I290}} | {{I291}} | {{I292}} | [Classic]({{L59}}) | 2: {{I293}} {{I294}}<br> 3: {{I295}} {{I296}} |

> [!NOTE]
> These estimates are the mean of a 100 mm cube, a 3DBenchy and the Stanford bunny, sliced on a Qidi Q2 with a 0.4 mm nozzle, the 0.20mm Standard profile and QIDI PLA Rapido at 5, 15, 30 and 50% sparse infill density, measuring only the sparse infill and the travel in the layers that print it. The patterns that only print solid infill are measured at 100% on their internal solid infill and compared with the other patterns used as solid infill. Layer time variability comes from the cube alone.  
> They **WILL NOT** be the same for all models and only serve as a standard guideline.

> [!TIP]
> You can see how this analysis was made in [infill-analysis]({{L60}}) folder:
>
> - [infill_analysis.py]({{L61}}) slices a 100 mm cube and OrcaSlicer's 3DBenchy and Stanford bunny with every pattern and density with the OrcaSlicer CLI, changing the profile settings listed in it, and rates the material usage, print time and layer time variability above from its [statistics]({{L62}}).
> - [infill_patterns.csv]({{L63}}) holds the strength ratings, which are set by hand.
> - [infill_analysis_results.csv]({{L64}}) holds the measured values, and [infill_analysis_runs.csv]({{L65}}) those of every slice.
