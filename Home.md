## Reference for BDB and some other bits
Something I'm maintaining privately for myself, mostly filling in the gaps in existing BDB wiki whilst attempting to maintain the same look and feel.   More than happy to share / copy anything useful to the official BDB wiki if it helps.

![image](https://user-images.githubusercontent.com/12999059/58372985-fc965300-7f1d-11e9-9231-5774c7f89149.png)

### Launch Sequence
The process of getting a payload into orbit goes something like this:
1. Launch rocket into space.
1. Boost the payload into a "parking orbit" - typically by circularizing at the Apoapsis.
1. Boost the payload into an elliptical "transfer orbit" by raising Ap to the final desired altitude (or escape velocity if going interplanetary)
1. Kick the payload into final orbit by raising Pe to the final desired altitude.

Typically the first stage will launch the rocket into the upper atmosphere and the second stage will circularize.  "Apogee kick motors" are small, cheap and reliable solid rocket motors such as the BDB Staara (Star), which are used for boosting payloads the final two steps.  Some upper stage designs can deliver a payload direct to it's final orbit.  This requires the upper stage to be able to restart multiple times, which requires more complex engines (and thus prone to going wrong, though this is not an issue in KSP unless you're running a parts failure mod).

Calculating the exact burn time needed for solid rocket motors is challenging.  Thankfully BDB SRMs can be manually shut down once the desired altitude has been reached (using Part Action Window, an Action Hotkey or a mod like Smartparts).  It is recommended to include an Orbital Adjustment Module (such as the HAPS/PIBS or Athena OAMS) to tweak your orbit & trajectory before releasing the payload.

![Skylab Full](https://user-images.githubusercontent.com/12999059/58372951-90b3ea80-7f1d-11e9-95c4-aa81702ca72d.png)

### Image Settings
* KVV Color Adjust Off
* File Quality 3
* Resize 20%
* Pencil Sketch (Tip 1; Range -1)
* Font Consolas 14