## Background
Originally designed as an ICBM, the iconic Atlas rocket (BDB Bossart) launched the first four American astronauts into orbit in Project Mercury.  Atlas D derived variants have a unique stage and a half design, jettisoning the booster engines to save weight and using the sustainer engine alone to finalise orbit.  As a rough guide, jettison the booster stage at 3.5 to 4Gs for earlier models.  This can be done manually or with the auto jettison option in the booster skirt Part Action Window.  Burn time should extend from around 30s to 2 minutes at just above 1G.

For a more precise estimate of when to stage the booster skirt for a given payload:
1. Build the rocket with payload in the VAB
1. Remove the booster skirt with its engines
1. Reduce fuel in first stage until TWR is just great than 1
1. Re-attach the booster skirt and make a note of the time remaining in stage burn (e.g. 30s)
1. Refuel the tanks
1. Launch and stage at the noted time remaining

Refer to Marcelo Silveira's Atlas Payload Performance graphs for further details.

[![Icon_Atlas_Payload](https://user-images.githubusercontent.com/12999059/96424799-21662700-11f3-11eb-906d-1e1976d8b050.png)](Atlas-Payload-Performance)

Tags: Bossart

## Variants

|Launch Vehicle|First Stage|Second Stage|Remarks|
|---|---|---|---|
| Atlas-Able           | BMT LR89-5            | Alpha        |                  |
| Atlas-Agena LV-3A    | BMT LR89-5            | Belle A/B/D  |                  |
| Atlas-Mercury LV-3B  | BMT LR89-5            | Hermes       | Use 1.25m Part Swith |
| Atlas-Centaur LV-3C  | BMM LR89-5            | Inon D       |                  |
| Atlas SLV-3          | BMT LR89-7            | Belle D      |                  |
| Atlas SLV-3A         | BMST LR89-7           | Belle D      |                  |
| Atlas SLV-3B         | BMM LR89-7            | Belle D      | Agena inside 1.875m fairing|
| Atlas SLV-3C         | BMM LR89-7            | Inon D       |                  |
| Atlas SLV-3D         | BMM LR89-7            | Inon D-1A    |                  |
| Atlas E/F            | BM LR89-7             | Staara-37/48B|Refurbished ICBM  |
| Atlas H              | BMM LR89-7            |              |SLV-3D first stage|
| Atlas I              | BMMS LR89-7           | Inon D-1A    |                  |
| Atlas II             | BMMM RS56-OBA         | Inon II      | Straight Fairing |
| Atlas IIA            | BMMM RS56-OBA         | Inon II      | 2.5m Fairing     |
| Atlas IIAS           | BMMM RS56-OBA         | Inon II      | 4x Dioscuri-4A Dziran SRB |
| Atlas IIIA           | BMMMM RD-180          | Inon II      | Single Engine Centaur |
| Atlas IIIB           | BMMMM RD-180          | Inon III     | Dual Engine Centaur   |

## Basic Build Guide

### Upper Stages
Belle (Agena) sees heavy use in the early days, while Inon (Centaur) is continuously upgraded alongside Atlas. Atlas-Centaur is a capable platform for moderate geostationary and interplanetary payloads.

* Alpha
* Belle
* Inon

### First Stage
All stage and a half designs are built from a common set of parts. The large fuel tank is the Base(B) with an adapter tank and single sustainer engine.  The booster fairing fits twin booster engines. Two "Crow" verniers go on the flat spot on side of the tank.  On top of the Base goes various combinations of Medium(M), Small(S) and Tapered(T) tanks.  Refer to the table above for details.

![image](https://user-images.githubusercontent.com/12999059/57979955-292d0500-7a1c-11e9-8a4a-42ef85e603b4.png)

The Bossart-IE-105 "Vulture" main engine (LR-105) is optimised for vacuum and is supported by two Bossart-IE-89 "Buzzard" booster engines (LR-89).  The booster engines have two upgrades representing the LR89-5, LR89-7 and RS56-OBA (available via Part Switch once the relevant tech is unlocked).  Starting with Atlas III the stage and a half section is replaced by the single part RD-180 engine. The model of the RD-180 can be switched to fit either Atlas III or Atlas V.

## First Generation
The first generation launch vehicles were derived from the Atlas D ICBM and used LR89-5 booster engines with a single LR105-5 sustainer.  LV-3C is the original Atlas Centaur featuring the first ever liquid hydrogen upper stage.  The tapered fuel tank has a variant switch to fit the Able upper stage.

![image](https://user-images.githubusercontent.com/12999059/57979971-61344800-7a1c-11e9-972b-0196e366ffaa.png)

_LV-3A, LV-3B, and LV-3C_

## Second Generation
SLV-3 is the first dedicated satellite launch vehicle and included uprated LR89-7 and LR105-7 engines.  Atlas G and it's similar cousin Atlas 1 flew until 1997.

![image](https://user-images.githubusercontent.com/12999059/57979990-cbe58380-7a1c-11e9-82cf-cc2034ea0089.png)

_SLV-3, SLV-3A, SLV-3B, SLV-3C, SLV-3D, and Atlas I_

## Third Generation
Developed for the USAF MLV-3 competition in 1988, Atlas II features stretched tanks on both the first stage and Centaur upper stage and uprated RS56-OBA engines.  The vernier engines are removed to make room for strap on boosters and replaced by a single roll control thruster on the Centaur interstage.  The boosters are ignited in pairs, with the second set staging just after the first pair burn out.

![image](https://user-images.githubusercontent.com/12999059/57979995-e881bb80-7a1c-11e9-9d39-bf1ad52fb07f.png)

_Atlas II and Atlas IIAS_

## Fourth Generation
After the merger of Martin Marietta and General Dynamics in 1993, the Atlas launch vehicle was simplified.  The stage and a half design was replaced by a powerful RD-180 that allowed removal of one Centaur engine.  With two engines available throughout the burn Atlas III does not need vernier engines or roll control thrusters.

![image](https://user-images.githubusercontent.com/12999059/57980000-fcc5b880-7a1c-11e9-8ba8-0605f7098b30.png)

_Atlas IIIA, IIIB and Atlas V_
\
\
\
\
![Atlas LV3 Agena D Mariner 3](https://user-images.githubusercontent.com/12999059/62796202-89d65600-bad0-11e9-9079-e3acc0c68415.png)

_Atlas LV3 Agena D with Mariner 3_


## Background
Over the course of its long life, there have been many [proposed Atlas designs](https://web.archive.org/web/20220406013828/http://www.spacelaunchreport.com/atlasnot.html) that were never developed.  Some are essentially early concepts for launch vehicles that flew many years later.  Some of the more unique variants that can be built with BDB parts are listed below.

Tags: Bossart, SLV3X, CELV

## Variants

|Launch Vehicle|First Stage|Second Stage|Third Stage|
|---|---|---|---|
| Atlas-Vega           | BMM LR89-5            | Vejur        | _Optional_ JPL6K  |
| Atlas SLV-3X         | 2.4m dia; H-1D        | Centaur D    |                   |
| Atlas SLV-3XA        | 2.4m dia; H-1D        | Agena D      |                   |
| Atlas SLV-3K         | 3m dia; 5x H-1D       | Centaur D-1  |                   |
| Atlas II CELV        | 3.175m dia; 5x H-1D   | Centaur G Prime |                |

## Basic Build Guide
Atlas-Vega is a variant of Atlas LV3-C with a Vega (Vejur) second stage powered by a Vanguard (Viklun) first stage engine. In the three stage variant, a JPL 6K stage taken from Juno IV (Chryslus) can be added.  Vega is a drop in replacement for Centaur and uses the same interstage and fairing base under the avionics Unit.

![Atlas-Vega](https://user-images.githubusercontent.com/12999059/91436099-5a22f900-e85f-11ea-99b2-bcb2992dee29.png)

The SLV-3X designation is reused often to refer to experimental designs.  The 1970 SLV-3X is a "fat" Atlas SLV-3C with expanded 2.5m diameter (KSP Scale) first stage tanks and an H-1D sustainer engine in place of the LR105-7.  A roll control system on the interstage is used in place of verniers.

![front_Atlas SLV-3X_1](https://user-images.githubusercontent.com/12999059/76983294-15507900-6935-11ea-99a8-f93c9dbe1415.png)

SLV-3K is an even fatter Atlas with 3.125m diameter tanks boosted by 4x H-1D engines and a single H-1D sustainer topped by a Centaur D-1 and a widened fairing.

![front_Atlas SLV-3K_1](https://user-images.githubusercontent.com/12999059/76983306-184b6980-6935-11ea-85ae-fa856f62e821.png)

Atlas II Centaur G Prime (not to be confused with the later Atlas II that actually flew) was proposed for the USAF Complementary Expendable Launch Vehicle (CELV) competition in 1984.  It features a 3.125m diameter first stage powered by 5x H-1D engines and 4x SRB's not dissimilar to the AJ-60A's used on Atlas V.

![front_Atlas CELV_2](https://user-images.githubusercontent.com/12999059/76983314-197c9680-6935-11ea-980f-3e8c0255cfc6.png)