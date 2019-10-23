## Basic Rocket Launch Principles

The process of getting a payload into orbit goes something like this:
1. Launch rocket into space.
1. Boost the payload into a "parking orbit" - typically by circularizing at Apoapsis to enter into a low orbit.
1. Boost the payload into an elliptical "transfer orbit" by raising Ap to the final desired altitude (or escape velocity if going interplanetary)
1. Kick the payload into final orbit by raising Pe to the final desired altitude.

Typically the first stage will launch the rocket into the upper atmosphere and the second stage will circularize.  "Apogee kick motors" are small, cheap and reliable solid rocket motors such as the BDB Staara (Star), which are used for boosting payloads the final two steps when they reach the apoapsis (apogee).  Some upper stage designs can deliver a payload direct to it's final orbit.  This requires the engine to be able to restart multiple times, which requires more complex engineering and thus more prone to going wrong (though this is not an issue in KSP unless you're running a parts failure mod).

Calculating the exact burn time needed for solid rocket motors is challenging.  Thankfully BDB SRMs intended for upper stage use can be manually shut down once the desired altitude has been reached (using Part Action Window, an Action Hotkey or a mod like Smartparts).  It is recommended to include an Orbital Adjustment Module (such as the HAPS/PIBS or Athena OAMS) to tweak your orbit & trajectory before releasing the payload. Alternatively the payloads own thrusters can be used to trim the orbit.

![Skylab Full](https://user-images.githubusercontent.com/12999059/58372951-90b3ea80-7f1d-11e9-95c4-aa81702ca72d.png)

## Mechjeb Prime Vector Guidance and single burn to orbit

Mechjebs launch settings have an additional option called PVG, which was derived and built upon further on top of real world Atlas Centaur guidance algorithms. PVG was developed for playing at real scale such as Real Solar Solar system but it is usually quite effective at 2.5x/2.7x stock scale for which BDB is optimised.

Compared to the standard mechjeb ascent mode, which aims to follow a fixed trajectory, PVG dynamically adjusts the trajectory based on the TWR (thrust to weight ratio) of the stages. However it is not an AI and still needs some set up.

### 1. Set desired altitude and inclination
 - Somewhat counter intuitively, the first thing you need to set up is the ``Target Periapsis``. Normally you think of the altitude you are aiming for as an Apoapsis but this field is the periapsis of your final orbit. So for instance if you want to enter into a 90km orbit, set 90 in the ``Target Periapsis`` field. This will send you into a 90km circular orbit
 - For the Ap leave it at 0 if you want to enter a circular orbit. As long as the Ap field is smaller than the Per field, PVG will aim for a circular orbit equal to the Per field.
 - If you want to launch directly into a high orbit, the ``Target Apoapsis`` field becomes quite useful. Rather than setting the ``Target Periapsis`` field high, you leave it at a low figure such as 90km and then enter your desired ``Target Apoapsis`` such as 300km. PVG will then initially raise your altitude to 90km and then when circularising at 90km will contiue to burn until your apoapsis is raised to 300km. So your final orbit at the end of launch guidance will be 90km x 300km. You can then use a relatively small burn to circularise at 300km.
 - ``inclination`` is pretty self explanatory 

This method can be used to launch directly into GTO. Set 90km for Per and GEO altitude as Ap and you will launch into an elliptical transfer orbit.

## 2. Pitch settings
- ``Booster pitch start`` sets the velocity at which the gravity turn begins (when the rocket begins pitching over). The default value of ``50 m/s`` works well for most craft but you can increase to ``100 m/s`` to be safer. Increasing is safer for lower TWR craft as it will start the turn later and decreasing is more efficient for rockets with very high TWR (over 2) at lift off.
- ``Booster pitch rate`` controls the maximum rate at which the turn is executed. The default value of ``0.5`` degrees per second generally works well. Special cases are discussed below.

### 3. Coast
- If you leave ``Omit Coast`` unchecked, PVG will usually burn until the Per is established and then circularise on a second burn. If you check Omit Coast it will do the ascent in a single continuous burn. This is closer to most real world rocket launches. However ``Omit Coast`` can be very inefficient if your upper stage TWR is too high. If you see the upper stage burning radially downwards towards the planet by a large angle at the end of the ascent, then either uncheck omit coast or use a lower TWR upper stage.

### 4. Other settings
- The rest of the settings are the same as normal mechjeb ascent. Usually there is no need to limit Q (basically makes MJ throttle down to limit Q or dynamic pressure to the set limit). If you have a very high TWR craft and you feel the need to limit Q, make sure to set ``keep limited throttle over`` to something reasonable like 70% or higher. I find it uneccesary usually although players using FAR might find more use for it.

## Lofted trajectories