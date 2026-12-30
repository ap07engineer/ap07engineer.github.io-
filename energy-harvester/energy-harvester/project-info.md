# Rack-and-Pinion Energy Harvester

Context: GNG1103 client project for Naroch, team of 5 (Group 16: TRS). My role: CAD, 3D printing, housing design.

Goal: compact battery-free energy harvester bolted to a machine's reciprocating rod.

Requirements: >= 35 mJ per stroke; 24 mJ energy load per transmission; duty cycle 1-60 movements per hour; 10-year minimum lifespan; <= 9 N force; 50 x 150 mm envelope; under $100.

Design: rack-and-pinion input; gear train where a 42-tooth gear drives a 20-tooth gear per stage, overall [RATIO]:1, with a 90-degree bevel stage into a Pololu #3036 DC motor used as a generator. Custom full-wave rectifier from discrete Schottky diodes (about 0.3 V drop vs 0.7-1 V in packaged bridges, so more energy reaches the capacitor; separate diodes fit the housing where packaged bridges didn't). Charges a 4700 uF capacitor with a 15 V Zener for overvoltage protection.

My work: modeled the full assembly in SolidWorks and designed the 46 x 132 mm PETG housing with bearing seats and shaft alignment. Ran infill density test prints and snap-fit closure fatigue testing on housing prototypes. FEA on the rod under a 5 N end load: peak von Mises stress 0.49 MPa at the flange root, safety factor about [FOS] in [MATERIAL].

Production materials plan: alloy steel for rack, pinion, gear train and shafts (wear resistance, ductility); stainless steel for bearings, housing and rod (corrosion resistance).

Result: stored 20 mJ per stroke against the 35 mJ target, within the size envelope at $78.48 out of pocket. Main loss: TODO. Next iteration: TODO.

## Images (in order)
- 01-main.jpg: prototype in hand (hero)
- 02-cad.jpg: cutaway render. Show beside 01 as "design vs build".
- 03-geartrain.jpg: drivetrain view. Add stage labels on the page. LOW-RES, replace with a 2000px export.
- 04-fea.jpg: caption "Von Mises stress under 5 N end load (deformation exaggerated). Peak at the rod-flange junction."
- 05-prototypes.jpg: infill density and snap-fit closure fatigue test pieces (cropped from poster)
- 06-electronics.jpg: custom Schottky rectifier (cropped from poster, LOW-RES, replace with original photo if available)
- 07-poster.jpg: full project poster, click to enlarge
