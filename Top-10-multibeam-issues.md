The MAC, technicians, and colleagues encounter several common factors that limit data quality across a wide variety of platforms.

<img src="https://github.com/oceanmapping/community/blob/main/this%20is%20why%20we%20cant%20have%20nice%20pings.PNG" width="50%" height="50%">

# Top 10 common issues
Here are ten all-too-common complications to consider when planning, collecting, and processing multibeam data:

1. **Inaccurate vessel offsets** (or incorrect interpretation)
    1. Data quality depends fundamentally on correct sensor configuration; see [Dimensional Control](https://github.com/oceanmapping/community/wiki/Dimensional-Control)
1. **Inadequate sound speed profiling** and/or mismatches at the transducer
    1. See [Sound Speed](https://github.com/oceanmapping/community/wiki/Sound-Speed) and [SmartMap](https://www.hydroffice.org/smartmap/)
1. **Higher noise levels** due to biofouling and changes in machinery
    1. Run pre- and post-shipyard [RX Noise tests](https://github.com/oceanmapping/community/wiki/Assessment-Tools#rx-noise-level) to examine this
    1. For Kongsberg systems, see the [Transducer Cleaning, Fairing, and Painting Procedure](https://github.com/oceanmapping/community/blob/main/Transducer%20Cleaning%2C%20Fairing%20and%20Painting%20Rev%202.pdf)
1. **Inappropriate runtime parameters**
    1. Automatic modes still need monitoring by experienced watchstanders
    1. For instance, the depth gates mean business!
    1. [Scanning acquisition parameters](https://github.com/oceanmapping/community/wiki/Assessment-Tools#acquisition-parameters) can help to identify the root causes of bad (or missing) data
1.  **Infrequent calibrations**
    1. Routine [patch testing](https://github.com/oceanmapping/community/wiki/Calibration-(Patch-Test)) can rule out some biases
1. **Interference** from other acoustic or electronic systems
    1. Is that 12 kHz bridge fathometer *really* secured?
    1. [Synchronize](https://github.com/oceanmapping/community/wiki/Water-Column-Mapping#synchronization) your scientific echosounders
1. **Sea state**, aeration, and bubble sweep along the hull
    1. Work is underway to [adjust ping cycles around washdown events](https://hydrography.ca/wp-content/uploads/2020/04/66_HughesClarke_JHC_CHC2020_Bubble_Imaging.pdf)
    1. Meanwhile, testing [RX Noise vs. swell direction](https://github.com/oceanmapping/community/wiki/Assessment-Tools#rx-noise-level) can help to identify quieter/better survey orientations for each particular vessel
    1. Mapping is often the 'back up plan' when other work is on hold due to sea state!
1. **Waterline errors**
    1. Like other sensor offsets, this *directly affects* the reported depth
    1. Waterline impacts refraction correction by changing the 'starting point' in the sound speed profile
    1. The value [depends on the manufacturer's conventions](https://github.com/oceanmapping/community/wiki/Dimensional-Control#axis-and-sign-conventions) and **is not always equivalent to the draft**
    1. Use the [Waterline Worksheet](https://github.com/oceanmapping/community/wiki/Dimensional-Control#waterline) to calculate this parameter for Kongsberg systems
    1. [Sound Speed Manager](https://www.hydroffice.org/soundspeed/) plots the transducer sound speed value and depth; this can be **extremely helpful** in verifying the waterline configuration
1. **Infrequent operation**
    1. It takes longer to identify issues when the systems are not operated routinely
    1. When issues do arise, they are under more 'critical' circumstances and become 'emergencies' 
    1. Opportunistic testing and transit mapping helps to maintain operator familiarity and catch problems early
1. **Outdated software and firmware**
    1. Over the 10+ year hardware lifespan, manufacturers routinely release software and firmware updates to fix real issues with operation
    1. While some of these might be simple user interface updates, some address fundamental errors in TX or RX processes
    1. [Keeping systems up to date](https://github.com/oceanmapping/community/wiki/Software-Updates) can improve data quality (e.g., reduce outliers, provide new warnings to users) and protect hardware health (e.g., adjust duty cycles or power limits)

# Uncommon multibeam issues
Here are a few examples of issues that severely impacted data quality and took a while to sort out, partially because they may are not common problems.

1. Transducer anti-fouling paint (over-application)
    1. If an array is painted, it **must follow the manufacturer spec**
    1. Adding mass (paint) to the transducer can drastically change its frequency response
    1. This reduces TX power and RX sensitivity, while increasing acoustic attenuation
    1. The net results are **very poor coverage and accuracy** for the incorrectly painted arrays

1. Array orientation in sensor setup (incorrect rotation)
    1. Some systems allow 180-deg rotations of the arrays to fit various configurations
    1. Incorrect 'rotation' in the sensor configuration (i.e., array heading) can be applied at the flick of a toggle button
    1. Incorrect 'rotation' of either array can lead to fundamental mismatches between the pulse forms transmitted at ping time and expected during the RX cycle
    1. The net results are wildly inaccurate soundings (or no bottom detections at all)
    1. These symptoms are often less severe with CW sectors and extremely severe where FM is used (a telltale sign of incorrect array rotation!)
    1. Array installations must be documented with pictures showing the cable orientations (and module numbers) to confirm setup in the software

1. Array module order (cabling out of sequence)
    1. Some arrays are made of multiple modules which must be installed in a particular order
    1. Installing or cabling the modules out of order leads to fundamental beamforming errors (TX, RX, or both!)
    1. When TX modules are cabled out of order, there is a risk of the radiated TX beampattern deviating severely from the intended shape and amplitude
    1. The net results are poor bottom detection, scattered distributions of soundings, and mistracking
    1. Mistracking is sometimes more clearly evident on slopes, where TX sidelobes ahead or behind the main lobe are providing stronger returns

