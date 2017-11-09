All inputs to the model are stored in the inputs sub-directory under the project folder.

## Networks and Zones

The primary input for a scenario is the SOABM.ver VISUM master version file.  This file contains the multiple zone systems, all zonal attributes, the highway network, and the transit network.  The version file uses the following VISUM network objects:

1. Nodes – network nodes, with no required attributes.
2. Links – network links, with the attributes required in Table 5.1.  VISUM’s CapPrT attribute is set during the skimming and assignment procedures based on the user-defined attributes for per lane capacity, number of lanes, and network time-of-day hourly factors. 
3. Turns – network turns, with no required attributes except for TSysSet=empty for prohibited turns.
4. Zones – TAZS, with the attributes required in [Table]() 4.4.  TAZs in SOABM are only for use auto skims and assignment and therefore do not contain land use data.  External TAZs are numbered 1-99 and internal TAZs are 100+.
5. Connectors – TAZ connectors, with TSySet and t0 (initial travel time) set.  Only TAZ (auto) connectors are coded in the input file.  The VISUM Python procedures code the MAZ and TAP connectors.  Make sure to code nodes along walk and bike paths so MAZ connectors can be built.
6. Main Zones – MAZs, with the attributes required in [Table]() 4.2.  SOABM generates all trips to and from MAZs, which requires all land use data to be coded at the MAZ level as well.  The MainZone SEQMAZ field is export to OR-RAMP as the MAZ ID.  The MainZone TAZ field is export to OR-RAMP as the MAZ’s TAZ.  The SEQMAZs is calculated by the procedures and is numbered from 1 to X, with X equal to the number of MAZs.  There are no external MAZs.  The MAZ polygon needs to be drawn since the VISUM calculated attribute AreaMi2 is used for the MAZ area for the density measures.  
7. Stop Points – Physical transit stops, with no required attributes.
8. Stop Areas – TAPs, with the attribute required in [Table]() 4.5.  TAPs are numbered from 1 to X, with X equal to the number of TAPs.  The Stop area ID is used as the TAP ID in OR-RAMP.  There can be multiple stop points per stop area in VISUM, but this is currently not the case since the network was imported from Google transit.  
9. Stops – Groups of stop areas.  There can be multiple stop areas per stop in VISUM, but this is currently not the case since the network was imported from Google transit.
10. Lines – Transit lines, with no required attributes.  The line name is currently set to the Google transit operator and route number.  The available Transport Systems for transit lines are Bus, Commuter Rail, Express Bus, and Light Rail.
11. Line Routes – Transit lines, with a headway attribute for each time period (see [Table]() 5.3).  The headway needs to be coded in seconds.  If the line is not available in a time period, then set the headway to a very large number such as 99999.  Line routes code the sequence of links and stop points for each line.  The lines are currently coded as round trip line routes due to the Google transit import.  Line routes can be coded by direction if desired.
12. Time Profiles – Transit line link run times and stop dwell times.  The transit line run and dwell times are updated after highway assignment using the VISUM procedure – Set Run and Dwell Times.  Even though Google transit schedules were loaded into the version file in order to calculate headways, they are not used in the model.
13. Network –  Each version file has a master Network object that all network objects inherit from.  The SOABM Network has a link capacity time-of-day factor for calculating time period specific link capacities from the input link attribute one-hour capacity.  

The highway network is shown in [Figure](Inputs#visum-highway-network), with a detailed view of Medford in [Figure](Inputs#medford-highway-network) and Grants Pass in [Figure](Inputs#grants-pass-highway-network). Table 4.1 lists the input link attributes.  For calibration, TomTom speed data was used.  The percent of links with TomTom speed data is summarized in [Figure](Inputs#tomtom-speed-links) below.

### TOMTOM Speed Links
![](wiki_images/figure8.jpg)

### VISUM Highway Network
![](wiki_images/figure9.jpg)

### MEDFORD Highway Network
![](wiki_images/figure10.jpg)

### GRANTS PASS Highway Network
![](wiki_images/figure11.jpg)

The version file also contains the transit networks. Each transit line route has a headway by time-of-day and each line route is currently coded roundtrip. Line routes could be coded by direction if desired. The VISUM stop model (shown in [Figure](Inputs#visum-stop-model)) is used as follows: 1) stop points – transit stop locations, 2) stop areas – TAPs, and 3) stops – groups of stop areas for virtual transferring. Transit walk transferring is also allowed by the assignment and skimming procedures if desired.  Since Stop Areas are converted to VISUM zones for TAP skimming and assignment, a stop area to nearest network node connector is built on-the-fly (as described earlier).  The Grants Pass transit network is shown in [Figure](Inputs#grants-pass-transit-network), whereas the Medford transit network is shown in [Figure](Inputs#medford-transit-network).

### VISUM STOP Model
![](wiki_images/figure12.jpg)

### GRANTS PASS Transit Network
![](wiki_images/figure13.jpg)

### MEDFORD Transit Network
![](wiki_images/figure14.jpg)

### TABLE 4.1 LINK ATTRIBUTES

| Field                | Description                                                                                                                      |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------|
| FromNodeNo           | From node                                                                                                                        |
| ToNodeNo             | To node                                                                                                                          |
| TypeNo               | Link type (used for the VDF function lookup)                                                                                     |
| TSysSet              | Allowed transport systems (i.e. modes): SOV, SOVToll HOV2, HOV2Toll HOV3, HOV3Toll Truck, TruckToll Bike Walk                    |
| V0PrT                | VISUM’s built-in attribute for free flow speed                                                                                   |
| Length               | Link length in miles                                                                                                             |
| Toll_PrTSys(DSEG)    | Toll for each demand segment                                                                                                     |
| Numlanes             | Number of lanes                                                                                                                  |
| LaneCap              | Per lane capacity. VISUM’s CapPrT attribute is overwritten by   the skimming and assignment procedures.                          |
| Speed                | Free flow speed                                                                                                                  |
| <TOD>_Speed          | TomTom speed by time-of-day                                                                                                      |
| Lanes_<TOD>          | Lanes by time-of-day, which is currently set by the TAZ skimming   and assignment procedures based on the Numlanes attribute.    |
| Sidewalk             | (NOT CURRENTLY USED FOR   ASSIGNMENT OR SKIMMING)  0 = No sidewalk, 1 = Sidewalk present                                         |
|    BikeFac           | (NOT CURRENTLY USED FOR   ASSIGNMENT OR SKIMMING)  Bike facility 1 = Class I Path 2 = Class II Lane 3 = Class III Route          |
|  PlanNo              | Facility type 1=Interstate 3=Principal Arterial 4=Minor Arterial 5=Major Collector 6=Minor Collector 7=Local Road 30=Ramp        |

### TABLE 4.2 MAZ (MAINZONE) ATTRIBUTES

| Name    | Description    |
|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SEQMAZ    | MAZ number for CT-RAMP.    From 1 to N (number of MAZs)    |
| NO    | VISUM zone number    |
| TAZID    | TAZ number for CT-RAMP    |
| DISTNAME    | District name    |
| COUNTY    | County    |
| HH    | Number of households    |
| SF_HH    | Number of single family households    |
| DUPLEX_HH    | Number of duplex households    |
| MF_HH    | Number of multifamily households    |
| MH_HH    | Number of mobile home households    |
| EMP_CONSTR    | Construction    |
| EMP_WHOLE    | Wholesale Trade    |
| EMP_RETAIL    | Retail Trade    |
| EMP_SPORT    | Sporting Goods, Hobby, Musical Instruments and Book stores    |
| EMP_ACCFD    | Accommodation and Food Services    |
| EMP_AGR    | Agriculture, Forestry, Fishing and Hunting    |
| EMP_MIN    | Mining, Quarrying, and Oil and Gas Extraction    |
| EMP_UTIL    | Utilities    |
| EMP_FOOD    | Food Manufacturing    |
| EMP_WOOD    | Wood Product Manufacturing    |
| EMP_METAL    | Primary Metal Manufacturing    |
| EMP_TRANS    | Transportation     |
| EMP_POSTAL    | Postal Service    |
| EMP_INFO    | Information    |
| EMP_FINANC    | Finance and Insurance    |
| EMP_REALES    | Real Estate and Rental and Leasing    |
| EMP_PROF    | Professional, Scientific, and Technical Services     |
| EMP_MGMT    | Management of Companies and Enterprises    |
| EMP_ADMIN    | Administrative and Support and Waste Management    |
| EMP_EDUC    | Educational Services    |
| EMP_HEALTH    | Health Care and Social Assistance    |
| EMP_ARTS    | Arts, Entertainment, and Recreation    |
| EMP_OTHER    | Other Services (except Public Administration) Religious    |
| EMP_PUBADM    | Public Administration    |
| EMP_TOTAL    | Total employment    |
| ENROLLK_8    | Grade School K-8 enrollment    |
| ENROLL9_12    | Grade School 9-12 enrollment    |
| ENROLLCOLL    | Major College enrollment    |
| ENROLLCOOT    | Other College enrollment    |
| ENROLLADSC    | Adult School enrollment    |
| universitySqFtClass    | Major university square footage classrooms    |
| universitySqFtOffice    | Major university square footage office     |
| universitySqFtRec    | Major university square footage recreation    |
| ECH_DIST    | Elementary school district    |
| HCH_DIST    | High school district    |
| HOTELRMTOT    | Total number of hotel rooms    |
| PARKAREA    | Parking model code:   1 - Trips with destinations in   this MAZ may choose to park in a different MAZ, parking charges apply   (downtown)   2 - Trips with destinations in   parkarea 1 may choose to park in this MAZ, parking charges might apply (1/4 mile   buffer around downtown)   3 - Only trips with destinations   in this MAZ may park here, parking charges apply (outside downtown paid   parking, only show cost no capacity issue)   4 - Only trips with destinations in this MAZ may park here,   parking charges do not apply (outside downtown, free parking)    |
| HSTALLSOTH    | Number of stalls allowing hourly parking for trips with   destinations in other MAZs    |
| HSTALLSSAM    | Number of stalls allowing hourly parking for trips with   destinations in the same MAZ    |
| HPARKCOST    | Average cost of parking for one hour in hourly stalls in this   MAZ, dollars    |
| NUMFREEHRS    | Number of hours of free parking allowed before parking charges   begin in hourly stalls    |
| DSTALLSOTH    | Stalls allowing daily parking for trips with destinations in   other MAZs    |
| DSTALLSSAM    | Stalls allowing daily parking for trips with destinations in the   same MAZ    |
| DPARKCOST    | Average cost of parking for one day in daily stalls, dollars    |
| MSTALLSOTH    | Stalls allowing monthly parking for trips with destinations in   other MAZs    |
| MSTALLSSAM    | Stalls allowing monthly parking for trips with destinations in   the same MAZ    |
| MPARKCOST    | Average cost of parking for one day in monthly stalls, amortized   over 22 workdays, dollars    |
| HHS    | Average household size in the MAZ    |
| POP    | Total population    |
| HHP    | Total household population (exclude GQ pop)    |
| HH_GQ_CIV    | GQ civilian (half-way houses and other similar GQ not associated   with military housing, on-campus housing, or fraternities/sororities)    |
| HH_GQ_MIL    | GQ military (includes military group quarters housing)    |
| HH_GQ_UNIV    | GQ University students (on-campus or off-campus dormitories,   fraternities, and sororities)    |
| WRK_EXT_PR    | Probability of working outside the region    |
| SCHDIST_NA    | School district name    |
| SCHDIST    | School district code    |
| HH_1    | Number of 1 person household    |
| HH_2    | Number of 2 persons household    |
| HH_3    | Number of 3 persons household    |
| HH_4    | Number of 4+ persons household    |
| TERMTIME    | Terminal time    |
| PARKACRES    | Park acres    |

### TABLE 4.3 LINEROUTE ATTRIBUTES

| Field    | Description    |
|---------------|---------------------------------|
| EA_Headway    | EA period headway in seconds    |
| AM_Headway    | AM period headway in seconds    |
| MD_Headway    | MD period headway in seconds    |
| PM_Headway    | PM period headway in seconds    |
| EV_Headway    | EV period headway in seconds    |

### TABLE 4.4 TAZ (ZONE) ATTRIBUTES

| Field    | Description    |
|----------|--------------------------------|
| No    | 1-7 external; 100+ internal    |

### TABLE 4.5 TAP (STOPAREA) ATTRIBUTES

| Field    | Description    |
|-----------|---------------------------------------------|
| No    | TAP number. From 1 to N (number of TAPs)    |
| CanPnr    | 1 for park and ride available; 0 if not    |

### TABLE 4.6 TIME-OF-DAY PERIODS AND LINK CAPACITIES

| Time-of-Day    | Description    | Hourly   Factor    | VISUM   Network Object    |
|----------------|----------------|--------------------|---------------------------|
| EA    | 3:00-7:00    | 4    | Network\TOD_FACTOR_EA    |
| AM    | 7:00-8:30    | 1.5    | Network\TOD_FACTOR_AM    |
| MD    | 8:30-16:30    | 8    | Network\TOD_FACTOR_MD    |
| PM    | 16:30-18:30    | 2    | Network\TOD_FACTOR_PM    |
| EV    | 18:30-27:00    | 8.5    | Network\TOD_FACTOR_EV    |

In addition to the version file, two additional network related files are included in the inputs folder:

1. Fares.csv – OD fares in the form FROMFAREZONE, TOFAREZONE, FARE (cents)
2. linkSpeeds.csv – link congested speeds lookup table in the form PLANNO (facility type), SPEED (free flow speed), TOD (time-of-day), TODSPEED (congested speed)
