# Overview
Data quality depends directly on correct configuration of linear and angular offsets between mapping sensors, typically determined through a dedicated survey of the vessel and sensors.  At a minimum, this survey includes locations and angles (meeting manufacturer uncertainty requirements) for the TX and RX arrays, motion sensor(s), and GNSS antennas in a uniform reference frame aligned with the vessel.

Many multibeam systems apply these offsets in real-time for beamforming and beemsteering; likewise, other calibration (e.g., 'patch test') results depend directly on these numbers.  Consequently, the data quality issues that arise from incorrect configuration of offsets cannot be fully addressed in post-processing.  

[Add dimensional control topics]

# Survey reports
A single vessel survey report is commonly referenced for the entire service life of a multibeam mapping system.  Keeping this in mind, the costs of a high-quality survey and clear report are small compared to the costs of acquiring and processing reduced-quality data.

The MAC developed a set of [recommendations for mapping vessel survey reports](https://github.com/oceanmapping/community/blob/main/MAC%20Survey%20Report%20Recommendations%20v1p0.pdf) based on a wide array of experiences interpreting these documents.  This guide is intended to help the surveyor ensure that their final report can be easily and correctly interpreted by the vessel operator to reduce windows of opportunity for error in translation, as well as serve as a clear foundation for future vessel surveys in the years ahead.

The recommendations address a few common pitfalls:

1. even 'good' survey results (meeting the manufacturer's requirements) are reported with ambiguous, inconsistent, or incorrect axis and sign conventions;
1. the mapping system reference frame and sensor reference points are not clearly identified;
1. the report lacks photos or diagrams of the measured locations, leading to errors in interpretation; 
1. mapping systems are sometimes configured using 'draft' reports before errors are discovered (e.g., when a final report is not available before sea acceptance trials).

The MAC welcomes other user experiences and recommendations related to mapping system survey reports.

# Axis and Sign Conventions
Manufacturers define axis and sign conventions that *must be applied correctly* when interpreting survey reports and configuring software. 
 Misinterpretation of these conventions will cause data quality issues that cannot always be addressed in post-processing.

Axis and sign conventions are presented below for several hardware manufacturers (alphabetical order).  All units are meters and degrees unless otherwise noted.

*It is always recommended to confirm these conventions with the most recent manufacturer documentation.  Sources are linked if publicly available; otherwise, please consult the manufacturer.*

| System      | +X  | +Y   | +Z   |  +Roll  | +Pitch   | +Heading| +Heave         | +Waterline       | Source    |
|-------------|-----|------|------|---------|----------|---------|----------------|------------------|-----------|
|**Applanix** | FWD | STBD | DOWN | PORT UP | BOW UP   | COMPASS | DOWN           | N/A              | POS MV V5 Guide (Rev. 4) secs. 2-31, 5-8|
|**iXBlue**   | FWD | PORT | UP   | PORT UP | BOW DOWN | COMPASS | N/A<sup>4</sup>| N/A              | PHINS Manual (Rev. Q) pp. 42-45 |
|**Kongsberg**| FWD | STBD | DOWN | PORT UP | BOW UP   | COMPASS | N/A<sup>4</sup>| DOWN <sup>5</sup>| [EM Installation Manual](https://www.kongsberg.com/globalassets/maritime/km-products/product-documents/427620_em304_installation_manual_en.pdf) p. 140 |
|**Reson**    | STBD| FWD  | UP   | PORT UP | BOW UP   | COMPASS | N/A<sup>4</sup>| UP <sup>6</sup>  | [Teledyne PDS](http://www.teledynemarine.com/Lists/Downloads/PDS%20leaflets%20and%20manuels/PDS%20Manuals/Teledyne%20PDS%20User%20Manual.pdf) p. 117, [Calibration](http://www.teledynemarine.com/Lists/Downloads/PDS%20leaflets%20and%20manuels/PDS%20Manuals/Multibeam%20Calibration.pdf) p. 20 |
|**Seapath**  | FWD | STBD | DOWN | PORT UP | BOW UP   | COMPASS | DOWN           | N/A              | MRU 5+ Installation Manual (Rev. 8) pp. 33, 146 |
|**Simrad**   | FWD | STBD | DOWN | PORT UP | BOW UP   | COMPASS | N/A<sup>4</sup>| DOWN <sup>7</sup>| [EK80 Manual](https://www.simrad.online/ek80/ref_en/default.htm), Transducer Installation |

1. iXBlue alongship (X), athwartship (Y), and vertical (Z) axes are named '1', '2', and '3', respectively.
1. Reson conventions may differ between models and documents (e.g., T50 dual-head drawings are +X forward, +Y starboard, Z+ down)
1. Simrad rotations are assumed to follow the right-hand rule (as do Seapath and other Kongsberg products)
1. Heave sign conventions in a mapping system are generally controlled by the selected attitude input format (e.g., Simrad 3000 or KM binary)
1. Kongsberg waterline in SIS is positive down from the origin
1. Reson waterline is positive up from the Center of Gravity Point (CGP)
1. Simrad EK80 water level is positive down from the origin (i.e., Kongsberg convention; personal communication 2021-05-04 with Kongsberg support, as this is not stated explicitly in Simrad documentation)

## Right-Hand Rule
Coordinate systems can be described as 'right-handed' (RH) or 'left-handed' (LH) based on the orientation of the +Z axis from the X-Y plane.

![Vessel reference frame and right-hand rule example](https://github.com/oceanmapping/community/blob/main/Applanix%20sign%20convention%20no%20figure%20number%20small.PNG)

In both cases, you can easily visualize a RH or LH coordinate system using your thumb as +X, pointer finger as +Y, and middle finger as +Z.  The only difference is which hand is used; this changes the orientation of the 'Z' finger relative to the 'X' and 'Y' fingers.

*Rotations* about these axes are typically described by the [right-hand rule](https://en.wikipedia.org/wiki/Right-hand_rule).  After aligning the right-hand thumb with the positive axis, the curvature of the right hand (i.e., the direction that the fingers are pointing) represents a positive rotation about that axis.  For instance, aligning the RH thumb with the +X axis (toward the bow) indicates that roll (rotation about X) is positive with starboard side down and port side up.

Most mapping systems use a right-handed coordinate system for linear offsets and follow the right-hand rule for angular offsets.  Almost all manufacturers use +X as the alongship axis, positive toward the bow.  The difference between manufacturers is typically the orientation of +Z (up or down) and the corresponding change in +Y (to starboard or port); these are still RH systems, simply rotated 180 degrees around the X axis.

Of course, a manufacturer may follow a LH system and apply the left-hand rule, so it **is critical to review and adhere to the manufacturer's definitions**.


