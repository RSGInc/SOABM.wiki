## 4.1  |	NETWORKS AND ZONES

The primary input for a scenario is the SOABM.ver VISUM master version file.  This file contains the multiple zone systems, all zonal attributes, the highway network, and the transit network.  The version file uses the following VISUM network objects:
1. Nodes – network nodes, with no required attributes.
2. Links – network links, with the attributes required in Table 4.1.  
3. Turns – network turns, with no required attributes except for TSysSet=empty for prohibited turns.
4. Zones – TAZS, with the attributes required in Table 4.4.  TAZs in SOABM are only for use auto skims and assignment and therefore do not contain land use data.  External TAZs are numbered 1-99 and internal TAZs are 100+.
5. Connectors – TAZ connectors, with TSySet and t0 (initial travel time) set.  Only TAZ (auto) connectors are coded in the input file.  The VISUM Python procedures code the MAZ and TAP connectors.  Make sure to code nodes along walk and bike paths so MAZ connectors can be built.
6. Main Zones – MAZs, with the attributes required in Table 4.5.  SOABM generates all trips to and from MAZs, which requires all land use data to be coded at the MAZ level as well.  The MainZone SEQMAZ field is export to OR-RAMP as the MAZ ID.  The MainZone TAZID field is export to OR-RAMP as the MAZ’s TAZ.  The SEQMAZs must be numbered from 1 to X, with X equal to the number of MAZs.  There are no external MAZs.  The MAZ polygon needs to be drawn since the VISUM calculated attribute AreaMi2 is used for the MAZ area for the density measures.  
7. Stop Points – Physical transit stops, with no required attributes.
8. Stop Areas – TAPs, with the attribute required in Table 4.6.  TAPs are numbered from 1 to X, with X equal to the number of TAPs.  The Stop area ID is used as the TAP ID in OR-RAMP.  There can be multiple stop points per stop area in VISUM, but this is currently not the case since the network was imported from Google transit.  
9. Stops – Groups of stop areas.  There can be multiple stop areas per stop in VISUM, but this is currently not the case since the network was imported from Google transit.
10. Lines – Transit lines, with no required attributes.  The line name is currently set to the Google transit operator and route number.  The available Transport Systems for transit lines are Bus, Commuter Rail, Express Bus, and Light Rail.
11. Line Routes – Transit lines, with a headway attribute for each time period (see Table 4.7).  The headway needs to be coded in seconds.  If the line is not available in a time period, then set the headway to a very large number such as 99999.  Line routes code the sequence of links and stop points for each line.  The lines are currently coded as round trip line routes due to the Google transit import.  Line routes can be coded by direction if desired.
12. Time Profiles – Transit line link run times and stop dwell times.  The transit line run and dwell times are updated after highway assignment using the VISUM procedure – Set Run and Dwell Times.  Even though Google transit schedules were loaded into the version file in order to calculate headways, they are not used in the model.
13. Network –  Each version file has a master Network object that all network objects inherit from.  The SOABM Network has a link capacity time-of-day factor for calculating time period specific link capacities from the input link attribute one-hour capacity.  

The highway network is shown in Figure 9, with a detailed view of Medford in Figure 10 and Grants Pass in Figure 11.  Table 4.1 lists the input link attributes.  In addition to standard VISUM link attributes such as TsysSet, Length, TypeNo (for VDF lookup), V0PrT (free flow speed), and Toll_PrTSys(Dseg), the network includes some additional attributes calculated by ODOT’s network development script.  These additional attributes include hourly capacity, number of lanes, facility type, and defaults congested speeds by time-of-day based on the TomTom data. 

![](wiki_images/figure8.jpg)
FIGURE 8 - TOMTOM SPEED LINKS

![](wiki_images/figure9.jpg)
FIGURE 9 - VISUM HIGHWAY NETWORK

![](wiki_images/figure10.jpg)
FIGURE 10 - MEDFORD HIGHWAY NETWORK

![](wiki_images/figure11.jpg)
FIGURE 11 - GRANTS PASS HIGHWAY NETWORK

The version file also contains the transit networks.  Each transit line route has a headway by time-of-day and each line route is currently coded roundtrip.  Line routes could be coded by direction if desired.  The VISUM stop model (shown in Figure 12) is used as follows: 1) stop points – transit stop locations, 2) stop areas – TAPs, and 3) stops – groups of stop areas for virtual transferring.  Transit walk transferring is also allowed by the assignment and skimming procedures if desired.  Since Stop Areas are converted to VISUM zones for TAP skimming and assignment, a stop area to nearest network node connector is built on-the-fly (as described earlier).  The Grants Pass transit network is shown in Figure 13, whereas the Medford transit network is shown in Figure 14.  

![](wiki_images/figure12.jpg)

FIGURE 12 - VISUM STOP MODEL

![](wiki_images/figure13.jpg)
FIGURE 13 - GRANTS PASS TRANSIT NETWORK

![](wiki_images/figure14.jpg)
FIGURE 14 - MEDFORD TRANSIT NETWORK

TABLE 4.1 LINK ATTRIBUTES

| Field                | Description                                                                                                                      |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------|
| FromNodeNo           | From node. Coded by VISUM when link is created.                                                                                  |
| ToNodeNo             | To node. Coded by VISUM when link is created.                                                                                    |
| TypeNo               | Link type (used for the VDF function lookup). See Table 4.2. User must code.                                                     |
| TSysSet              | Allowed transport systems (i.e. modes). See Table 4.3. User must code.                                                           |
| V0PrT                | VISUM’s built-in attribute for free flow speed. DOES THE USER HAVE TO CODE THIS?                                                 |
| Length               | Link length in miles. Coded by VISUM when link is created.                                                                       |
| Toll_PrTSys(DSEG)    | Toll for each demand segment (in 2010 cents). User must code.                                                                    |
| Numlanes             | Number of lanes. User must code.                                                                                                 |
| LaneCap              | Per lane capacity. The per lane capacity is calculated by skimming and assignment procedures.                                    |
| Speed                | Free flow speed. User must code.                                                                                                 |
| <TOD>_Speed          | TomTom speed by time-of-day period (Table 4.8). Enter if TomTom speed is available; if not, leave empty and model will populate using lookup tsble  |
| Lanes_<TOD>          | Lanes by time-of-day, which is currently set by the TAZ skimming and assignment procedures based on the Numlanes attribute.      |
| Sidewalk             | (NOT CURRENTLY USED FOR ASSIGNMENT OR SKIMMING)  0 = No sidewalk, 1 = Sidewalk present                                         |
| BikeFac              | (NOT CURRENTLY USED FOR ASSIGNMENT OR SKIMMING)  Bike facility 1 = Class I Path 2 = Class II Lane 3 = Class III Route          |
| PlanNo               | Facility type 1=Interstate 3=Principal Arterial 4=Minor Arterial 5=Major Collector 6=Minor Collector 7=Local Road 30=Ramp        |
| CapPrT               | Set during the skimming and assignment procedures based on the above user-defined attributes                                     |        

TABLE 4.2 LINK TYPES

| NUMBER               | Description
|----------------------|----------------------------------------------------------------------------------------------------------------------------------|
| TODO                 | POPULATE THIS TABLE                                                                                                              |


TABLE 4.3 TRANSPORT SYSTEMS

| Mode                 | Description
|----------------------|----------------------------------------------------------------------------------------------------------------------------------|
| SOV                  | Single-occupant non-toll vehicle                                                                                                 | 
| SOVToll              | Single-occupant toll vehicle                                                                                                     |
| HOV2                 | High-occupant 2 person non-toll vehicle                                                                                          |
| HOV2Toll             | High-occupant 2 person toll vehicle                                                                                              |
| HOV3                 | High-occupant 3+ person non-toll vehicle                                                                                         |
| HOV3Toll             | High-occupant 3+ person toll vehicle                                                                                             |
| Truck                | Truck non-toll vehicle                                                                                                           |
| TruckToll            | Truck toll vehicle                                                                                                               |
| Bike                 | Bike mode allowed                                                                                                                |
| Walk                 | Walk mode allowed                                                                                                                |

TABLE 4.4 TAZ (ZONE) ATTRIBUTES

| Field    | Description                    |
|----------|--------------------------------|
| No       | 1-7 external; 100+ internal    |

TABLE 4.5 MAZ (MAINZONE) ATTRIBUTES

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
| ENROLLCOLL    | 2-yr\4-yr college enrollment. Include all college\university enrollment except for community colleges.    |
| ENROLLCOOT    | Other College enrollment. Include community colleges.     |
| ENROLLADSC    | Adult School enrollment. Vocational schools.    |
| universitySqFtClass    | Major university square footage classrooms. Only necessary if running the major university model. Otherwise set to 0.    |
| universitySqFtOffice    | Major university square footage office. Only necessary if running the major university model. Otherwise set to 0.     |
| universitySqFtRec    | Major university square footage recreation. Only necessary if running the major university model. Otherwise set to 0.    |
| ECH_DIST    | Elementary school district. Note: there must be at least some ENROLLK_8 enrollment in each ECH_DIST.    |
| HCH_DIST    | High school district. Note: there must be at least some ENROLL9_12 enrollment in each HCH_DIST.    |
| HOTELRMTOT    | Total number of hotel rooms. NOT CURRENTLY USED.    |
| PARKAREA    | Parking model code:   1 - Trips with destinations in this MAZ may choose to park in a different MAZ, parking charges apply (downtown)   2 - Trips with destinations in   parkarea 1 may choose to park in this MAZ, parking charges might apply (1/4 mile buffer around downtown)   3 - Only trips with destinations   in this MAZ may park here, parking charges apply (outside downtown paid parking, only show cost no capacity issue)   4 - Only trips with destinations in this MAZ may park here, parking charges do not apply (outside downtown, free parking)    |
| HSTALLSOTH    | Number of stalls allowing hourly parking for trips with destinations in other MAZs    |
| HSTALLSSAM    | Number of stalls allowing hourly parking for trips with destinations in the same MAZ    |
| HPARKCOST    | Average cost of parking for one hour in hourly stalls in this MAZ, $2010 dollars    |
| NUMFREEHRS    | Number of hours of free parking allowed before parking charges begin in hourly stalls    |
| DSTALLSOTH    | Stalls allowing daily parking for trips with destinations in other MAZs    |
| DSTALLSSAM    | Stalls allowing daily parking for trips with destinations in the same MAZ    |
| DPARKCOST    | Average cost of parking for one day in daily stalls, $2010 dollars    |
| MSTALLSOTH    | Stalls allowing monthly parking for trips with destinations in other MAZs    |
| MSTALLSSAM    | Stalls allowing monthly parking for trips with destinations in the same MAZ    |
| MPARKCOST    | Average cost of parking for one day in monthly stalls, amortized over 22 workdays, $2010 dollars    |
| HHS    | Average household size in the MAZ. NOT CURRENTLY USED.    |
| POP    | Total population    |
| HHP    | Total household population (exclude GQ pop). READ BY SOFTWARE, BUT NOT CURRENTLY USED. CAN SET TO 0.    |
| HH_GQ_CIV    | GQ civilian (half-way houses and other similar GQ not associated with military housing, on-campus housing, or fraternities/sororities). Used by population synthesis procedure.    |
| HH_GQ_MIL    | GQ military (includes military group quarters housing). Used by population synthesis procedure.    |
| HH_GQ_UNIV    | GQ University students (on-campus or off-campus dormitories, fraternities, and sororities). Used by population synthesis procedure.    |
| WRK_EXT_PR    | Probability of working outside the region. NOT CURRENTLY USED.    |
| SCHDIST_NA    | School district name. NOT CURRENTLY USED.    |
| SCHDIST    | School district code. NOT CURRENTLY USED.    |
| HH_1    | Number of 1 person household. NOT CURRENTLY USED.    |
| HH_2    | Number of 2 persons household. NOT CURRENTLY USED.   |
| HH_3    | Number of 3 persons household. NOT CURRENTLY USED.    |
| HH_4    | Number of 4+ persons household. NOT CURRENTLY USED.    |
| TERMTIME    | Terminal time, in minutes. READ BY SOFTWARE BUT NOT CURRENTLY USED, SET TO 0.    |
| PARKACRES    | Park acres. Acres of 'active' park space.    |


TABLE 4.6 TAP (STOPAREA) ATTRIBUTES

| Field     | Description                                 |
|-----------|---------------------------------------------|
| No        | TAP number. From 1 to N (number of TAPs)    |
| CanPnr    | 1 for park and ride available; 0 if not     |

TABLE 4.7 LINEROUTE ATTRIBUTES

| Field         | Description                     |
|---------------|---------------------------------|
| EA_Headway    | EA period headway in seconds    |
| AM_Headway    | AM period headway in seconds    |
| MD_Headway    | MD period headway in seconds    |
| PM_Headway    | PM period headway in seconds    |
| EV_Headway    | EV period headway in seconds    |


TABLE 4.8 TIME-OF-DAY PERIODS AND LINK CAPACITIES

| Time-of-Day    | Description    | Hourly Factor      | VISUM Network Object      |
|----------------|----------------|--------------------|---------------------------|
| EA             | 3:00-7:00      | 4                  | Network\TOD_FACTOR_EA     |
| AM             | 7:00-8:30      | 1.5                | Network\TOD_FACTOR_AM     |
| MD             | 8:30-16:30     | 8                  | Network\TOD_FACTOR_MD     |
| PM             | 16:30-18:30    | 2                  | Network\TOD_FACTOR_PM     |
| EV             | 18:30-27:00    | 8.5                | Network\TOD_FACTOR_EV     |