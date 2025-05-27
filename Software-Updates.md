It is good practice to keep software and firmware updated as manufacturers release new versions.

These updates can help your mapping program avoid problems that other users have reported to the manufacturer.  When problems do arise, technical support will frequently suggest updating to the latest versions, anyway, before troubleshooting can begin in earnest.  This keeps the focus on 'new' problems and improves troubleshooting for all.

# Resources
This section highlights resources for updating software/firmware on common mapping systems, ancillary equipment, and processing packages (organized by manufacturer or trade name).

Wherever possible, the MAC suggests that manufacturers provide a public overview of software versions and descriptive release notes to help technicians assess their equipment and plan updates.  Manufacturers are encouraged to [provide the recommended links](mailto:omcadmin@ccom.unh.edu) for this page (and will be added if not already listed).

**This page is not intended to replace or duplicate manufacturer guidance.**

## Applanix
1. [General Support](https://www.applanix.com/contact.htm#support)
1. [Product EOL Tables](https://www.applanix.com/support/eol-tables.htm) (scroll down)

### KM Binary output from POS MV
For Kongsberg users, it is typically simpler / better to provide position, attitude, and attitude velocities in KM Binary format over ethernet (and may be required for [some installations](https://github.com/oceanmapping/community/issues/55)).

POS MV users can enable KM Binary output with the following steps:
1. Update POSView to 11.7 or later
1. Contact [Applanix support](mailto:marinesupport@applanix.com):
    1. provide the POS serial number
    1. request the latest POSConfig utility and an activation code for KM Binary output
1. Run the POSConfig utility and enable 'Option 37' (KM Binary) with the activation code
1. Configure Input/Output Ports Set-Up --> Binary on Ethernet --> Enable 'KMB' format with following settings:
    1. 100 Hz update rate
    1. Roll positive with port side up
    1. Pitch positive with bow up
    1. Heave positive up

## CARIS
## Edgetech
## iXBlue

## Kongsberg
SIS 5 users with latest-generation EM systems are encouraged to update and verify current firmware with Kongsberg support.

NOTE: Before updating to SIS 5.14.X, all Kongsberg software, files, and folders from previous versions MUST be deleted. Failure to delete these may result in communication ('socket closed') errors between the HWS (PC running SIS) and the PU. This issue requires a completely fresh reinstall from a separate laptop cabled directly to the PU.

1. [EM update notifications](https://www.kongsberg.com/discovery/support/newsletter-mapping/) - _**Recommended:**_ Sign up for notifications about EM and SBP software updates
    1. _Note: disable ad blockers if the sign-up fields do not display_
1. [Software Downloads](https://www.kongsberg.com/discovery/support/software-downloads/) 
1. [Product Support](https://www.kongsbergdiscovery.net/) - Manuals, datagram format descriptions, and other support


Customer support:
1. [Kongsberg Discovery- General](https://www.kongsberg.com/discovery/support/) - Search topics and find contact information
1. [KM-Support App (iPhone/Android)](https://www.kongsberg.com/maritime/support/km-support-app/) - Quickly connect to support engineers (works for Kongsberg Discovery too). If you are having a critical issue, please CALL. 
1. [US - Kongsberg Discovery U.S.](https://www.kongsberg.com/discovery/contact/where-to-buy/?selectedOffice=201849) - US sales and support based in Lynnwood, WA (email [KD US Customer Support](mailto:support.lynnwood@kd.kongsberg.com))
1. [KD Hydrographic Customer Support (Horten)](mailto:support.umap@kd.kongsberg.com)

## NORBIT
## QPS

1. [Software downloads and release notes](https://qps.nl/downloads/)
1. [QPS Support Desk](https://qpssoftware.atlassian.net/servicedesk/customer/user/login?destination=portals) - Support tickets, voting, and contact
1. [Qimera system requirements](https://qps.nl/qimera/all-specifications/) - recommended hardware and setup
    1. Seemingly small differences in graphics cards and data storage can strongly impact the user experience!
## R2Sonic
## RDI
## Reson
## Seabird
## Seapath
## Simrad
1. [Current EK80 software and release notes](https://www.kongsberg.com/discovery/ocean-science/ek80-family/ek80/)
    1. Download links are handled through your Simrad representative or Simrad Dealer Club
1. [Other Ocean Science support](https://www.kongsberg.com/discovery/ocean-science/) - Including EK80, EC150, ME70, etc.

## Sippican
## Turo
