Laser cutters, 3D printers and associated equipment at the space.

# Laser cutter and other CNC

## K40 Laser Cutter (40w)

**Status**: ✅ OPERATIONAL

> [!CAUTION]
> **DO NOT** adjust the laser power (current) knob, as this will shorten the life of the laser tube. Max laser drive current is 10mA.

### Usage

> [!IMPORTANT]
> _Make sure the exhaust fan is running when performing any cutting._

The fan does not need to be running very fast. At full speed, it will drag any loose items into the vent (eg: cut parts, small pieces of material, etc).

K40 Whisperer software is installed on the PC next to the laser cutter.

Usually recommended to raise the height of the material off the bed by 1-3mm (optimal focus point), depending on material thickness.

### Bed geometry

Max material size is 359mm x 227mm. Max cut size is 316mm x 216mm. x=0 is 26mm from left, y=0 is 2-3mm outside the material area.

### Material

Recommended to use Laser Ply or Acrylic

For cutting, max material thickness is 4mm. Will require multiple passes.

### Notes

Firstly, note that the laser cutter is really good at making lines (straight or curved, cutting or engraving) and not so great at engraving filled areas. As such, keep this in mind when creating your artwork. When doing cuts, you want to keep in mind the order of operations. Central areas usually need to be cut out first, with outside cuts done later (eg: if you're cutting out the letter O, you want to cut out the center part first before doing the outside). This can be achieved by using SVG as your file format and colouring one set of your operations in BLUE, with the rest in BLACK. If you're using DXF, it may be worth importing the file into Inkscape and then exporting it as an SVG.

When using SVG:
* Make sure you reduce the canvas size of your SVG file to match the object size. If the canvas is larger, you will not be able to move the object around on the laser cutter to match your material.
* Where possible, set your measurements and canvas size to mm, rather than pixels/DPI.
* If using pixels/DPI, make note of the DPI you are using, as it most likely will be required on import.
* Colour key:
    * RED - Vector Cut (line cutting).
    * BLUE - Vector Engrave (line engraving). Can also be used to cut if you slow down the engrave speed in K40 Whisperer (good for ordering your cuts).
    * BLACK - Raster Engrave (area engraving). Should be used for small areas if possible. Large areas can end up with issues due to alignment and/or laser power.
    * Note: All colours should be at full intensity, except possibly BLACK (for dithering).

When using DXF:
* Make sure your DXF file is ONLY the geometry of the part (no dimensions, etc).
* DXF handling treats all lines as Vector Cuts, since it cannot process colour information.
* Software cuts outside edges first, which can lead to the part dropping out of the material and losing registration for inside cuts.
    * Better here to use or convert the file to SVG (eg: using Inkscape). Make all inside cut lines BLUE (`Vector Engrave`), and all outside cuts RED (`Vector Cut`). Change the cut speed for `Vector Engrave` down to match the cut speed of `Vector Cut`. Do all the `Vector Engrave` operations first to do all the interior features till they have cut through. You can then do the outside `Vector Cut` operations to cut the outside of the part(s). This ensures the material does not move and does not require loading multiple documents (and possibly needing to manually align them).


### Resources

 - [Software Download](https://www.scorchworks.com/K40whisperer/k40whisperer.html) - At Scorchworks
 - [Software Reference Manual](https://www.scorchworks.com/K40whisperer/k40w_manual.html) - At Scorchworks
 - [Useful Reference Website](https://k40.se/) - K40 laser FAQ @ K40.se


# 3D Printers 

## Elegoo Centauri Carbon

<dl>
<dt>Status</dt><dd>✅ NOT OPERATIONAL</dd>
<dt>Nozzle</dt><dd>0.4mm</dd>
<dt>Filament</dt><dd>1.75mm PLA</dd>
<dt>Print volume</dt><dd>256x256x256mm</dd>
<dt>Cura/OrcaSlicer profile</dt><dd>Use "Elegoo Centauri Carbon" profiles in Cura/OrcaSlicer</dd>
</dl>

Default settings in Cura or OrcaSlicer pretty much just work for this printer.

Can also printer other plastics than PLA, though best to chat to someone to confirm any specifics.

### Resources
- [Product Page](https://au.elegoo.com/products/centauri-carbon)
- [Wiki](https://wiki.elegoo.com/en/Centauri-carbon)

## Voxelabs Aquilla X2

> [!IMPORTANT]
> _Printer uses a modified Cura Ender 3 V2 profile with reduced bed size and changed start/end G-code_

<dl>
<dt>Status</dt><dd>❌ NOT OPERATIONAL - Being upgraded</dd>
<dt>Nozzle</dt><dd>0.4mm</dd>
<dt>Filament</dt><dd>1.75mm PLA</dd>
<dt>Print volume</dt><dd>225x225x250mm</dd>
<dt>Cura profile</dt><dd>Use "Creality Ender-3/Ender-3 v2" as a base, edit as below, then rename as "MHV Aquila X2"</dd>
</dl>

### Profile changes

**X (Width):** 225 mm

**Y (Depth):** 225 mm

**Start G-Code**

```
; MHV Aquila X2 Custom Start G-code
G90 ; Absolute positioning
G28 ; Home
G29 ; Auto bed Level
M500 ; Save mesh to eeprom
M420 S1 ; Save and use mesh
G92 E0 ; Reset Extruder
G1 Z4.0 F3000 ; Move Z up 4mm
G1 E0.4 ; Prime the extruder
G92 E0 ; Reset Extruder
G1 X1.1 Y20 X0.28 F5000 ; Move to first prime line start
G1 X1.1 Y80 Z0.28 F1500 E10 ; Draw first prime line
G1 X1.4 Y80 Z0.28 F5000 E10 ; Move to second prime line
G1 X1.4 Y20 Z0.28 F1500 E10 ; Draw second prime line
G92 E0 ; Reset extruder
G1 Z2.0 F3000 ; Move Z up 2mm
G1 X5 Y20 Z0.3 F5000.0 ; Move over to prevent blob squish
```

**Stop G-Code**

```
; MHV Aquila X2 Custom End G-Code
G91 ; Relative positioning
G1 E-2 F2700 ; Retract 2mm
G1 E-2 Z0.2 F1600 ; Retract 2mm and move Z up 0.2mm
G1 X5 Y5 F3000 ; Wipe out
G1 Z10 ; Raise Z up 10mm
G90 ; Absolute positioning
G1 X0 Y{machine_depth} ; Present bed forwards
M106 S0 ; Fan off
M104 S0 ; Hotend off
M140 S0 ; Bed off
M84 X Y E ; Disable all steppers but Z
```

### Advanced settings

**General settings:**
- Add Machine Prefix to job name: Unticked

### Changes for "Standard Quality" settings:

**Walls:**
- Wall Thickness: 1.2mm
- Wall Ordering: Outside to Inside
- Z Seam Alignment: Sharpest Corner

**Top/Bottom:**
- Top/Bottom Thickness: 1.2mm

**Infill:**
- Connect Infill Lines: Ticked

**Travel:**
- Retract at Layer Change: Ticked
- Travel Avoid Distance: 1mm

**Support:**
- Support Structure: Tree
- Support Placement: Touching Buildplate
- Support Overhang Angle: 48°

**Build Plate Adhesion:**
- Build Plate Adhesion Type: Skirt
- Skirt Height: 1
- Skirt Distance: 5
- Skirt/Brim Minimum Length: 200

**Materials:**

These need to be set per material, after selecting.

- eSun PLA+:
    - Temp: 218-220°C
    - Retraction: 5mm

No enclosure. Marlin v2.1.3-b3 firmware. Magnetic build plate. Bed springs replaced by rubber mounts. 3DTouch bed leveling sensor. New Capricorn PTFE bowden tube.\
Cura on the PC next to the laser cutter has been set up with a suitable profile.

### Upgrade Notes
- Upgraded to Marlin v2.1.3-b3 with Marlin UI on the display.
- Enabled support for M600 filament changing during prints.

### Resources

 - [Manual](https://enfss.voxelab3dp.com/10000/software/d0e7ef9ce2588f3a87c4cae9c20aaf47.pdf) - At Voxelabs (broken link)

## Cocoon Create ModelMaker

**Status**: ✅ OPERATIONAL

Nozzle: 0.4mm. Filament: 1.75mm PLA. Print volume of 120 x 135 x 100mm. No enclosure. No heated bed. Magnetic build plate.\
Cura on the PC next to the laser cutter has been set up with a suitable profile.

### Resources

 - [Manuals and Guides](https://support.cocoonproducts.com.au/hc/en-au/sections/360000182955-Cocoon-Create-Model-Maker-3D-Printer) - At Cocoon

## Lulzbot Taz 5

**Status**: ❌ NOT OPERATIONAL - Being upgraded

### Resources
 - [Manual](https://download.lulzbot.com/TAZ/5.0.1/documentation/Manual/Manual.pdf) - At Lulzbot
 - [Quick Start Guide](https://download.lulzbot.com/TAZ/5.0.1/documentation/Quick_Start_Guide/final/quick_start_guide.pdf) - At Lulzbot

Currently not operational (needs tuning and a general service, plus construction of an enclosure).\
Nozzle: 0.5mm. Filament: 3mm PLA/ABS. Print volume of 298 x 275 x 250mm. No enclosure (currently). PEI build plate.\
Cura on the PC next to the laser cutter has been set up with a suitable profile.

## Cocoon Create 3D Pen

Nozzle: 0.7mm. Filament: 1.75mm PLA/ABS. Hand-held operation.

### Resources

 - [Manual and Getting Started](https://support.cocoonproducts.com.au/hc/en-au/sections/360000183235-Cocoon-Create-3D-Pen) - At Cocoon

## Creality CR-10S Pro V2

<dl>
<dt>Status</dt><dd>❌ RETIRED - Details kept for info purposes</dd>
<dt>Nozzle</dt><dd>0.4mm</dd>
<dt>Print volume</dt><dd>300x300x400mm</dd>
<dt>Cura profile</dt><dd>Creality CR-10S Pro</dd>
</dl>

### Intermediate (Recommended)

* Under **Support** (when enabled) change the default `Support Overhang Angle` to `46°`. This will stop Cura generating supports for 45 degree fillets and edges. The printer should be able to do 50° overhangs with 0.2mm layer heights, if not larger (actual value depends on layer height to layer width ratio).
* Under **Build Plate Adhesion**, if using `Skirt`, change `Skirt Height` to `1`.
    * The skirt prints first 10mm (adjustable) beyond the edge of the print. This will allow you to see if the plastic is adhering to the bed properly before the first layer of your object(s) start printing.

### (Advanced) 

```
G28 ;Home
G29 ;Auto bed Level
M500 ; save mesh to eeprom
M420 S1 ;Save and use mesh
```

### Resources

## Sunbeam VAC440 FoodSaver Vacuum packaging system

Used for sealing filament up with desiccant after drying so it stays dry. 28mm and 22mm wide plastic continuous pouch material available.

### Resources
 - [Instruction Booklet](https://www.manualslib.com/manual/583928/Sunbeam-Foodsaver-Vac440.html) - at Manuals.Lib
