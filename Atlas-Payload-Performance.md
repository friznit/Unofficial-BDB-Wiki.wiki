Atlas (Bossart) Performance calculations
----------------------------------------
The atlas launch vehicle uses a stage and half design so the process to calculate its Δv capability is more complicated than for a standard launch vehicle like the Titan II. A stage and half rocket has two flight phases, the booster phase (before the booster skirt jettison) and the sustainer phase. The Δv budget depends on the payload mass AND the propellant burned by the sustainer phase while in standard rockets the Δv capability depends only on the payload mass. The Δv budget can also be calculated as a function of Thrust-to-weight ratio (abbreviated as TWR) at booster skirt jettison to better integrate with the skirt autojettison module currently used by the Atlas booster skirt.

First let's understand the information in this chart.
* On the horizontal axis we have the _payload mass_ in tons (same unit as ksp). It includes everything that goes on top of the rocket (spacecraft, upper stage, fairing, decoupler and so on).
* On the vertical axis we have the _TWR at booster skirt jettison_ in Gees (1 Gee = 9.8m/s²).
* The horizontal dotted lines show the TWR after skirt jettison, also in Gees. This is important to know because it affects the rocket's stability..
* The two solid lines are the flight envelope boundaries, the bottom one represents a scenario where the skirt is jettisoned at launch (full sustainer phase) while the top one represents a scenario without skirt jettison (full booster scenario).

![Picture1](https://user-images.githubusercontent.com/28099190/162621178-f8362d6a-5a8e-49a8-bd2e-570df40af074.png)

The interaction between flight envelope limits and required TWR after skirt jettison allow us to classify the rocket configuration (payload mass and TWR at skirt jettison) into 5 categories:
1. Late Skirt Separation: TWR too high due to long booster phase, this results in Δv losses as the booster phase Isp is smaller than the sustainer phase. Consider using a smaller rocket.
2. Good to go and Ideal configuration: booster and sustainer phases are well balanced, a steeper launch trajectory will benefit from having a higher TWR at a Δv cost.
3. Separation at High altitude: longer sustainer phase increasing the Δv budget due to its higher Isp while keeping the TWR after skirt jettison at an acceptable value. Atlas II benefits the most from this configuration due to its long tanks.
4. Early skirt separation: booster phase too short, this will induce larger gravity losses and might degrade rocket stability. It can be used for launching a small payload to a high energy orbit as jettisoning the skirt at high altitude will mitigate its negative effects on the rocket stability.
5. TWR too low after separation: booster phase extremely short, avoid it at all costs with MOAR boosters™ or using a larger rocket.

You can find a detailed manual describing how to read these maps using a graphic method in the following link. 

[Atlas Performance Analysis](https://www.dropbox.com/s/lz9xn5vmy4uvi1z/Atlas%20Performance%20Analysis.pdf?dl=0)

It is recommended to read the Atlas performance manual before using the Δv maps. The manual also describes the mathematical procedures used to calculate the Δv budget. It is not necessary to understand the mathematics used to create the maps, but some users might want to know it. (It’s not rocket surgery) 

the Δv maps all have quite big dimensions (9000 x 3000), so it is recommended to open them in a new tab.


ICBM Generation (XLR-89-1)
-------------------------
The first Atlases were derived directly from ICBMs. Reduce the booster engines thrust to 90%

**Atlas-B**
Construction: B T

![](https://user-images.githubusercontent.com/28099190/161608994-7eed7dad-2033-479e-915c-2751c6221d34.png)

**Atlas-C**
Construction: B S C

![Atlas_TWR_dV_Atlas C](https://user-images.githubusercontent.com/28099190/161609437-8a0550f9-8ffa-49b3-a019-269ff6613392.png)

**Atlas-D**
Construction: B M T

![Atlas_TWR_dV_Atlas D](https://user-images.githubusercontent.com/28099190/161609456-637b3434-2366-45ee-a542-b02147dcd5f6.png)

First Generation (LR79-5)
-------------------------

**LV-3A & LV3-B**
Construction: B M T

![Atlas_TWR_dV_Atlas LV-3A](https://user-images.githubusercontent.com/28099190/161609495-beb92f83-e427-4af6-baa8-63504e827424.png)

**LV-3C**
Construction: B M M

![Atlas_TWR_dV_Atlas LV-3C](https://user-images.githubusercontent.com/28099190/161609524-e377695b-bae6-4dc7-bdf3-acd9219f72b2.png)

**LV3-D**
Construction: B M C(1.5m conical adapter)

![Atlas_TWR_dV_Atlas LV-3D](https://user-images.githubusercontent.com/28099190/161609586-9359eeaf-0dd4-4734-bdaf-4d0d82376370.png)

First Upgrade (LR79-7)
--------------------------
**SLV-3**
Construction: B M T

![Atlas_TWR_dV_Atlas SLV-3](https://user-images.githubusercontent.com/28099190/161609657-91e3aa6c-252e-48f3-968f-9ab3eb0ca75a.png)

**SLV-3A**
Construction: B M S T

![Atlas_TWR_dV_Atlas SLV-3A](https://user-images.githubusercontent.com/28099190/161609673-25f90b00-e108-4d67-a472-0e4134b838b9.png)

**SLV-3B, C and D**
Construction: B M M

![Atlas_TWR_dV_Atlas SLV-3B](https://user-images.githubusercontent.com/28099190/161609699-c53533a2-39f2-4a8c-8bda-0c3620d44665.png)

**SLV-3E**
Construction: B M S C

![Atlas_TWR_dV_Atlas SLV-3E](https://user-images.githubusercontent.com/28099190/161609776-af854674-59ff-4482-aab1-eb86eaa8568f.png)

**Atlas E/F**
Construction: B M

![Atlas_TWR_dV_Atlas E-F](https://user-images.githubusercontent.com/28099190/161609738-c5cd3657-dd2c-4e89-9049-77c9dacf0a4f.png)

**Atlas I**
Construction: B M M S

![Atlas_TWR_dV_Atlas I](https://user-images.githubusercontent.com/28099190/161609800-032db41a-5ce2-4f1e-9ba5-9eb239dfce59.png)

Second Upgrade (RS56-OBA)
--------------------------

**Atlas II**
Atlas II is recommended for high energy orbits.
Atlas II has a very narrow payload range due to its large amount of propellant (LFO).
Construction: B M M M

![Atlas_TWR_dV_Atlas II](https://user-images.githubusercontent.com/28099190/161609829-7a35af5b-4e9b-45c3-aff8-346c3688f9ff.png)

**Atlas IIAS**
Construction: B M M M + 4x Dioscuri-4A (Castor-IVA)

![Atlas_TWR_dV_Atlas IIAS](https://user-images.githubusercontent.com/28099190/161609880-2964eea4-9a4a-4aa6-84a0-6d5324331860.png)

**Atlas IIA2**
Proposed variant with 2 SRBs only
Construction: B M M M + 2x Dioscuri-4A (Castor-IVA)

![Atlas_TWR_dV_Atlas IIA2](https://user-images.githubusercontent.com/28099190/161609905-93631123-bf0c-44f9-b695-97bfa4b57fe7.png)

**Atlas III**
This one doesn't use a stage and half design, so KSP can calculate its delta V  accurately.