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

Several services exist to correct for atmospheric effects and improve the quality of a remote GNSS receiver's position solution through [precise point positioning (PPP)](https://novatel.com/an-introduction-to-gnss/resolving-errors/ppp).  Corrections are calculated using a network of reference stations, adjusted for the remote receiver's location, and then transmitted by satellite or internet to the receiver for real-time application.

Corrections are broadcast by providers and accepted by remote receiver using [common formats](https://gssc.esa.int/navipedia/index.php/RTK_Standards) such as [RTCM](https://www.rtcm.org/) and [CMR](https://kernelsat.com/kb/kb_cmr.php).

The following table outlines several commercial correction services and application notes with three navigation systems widely installed across the ocean mapping community.  Service and hardware providers are listed in alphabetical order.

| Correction service | Applanix POS MV notes        | iXBlue PHINS notes           | Kongsberg Seapath notes      | Source                 |
|:-------------------|:-----------------------------|:-----------------------------|:-----------------------------|:-----------------------|
| Fugro Marinestar   | Seeking input                | Seeking input                |  Seeking input               | [Marinestar](https://www.fugro.com/expertise/other-expertise/marinestar)|
| Fugro Seastar      | Seeking input                | Seeking input                |  Seeking input               | [Seastar](https://www.fugro.com/expertise/other-expertise/seastar)|
| Novatel Oceanix    | Seeking input                | Seeking input                |  Seeking input               | [Oceanix](https://novatel.com/products/gps-gnss-correction-services/oceanix-correction-services)|
| Trimble RTX Marine | Seeking input                | Seeking input                |  Seeking input               | [Trimble](https://positioningservices.trimble.com/en/marine)|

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