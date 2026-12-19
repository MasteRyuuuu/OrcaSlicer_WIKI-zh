# Welcome to the OrcaSlicer Wiki

OrcaSlicer is a powerful open source slicer for FFF (FDM) 3D Printers. This wiki page aims to provide an detailed explanation of the slicer settings, how to get the most out of them as well as how to calibrate and setup your printer.

{{T1}}

> [!NOTE]
> Please consider contributing to the wiki following the [How to contribute to the wiki]({{L1}}) guide.

## Printer Settings

{{I120}}  
{{I1}} Settings related to the 3D printer hardware and its configuration.

- Basic Information
    - [{{I2}} Printable space]({{L2}})
    - [{{I3}} Advanced]({{L3}})
    - [{{I4}} Belt printer]({{L4}})
    - [{{I5}} Machine frame transforms]({{L5}})
    - [{{I6}} Cooling Fan]({{L6}})
    - [{{I7}} Extruder Clearance]({{L7}})
    - [{{I8}} Adaptive bed mesh]({{L8}})
    - [{{I9}} Accessory]({{L9}})
- [{{I10}} Machine G_Code]({{L10}})
- Multimaterial
    - [{{I11}} Multimaterial setup]({{L11}})
    - [{{I12}} Wipe tower]({{L12}})
    - [{{I13}} Single extruder multi_material parameters]({{L13}})
    - [{{I14}} Advanced]({{L14}})
    - [{{I15}} IDEX/IQEX Configuration]({{L15}})
- Extruder
    - [{{I16}} Basic Information]({{L16}})
    - [{{I17}} Retraction]({{L17}})
        - [{{I18}} Retraction when switching materials]({{L18}})
    - [{{I19}} Z_Hop]({{L19}})
- [{{I20}} Motion ability]({{L20}})

## Material Settings

{{I121}}  
{{I21}} Settings related to the 3D printing material.

- Material settings
    - [{{I22}} Basic Information]({{L21}})
    - [{{I23}} Flow Ratio and Pressure Advance]({{L22}})
    - [{{I24}} Material temperatures]({{L23}})
        - [{{I25}} Print Chamber temperature]({{L24}})
        - [{{I26}} Print temperature]({{L25}})
        - [{{I27}} Bed temperature]({{L26}})
    - [{{I28}} Volumetric Speed limitation]({{L27}})
- [{{I29}} Material Cooling]({{L28}})
- [{{I30}} Setting Overrides]({{L29}})
- [{{I31}} Advanced]({{L30}})
- [{{I32}} Multimaterial]({{L31}})
- [{{I33}} Dependencies]({{L32}})

## Process Settings

{{I122}}  
{{I34}} Settings related to the 3D printing process.

### Quality Settings

{{I123}}  
{{I35}} Settings related to print quality and aesthetics.

- [{{I36}} Layer Height Settings]({{L33}})
- [{{I37}} Line Width Settings]({{L34}})
- [{{I38}} Seam Settings]({{L35}})
- [{{I39}} Precision]({{L36}})
- [{{I40}} Ironing]({{L37}})
- [{{I41}} Z Contouring]({{L38}})
- [{{I42}} Wall generator]({{L39}})
- [{{I43}} Walls and surfaces]({{L40}})
- [{{I44}} Bridging]({{L41}})
- [{{I45}} Overhangs]({{L42}})

### Strength Settings

{{I124}}  
{{I46}} Settings related to print strength and durability.

- [{{I47}} Walls]({{L43}})
- [{{I48}} Top and Bottom Shells]({{L44}})
- [{{I49}} Infill]({{L45}})
    - [{{I50}} Fill Patterns]({{L46}})
        - [Patterns Quick Reference Table Guide]({{L47}})
    - [{{I51}} Template Metalanguage for infill rotation]({{L48}})
- [{{I52}} Advanced]({{L49}})

### Speed Settings

{{I125}}  
{{I53}} Settings related to print speed and movement.

- [{{I54}} Initial Layer Speed]({{L50}})
- [{{I55}} Other Layers Speed]({{L51}})
- [{{I56}} Overhang Speed]({{L52}})
- [{{I57}} Travel Speed]({{L53}})
- [{{I58}} Acceleration]({{L54}})
- [{{I59}} Jerk (XY)]({{L55}})
- [{{I60}} Advanced / Extrusion rate smoothing]({{L56}})

### Support Settings

{{I126}}  
{{I61}} Settings related to support structures and their properties.

- [{{I62}} Support]({{L57}})
- [{{I63}} Raft]({{L58}})
- [{{I64}} Support Filament]({{L59}})
- [{{I65}} Support Ironing]({{L60}})
- [{{I66}} Advanced]({{L61}})
- [{{I67}} Tree Supports]({{L62}})

### Multimaterial Settings

{{I127}}  
{{I68}} Settings related to multimaterial printing.

> [!NOTE]
> This tab is only shown when the filament list has more than one filament, or the printer is a Bambu Lab printer.

- [{{I69}} Multicolor]({{L63}})
- [{{I70}} Filament for Features]({{L64}})
- [{{I71}} Prime Tower]({{L65}})
- [{{I72}} Ooze Prevention]({{L66}})
- [{{I73}} Flush Options]({{L67}})
- [{{I74}} Advanced]({{L68}})

### Others Settings

{{I128}}  
{{I75}} Settings related to various other print settings.

- [{{I76}} Skirt]({{L69}})
- [{{I77}} Brim]({{L70}})
- [{{I78}} Special Mode]({{L71}})
- [{{I79}} Fuzzy Skin]({{L72}})
- [{{I80}} G-Code Output]({{L73}})
- [{{I81}} Post Processing Scripts]({{L74}})
- [{{I82}} Notes]({{L75}})

## Design

{{I83}} Parametric CAD inside the slicer: sketch, constrain, build solids and send them to the plate. Experimental, and switched on in [Preferences]({{L76}}).

- [Design Tab]({{L77}})
    - [Sketching]({{L78}})
    - [Modeling Tools]({{L79}})
    - [Design Keyboard Shortcuts]({{L80}})

## Prepare

{{I84}} First steps to prepare your model/s for printing.

- Right-Click Menu
    - [STL Transformation]({{L81}})
        - [Simplify model]({{L82}})
        - [Fix model]({{L83}})
    - [Precise Seam]({{L84}})
    - Work In Progress...
- Toolbar
    - [Basic]({{L85}})
        - [{{I85}} Add Objects]({{L86}})
        - [{{I86}} Add Plate]({{L87}})
        - [{{I87}} Measure Tool]({{L88}})
    - [{{I88}} Auto Orient]({{L89}})
    - [{{I89}} Auto Arrange]({{L90}})
    - [{{I90}} Object Set]({{L91}})
        - [{{I91}} Add/Remove Instances]({{L92}})
        - [{{I92}} Split to Objects]({{L93}})
        - [{{I93}} Split to Parts]({{L94}})
    - [{{I94}} Variable Layer Height]({{L95}})
    - [Object Manipulation]({{L96}})
        - [{{I95}} Move]({{L97}})
        - [{{I96}} Rotate]({{L98}})
        - [{{I97}} Scale]({{L99}})
        - [{{I98}} Lay on Face]({{L100}})
    - [{{I99}} Cutting Tool]({{L101}})
    - [{{I100}} Mesh Boolean]({{L102}})
    - Painting/Marking Tools
        - [{{I101}} Support Painting]({{L103}})
        - [{{I102}} Seam Painting]({{L104}})
        - [{{I103}} Paint-on fuzzy skin]({{L105}})
        - [{{I104}} Color Painting]({{L106}})
        - [Texture Displacement]({{L107}})
            - [UV Editor]({{L108}})
            - [Pro Mode]({{L109}})
        - [Image]({{L110}})
        - [{{I105}} Emboss]({{L111}})
        - [{{I106}} Brim Ears Painting]({{L112}})
    - [Assembly Tools]({{L113}})
        - [{{I107}} Assemble]({{L114}})
        - [{{I108}} Assembly View]({{L115}})

## Calibrations

{{I109}} The [Calibration Guide]({{L116}}) outlines Orca’s key calibration tests and their suggested order of execution.

- [{{I110}} Temperature]({{L117}})
- [{{I111}} Volumetric Speed]({{L118}})
- [{{I112}} Pressure Advance]({{L119}})
- [{{I113}} Flow Ratio]({{L120}})
- [{{I114}} Retraction]({{L121}})
- Advanced:
    - [{{I115}} Cornering (Jerk & Junction Deviation)]({{L122}})
    - [{{I116}} Input Shaping]({{L123}})
        - [VFA]({{L124}})
    - [{{I117}} Adaptive Pressure Advance]({{L125}})
- [{{I118}} Tolerance]({{L126}})

## General Settings

- [Import and Export]({{L127}})
- [Modes]({{L128}})
- [Option Types]({{L129}})
- [Keyboard Shortcuts]({{L130}})
- [Transfer or Discard Changes popup dialog]({{L131}})
- [User Profiles]({{L132}})
- [Troubleshoot Center]({{L133}})

## Command Line Interface

OrcaSlicer can run headless from the command line for automation, batch processing, and CI pipelines.

- [CLI Mode]({{L134}})
- [Actions]({{L135}})
- [Transform]({{L136}})
- [Misc]({{L137}})

## Plugins

- [Getting Started]({{L138}})
- [Local Plugins]({{L139}})
- [Cloud Plugins]({{L140}})
- [Plugin Types]({{L141}})
- [Managing Plugins]({{L142}})

## Speed Dial

- [Speed Dial]({{L143}})

## Publishing 3MF

- [What does Publish 3MF do?]({{L144}})
- [For creators]({{L145}})

## Guides

- How to:
    - [Use mixed with different nozzle sizes]({{L146}})
    - [Calibrate Your Printer]({{L147}})
    - [Print on a Belt Printer]({{L148}})
    - [Print in Parallel on an IDEX/IQEX Printer]({{L149}})
    - [Create Profiles]({{L150}})
    - [Download Pull Requests Artifacts for Testing]({{L151}})

## Release Notes

See the [all releases]({{L152}}) overview, or jump straight to a version:

- [OrcaSlicer V2.5.4]({{L153}})
- [OrcaSlicer V2.5.3]({{L154}})
- [OrcaSlicer V2.5.2]({{L155}})
- [OrcaSlicer V2.5.1]({{L156}})
- [OrcaSlicer V2.5.0]({{L157}})
- [OrcaSlicer V2.5.0 RC]({{L158}})
- [OrcaSlicer V2.5.0 Beta]({{L159}})
- [OrcaSlicer V2.5.0 Alpha]({{L160}})
- [OrcaSlicer V2.4.2]({{L161}})
- [OrcaSlicer V2.4.1]({{L162}})
- [OrcaSlicer V2.4.0]({{L163}})
- [OrcaSlicer V2.4.0 Beta]({{L164}})
- [OrcaSlicer V2.4.0 Alpha]({{L165}})

## Developer Section

{{I119}} This is a documentation from someone exploring the code and is by no means complete or even completely accurate. Please edit the parts you might find inaccurate. This is probably going to be helpful nonetheless.

- [How to contribute]({{L166}})
- [How to build OrcaSlicer]({{L167}})
    - [Windows]({{L168}})
    - [macOS]({{L169}})
    - [Linux]({{L170}})
    - [Compiler caching]({{L171}})
- [How to run tests]({{L172}})
- [How to run the clang-tidy check]({{L173}})
- [Localization and translation guide]({{L174}})
    - [Glossary]({{L175}})
- [How to create profiles]({{L176}})
- [How to contribute to the wiki]({{L177}})
- [Preset, PresetBundle and PresetCollection]({{L178}})
- [Plater, Sidebar, Tab, ComboBox]({{L179}})
- Plugin Development
    - [Plugin System Overview]({{L180}})
    - [Plugin Development]({{L181}})
    - API Reference
        - [Registry]({{L182}})
        - [Host]({{L183}})
        - [Host UI]({{L184}})
        - [Script]({{L185}})
        - [Printer Agent]({{L186}})
        - [Lifecycle Events]({{L187}})
        - [Pages]({{L188}})
        - [Resource Texture]({{L189}})
        - [Resource Printer Asset]({{L190}})
        - [Slicing Pipeline]({{L191}})
    - [Plugin Audit Hook]({{L192}})
- [Placeholders and Expressions]({{L193}})
- [Slicing Call Hierarchy]({{L194}})
