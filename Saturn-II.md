## Background
The Saturn II concept was intended to create a lower-cost heavy launch vehicle based on Saturn V hardware and phase out production of the Saturn IB.  Saturn II variants use the S-II as a first stage and S-IVB as the upper stage.  INT-17 uses seven HG-3 engines on the first stage and is a bit underwhelming, even after reducing the fuel load to compensate.  The J-2 engine modified to work at sea level and coupled with strap on boosters from Titan (INT-18) or Minuteman (INT-19) provide a better lift capability.

The HG-3 is not included in BDB by default as it sees limited use and the J-2 and J-2SL are very similar.  An optional patch is available in BDB Extras to add an HG-3.

Tags: Sarnus

## Variants

|Launch Vehicle|First Stage|Boosters|Second Stage|
|---|---|---|---|
|Saturn II INT-17 |Sarnus S-II (7x HG-3SL)|                      | S-IVB     |
|Saturn II INT-18 |Sarnus S-II (5x J-2SL)| 2/4x SRB1205 or 1207 | S-IVB     |
|Saturn II INT-19 |Sarnus S-II (5x J-2SL)| 4-12x Minuteman SRB  | S-IVB     |

## Basic Build Guide
From top to bottom

### Upper Stage
* S-IVB with Sarnus-HE2JS-428 "Dnoces" Cryogenic engine

### First Stage & Boosters

+ Sarnus-SIVB Interstage adapter
+ S-II
   + Sarnus SII-47k Cryogenic fuel tank
   + Sarnus SII-2300 Engine mount
   + Sarnus HESL2J-475 "Dnoces Sea Level" Cryogenic engine
+ Sarnus SII Interstage
+ 0-4x Prometheus-1205 or 1207 SRB (INT-18)
+ 4-12x Dioscuri-MGU27A "Perseir" SRB (INT-19)

![image](https://user-images.githubusercontent.com/12999059/58336440-a355f300-7e3b-11e9-93a0-556e1fbede3b.png)

_Saturn II INT-18_