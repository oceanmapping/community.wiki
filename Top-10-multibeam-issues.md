The MAC, technicians, and colleagues tend to encounter several common factors that limit data quality across a wide variety of platforms.

<img src="https://github.com/oceanmapping/community/blob/main/this%20is%20why%20we%20cant%20have%20nice%20pings.PNG" width="50%" height="50%">

# Top 10 common issues
In no particular order, here are ten common complications to consider when planning, collecting, and processing multibeam data:

1. **Inaccurate vessel offsets** (or incorrect interpretation)
    1. Data quality depends fundamentally on sensor configuration; see [Dimensional Control](https://github.com/oceanmapping/community/wiki/Dimensional-Control)
1. **Inadequate sound speed profiling** and/or mismatches at the transducer
    1. See [Sound Speed](https://github.com/oceanmapping/community/wiki/Sound-Speed) and [SmartMap](https://www.hydroffice.org/smartmap/)
1. **Higher noise levels** due to biofouling on the arrays and hull
    1. Run pre- and post-shipyard [RX Noise tests](https://github.com/oceanmapping/community/wiki/Assessment-Tools#rx-noise-level) to examine this
1. **Inappropriate runtime parameters**
    1. The depth gates mean business!
1.  **Infrequent calibrations**
    1. Routine [patch testing](https://github.com/oceanmapping/community/wiki/Calibration-(Patch-Test)) can rule out some biases
1. **Interference** from other acoustic or electronic systems
    1. Is that 12 kHz bridge fathometer *really* secured?
    1. [Synchronize](https://github.com/oceanmapping/community/wiki/Water-Column-Mapping#synchronization) your scientific echosounders!
1. **Sea state**, aeration, and bubble sweep along the hull
    1. Work is underway to [adjust ping cycles around washdown events](https://hydrography.ca/wp-content/uploads/2020/04/66_HughesClarke_JHC_CHC2020_Bubble_Imaging.pdf)
    1. Meanwhile, testing [RX Noise vs. swell direction](https://github.com/oceanmapping/community/wiki/Assessment-Tools#rx-noise-level) can help to identify quieter/better survey orientations for each particular vessel
    1. Mapping is often the 'back up plan' when other work is on hold due to sea state!
1. **Waterline errors**
    1. Like other sensor offsets, this *directly affects* the reported depth
    1. Waterline impacts refraction correction by changing the 'starting point' in the sound speed profile
    1. The value [depends on the manufacturer's conventions](https://github.com/oceanmapping/community/wiki/Dimensional-Control#waterline) and **is not always equivalent to the draft**
1. **Infrequent operation**
    1. It takes longer to identify issues when the systems are not operated routinely
    1. When issues do arise, they are under more 'critical' circumstances and become 'emergencies' 
    1. Opportunistic testing and transit mapping helps to maintain operator familiarity and catch problems early

