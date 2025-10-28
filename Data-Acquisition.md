# Seeking Contributors
This section is under development. If you have expertise in multibeam data acquisition, please reach out to the admins at omcadmin@ccom.unh.edu to become a contributor today!

# Overview
Resources for planning and conducting a multibeam survey.

Add / modify topics as needed. This page is not going to be a one-size-fits-all SOP, as platforms, systems, and survey requirements vary wildly.  These resources may be split into different pages as they grow.

See [Transit Mapping](https://github.com/oceanmapping/community/wiki/Transit-Mapping) for optimizing mapping opportunities on transits.

# Planning
Where do you want to survey?

## Finding existing data
Links to data repositories and planning resources

1. [GMRT resources](https://www.gmrt.org) - only processed data is published to this grid; GMRT includes much more than bathymetry
1. [GMRT Map Tool](https://www.gmrt.org/GMRTMapTool/) - select subsets of GMRT data for download in a variety of formats 
1. [GEBCO](https://download.gebco.net/) - download grids with or without satellite altimetry mask
1. [Seabed2030](https://seabed2030.org/) - a global effort to map the seafloor in high resolution
1. [IHO Data Centre for Digital Bathymetry](https://www.ncei.noaa.gov/maps/iho_dcdb/) - find out where industry and other non-public data exists
1. [NCEI Bathymetry Viewer](https://www.ncei.noaa.gov/maps/bathymetry/) - most of the data in this mosaic is not processed - user beware
1. [EMODnet Bathymetry](https://www.emodnet-bathymetry.eu/data-products) - European data portal, including access requests for non-public data
1. [AusSeabed Data Portal](https://www.ausseabed.gov.au/data) - Australian marine data resources, including national compilations and regional surveys 
1. [SCUFN](https://www.gebco.net/about_us/committees_and_groups/scufn/) - find a seafloor feature name, or submit a name for a new seafloor feature!
1. [GeoMapApp](https://www.geomapapp.org/_) - visualize a variety of geoscience datasets on top of the GMRT base map

## Planning surveys
1. [NOAA Tides & Currents](https://tidesandcurrents.noaa.gov/stations.html?type=Water+Levels) - predicted and verified tides for planning and processing
1. [HydrOffice SmartMap](https://www.hydroffice.org/smartmap/) - sound speed forecasting and line planning web service  
1. [UNH Map Portal](https://maps.ccom.unh.edu/portal/home/) - web map apps for CCOM-related data products; also available to integrate with ESRI Arc Pro/Online
1. [AusSeabed Survey Coordination](https://www.ausseabed.gov.au/survey-coordination-tool) - identify areas of interest and coordinate survey plans within Australian waters
1. [Multibeam Survey Plan for Scientists](https://docs.google.com/document/d/1FSebk7vng6YcwCU6bnDFTM10T517JpF9pzSm9GoxZoA/edit?usp=sharing) - a template for helping science parties communicate their survey priorities (copy and modify for each ship)

## Creating line plans
Helpful tools for converting and translating waypoints
1. [HydrOffice SmartMap Survey Planner (Beta)](https://www.hydroffice.org/smartmap/) - draw lines, fill areas, export, and import (Hypack .lnw and GeoJSON)
1. [Coordinate Systems](https://epsg.io/) - find the EPSG code for a given coordinate system (useful for QPS, ESRI, etc.) 
1. [Coordinate Conversion](http://rcn.montana.edu/resources/converter.aspx) - handy for converting between geographic and UTM for single points
1. [Mapshaper](https://mapshaper.org/) - quick conversions of line planning file formats
1. [ECDIS converter](https://github.com/oceanmapping/community/wiki/Assessment-Tools#ecdis-converter) - convert waypoints into ECDIS and other formats
    1. Need a different format?  Submit a request (and example) to mac-help@unols.org and it could be added in a future version!

## Finding ancillary information
1. [NOAA Tides & Currents](https://tidesandcurrents.noaa.gov/stations.html?type=Water+Levels) - predicted, observed, and verified tides in US waters

# Coverage
How much coverage do I need?

Coverage is typically specified in the Cruise/Mission Plan. In deeper water, during exploration operations, 30-50% is common. In the inshore environment, where tides, currents and sound speed are widely variable, more overlap is generally encouraged.  For the purpose of making nautical charts, 200% coverage (100% overlap) is generally required. 

If available, it is helpful to use a table or swath curve from the multibeam manufacturer to estimate how much coverage you should expect in a given depth. If one is not available (some companies hesitate to publish these as there are so many factors that contribute to swath width), then you may build one with your own data for future reference. This will allow you to see the expected swath for a given depth, pick an overlap percentage and then calculate the recommended line spacing. 

![Example Swath Coverage](https://github.com/oceanmapping/community/blob/main/Example%20swath%20coverage.png)

Once you have compiled data for your system on your platform, you can create a handy visual diagram for reference by all mappers.

For Kongsberg EM systems, this information can be found in the Product Description for the EM system. The product description can be found in the EM system installation files on your workstation at _C:\Program Files\Kongsberg Maritime\EMSystem\Doc\EM_.

If you install Seafloor Information System (SIS) with an EM system, you can also access this document through the documents main page; this is found in the installation documents or through the SIS Help menu at _C:/Program%20Files/Kongsberg%20Maritime/EMSystem/Doc/EM/EM_documents.html_.

Each table notes which size array is used, warm or cold ocean, and the three main types of substrates for comparison. These figures are a GUIDE based on theoretical performance, and it is recommended to collect data with your system and observe the real-world performance of your system as results may vary between platform, installation, environment, and system maintenance. 

[Future: insert Charlie's Okeanos Explorer coverage graphic]

# Acquisition
## Sound speed
See the [Sound Speed](https://github.com/oceanmapping/community/wiki/Sound-Speed) page for details on this critical consideration. 

It is imperative to collect sound speed at the transducers and profiles through the water column while conducting a survey. There are several different tools, many of which are described on the [Sound Speed](https://github.com/oceanmapping/community/wiki/Sound-Speed) page. 
1. While offshore, working in the deep ocean, 4 profiles per day are common. XBTs and UCTDs are helpful because you can conduct a profile while underway, not having to stop mapping. 
1. While inshore, you may need significantly more--which is why moving vessel profilers are common on hydrographic survey ships/launches. They do not require the vessel to stop. 
1. While working offshore, but in a dynamic environment (e.g Columbia River, Chesapeake Bay, Gulf Stream), you may need to conduct profiles as much as once per hour or two. 

It is important to monitor the data as it is coming in--the Kongsberg SIS software allows the user to see when there is "too great" a difference between the probe and the recent profile, which is very helpful to signal that a new cast is needed. It is also important to examine the data as it is being collected (where practicable!) to ensure that there are no significant velocity artifacts. By collecting lots of profiles, you then have the option to select different profiles (e.g. nearest in time or distance) in post-processing, according to whichever profile reduces artifacts the most. 

## Navigation sources
For vessels with multiple navigation sources, it is imperative that the active position, attitude, attitude velocity, and timing sources are consistent during acquisition.  See this example of [selecting active navigation sources](https://github.com/oceanmapping/community/blob/main/Selecting%20active%20navigation%20sources%20in%20SIS%20-%20MGL2301%20example.pdf) as an overview of the sources that must be valid and selected consistently.

Secondary or 'backup' navigation sources should be logged to the raw files, if possible.  These data may be applied in post-processing if issues arise with the primary source that were not detected or resolved quickly during acquisition, potentially 'saving' the survey dataset.  Note there are some components of the active source that are applied in real time and cannot be fully applied in post-processing, even if logged (e.g., attitude velocity for Doppler correction).

For this reason, it is important that all configurations and offsets for secondary or 'backup' navigation sources be fully reviewed and calibrated (patch tested) to the same standard as the primary navigation source.  Given the challenge of finding suitable time and locations for emergency patch tests, it is often most efficient and least risky to patch test all navigation sources using the same site at the start of the field season or before major survey missions. See the [MBES Test Site Database](https://arcg.is/1GC04u0) and [Calibration](https://github.com/oceanmapping/community/wiki/Calibration-(Patch-Test)) sections for more information, and reach out to the [OMC Admins](mailto:omcadmin@ccom.unh.edu) with any feedback or questions on these topics.

## Runtime parameters
Recommended settings depend on the survey goals and systems in use. It is generally recommended to start with a 'baseline' or 'automatic' setup and then dial it in according to the depth, weather conditions, substrate, etc., as necessary to maintain high swath quality and coverage.

The following settings can be considered a 'starting point' for general mapping with Kongsberg EM systems. Depth gates MUST be adjusted to accommodate the changing seafloor and avoid losing data. Note: these are similar to the [swath coverage testing parameters](https://github.com/oceanmapping/community/wiki/Assessment-Tools#runtime-parameters), which are meant to illustrate performance under 'typical' mapping conditions.

| Parameter               | Recommended | Notes                       |
|-------------------------|-------------|-----------------------------|
| **Depth mode**          | Automatic   |                             |
| **Dual swath**          | Dynamic     |                             |
| **FM Transmission**     | Enabled     | Read checkbox carefully <sup>1</sup>|
| **Max angles (deg)**    | 75°/75°     | 70°/70° for some systems    |
| **Max coverage (m)**    | Maximum     | Varies by model             |
| **Depth limits**        | As needed   | Adjust as needed<sup>2</sup>|
| **TX power**            | Maximum     | 0 dB                        |
| **Frequency**           | Typical     | Match 'typical' mapping freq. <sup>3</sup>|
| **Pitch stabilization** | Enabled     |                             |
| **Alongship direction** | 0           |                             |
| **Auto tilt**           | Off         |                             |
| **Yaw stabilization**   | RMH         | Relative Mean Heading (Med.)|
| **Enable scanning**     | Off         |                             |
| **Spike filter**        | Medium      |                             |
| **Range gate**          | Normal      |                             |
| **Phase ramp**          | Normal      |                             |
| **Penetration filter**  | Off         |                             |
| **Slope filter**        | Checked     |                             |
| **Aeration filter**     | Unchecked   |                             |
| **Sector tracking**     | Unchecked   |                             |
| **Interference filter** | Unchecked   |                             |

1. The FM checkbox *enables* or *disables* this option, depending on software version; ensure the correct selection to enable FM transmission as needed
1. Operator should monitor the system and adjust depth gates as necessary to reduce outliers while ensuring a sufficient buffer to accommodate changes
1. If user-selectable, the frequency range should match that used for ‘typical’ mapping operations (e.g., as a starting point, 40-100 kHz for EM712, 70-100 kHz for EM710, and 300 kHz for EM2040, unless otherwise specified)


### Filters
**Penetration Filter Strength**: Kongsberg recommends that you keep the penetration filter **OFF** unless you actually observe penetration issues. The penetration filter forces the bottom detector to look for a weaker signal shallower than the strongest and best bottom candidate. Penetration issues will be visible in the Water Column window -- the bottom detections around nadir will start tracking on subbottom layers. In areas without penetration, this filter may lead to detections above the bottom. This may show up as 'lifted' seafloor along nadir going up and down slopes; in this case, the penetration filter is leading to tracking on strong sidelobes from up-slope.

<img src="https://github.com/oceanmapping/community/assets/80911286/466ef550-76b2-4831-83c7-1dfbdf418b93" width=50% height=50%>  

Example of penetration visible in the Water Column window. The bottom detections are 'latching on' to sub-surface layers.

<img src="https://github.com/oceanmapping/community/assets/80911286/3aae1f91-b48a-47ee-a368-68c54481d681" width=50% height=50%>  

Example of tracking on a weaker signal due to the penetration filter being on over a sloped area.

<img src="https://github.com/oceanmapping/community/assets/80911286/d14f1c0d-b041-4a93-8c8f-3111af415857" width=50% height=50%>  

Example of a 'lifted' section of seafloor due to mistracking.

## Watchstanding
Number ONE is to WATCH the acquisition of data. Do not try to do too many things at once! It is highly recommended to have two separate people (when feasible) for acquisition and processing. If you get distracted, you can easily leave holidays in the data, miss logging cues, or completing regular system checks. The number one most important thing is to collect high quality data--processing always comes second. 

It is important to either log your settings periodically, or provide a review of the settings during a watch handover. If you change the min/max depth, for example, and the next person doesn't notice, a holiday can be left in the survey which will take additional time to fill in. 

Many vessels have developed watch-standing checklists. This is very helpful to lay out the specific things that need to be checked periodically. This not only helps you remember what to do, but is helpful in training new surveyors. 

It is also helpful to log changes to the acquisition settings, observations in the acquisition screen, SVP casts, etc. Anything that a processor might need to know if they see anything questionable in the data. 

# Processing
Recommendations for minimum required processing effort underway to ensure data quality

See the [Data Processing](https://github.com/oceanmapping/community/wiki/Multibeam-Data-Processing) page for further details on processing practices. 

In general, you want to do enough processing underway to verify that what you are seeing in acquisition is reflected correctly in preliminary bathymetry products.

Some basic data quality examples to check include:
1. No 'holidays' (gaps in coverage)
1. No gaps between lines (improper line spacing)
1. Sound velocity alignment
1. No major navigation/motion issues
1. Adequate data density for desired resolution
1. No major or concerning outliers
    1. These may be related to acquisition settings (e.g., filters) that can be modified or environmental factors (e.g., sea state, bubbles) that might be more difficult to avoid

Some vessels will perform other operations and require products to select locations for deploying other equipment (e.g., dredging or coring). See the [Data Processing](https://github.com/oceanmapping/community/wiki/Multibeam-Data-Processing) page for suggestions. 

## Metadata
Data is only as useful as its description for downstream users. It is recommended to provide an Acquisition or Cruise Report with each survey that details information about the mission, what was completed, what was discovered or achieved. 

### Examples
1. [EX-21-01 Mapping Data Acquisition and Processing Summary Report](https://repository.library.noaa.gov/view/noaa/30738)
1. [Ocean Exploration Cooperative Institute Data Management Plan](https://web.uri.edu/oeci/files/2021-02-02_OECI_DMUWG_DMP-Plan.pdf)

