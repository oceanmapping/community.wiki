# Seeking Contributors
This section is under development. If you have expertise in marine positioning systems and correction services, please reach out to the admins at omcadmin@ccom.unh.edu to become a contributor!

# GNSS visualization
This [GPS visualization](https://ciechanow.ski/gps/) provides a useful introduction to several concepts discussed below.

# Accuracy requirements
Positioning requirements vary widely with survey goals and relative depth ranges. The terms 'shallower' and 'deeper' are relative for this overview, as the specific depth ranges and contributions to total uncertainty vary widely with sensor configurations and acquisition parameters.

In a general and practical sense, GNSS positioning accuracy becomes more significant in 'shallower' water as the survey platform's horizontal uncertainty becomes large relative to the multibeam's projected footprints on the seafloor and related contributions to total horizontal uncertainty (e.g., through horizontal components of bottom detection, refraction correction, etc.).

In this regard, the correct locations of shoals and hazards become critical for safety of navigation in 'shallower' water while the survey platform's positioning uncertainty makes up a more significant portion of the final sounding uncertainty.  Conversely, in 'deeper' water, the sonar's footprint for a given beam and contribution to total horizontal uncertainty may significantly exceed the survey platform's positioning uncertainty (thereby relaxing the platform's positioning requirements).

# Antennas
[Seeking input on marine GNSS antenna applications, limitations, and best practices.]

# Correction services
[Seeking input on correction service applications, limitations, and best practices.]

Several commercial services exist to correct for atmospheric effects and satellite orbits to improve the accuracy of a remote receiver's position.  Corrections are calculated from a network of reference stations, adjusted for the remote receiver's location, and then transmitted by satellite or internet to the remote receiver for real-time application (e.g., as shown in this example of [precise point positioning (PPP)](https://novatel.com/an-introduction-to-gnss/resolving-errors/ppp)).

Corrections are broadcast by providers and accepted by remote receiver using [common formats](https://gssc.esa.int/navipedia/index.php/RTK_Standards) such as [RTCM](https://www.rtcm.org/) and [CMR](https://kernelsat.com/kb/kb_cmr.php).

The following table outlines several commercial correction services (some of which are compared [here](https://www.canalgeomatics.com/knowledgebase/comparison-l-band-correction-services-marine/#:~:text=Seastar%20services%20are%20available%20by,save%20fuel%20and%20improve%20efficiency)) and users across the ocean mapping community.  

Note: Service and hardware providers are listed in alphabetical order.

[Additional provider / vessel / user information is welcome!]

| Correction service | Applanix POS MV users        | iXBlue PHINS users           | Kongsberg Seapath users      | Notes                  |
|:-------------------|:-----------------------------|:-----------------------------|:-----------------------------|:-----------------------|
| [Fugro Marinestar](https://www.fugro.com/expertise/other-expertise/marinestar) | [OXR Metal Shark](https://www.oceanxscience.org/oceanxplorer), [FK(too)](https://schmidtocean.org/falkortoo_specifications/)<sup>1,2</sup> | Seeking input | [TGT](https://mac.unols.org/ship/thomas-g-thompson/)<sup>4</sup>, [SR](https://mac.unols.org/ship/sally-ride/)<sup>5</sup>, [RR](https://mac.unols.org/ship/roger-revelle/)<sup>6</<sup>, [EX](https://oceanexplorer.noaa.gov/okeanos/about.html), [FK(too)](https://schmidtocean.org/falkortoo_specifications/)<sup>1,3</sup> | Seeking input |
| [Fugro Seastar](https://www.fugro.com/expertise/other-expertise/seastar)| Seeking input | Seeking input |  Seeking input | Seeking input |
| [NovAtel Oceanix](https://novatel.com/products/gps-gnss-correction-services/oceanix-correction-services) | Seeking input | Seeking input | Seeking input               | Seeking input |
| [Trimble RTX Marine](https://positioningservices.trimble.com/en/marine) | Seeking input | Seeking input |  Seeking input | Seeking input |
| [Veripos Spotbeam](https://veripos.com/services) | Seeking input | Seeking input |  [OXR](https://oceanx.org/oceanxplorer)  | Seeking input |

Correction service notes:
1. Different services are used by the same vessel (GPX XP for POS MV and XP2 for Seapath) for redundancy during solar flare events
1. GPX XP corrections are received by the POS MV's Trimble GA-830 antennas (i.e., no additional antenna necessary)
1. XP2 corrections are received via standalone Veripos Spotbeam antenna for application in Seapath
1. Seapath 3710 DGNSS receiver using standalone Fugro AD431-3960 antenna
1. Seapath 3710 DGNSS receiver using one of the Seapath 380's NovAtel GNSS-850 antennas (split signal with Optical Zonu RF-over-fiber system)
1. Seapath 3710 DGNSS receiver using one of the Seapath 380's NovAtel GNSS-850 antennas (split signal with GPSS RF splitter)


## Applanix application
Notes for correction services applied to Applanix POS MV systems.

## iXBlue application
Notes for correction services applied to iXBlue systems.

## Seapath application
Notes for correction services applied to Seapath systems.

# DGNSS Receivers
[Seeking input on DGNSS receiver applications, limitations, and best practices.]

Some positioning systems may be able to receive corrections directly through their own GNSS antennas and on-board internet connections.  In other cases, either due to hardware limitations or particular vessel configurations, a separate receiver is used to deliver the corrections to the positioning system.

[NOTE: the list below may be turned into a table with references to the correction services table above and/or troubleshooting under the Issues section.]

Commonly installed DGNSS receivers are listed below in alphabetical order:
1. [Seapath 3710](https://www.kongsberg.com/discovery/navigation-positioning/3710-dgnss-receiver/)

# High Latitudes
Positioning in high latitudes and polar regions can be compromised by limited satellite coverage, low grazing angles, and more complex atmospheric effects.

[Seeking input on positioning best practices in high latitudes.]