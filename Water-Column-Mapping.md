# Overview

# Data acquisition
Water column backscatter data can be acquired with a variety of systems, each with specific advantages and drawbacks.

# Simrad split-beam
## EK60

## EK80

## Data rates
Discussion and examples of factors affecting data rates.

Impacts of acquisition settings:
1. CW vs FM
1. low, standard, and high resolution
1. logging complex samples / raw stave data
1. recording range and ping rate
1. other factors?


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
1. CW vs FM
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


| Transducer                    | Reference Point                             | Source                 |
|:------------------------------|:--------------------------------------------|:-----------------------|
| Kongsberg TX/RX arrays        | Center of array face<sup>1</sup>            | [Kongsberg manual](https://github.com/oceanmapping/community/blob/main/Kongsberg%20EM122%20transducer%20position%20and%20accuracy.PNG)|
| Kongsberg EM2040 portable     | [Pending review]<sup>2</sup>                | [Kongsberg manual](https://github.com/oceanmapping/community/blob/main/Kongsberg%20EM122%20transducer%20position%20and%20accuracy.PNG)|


