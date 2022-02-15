# Overview
Water column (or midwater) mapping involves recording backscatter information during the propagation time between transmission and seafloor detection.  This enables acoustic imaging of discrete targets (such as fish and plankton) and oceanographic phenomena (such as stratified layers or turbulent mixing).

Water column logging is possible with practically any sonar, including single-beam, split-beam, and multibeam echounders, as well as subbottom profilers and seismic systems.  Manufacturers provide different levels of support for water column logging and processing.

Recent advances in hardware and software have opened up a wide array of transmission capabilities (and related logging options), vastly improving range resolution and frequency-response discrimination among targets.  This section is intended to help users consider their options for data acquisition, calibration, and processing to push these new boundaries of water column mapping while supporting meaningful comparison with historic datasets.

# Data acquisition
Water column backscatter data can be acquired with a variety of systems, each with specific advantages and drawbacks.

# Simrad split-beam
## EK60

## EK80

## Data purposes
Discussion and examples of typical acquisition settings and their purposes.

Advantages and tradeoffs of acquisition settings:
1. Continuous waveform (CW) vs frequency-modulated (FM)
1. low, standard, and high resolution
1. logging complex samples / raw stave data
1. recording range and ping rate
1. other factors?
1. application of sound speed
    1. surface / transducer sound speed
    1. sound speed profiles

## Data rates
Impacts of acquisition settings on data rates.

# Kongsberg multibeam

# Reson multibeam

# Data processing
## FM Midwater
## ESP3
## EchoLab

# Data management
Water column data rates can far exceed other typical data streams during a cruise.  This section provides some examples of how plan and manage the data flow and storage.

## Data rates
Discussion and examples of factors affecting data rates.

Impacts of acquisition settings:
1. Continuous waveform (CW) vs frequency-modulated (FM)
1. low, standard, and high resolution
1. logging complex samples / raw stave data
1. recording range and ping rate
1. other factors?

Options to downsample / reduce data rates?

## Repositories
Who wants the data, and where should it go?

# Target strength calibration
Target strength calibration can significantly increase the utility of backscatter data from any echosounding system.  This process corrects for beam pattern effects and hardware-level biases that may stray from the modeled beam pattern.


For midwater mapping systems, calibrated target strength information improves the reliability of species identification, bubble size estimation and cross-calibration with other systems, such as for seafloor backscatter.

## When to calibrate
Calibration results depend heavily on:
1. local oceanographic parameters, such as 
    1. temperature impacts on hardware sensitivity
    1. salinity/turbidity impacts on acoustic attenuation
1. hardware conditions, such as:
    1. transducer element health
    1. external impedance impacts, such as paint or biofouling
    1. other attenuation factors, such as ice protection windows

When TS information is critical, calibration should be completed:
1. at least annually for a system in the same general water mass
1. at least once prior to data collection in each distinct water mass
    1. for instance, one for Gulf of Mexico and one for the New England seaboard
1. after data collection for verification


## Modes to calibrate
The following tables outline typical Simrad EK60/80 TX calibration parameters and their purposes

## CW pulse parameters
The following pulse parameters have historically been used for fisheries research.

Regardless of other modes and intended uses on a given mission, these standard CW, 1-ms, max-power parameter are broadly considered the 'base' parameters across all frequencies that facilitate comparison to historic datasets.  These modes should be prioritized for TS calibration in most cases. 

[Note: seeking input from WC experts on the most common uses for each frequency in CW.  Add other CW parameters that are important!]

| Frequency         | Pulse length | Pulse form | Power | Purposes                      |
|:------------------|:-------------|:-----------|:------|:------------------------------|
| 12 kHz<sup>1</sup>| 1 ms         | CW         | Max   | Fisheries / seeps / deepwater    |
| 18 kHz            | 1 ms         | CW         | Max   | Fisheries / seeps                |
| 38 kHz<sup>2</sup>| 1 ms         | CW         | Max   | Fisheries standard / seeps       |
| 70 kHz            | 1 ms         | CW         | Max   | Fisheries / seeps                |
| 120 kHz           | 1 ms         | CW         | Max   | Fisheries / upper WC structure   |
| 200 kHz           | 1 ms         | CW         | Max   | Fisheries / upper WC structure   |
| 333 kHz           | 1 ms         | CW         | Max   | Fisheries / upper WC structure   |
1. Not widely installed
1. 38 kHz transducers are widely installed; this is a standard for fisheries research

In addition to the standard fisheries research parameters above, **non-standard CW pulses** that have been used for specific purposes are outlined below.

| Frequency         | Pulse length | Pulse form | Power | Purposes                            |
|:------------------|:-------------|:-----------|:------|:------------------------------------|
| 18 kHz            | 8 ms         | CW         | Max   | Deep seeps / icebreakers<sup>1</sup>|
1. A tradeoff of reduced resolution to help overcome attenuation from long range and ice windows

## FM pulse parameters
New wideband transceiver hardware supports a massive range of CW and FM pThe following pulse parameters are sup

Regardless of other modes and intended uses on a given mission, these standard CW, 1-ms, max-power parameter are broadly considered the 'base' parameters across all frequencies that facilitate comparison to historic datasets.  These modes should be prioritized for TS calibration in most cases. 

[Note: seeking input from WC experts on the most common uses for each frequency in CW.  Add other CW parameters that are important!]

| Frequency         | Pulse length | Pulse form | Power | Purposes                      |
|:------------------|:-------------|:-----------|:------|:------------------------------|
| 12 kHz<sup>1</sup>| 1 ms         | CW         | Max   | Fisheries / seeps / deepwater    |
| 18 kHz            | 1 ms         | CW         | Max   | Fisheries / seeps                |
| 38 kHz<sup>2</sup>| 1 ms         | CW         | Max   | Fisheries standard / seeps       |
| 70 kHz            | 1 ms         | CW         | Max   | Fisheries / seeps                |
| 120 kHz           | 1 ms         | CW         | Max   | Fisheries / upper WC structure   |
| 200 kHz           | 1 ms         | CW         | Max   | Fisheries / upper WC structure   |
| 333 kHz           | 1 ms         | CW         | Max   | Fisheries / upper WC structure   |
1. Not widely installed
1. 38 kHz transducers are widely installed; this is a standard for fisheries research