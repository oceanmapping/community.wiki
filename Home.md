![SF Bay sand waves [https://maps.ccom.unh.edu/portal/apps/webappviewer/index.html?id=c006169df0c84097a0f943b3ef027e67]](https://github.com/oceanmapping/community/blob/main/oceanmapping%20community%20wiki%20banner%20SF%20Bay%20ESRI%20CCOM%20map%20server%20narrow%20v2.PNG)

The **Ocean Mapping Community Wiki** is hosted by the [Multibeam Advisory Committee (MAC)](https://mac.unols.org), providing resources and expertise from the global ocean mapping community, with the aim of improving data quality and uptime for all.

This platform is for sharing your configurations, practices, and 'lessons learned' with other mappers.

# Contributing
We hope you'll [add your expertise](https://github.com/oceanmapping/community/wiki/Adding-and-Editing-Content) to the conversation and [provide feedback](#contact-us).

# Multibeam topics
A wide variety of topics have been suggested by partners in academia, government, and industry.

1. [Dimensional control](https://github.com/oceanmapping/community/wiki/Dimensional-control) - recommendations for acquiring sensor offsets to enhance system accuracy
1. [Calibration](https://github.com/oceanmapping/community/wiki/Calibration-(Patch-Test)) - how to calibrate the multibeam sonars
1. [Sound speed](https://github.com/oceanmapping/community/wiki/Sound-Speed) - best practices and recommendations for incorporating sound speed into the multibeam survey
1. [Data acquisition](https://github.com/oceanmapping/community/wiki/Data-Acquisition)
1. Data processing
1. Performance testing
1. [Assessment tools](https://github.com/oceanmapping/community/wiki/Assessment-Tools) - tools to help assess multibeam data quality and performance
1. Transit mapping
1. [Troubleshooting](https://github.com/oceanmapping/community/wiki/Troubleshooting) - common symptoms and solutions for acquisition and processing
1. Bug trackers

# Other mapping topics
Links to other system guidance, from the surface through the seabed.
## ADCP Resources
[UHDAS](https://currents.soest.hawaii.edu/uhdas_home/) - University of Hawaii Data Acquisition System for ADCPs

[UHDAS Presentation at RVTEC 2020](https://www.unols.org/sites/default/files/202010rvt_ap07.pdf)

## Midwater Mapping
1. [What is Water Column Data?](https://storymaps.arcgis.com/stories/e245977def474bdba60952f30576908f)
1. [Water Column Mapping](http://ccom.unh.edu/theme/water-column-mapping) - UNH overview
1. [Water Column Sonar Data Viewer](https://www.ngdc.noaa.gov/maps/water_column_sonar/index.html) - where to find publicly available water column data
1. Midwater Mapping Working Group

### Fisheries Water Column Sonars
Some vessels may also collect data with an EK60 or EK80 system, which can be contributed to the NOAA Water Column Sonar Data archive linked above. Many fisheries/acoustics groups will use their own MatLab regimes to process the data. Some groups use [Echoview](https://echoview.com/) for target detection and other in-depth analysis. Others, like those looking for seeps or other anomalies, use [Fledermaus Midwater](https://www.qps.nl/fledermaus/). 

#### Open Source Tools for processing EK data
1. [ESP3](https://github.com/petejan/esp3)
1. [EchoLab](https://github.com/CI-CMG/pyEcholab/tree/RHT-EK80)

## Subbottom Profiling
Subbottom topics

# Resources
Below are a few helpful resources to find, manage and evaluate ocean mapping data.

## Finding Data
1. [GMRT resources](https://www.gmrt.org) - only processed data is published to this grid; GMRT includes much more than bathymetry
1. [GEBCO](https://download.gebco.net/) - download grids with or without satellite altimetry mask
1. [IHO Data Centre for Digital Bathymetry](https://www.ncei.noaa.gov/maps/iho_dcdb/) - find out where industry and other non-public data exists
1. [NCEI Bathymetry Viewer](https://www.ncei.noaa.gov/maps/bathymetry/) - most of the data in this mosaic is not processed--user beware
1. [EMODnet Bathymetry](https://www.emodnet-bathymetry.eu/data-products) - data for the European region; can also find out where non-public data exists and make inquiries for access
1. [SCUFN](https://www.gebco.net/about_us/committees_and_groups/scufn/) How to determine if a feature has already been named, or to submit a name for a new seafloor feature!

## Data Tools
1. [Ocean Data Tools](https://github.com/OceanDataTools) - tools for data acquisition, management and event logging, including OpenRVDAS, OpenVDM and Sealog. 
1. GMRT Tiler - used to evaluate processed data compared to the GMRT grid before submitting--this helps identify issues with sound velocity, etc. so that you can be sure that what you are submitting is suited for archive

## Planning Tools
1. [NOAA Tides & Currents](https://tidesandcurrents.noaa.gov/stations.html?type=Water+Levels)
1. [GMRT Map Tool](https://www.gmrt.org/GMRTMapTool/) - helpful for locating/downloading background data for planning maps, Fledermaus visualizations, etc. 
1. [SmartMap](https://www.hydroffice.org/smartmap/) - sound speed forecasting and line planning web service  
1. [Coordinate Systems](https://epsg.io/) - find the espg code for a given coordinate system (useful for QPS, ESRI, etc.) 
1. [Coordinate Conversion](http://rcn.montana.edu/resources/converter.aspx) - handy for converting between geographic and UTM for single points
1. [UNH Map Portal](https://maps.ccom.unh.edu/portal/home/) - a library of web map applications for background data products, also available to integrate with ESRI Arc Pro/Online
1. [Mapshaper](https://mapshaper.org/) - quick conversions of line planning file formats

## Best Practices
1. [Ocean Best Practices](https://www.oceanbestpractices.org/) - repository for ocean science SOPs from around the world
1. [GEBCO Manual](https://www.gebco.net/data_and_products/gebco_cook_book/)
1. [NOAA OER DEEPWATER EXPLORATION MAPPING PROCEDURES MANUAL](https://oceanexplorer.noaa.gov/data/publications/media/mapping-procedures-manual.pdf) - reference for how NOAA OER conduct mapping operations on the NOAA Ship Okeanos Explorer

## Helpful Presentations
1. [Sonar Synchronization and Tradeoffs](https://github.com/oceanmapping/community/blob/main/201910rvt_breakout10_ekfmtradeoffs.pdf)
1. [Rolling Deck to Repository](https://www.unols.org/sites/default/files/202010rvt_ap04.pdf)
1. [Open Vessel Data Management](https://www.unols.org/sites/default/files/202010rvt_ap06.pdf)
1. [Lessons Learned from a Successful Integration of the EM 304 MKII Variant Multibeam Sonar](https://www.unols.org/sites/default/files/202110RVTap_08.pdf)

# Contact Us
[Kevin Jerram](mailto:mac-help@unols.org), UNH CCOM-JHC, Multibeam Advisory Committee\
[Shannon Hoy](mailto:shannon.hoy@noaa.gov), NOAA Office of Ocean Exploration and Research\
[Colleen Peters](mailto:colleen.peters@saildrone.com), Saildrone