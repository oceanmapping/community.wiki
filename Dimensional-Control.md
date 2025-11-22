# Overview
Data quality depends directly on correct configuration of the linear and angular offsets between mapping sensors.

These offsets are typically determined through a professional survey of the vessel and sensors.  At a minimum, this survey includes an [origin](#origin), locations and angles (meeting manufacturer [accuracy requirements](#survey-accuracy) for [reference points](#reference-points) on the TX and RX arrays, motion sensor(s), and GNSS antennas in a unified reference frame aligned with the vessel.  The results are carefully documented in a [survey report](#survey-reports) for error-free interpretation during software setup.

Many multibeam systems apply these offsets in real-time for beamforming, beemsteering, and Doppler correction, among other critical functions.  Likewise, other calibration (e.g., 'patch test') results depend directly on these numbers.

**Consequently, some data quality issues that arise from incorrect configuration of offsets cannot be fully addressed in post-processing.**

Some important topics for the end-user are presented below:
1. [Survey reports](#survey-reports)
1. [Reference points](#reference-points)
1. [Axis and sign conventions](#axis-and-sign-conventions)
1. [Waterline calculations](#waterline)

# Survey reports
It is common for a single survey report to be referenced routinely for the entire service life of a multibeam mapping system.  When sensors are moved or replaced, the original survey is used to re-establish the vessel frame and tie in new equipment.

Keeping this in mind, the costs of a high-quality initial survey and clear report are relatively small compared to the ship (and human) time spent acquiring and processing reduced-quality data.  In some cases, the vessel must be dry-docked to [repeat the survey](https://github.com/oceanmapping/community/blob/main/Kongsberg%20survey%20requirements.PNG) for proper mapping system configuration.

## Recommendations
The MAC developed a set of [recommendations for mapping vessel survey reports](https://github.com/oceanmapping/community/blob/main/MAC%20Survey%20Report%20Recommendations%20v1p0.pdf) based on a wide array of experiences interpreting these documents.  This guide is intended to help the surveyor ensure that their final report can be easily and correctly interpreted by the vessel operator to reduce windows of opportunity for error in translation, as well as serve as a clear foundation for future vessel surveys in the years ahead.

The recommendations address a few common pitfalls:

1. even 'good' survey results (meeting the manufacturer's requirements) are reported with ambiguous, inconsistent, or incorrect axis and sign conventions;
1. the mapping system reference frame and sensor reference points are not clearly identified;
1. the report lacks photos or diagrams of the measured locations, leading to errors in interpretation; 
1. mapping systems are sometimes configured using 'draft' reports before errors are discovered (e.g., when a final report is not available before sea acceptance trials).

The MAC welcomes other user experiences and recommendations related to mapping system survey reports.

## Survey Accuracy
Manufacturers specify the survey tolerances required to meet sensor performance expectations.

[Add references to survey tolerances]

| Manufacturer | Sensor orientation        | Survey accuracy required<sup>1</sup>           | Source                 |
|:-------------|:--------------------------|:-----------------------------------------------|:-----------------------|
| Kongsberg    | EM124 TX/RX array XYZ     | X: 0.05 m, Y: 0.05 m, Z: 0.02 m                | [Kongsberg manual](https://github.com/oceanmapping/community/blob/main/EM124%20installation%20survey%20accuracy%20requirements.PNG)|
| Kongsberg    | EM124 TX array angle<sup>2</sup>| Pitch: 0.05 deg, Roll: 0.20 deg, Hdg: 0.10 deg | [Kongsberg manual](https://github.com/oceanmapping/community/blob/main/EM124%20installation%20survey%20accuracy%20requirements.PNG)|
| Kongsberg    | EM124 RX array angle<sup>2</sup>| Pitch: 0.20 deg, Roll: 0.02 deg, Hdg: 0.10 deg | [Kongsberg manual](https://github.com/oceanmapping/community/blob/main/EM124%20installation%20survey%20accuracy%20requirements.PNG)|
| Kongsberg    | EM124 motion sensor XYZ   | X: 0.05 m, Y: 0.05 m, Z: 0.05 m                | [Kongsberg manual](https://github.com/oceanmapping/community/blob/main/EM124%20installation%20survey%20accuracy%20requirements.PNG)|
| Kongsberg    | EM124 motion sensor angle | Pitch: 0.05 deg, Roll: 0.02 deg, Hdg: 0.10 deg | [Kongsberg manual](https://github.com/oceanmapping/community/blob/main/EM124%20installation%20survey%20accuracy%20requirements.PNG)|

1. Minimum required accuracy for basic operation; higher accuracy will minimize patch test results and improve performance
1. Heading difference cannot exceed 0.10 deg between TX and RX arrays

# System Geometry Review
The survey report should present offsets for clearly defined points on the vessel (e.g., benchmarks) and sensors (e.g., reference targets) for correct interpretation and configuration of sensor software.

A system geometry review must be carried out (ideally by multiple individuals) to ensure the final mapping system reference frame and sensor offsets are consistent with definitions for the [reference points](#reference-points) and [axis and sign conventions](#axis-and-sign-conventions).

In some cases, it is necessary to modify the reported locations by known offsets for consistency with the manufacturers' specifications and users' expectations of a unified mapping system reference frame.

This process can involve any range of adjustments, individually or en masse, from applying small vertical offsets for an antenna phase center height to adjusting the sign convention of a transducer roll angle to choosing a different mapping system origin altogether.  Each step of the system geometry review should be carried out by multiple reviewers to ensure consistent interpretation.

The final reference frame must be consistent and intuitive for users in order to avoid errors in configuration.  Likewise, the final offsets for each sensor must be consistent with the manufacturer's specification for software configuration.

# Reference Points
The mapping system reference frame and the vessel / sensor reference points are reviewed to ensure the survey report can be used directly - or interpreted correctly - for configuration.  The [origin](#origin) and [sensor reference point](#sensors) definitions are critical for this step, as the reported location on a piece of equipment may differ from the manufacturer or user expectation.

## Origin
The mapping system origin can be defined by the user.  Ideally, it is a physical marker on the hull or equipment that provides an unambiguous and easily surveyed reference point.

There is _tremendous value_ for future users to be able to identify this point with complete certainty.  If a sensor reference point (e.g., MRU housing target) is used for the origin, document nearby reference points so the origin's location in space can be re-established and reported consistently if/when the sensor is removed.

## Sensors
Manufacturers define sensor reference points that must be interpreted correctly when configuring that sensor's software.

As with axis and sign conventions, misinterpretation of these definitions will cause data quality issues that cannot always be addressed in post-processing.

Reference points are presented below for several common sensors (alphabetical order).  All units are meters unless otherwise noted.

**TABLE IN DEVELOPMENT; GitHub-flavored Markdown experts welcome!**

*It is always recommended to confirm these conventions with the most recent manufacturer documentation.  Sources are linked if publicly available; otherwise, please consult the manufacturer.*

| Transducer                    | Reference Point                             | Source                 |
|:------------------------------|:--------------------------------------------|:-----------------------|
| Kongsberg EM TX/RX arrays     | Center of each array face<sup>1</sup>            | [Kongsberg manual](https://github.com/oceanmapping/community/blob/main/Kongsberg%20EM122%20transducer%20position%20and%20accuracy.PNG)|
| Kongsberg EM2040P (portable)  | Transducer ref. point<sup>2</sup>                | [Kongsberg manual](https://github.com/oceanmapping/community/blob/main/Kongsberg%20EM2040P%20reference%20point%20.png)|
| Kongsberg EM2040PHS (portable)| Transducer ref. point<sup>2</sup>                | [Kongsberg manual](https://github.com/oceanmapping/community/blob/main/Kongsberg%20EM2040PHS%20reference%20point%20.png)|
| Norbit                        |                                             |                        |
| Reson T20/T50                 | Sonar ref. point (see manual)<sup>3</sup>   | [Reson T-Series manual](https://github.com/oceanmapping/community/blob/main/Reson%20T-Series%20reference%20point.PNG)|
| Reson 7125                    |                                             |                        |
| Reson 7160                    | Sonar ref. point (see manual)<sup>3</sup>   | [Reson 7160 manual](https://github.com/oceanmapping/community/blob/main/Reson%207160%20reference%20point.PNG)|
| R2Sonic                       | Acoustic centers of TX (horiz.) / RX (vert.)| [R2Sonic knowledgebase](https://www.r2sonic.com/how-to-best-use-the-multibeam-echosounder-manual/)|
| Simrad EK80                   | Center of array face                        | Simrad manual (?)      |
||
||
| **Motion Sensor**             | **Reference Point**                         | **Source**             |
| Applanix IMU                  | Target on housing                           | [Applanix manual<sup>4</sup>](https://github.com/oceanmapping/community/blob/main/Applanix%20IMU%20reference%20target.PNG)|
| iXBlue PHINS IMU              | Sensing center                              |                           |
| Seapath MRU 5+                | Target on housing                           | [Seapath MRU manual<sup>5</sup>](https://github.com/oceanmapping/community/blob/main/Seapath%20MRU%205plus%20reference%20point.png)|
| Seapath MGC                   | Sensing center                              | [Seapath MGC manual<sup>6</sup>](https://github.com/oceanmapping/community/blob/main/Pages%20from%20472872aa_mgc_compass_r-series_installation.pdf)|
||
||
| **Antenna**                   | **Reference Point**                         | **Source**             |
| AeroAntenna                   | Notch 1.90 inch above base                  | [Antenna 'notch' specification](https://apollosat.com/wp-content/uploads/wpdm-cache/pdfthumbs/46382c244afb86543c0bcc1518662f53.png)|
| Trimble (AeroAntenna) AT1675-540-TS         | Phase center 57.75 mm above base            | [Antenna specification](https://trimbletools.com/cgi-bin/Antenna.ini/display_antenna?antenna=TRM+AT1675-540TS)|
| Trimble GA830                 | Phase center 88.8 mm above base             |  [Antenna specification](https://github.com/oceanmapping/community/blob/main/Trimble%20GA830%20antenna%20diagram%20L1%200p0885%20m%20above%20bottom.pdf)|
| NovAtel GNSS-850              | Phase center 51.7 mm above base             | [Antenna diagram<sup>7</sup>](https://github.com/oceanmapping/community/blob/main/NovAtel%20GNSS%20850%20phase%20center.jpg)|
| NovAtel GPS-702-GG            | Phase center 66.0 mm (L1) above base        | NovAtel GPS-702/701 User Guide | 
| NovAtel GPS-702-GGG           | Phase center 65.0 mm above base             |                        |
| NovAtel GPS-713-GGG-N         | Phase center 61.5 mm (L1) above base        | [Antenna specification](https://hexagondownloads.blob.core.windows.net/public/Novatel/assets/Documents/Papers/GPS-713-GGGL-N-GPS-713-GGG-N-GM-14915135-UG/GPS-713-GGGL-N-GPS-713-GGG-N-GM-14915135-UG.pdf)|
||
||
| **Waterline**                 | **Reference Point**                         | **Source**             |
| Kongsberg                     | WL from origin **meters positive down**     | [Kongsberg manual](https://github.com/oceanmapping/community/blob/main/Kongsberg%20dimensional%20survey%20requirements%20from%20EM304MKII%20manual.PNG)|
||
||
| **PPS Output**                | **Edge Configuration**                      | **Source**             |
| Applanix POS MV               | Falling edge                                | [Applanix manual](https://github.com/oceanmapping/community/blob/main/Applanix_POS_MV_v5_PPS_falling_edge.PNG)|
| Seapath                       | Rising edge                                 | [Seapath 320 manual](https://github.com/oceanmapping/community/blob/main/Seapath_320_PPS_rising_edge.PNG)|

1. Separate TX and RX array offsets for all models except EM2040P, 2040PHS, and possibly 2040C; note that ice-protected systems must be measured on transducer array faces, not ice windows
1. EM2040P and PHS (and possibly C) use a single reference point at the center of the combined transducer unit
1. Bracket reference point, if applicable; otherwise, alongship position of TX array center and athwartship/vertical positions of RX array center (see Reson spec)
1. Applanix POS MV v5 manual (Rev. 4, section 2-8 / p. 44)
1. Seapath MRU [mounting wizard](https://github.com/oceanmapping/community/blob/main/Seapath%20MRU%205plus%20reference%20target%20in%20setup%20wizard.PNG) indicates offsets to target on housing
1. Seapath MCG configuration expects the sensing center
1. Image provided by WHOI (2021 _Atlantis_ EM124 SAT)


# Waterline
<img align="right" src="https://github.com/oceanmapping/community/blob/main/waterline%20overview%20with%20ship%20small.PNG" alt="Waterline measurements from surveyed benchmarks translated into the mapping system reference frame">

If survey data are to be referenced to the water level (regardless of later tide correction), then the waterline on the vessel must be measured and configured appropriately in the mapping system reference frame.

The conventions for measuring and configuring waterline vary, and waterline naturally changes with loading and location around the hull.  For many applications, it is sufficient to estimate waterline using draft marks or sight tubes and converting these into a 'best-fit' water level around the vessel; this yields the waterline offset at the location required by the mapping system.

For instance, Kongsberg requires the Waterline parameter in **[meters, positive down from the origin](https://github.com/oceanmapping/community/blob/main/Kongsberg%20dimensional%20survey%20requirements%20from%20EM304MKII%20manual.PNG)**.  The example shows a best-fit line through water level measurements taken from surveyed benchmarks around the hull, yielding the waterline offset of +1.80 m at the mapping system origin.

The approach outlined above, translating water levels measured from benchmarks into the mapping system frame, is typically sufficient for deepwater mapping referenced to the water level.  However, shallow water configurations may require more detailed waterline estimates with consideration for dynamic draft (if not referenced to the ellipsoid).

<br clear="right"/>

## Waterline worksheet
The MAC has developed a waterline worksheet intended for Kongsberg installations.  This Google Sheet is available for others to use (and provide feedback).

1. Make a copy of the (read-only) [waterline worksheet](https://docs.google.com/spreadsheets/d/18RuH-6TFXN0uOwjN7U-rCR3rWg1q5dJMyQjMAjSYDQw/edit?usp=sharing)
1. Follow the instructions to update each field in green with offsets, reference points, and draft readings
1. Configure the WL result in SIS under Installation Parameters --> Transducer Setup
1. Contact the MAC at [mac-help@unols.org](mailto:mac-help@unols.org) with any questions, suggestions, or errors 

![Overview of MAC waterline worksheet](https://github.com/oceanmapping/community/blob/main/MAC%20Kongsberg%20Waterline%20Worksheet%20example%2020230223.PNG)

# Axis and Sign Conventions
Manufacturers define axis and sign conventions that *must be applied correctly* when interpreting survey reports and configuring software. 
 Misinterpretation of these conventions will cause data quality issues that cannot always be addressed in post-processing.

For example, the Kongsberg reference frame convention is presented below.

![Example of the Kongsberg mapping system reference frame aligned with the vessel.](https://github.com/oceanmapping/community/blob/main/Kongsberg%20reference%20frame%20example.PNG)

Axis and sign conventions are presented below for several hardware manufacturers (alphabetical order).  All units are meters and degrees unless otherwise noted.

For linear offsets, this online [Convention Translator](https://convtrans.lovable.app/) can be used to verify conversions among several common sonar and software providers.

*It is always recommended to confirm these conventions with the most recent manufacturer documentation (and update the wiki accordingly).  Sources are linked if publicly available; otherwise, please consult the manufacturer.*

| **System**       |**+X**|**+Y**|**+Z**|**+Roll**|**+Pitch**|**+Heading**|**+Heave**|**+Waterline**| **Source** |
|:-----------------|:-----|:-----|:-----|:--------|:---------|:-----------|:---------|:-------------|:-----------|
|Applanix          | FWD  | STBD | DOWN | PORT UP | BOW UP   | COMPASS    | DOWN           | N/A              | POS MV V5 Guide (Rev. 4) secs. 2-31, 5-8|
|iXBlue<sup>1</sup>| FWD  | PORT | UP   | PORT UP | BOW DOWN | COMPASS    | N/A<sup>4</sup>| N/A              | PHINS Manual (Rev. Q) pp. 42-45 |
|Kongsberg         | FWD  | STBD | DOWN | PORT UP | BOW UP   | COMPASS    | N/A<sup>4</sup>| DOWN<sup>5</sup> | [EM Installation Manual](https://www.kongsberg.com/globalassets/maritime/km-products/product-documents/427620_em304_installation_manual_en.pdf) p. 140 |
|Reson<sup>2</sup> | STBD | FWD  | UP   | PORT UP | BOW UP   | COMPASS    | N/A<sup>4</sup>| UP<sup>6</sup>   | [Teledyne PDS](http://www.teledynemarine.com/Lists/Downloads/PDS%20leaflets%20and%20manuels/PDS%20Manuals/Teledyne%20PDS%20User%20Manual.pdf) p. 117, [Calibration](http://www.teledynemarine.com/Lists/Downloads/PDS%20leaflets%20and%20manuels/PDS%20Manuals/Multibeam%20Calibration.pdf) p. 20 |
|Seapath           | FWD  | STBD | DOWN | PORT UP | BOW UP   | COMPASS    | DOWN           | N/A              | [MRU 5+ Installation Manual (Rev. 8) pp. 33, 146](https://github.com/oceanmapping/community/blob/main/Seapath%20MRU%205plus%20axis%20and%20sign%20conventions.PNG) |
|Simrad<sup>3</sup>| FWD  | STBD | DOWN | PORT UP | BOW UP   | COMPASS    | N/A<sup>4</sup>| DOWN<sup>7</sup> | [EK80 Manual](https://www.simrad.online/ek80/ref_en/default.htm), Transducer Installation |
||
||
| **Software**     |**+X**|**+Y**|**+Z**|**+Roll**|**+Pitch**|**+Heading**|**+Heave**|**+Waterline**| **Source** |
|Caris HIPS/SIPS   | STBD | FWD  | DOWN | PORT UP | BOW UP   | COMPASS    | (needed) | (needed)     | [Caris HIPS/SIPS v8.1 manual](https://github.com/oceanmapping/community/blob/main/Caris%20axis%20and%20sign%20conventions.PNG)|
|QPS Qimera        | FWD  | STBD | UP   | PORT UP | BOW UP   | COMPASS    | DOWN     | Draft and HADR<sup>8</sup>| [Qimera v2.5 manual](https://qpssoftware.scrollhelp.site/qimera/2.5/qimera-vessel-editor)|
|QPS Qinsy         | STBD  | FWD | UP   | PORT UP | BOW UP   | COMPASS    | UP       || Qinsy Knowledge Base|

1. iXBlue alongship (X), athwartship (Y), and vertical (Z) axes are named '1', '2', and '3', respectively.
1. Reson conventions may differ between models and documents (e.g., T50 dual-head drawings are +X forward, +Y starboard, Z+ down)
1. Simrad rotations are assumed to follow the right-hand rule (as do Seapath and other Kongsberg products)
1. Heave sign conventions in a mapping system are generally controlled by the selected attitude input format (e.g., Simrad 3000 or KM binary)
1. Kongsberg waterline in SIS is positive down from the origin
1. Reson waterline is positive up from the Center of Gravity Point (CGP)
1. Simrad EK80 water level is positive down from the origin (i.e., Kongsberg convention; personal communication 2021-05-04 with Kongsberg support, as this is not stated explicitly in Simrad documentation)
1. Height Above Draft Reference (HADR) is generated automatically in Qimera's vessel configuration, measured +Z up from the vessel's draft reference point (assumed to be the TX array by default) to the mapping system origin height; in other words, the difference between HADR and measured draft (both measured +Z up from the draft reference) equals the Kongsberg 'Waterline' (+Z down from mapping system origin)

## Right-Hand Rule
Coordinate systems can be described as 'right-handed' (RH) or 'left-handed' (LH) based on the orientation of the +Z axis from the X-Y plane.

![Vessel reference frame and right-hand rule example](https://github.com/oceanmapping/community/blob/main/Applanix%20sign%20convention%20no%20figure%20number%20small.PNG)

In both cases, you can easily visualize a RH or LH coordinate system using your thumb as +X, pointer finger as +Y, and middle finger as +Z.  The only difference is which hand is used; this changes the orientation of the 'Z' finger relative to the 'X' and 'Y' fingers.

*Rotations* about these axes are typically described by the [right-hand rule](https://en.wikipedia.org/wiki/Right-hand_rule).  After aligning the right-hand thumb with the positive axis, the curvature of the right hand (i.e., the direction that the fingers are pointing) represents a positive rotation about that axis.  For instance, aligning the RH thumb with the +X axis (toward the bow) indicates that roll (rotation about X) is positive with starboard side down and port side up.

Most mapping systems use a right-handed coordinate system for linear offsets and follow the right-hand rule for angular offsets.  Almost all manufacturers use +X as the alongship axis, positive toward the bow.  The difference between manufacturers is typically the orientation of +Z (up or down) and the corresponding change in +Y (to starboard or port); these are still RH systems, simply rotated 180 degrees around the X axis.

Of course, a manufacturer may follow a LH system and apply the left-hand rule, so it **is critical to review and adhere to the manufacturer's definitions**.

