

![Skylab Top](https://user-images.githubusercontent.com/12999059/137488895-18010a47-5b08-4227-8e5b-bc5ff60e88df.png)

Skylab is a large orbital lab supporting up to 6 scientists. Two wet lab variants and parts to build Spacelab from the [Eyes Turned Skyward](https://www.alternatehistory.com/wiki/doku.php?id=timelines:eyes_turned_skyward_spacecraft_and_launch_vehicle_technical_data) alternate history timeline (not to be confused with the the Space Shuttle Spacelab), and the Venus Flyby craft are available.

* [Skylab](#Skylab)
* [Wetlab](#Wetlab)
* [Spacelab](#Spacelab)
* [Venus Flyby](#Venus-Flyby)

Tags: Hokulani; VFB

## Skylab
Start by placing a Sarnus-S-IVB-IU Instrument Unit as the root part, then add the Hokulani-OWS Orbital Workshop and RMPS Radiator Unit below.  Stack the ALM Airlock and MDA Multiple Docking Adapter above the IU.  The RT90 Truss Structure attaches to a hidden node in the Airlock Module so that it sits over the top of Docking Adapter assembly.  Finally, assemble the Telescope on the truss and add the external experiments, antennae, solar panels and RCS units.  Make sure that the OWS Orbital workshop is not the root part.  It causes a bug with the shield jettison.

![Skylab Offset](https://user-images.githubusercontent.com/12999059/137493788-8206f07d-e968-4d5d-b03e-20226ff59c56.png)

From Top to Bottom:

- Kane-OCO Telescope Mount Experiments
  - Hokulani EVE Lightbulb (placed on the block at the top of the ladder)
  - 4x Kane-OCO-PP Solar Panel (1x FMU config, 1x Triangle config)
- Kane-OCO Telescope Mount (Ladder config on)
  - Kane-OCO-CA Command Antenna
- Hokulani RT90 Truss Structure (attaches to hidden node in Airlock Module)
- Hokulani-MDA Multiple Docking Adapter
  - 2x Kane-11-DDM6 Passive Docking Mechanism
  - Hokulani Experiments (see diagram)
- Hokulani-ALM Airlock Module
  - 2x Hokulani-DCA Discone Antenna (rotated to extend at 45 degrees)
- Sarnus-SIVB-IU Instrument Unit (must be the root part)
- Hokulani-OWS Orbital Workshop
  - 2x Hokulani-PPA Solar Panel (these are installed off centre and the panel on the right sits just behind the longer raceway)
- Hokulani-RMPS Radiator Unit
  - 2x Hokulani-ACT RCS Units (placed top and bottom on the flat part of the radiator)

![Skylab Side Labelled](https://user-images.githubusercontent.com/12999059/137493732-d7059e86-d598-4d77-b2c2-796214cc5fdf.png)

Skylab is surrounded by a sun shield with the white part of the Workshop facing 'up' towards the sun.  Historically, the shield was accidentally torn off during ascent leaving a small panel of shielding underneath a single surviving solar panel.  A parasol sunshield (Hokulani-UB22 "Brolly") was installed on EVA to provide emergency cooling.  There is a B9 Switch to recreate the historical look:

1) Launch as planned - Shield On (Auto Jettison Off); Panel On
2) Launch as it happened - Shield On (Auto Jettison to simulate the accident); Panel On
3) Ahistorical, all gold Skylab - Shield Off; Panel Off (Texture Unlimited mod required for extra shiny gold)

Skylab is launched on a two stage Saturn V rocket: the lower S-IC first stage and S-II second stage. Skylab itself replaces the S-IVB upper stage and Apollo crew module. Once in orbit, the Truss Structure is rotated to place the Telescope Mount in position (requires Breaking Ground DLC).

![Skylab Launch Config](https://user-images.githubusercontent.com/12999059/137493869-bf4cc1f2-94ea-40c5-aa44-6fc2975fe0e5.png)

## Wetlab
The original plan was to launch Skylab on a Saturn 1B rocket as a wetlab. Once in orbit, the modified S-IVB stage would be drained of fuel and converted into a lab. The ATM would be attached to a LEM Ascent Module and launched with the crew separately. This assembly replaces the S-IVB stage.

- Replace OWS Orbital Workshop with a WWS Wet Workshop.
- Replace RMPS Radiator Unit with an S-IVB Engine Mount and J2 Engine
- Remove the Truss Structure
- Replace the upper docking port with an Apollo Active Docking Port

## Spacelab
Additional parts are provided to build the Spacelab concept from the Eyes Turned Skyward alternate history timeline.

- Hokulani-RAM Adapter Module replaces the Airlock Module
- Hokulani-PPAx Double Solar Panel replace the regular short panels
- Hokulani-FRM Foreign Research Module - Flown up separately and docked to the end of the MDA
- Hokulani-EALM Expansion Airlock Module - Also flown up separately and docked to the upper docking node.  Final assembly requires some EVA to attach 4 EAS Struts.

![Spacelab Assembled PS](https://user-images.githubusercontent.com/12999059/137494766-dd0f6c40-5e06-44f0-8f5b-a4325128ad79.png)

## Venus Flyby
The Service Module uses a a dual engine mount with 2x Lunar Module Descent Engines engines configured as a Service Propulsion System.  Probes must be fitted with decouplers before placing in the Multi Probe Dispenser.

In lift off configuration, the Wet Workshop is filled with Hydrolox fuel and replaces the Saturn S-IVB stage.  After lift off and the ejection burn towards Venus is completed, the SLAM segments are jettisoned and the CSM carries out a transposition and docking manoeuvre with the flyby module.  The wet workshop is drained of any remaining fuel and converted into a lab.  The angle of the solar panels should then be adjusted individually to optimise alignment with the sun.

![front_Venus Flyby_3](https://user-images.githubusercontent.com/12999059/164062472-dcc4f706-4eb8-4e1d-95a3-7a86f39f64f1.png)

![front_Venus Flyby_2](https://user-images.githubusercontent.com/12999059/142035053-71d5e3df-fc3a-4933-b47a-abcd37bdde3d.png)