All outputs are stored in the [directory “outputs/”](https://github.com/RSGInc/SOABM/tree/master/template/outputs) under the project folder. Inside the “outputs” folder is a “networks”, “skims”, “trips”, and “other” folder, each with its respective files.  

## VISUM Export Data

A number of initial output files are created before running OR-RAMP. These output files are illustrated in the following tables.

### MAZ Data File Export From VISUM – INPUTS\MAZ_DATA_EXPORT.CSV

| Name                 | Description                                                                                                                                             |
|----------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| MAZ                  | MAZ number for CT-RAMP.  From 1 to N (number of MAZs).  This is the SEQMAZ field in the version   file.                                                 |
| NO                   | VISUM zone number                                                                                                                                       |
| TAZ                  | TAZ number                                                                                                                                              |
| DISTNAME             | District name                                                                                                                                           |
| COUNTY               | County                                                                                                                                                  |
| HH                   | Number of households                                                                                                                                    |
| EMP_CONSTR           | Construction employment                                                                                                                                 |
| EMP_WHOLE            | Wholesale Trade employment                                                                                                                              |
| EMP_RETAIL           | Retail Trade employment                                                                                                                                 |
| EMP_SPORT            | Sporting Goods, Hobby, Musical   Instruments and Book stores employment                                                                                 |
| EMP_ACCFD            | Accommodation and Food   Services employment                                                                                                            |
| EMP_AGR              | Agriculture, Forestry, Fishing   and Hunting employment                                                                                                 |
| EMP_MIN              | Mining, Quarrying, and Oil and   Gas Extraction employment                                                                                              |
| EMP_UTIL             | Utilities employment                                                                                                                                    |
| EMP_FOOD             | Food Manufacturing employment                                                                                                                           |
| EMP_WOOD             | Wood Product Manufacturing   employment                                                                                                                 |
| EMP_METAL            | Primary Metal Manufacturing   employment                                                                                                                |
| EMP_TRANS            | Transportation employment                                                                                                                               |
| EMP_POSTAL           | Postal Service employment                                                                                                                               |
| EMP_INFO             | Information employment                                                                                                                                  |
| EMP_FINANC           | Finance and Insurance   employment                                                                                                                      |
| EMP_REALES           | Real Estate and Rental and   Leasing employment                                                                                                         |
| EMP_PROF             | Professional, Scientific, and   Technical Services employment                                                                                           |
| EMP_MGMT             | Management of Companies and   Enterprises employment                                                                                                    |
| EMP_ADMIN            | Administrative and Support and   Waste Management employment                                                                                            |
| EMP_EDUC             | Educational Services   employment                                                                                                                       |
| EMP_HEALTH           | Health Care and Social   Assistance employment                                                                                                          |
| EMP_ARTS             | Arts, Entertainment, and   Recreation employment                                                                                                        |
| EMP_OTHER            | Other Services (except Public   Administration) Religious employment                                                                                    |
| EMP_PUBADM           | Public Administration   employment                                                                                                                      |
| EMP_TOTAL            | Total employment                                                                                                                                        |
| ENROLLK_8            | Grade School K-8 enrollment                                                                                                                             |
| ENROLL9_12           | Grade School 9-12 enrollment                                                                                                                            |
| ENROLLCOLL           | Major College enrollment                                                                                                                                |
| ENROLLCOOT           | Other College enrollment                                                                                                                                |
| ENROLLADSC           | Adult School enrollment                                                                                                                                 |
| universitySqFtClass  | University square footage   classrooms                                                                                                                  |
| universitySqFtOffice | University square footage   office                                                                                                                      |
| universitySqFtRec    | University square footage   recreation                                                                                                                  |
| ECH_DIST             | Elementary school district                                                                                                                              |
| HCH_DIST             | High school district                                                                                                                                    |
| HOTELRMTOT           | Total number of hotel rooms                                                                                                                             |
| PARKAREA             | Parking model code:                                                                                                                                     |
|                      | 1 - Trips with destinations in this MAZ may choose to park in a different   MAZ, parking charges apply (downtown)                                       |
|                      | 2 - Trips with destinations in parkarea 1 may choose to park in this MAZ,   parking charges might apply (quarter mile buffer around downtown)           |
|                      | 3 - Only trips with destinations in this MAZ may park here, parking   charges apply (outside downtown paid parking, only show cost no capacity   issue) |
|                      | 4 - Only trips with destinations in this MAZ may park here, parking   charges do not apply (outside downtown, free parking)                             |
| HSTALLSOTH           | Number of stalls allowing   hourly parking for trips with destinations in other MAZs                                                                    |
| HSTALLSSAM           | Number of stalls allowing   hourly parking for trips with destinations in the same MAZ                                                                  |
| HPARKCOST            | Average cost of parking for   one hour in hourly stalls in this MAZ, dollars                                                                            |
| NUMFREEHRS           | Number of hours of free   parking allowed before parking charges begin in hourly stalls                                                                 |
| DSTALLSOTH           | Stalls allowing daily parking   for trips with destinations in other MAZs                                                                               |
| DSTALLSSAM           | Stalls allowing daily parking   for trips with destinations in the same MAZ                                                                             |
| DPARKCOST            | Average cost of parking for   one day in daily stalls, dollars                                                                                          |
| MSTALLSOTH           | Stalls allowing monthly   parking for trips with destinations in other MAZs                                                                             |
| MSTALLSSAM           | Stalls allowing monthly   parking for trips with destinations in the same MAZ                                                                           |
| MPARKCOST            | Average cost of parking for   one day in monthly stalls, amortized over 22 workdays, dollars                                                            |
| POP                  | Total population                                                                                                                                        |
| HHP                  | Total household population   (exclude GQ pop)                                                                                                           |
| WRK_EXT_PR           | Probability of working outside   the region                                                                                                             |
| SCHDIST_NA           | School district name                                                                                                                                    |
| SCHDIST              | School district code                                                                                                                                    |
| DUDEN                | Dwelling unit density within ½   mile                                                                                                                   |
| EMPDEN               | Employment density within ½   mile                                                                                                                      |
| TOTINT               | Intersection count within ½   mile                                                                                                                      |
| POPDEN               | Population density                                                                                                                                      |
| RETDEN               | Retail employment density   within ½ mile                                                                                                               |
| TERMTIME             | Terminal time                                                                                                                                           |
| PARKACRES            | Park acres                                                                                                                                              |

[Go to Top](Outputs#network-and-zone-data)

### TAZ Assignment Speeds for Transit Assignment - TAZ_SKIM_[TOD] _SPEED_LINKSPEEDS.CSV

| Name    | Units/Description    |
|-------------|-----------------------------------------|
| FROMNODE    | Link from node no    |
| TONODE    | Link to node no    |
| V0PRT    | Free flow speed for transit runtimes    |

### TAPS Input File for OR-RAMP - TAP_DATA.CSV

| Field    | Description    |
|-------------|----------------------------------------------|
| TAP    | TAP ID    |
| TAP    | TAP’s TAZ    |
| LOTID    | Parking lot ID, which is currently set to the TAP ID y tazsToTapsForDriveAccess() in SOABM.py    |
| CAPACITY    | Parking lot capacity, which is currently set to 1 by tazsToTapsForDriveAccess() in SOABM.py    |

### TAP Lines CSV File for OR-RAMP - TAPLINES.CSV

| Name    | Units/Description    |
|----------|-----------------------------------------|
| TAP    | TAP number    |
| LINES    | Space delimited list of lines served    |

### Park Locations Alternatives for OR-RAMP - PARKLOCATIONALTS.CSV

| Name    | Units/Description    |
|-------------|-----------------------------------------------------|
| A    | Alternative number    |
| MGRA    | MAZ    |
| PARKAREA    | Park area type, which is set to 4 for all zones    |

### Destination Choice Alternatives for OR-RAMP - DESTINATIONCHOICEALTERNATIVES.CSV

| Name    | Units/Description    |
|---------|-----------------------|
| A    | Alternative number for the CT-RAMP destination choice models.  This is an index to the list of zones, i.e. from 1 to the max number of zones    |
| MGRA    | MAZ    |
| DEST    | TAZ    |

### Sample of Alternatives TAZ Distances Alternatives for OR-RAMP - SOATAZDISTALTERNATIVES.CSV

| Name    | Units/Description    |
|---------|-----------------------|
| A    | Alternative number    |
| DEST    | TAZ    |

### Park Location Sampling Alternatives for OR-RAMP - PARKLOCATIONSAMPLEALTS.CSV

| Name    | Units/Description    |
|---------|-----------------------|
| A    | Alternative number    |
| MGRA    | MAZ    |

[Go to Top](Outputs#network-and-zone-data)

## CVM and External Model

The CVM and SWIM external model both output OMX trip matrices for import into VISUM for eventual assignment on the TAZ network.  The output matrices are listed below.  See [[CVM]] and [External Model](external-model) for more information.

### CVM Outputs

| File    | Description    | Input/Output    |
|-------------------------|------------------------------------------------------------------------------------|-----------------|
| outputs/cvmTrips.omx    | Trip matrices by type and time period   CAR, SU, MU   EV1, EA, AM, MD, PM, EV2     | Output    |

### Swim External Model Outputs

| File    | Description    | Input/Output    |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------|-----------------|
| outputs/externalOD.omx    | Trips matrices by purpose and time period   hbw, hbcoll, hbsch, hbo, hbr, hbs, nhbnw, nhbw, truck   EV1, EA, AM, MD, PM, EV2    | Output    |

## Skims

SOABM produces multiple types of network LOS indicators, often called skim matrices.  The following skims are output.  

### TAP Skim Matrices - TAP_SKIM_[TOD] _SET[SETID].OMX

The TAP skims are created by calling the  tap_skim_speed entry point in the SOABM.py Python script.  The tap_skim_speed call of the script does the following by time-of-day and skim set:
1) Starts VISUM via the Python win32 COM server
2) Loads the outputs/taz_skim_<TOD>_speed.ver version file and writes the link speeds to a CSV file for updating the transit run times - outputs/taz_skim_<TOD>_speed_linkspeeds.csv.  The link speed used in the VCur_PrTSys(HOV3Toll) attribute (see Table 5.2).
3) Loads the outputs/tap_skim_initial.ver version file and loads the link speeds written out earlier into the link V0PrT attribute in order to set the transit runtimes as a function of the highway congested link times.  
4) Loads and runs the config/visum/tap_skim_speed_<TOD>.par procedure file to calculate the transit run and dwell times and skims.  The transit run and dwell time functions, plus the path-finding settings are below:
   1. Link runtime for freeways = tCur / 0.9 
   1. Link runtime for other facilities = tCur / 0.75
   1. Node dwell time = 120 seconds per mile traveled
   1. Path finding choice using ‘optimal strategies’
   1. Path finding weights for set 1 = IVT=1, WLK=2, OWT=2, TWT=2, NTR=10min
   1. Path finding weights for set 2 = IVT=1, WLK=2, OWT=2, TWT=2, NTR=20min
   1. Path finding weights for set 3 = IVT=1, WLK=2, OWT=2, TWT=2, NTR=20min (same as set2 for now)
   1. Headway attribute = LineRoute\<TOD>_HEADWAY (seconds)
   1. Transit walk links are permitted and max walk time is set to 30 minutes 
   1. Uses 0.0001 for one OD pair in order to trick VISUM to run assignment and skimming
5) Writes the skims to OMX files using the config/visum/tap_skim_<TOD>_set<SETID>.par file.  The skims are defined in Table 5.11.
6) Save the version file, which includes the skims, to outputs/tap_skim_<TOD>_speed_set<SETID>.ver
7) Updates the fare matrix created in the skimming procedure (which is 0) with the custom fare matrix created earlier – outputs\fare.omx
8) Revises skims across skim sets with duplicate levels-of-service in order to avoid CT-RAMP seeing duplicate service.  This is done by setting all skims to 0 if the total time in an OD pair (IVT+OWT+TWT+WKT) is the same across skim sets.  This is done only in the OMX files and not in the skims in the VISUM version files.
9) Closes VISUM


| Skim    | Description    | Skim Number    |
|--------------------|-----------------------------------|----------------|
| IVT    | In-Vehicle Time    | 1    |
| OWT    | Origin Wait Time    | 2    |
| TWT    | Transfer Wait Time    | 3    |
| WKT    | Walk Time    | 4    |
| NTR    | Transfers (Boardings-1)    | 5    |
| FAR    | Fare    | 6    |
| IVTT(Bus)    | In-Vehicle Time Tsys Bus    | 7    |
| IVTT(ComRail)    | In-Vehicle Time Tsys ComRail    | 8    |
| IVTT(ExpBus)    | In-Vehicle Time Tsys ExpBus    | 9    |
| IVTT(LightRail)    | In-Vehicle Time Tsys LightRail    | 10    |

### MAZ TO MAZ Distances (Bike and Walk) - MAZ2MAZ_[BIKE|WALK].CSV

The non-motorized MAZ skims are created by calling the maz_skim entry point in the SOABM.py Python script.  The maz_skim call of the script does the following for bike and then for walk:
1) Starts VISUM via the Python win32 COM server
2) Loads the outputs/maz_skim_initial.ver version file
3) Creates the MAZ to TAP output files – outputs/tap2maz_<walk|bike>.csv (see Table 5.13).  The procedure loops by TAP node and runs the VISUM Isochrone procedure to code the travel distance from the TAP node to all network elements (including MAZ centroids).  The setting by mode are:
   1. Walk - 4 mph and 2 miles max
   1. Bike – 10 mph and 5 miles max 
4) Loads and run the MAZ to MAZ skimming procedures stored in config/visum/maz_skim_<walk|bike>.par. The output distance skim is stored in the version file.  The walk network is all links with walk in the TSysSet.  The bike network is all links with bike in the TSysSet.
5) Creates the nearby MAZ file by looping through cells in the MAZ to MAZ skim matrix and writing to the output CSV file all OD pairs less than the maximum distances.  The output file is outputs/maz2maz_<walk|bike>.csv (as defined in ).
6) Save the version file, which includes the skims, to outputs\maz_skim_<walk|bike>.ver
7) Closes VISUM


| Name    | Units/Description    |
|--------------|------------------------------|
| OMAZ    | Origin MAZ    |
| DMAZ    | Destination MAZ    |
| DISTMILES    | Network distance in miles    |

### TAP to MAZ Distances (Bike and Walk) - TAP2MAZ_[BIKE|WALK].CSV

| Name    | Units/Description    |
|--------------|------------------------------|
| TAP    | TAP ID    |
| MAZ    | MAZ ID    |
| DISTMILES    | Network distance in miles    |

### TAZ to NEAR TAPS Impedances for Drive Transit - DRIVE_TAZ_TAP.CSV

| Field    | Description    |
|-----------|-------------------|
| FTAZ    | From TAZ    |
| MODE    | Transit mode    |
| PERIOD    | Time period    |
| TTAP    | To TAP    |
| TMAZ    | To TAP’s MAZ    |
| TTAZ    | To TAP’s TAZ    |
| DTIME    | Drive time    |
| DDIST    | Drive distance    |
| DTOLL    | Drive toll    |
| WDIST    | Walk distance    |

### TAZ Skim Matrices - TAZ_SKIM_[DSEG] _[TOD].OMX

The TAZ skims are created by calling the taz_skim_speed entry point in the SOABM.py Python script.  The taz_skim_speed call of the script does the following by time-of-day:
1) Starts VISUM via the Python win32 COM server
2) Loads the outputs/taz_skim_initial.ver version file
3) Loads and run the TAZ skimming procedures stored in config/visum/taz_skim_<TOD>_speed.par.  The procedures do the following:
   1. Set time-of-day link number of lanes based on the generic number of lanes
   1. Set time-of-day link capacity based on number of lanes (LANES_<TOD>, capacity per lane (LANECAP), and time-of-day (NETWORK\TOD_FACTOR_<TOD>)
   1. Set time-of-day link speed using <TOD>_SPEED
   1. Calculates and output skims in OMX format, as defined in Table 5.15.  
   1. The procedures define the link generalized cost by demand segment and volume-delay functions as follows:
      * GenCost = 1 * Tcur_PrTSys(<DSEG>) + (3600/<VOT>) * Toll_PrTSys(<DSEG>)
      * VOT = Value-of-time, currently set to $25/hour
      * VDF = [Modified BPR](soabm-volume-delay-function-definition); connectors have fixed travel times
4) Save the version file, which includes the skims, to outputs\taz_skim_<TOD> _speed.ver
5) Creates the TAZ to TAP drive access time information for drive transit impedance.  The procedure gets the SOV time, distance, and toll skims, as well as the list of TAPs with CANPNR=1 (true).  It then assigns each TAP centroid to the nearest TAZ centroid.  CT-RAMP requires a TAP input file (outputs/tap_data.csv), which it then writes out.  The final step is to loop through all TAZs and TAPs with CANPNR=1 and write data for the interchanges that are within the max distance.  The procedure has a different max distance by transit sub-mode, which is currently set to 4 miles for local bus.  The results are written to outputs/drive_taz_tap.csv.  See Table 5.3 and Table 5.14 for more information on the output files.
6) Closes VISUM

| Transport Systems    | Demand Segment    | Skims    | Skim Numbers    |
|----------------------|-------------------|----------------------------|----------------------|
| SOV    | SOV    | TTO,TTC,DIS    | 1,2,3    |
| SOVToll    | SOVToll    | TTO,TTC,DIS,AD1,TOL    | 4,5,6,7,8    |
| HOV2    | HOV2    | TTO,TTC,DIS,AD2    | 9,10,11,12    |
| HOV2Toll    | HOV2Toll    | TTO,TTC,DIS,AD1,AD2,TOL    | 13,14,15,16,17,18    |
| HOV3    | HOV3    | TTO,TTC,DIS,AD3    | 19,20,21,22    |
| HOV3Toll    | HOV3Toll    | TTO,TTC,DIS,AD1,AD3,TOL    | 23,24,25,26,27,28    |
| Truck    | Truck    | TTO,TTC,DIS    | 29,30,31    |
| TruckToll    | TruckToll    | TTO,TTC,DIS,AD1,TOL    | 32,33,34,35,36    |

### TAZ Skim Definitions

| Skim    | Description    | Intrazonal    |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------|-------------------------|
| TT0    | Free flow travel time    | 0.5 * mean nearest 3    |
| TTC    | Congested travel time    | 0.5 * mean nearest 3    |
| DIS    | Trip distance    | 0.5 * mean nearest 3    |
| AD1    | Toll only distance*    | 0.5 * mean nearest 3    |
| AD2    | HOV2 only distance*    | 0.5 * mean nearest 3    |
| AD3    | HOV3 only distance*    | 0.5 * mean nearest 3    |
| TOL    | Toll    | 0.5 * mean nearest 3    |
| *Before skimming each demand segment
AddVal1 = Length * (Toll_PrTSys([DSEG]) > 0)
AddVal2 = Length * (T0_PrTSys(HOV2/HOV2Toll) < 99999 & T0_PrTSys(SOV) >= 99999) 
AddVal3 = Length * (T0_PrTSys(HOV3/HOV3Toll) < 99999 & T0_PrTSys(SOV) >= 99999)
Note AddVal1,2,3 are used for internal calculations and should not be used by the user    |

[Go to Top](Outputs#network-and-zone-data)

## Trip Lists

OR-RAMP produces the following tour and trip microsimulation trip lists for both individual and joint travel. The files output are listed below. The modes are defined in [Tour and Trip Modes](Outputs#tour-and-trip-modes-codes) below.  

* Individual tours - outputs/other/indivTourData_[iteration].csv
* Individual trips - outputs/other/indivTripData_[iteration].csv
* Joint tours – outputs/other/jointTourData_[iteration].csv
* Joint trips - outputs/other/jointTripData_[iteration].csv

### IndivTour Data Example
![](wiki_images/figure18.jpg)

### Individual Tours File - INDIVTOURDATA_[ITERATION].CSV

| Field           | Description                                                                                    |
|-----------------|------------------------------------------------------------------------------------------------|
| hh_id           | Household ID                                                                                   |
| person_id       | Person ID                                                                                      |
| person_num      | Person number in HH                                                                            |
| person_type     | Person type                                                                                    |
| tour_id         | Tour ID                                                                                        |
| tour_category   | Tour category:                                                                                 |
|                 | INDIVIDUAL_NON_MANDATORY                                                                       |
|                 | MANDATORY                                                                                      |
|                 | AT_WORK                                                                                        |
| tour_purpose    | Tour purpose:                                                                                  |
|                 | Discretionary                                                                                  |
|                 | Eating Out                                                                                     |
|                 | Escort                                                                                         |
|                 | Maintenance                                                                                    |
|                 | School                                                                                         |
|                 | Shop                                                                                           |
|                 | University                                                                                     |
|                 | Visiting                                                                                       |
|                 | Work                                                                                           |
|                 | Work-Based                                                                                     |
| orig_maz        | Origin MAZ                                                                                     |
| dest_maz        | Destination MAZ                                                                                |
| start_period    | Tour start period (30min  periods starting at 4:30)                                           |
| end_period      | Tour end period (30min periods  starting at 4:30)                                             |
| tour_mode       | Tour mode (see [Tour and Trip Modes Codes](Outputs#tour-and-trip-modes-codes))                                                                     |
| tour_distance   | Tour distance                                                                                  |
| tour_time       | Tour time                                                                                      |
| atWork_freq     | At work stop frequency                                                                         |
| num_ob_stops    | Number of outbound stops                                                                       |
| num_ib_stops    | Number of inbound stops                                                                        |
| escort_type_out | Escort type outbound (0 = no   escorting; 1 = ride-share, 2 = pure escort)                     |
| escort_type_in  | Escort type inbound (0 = no   escorting; 1 = ride-share, 2 = pure escort)                      |
| driver_num_out  | Escort driver number outbound   (person number of driver on outbound direction if escort tour) |
| driver_num_in   | Escort driver number inbound   (person number of driver on inbound direction if escort tour)   |
| out_btap        | Outbound boarding tap                                                                          |
| out_atap        | Outbound alighting tap                                                                         |
| in_btap         | Inbound boarding tap                                                                           |
| in_atap         | Inbound alighting tap                                                                          |
| out_set         | Outbound transit set                                                                           |
| in_set          | Inbound transit set                                                                            |
| Util_[1-14]     | Utility for each tour mode   (see [Tour and Trip Modes Codes](Outputs#tour-and-trip-modes-codes))                                                  |
| Prob_[1-14]     | Probabilities for each tour   mode (see [Tour and Trip Modes Codes](Outputs#tour-and-trip-modes-codes))                                            |

### IndivTrip Data Example
![](wiki_images/figure19.jpg)

### Individual Trips File - INDIVTRIPDATA_[ITERATION].CSV

| Field                | Description                                                                                                                                      |
|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| hh_id                | Household ID                                                                                                                                     |
| person_id            | Person ID                                                                                                                                        |
| person_num           | Person number in HH                                                                                                                              |
| person_type          | Person type                                                                                                                                      |
| tour_id              | Tour ID                                                                                                                                          |
| Stop_id              | Trip ID                                                                                                                                          |
| Inbound              | Inbound or outbound trip                                                                                                                         |
| Tour_purpose         | Tour purpose:                                                                                                                                    |
|                      | Discretionary                                                                                                                                    |
|                      | Eating Out                                                                                                                                       |
|                      | Escort                                                                                                                                           |
|                      | Maintenance                                                                                                                                      |
|                      | School                                                                                                                                           |
|                      | Shop                                                                                                                                             |
|                      | University                                                                                                                                       |
|                      | Visiting                                                                                                                                         |
|                      | Work                                                                                                                                             |
|                      | Work-Based                                                                                                                                       |
| orig_purpose         | Trip origin purpose:                                                                                                                             |
|                      | Discretionary                                                                                                                                    |
|                      | Eating Out                                                                                                                                       |
|                      | Escort                                                                                                                                           |
|                      | Home                                                                                                                                             |
|                      | Maintenance                                                                                                                                      |
|                      | School                                                                                                                                           |
|                      | Shop                                                                                                                                             |
|                      | University                                                                                                                                       |
|                      | Visiting                                                                                                                                         |
|                      | Work                                                                                                                                             |
|                      | work related                                                                                                                                     |
|                      | Work-Based                                                                                                                                       |
| dest_purpose         | Trip destination purpose:                                                                                                                        |
|                      | Discretionary                                                                                                                                    |
|                      | Eating Out                                                                                                                                       |
|                      | Escort                                                                                                                                           |
|                      | Home                                                                                                                                             |
|                      | Maintenance                                                                                                                                      |
|                      | School                                                                                                                                           |
|                      | Shop                                                                                                                                             |
|                      | University                                                                                                                                       |
|                      | Visiting                                                                                                                                         |
|                      | Work                                                                                                                                             |
|                      | work related                                                                                                                                     |
|                      | Work-Based                                                                                                                                       |
| orig_maz             | Origin MAZ                                                                                                                                       |
| dest_maz             | Destination MAZ                                                                                                                                  |
| universityParking    | University parking (1 for   true)                                                                                                                |
| Parking_maz          | Parking MAZ                                                                                                                                      |
| stop_period          | Trip period (30min periods   starting at 4:30)                                                                                                   |
| trip_mode            | Trip mode (see [Table](Outputs#tour-and-trip-modes-codes))                                                                                                                       |
| Trip_board_tap       | Trip boarding tap                                                                                                                                |
| Trip_alight_tap      | Trip alighting tap                                                                                                                               |
| Tour_mode            | Tour mode (see [Table](Outputs#tour-and-trip-modes-codes))                                                                                                                       |
| Driver_pnum          | The person_num of the driver   if the trip origin or destination is escort; else 0 if neither end of the   trip is part of the escort model.     |
| Orig_escort_stoptype | Origin escort trip stop type   (0 = no escorting; 1 = dropped-off, 2 = picked-up)                                                                |
| orig_escortee_pnum   | The person_num of the child   being picked-up or dropped off at the origin end of the trip                                                       |
| dest_escort_stoptype | Destination escort trip stop   type (0 = no escorting; 1 = dropped-off, 2 = picked-up)                                                           |
| dest_escortee_pnum   | The person_num of the child   being picked-up or dropped off at the destination end of the trip                                                  |
| Set                  | Transit set ID                                                                                                                                   |

[Go to Top](Outputs#network-and-zone-data)

### JointTour Data Example
![](wiki_images/figure20.jpg)

### Joint Tours File - JOINTTOURDATA_[ITERATION].CSV

| Field             | Description                                          |
|-------------------|------------------------------------------------------|
| hh_id             | Hosehold ID                                          |
| tour_id           | Tour ID                                              |
| tour_category     | Tour category                                        |
| tour_purpose      | Tour purpose                                         |
| tour_composition  | Tour composition code                                |
| tour_participants | Household person numbers                             |
| orig_maz          | Origin MAZ                                           |
| dest_maz          | Destination MAZ                                      |
| start_period      | Tour start period (30min   periods starting at 4:30) |
| end_period        | Tour end period (30min periods   starting at 4:30)   |
| tour_mode         | Tour mode (see [Table](Outputs#tour-and-trip-modes-codes))                           |
| tour_distance     | Tour distance                                        |
| tour_time         | Tour time                                            |
| num_ob_stops      | Number of outbound stops                             |
| num_ib_stops      | Number of inbound stops                              |
| out_btap          | Outbound boarding tap                                |
| out_atap          | Outbound alighting tap                               |
| in_btap           | Inbound boarding tap                                 |
| in_atap           | Inbound alighting tap                                |
| out_set           | Outbound transit set                                 |
| in_set            | Inbound transit set                                  |
| Util_[1-14]       | Utility for each mode                                |
| Prob_[1-14]       | Probabilities for each mode                          |

### JointTrip Data Example
![](wiki_images/figure21.jpg)

### Joint Trips File - JOINTTRIPDATA_[ITERATION].CSV

|    Field    |    Description    |
|-------------------------|------------------------------------------------------|
|    hh_id    |    Household ID    |
|    tour_id    |    Tour ID    |
|    Stop_id    |    Trip ID    |
|    Inbound    |    Inbound or outbound trip    |
|    tour_purpose    |    Tour purpose    |
|    orig_purpose    |    Trip origin purpose    |
|    dest_purpose    |    Trip destination purpose    |
|    orig_maz    |    Origin MAZ    |
|    dest_maz    |    Destination MAZ    |
|    Parking_maz    |    Parking MAZ    |
|    universityParking    |    University parking (1 for   true)    |
|    stop_period    |    Trip period (30min   periods starting at 4:30)    |
|    trip_mode    |    Trip mode (see [Table](Outputs#tour-and-trip-modes-codes))    |
|    Num_participants    |    Number of participants    |
|    Trip_board_tap    |    Trip boarding tap    |
|    Trip_alight_tap    |    Trip alighting tap    |
|    Tour_mode    |    Tour mode (see [Table](Outputs#tour-and-trip-modes-codes))    |
|    Set    |    Transit set ID    |

### Tour and Trip Modes Codes

| Code | Mode | Description |
|------|----------------|------------------------------------------------------------------------------------------------------|
| 1 | DRIVEALONEFREE | Drive alone free (non-toll) |
| 2 | DRIVEALONEPAY | Drive alone pay (toll   eligible) |
| 3 | SHARED2GP | Shared-2 general purpose lanes   (non-toll, non-HOV) |
| 4 | SHARED2HOV | Shared-2 HOV-eligible   (non-toll) |
| 5 | SHARED2PAY | Shared-2 pay (HOV and toll   eligible) |
| 6 | SHARED3GP | Shared 3+ general purpose   lanes (non-toll, non-HOV) |
| 7 | SHARED3HOV | Shared 3+ HOV-eligible   (non-toll) |
| 8 | SHARED3PAY | Shared 3+ pay (HOV and toll   eligible) |
| 9 | WALK | Walk |
| 10 | BIKE | Bike |
| 11 | WALK_SET | Walk-transit tour, or   walk-transit-walk trip |
| 12 | PNR_SET | Park and Ride transit tour, or   PNR-transit-walk if outbound trip, walk-transit-PNR if inbound trip |
| 13 | KNR_SET | Kiss and Ride transit tour, or   KNR-transit-walk if outbound trip, walk-transit-KNR if inbound trip |
| 14 | SCHBUS | School bus |

[Go to Top](Outputs#network-and-zone-data)

## Demand Matrices

The output demand matrices from a run are shown in [Demand Matrices in OMX Format](Outputs#demand-matrices-in-omx-format) and listed in [Demand Matrices](Outputs#demand-matrices-1) below.  

### Demand Matrices in OMX Format
![](wiki_images/figure22.jpg)

### Demand Matrices

| File | Description | Matrices |
|--------------------|-------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| ctrampTazTrips.omx | TAP level matrices by mode and   time-of-day | SOV_[TOD],   SOVToll_[TOD], HOV2_[TOD], HOV2Toll_[TOD],   HOV3_[TOD], HOV3Toll_[TOD] |
| ctrampTapTrips.omx | TAP level matrices by mode and   time-of-day | Set1_[TOD],   Set2_[TOD], Set3_[TOD] |
| cvmTrips.omx | CVM TAZ level matrices by mode   and time-of-day | CAR_[TOD],   SU_[TOD], MU_[TOD] |
| externalOD.omx | External model TAZ level   matrices by mode and time-of-day | hbw_[TOD],   hbcoll_[TOD], hbsch_[TOD], hbo_[TOD], hbr_[TOD],   hbs_[TOD], nhbnw_[TOD], nhbw_[TOD], truck_[TOD] |

## Assignments

The TAZ and TAP level assignment results are stored in VISUM version files. The version files store the assignment paths so select-link, select-line, and other on-the-fly analyses can be performed. The assigned version files are:

* TAZ - taz_skim_[tod]_speed.ver (see [TAZ Assignment Results](Outputs#taz-assignment-results))
* TAP - tap_skim_[tod]_speed_set[setid].ver (see [TAP Assignment Results](Outputs#taz-assignment-results))
[]() lists commonly used VISUM assignment attributes.

### TAZ Assignment Results
![](wiki_images/figure23.jpg)

### TAP Assignment Results
![](wiki_images/figure24.jpg)

### Common Assignment Outputs - TAZ_SKIM_[TOD]_SPEED.VER, TAP_SKIM_[TOD]_SPEED_SET[SETID].VER

| Field | Description |
|-------------------------------------|-----------------------------------------------|
| Link\VolVehPrT | Total assigned link volume |
| Link\VCur-PrTSys(Tsys) | Link speed by mode |
| Link\VolVeh_TSys(TSys) | Link volume by mode |
| Link\TCur_PrTSys(TSys) | Link travel time by mode |
| Zone\OTraffic(DSeg) | Zone trips origins by demand   segment |
| Zone\DTraffic(DSeg) | Zone trips destinations by   demand segment |
| LineRoute\PTripsUnlinked | Line route unlinked trips |
| LineRoute\PTripsUnlinked_Dseg(Dseg) | Line route unlinked trips by   demand segment |
| StopPoint\PassBoard | Stop point total boardings |
| StopPoint\PassAlight | Stop point total alighting |
| StopPoint\PassOrigin | Stop point boardings at origin |
| StopPoint\PassDestination | Stop point alighting at   destination |
| StopPoint\PassTransTotal | Stop point total transfers |
| StopPoint\PassThroughStop | Stop point through with stop |
| StopPoint\PassThroughNoStop | Stop point through without   stop |
| StopPoint\PassBoard_TSys(TSys) | Stop point total boardings by   sub-mode |

[Go to Top](Outputs#network-and-zone-data)

## Other CT-RAMP Outputs

Other CT-RAMP outputs, including key fields, are described below:

* Various accessibility measures by microzone - outputs/other/accessibilities.csv
* Household auto ownership before and after usual work and school location choice - outputs/other/aoResults_pre.csv (before) and outputs/other/aoResults.csv (after)
* Household level model results – outputs/other/householdData_[iteration].csv
  * transponder – transponder ownership model result
  * cdap_pattern – CDAP model result
  * out_escort_choice – outbound escort model result
  * inb_escort_choice – inbound escort model result
  * jtf_choice – joint tour frequency model result
* Person level model results – outputs/other/personData_[iteration].csv
  * value_of_time – value of time
  * activity_pattern – CDAP model result
  * imf_choice – individual mandatory tour frequency model result
  * inmf_choice – individual non-mandatory tour frequency model result
  * fp_choice – free parking model result
  * reimb_pct – parking reimbursement percent
* Work and school location choice - outputs/other/wsLocResults_[iteration].csv
  * EmploymentCategory – employment category
    * 1: employed FT
    * 2: employed PT
    * 3: not employed
    * 4: under age 16
  * StudentCategory – student category
    * 1: student in grade or high school
    * 2: student in college or higher
    * 3: not a student
  * WorkSegment – work segment 
    * -1: Not a worker
    * 0 : Management
    * 1 : White Collar
    * 2 : Blue Collar
    * 3 : Sales
    * 4 : Natural
    * 5: Production
    * 99999: Works from home
  * SchoolSegment – school segment
    * -1: non-student
    * 0: pre-schooler
    * 1-8: grade school school district
    * 9-16: high school districts
    * 17-18: typical and non-typical university student
    * 88888: home-schooled
  * WorkLocation – work location zone
  * WorkLocationDistance – work location distance
  * WorkLocationLogsum – work location logsum
  * SchoolLocation – school location zone
  * SchoolLocationDistance – school location distance 
  * SchoolLocationLogsum – school location logsum
* Shadow price by microzone, market segment, and iteration – outputs/other/ShadowPricingOutput_school_[iteration].csv and outputs/other/ShadowPricingOutput_work_[iteration].csv

[Go to Top](Outputs#network-and-zone-data)

2018-10-01