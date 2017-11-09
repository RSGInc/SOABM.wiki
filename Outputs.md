All outputs are stored in the directory “outputs/” under the project folder.  Inside the “outputs” folder is a “networks”, “skims”, “trips”, and “other” folder, each with its respective files.  

## Network and Zone Data

A number of initial output files are created before running OR-RAMP.  These output files are illustrated in the following tables.

### Table 5.1 MAZ Data File Export From VISUM – INPUTS\MAZ_DATA_EXPORT.CSV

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

### Table 5.2 TAZ Assignment Speeds for Transit Assignment - TAZ_SKIM_[TOD] _SPEED_LINKSPEEDS.CSV

| Name    | Units/Description    |
|-------------|-----------------------------------------|
| FROMNODE    | Link from node no    |
| TONODE    | Link to node no    |
| V0PRT    | Free flow speed for transit runtimes    |

### Table 5.3 TAPS Input File for OR-RAMP - TAP_DATA.CSV

| Field    | Description    |
|-------------|----------------------------------------------|
| TAP    | TAP ID    |
| TAP    | TAP’s TAZ    |
| LOTID    | Parking lot ID, which is currently set to the TAP ID y tazsToTapsForDriveAccess() in SOABM.py    |
| CAPACITY    | Parking lot capacity, which is currently set to 1 by tazsToTapsForDriveAccess() in SOABM.py    |

### Table 5.4 TAP Lines CSV File for OR-RAMP - TAPLINES.CSV

| Name    | Units/Description    |
|----------|-----------------------------------------|
| TAP    | TAP number    |
| LINES    | Space delimited list of lines served    |

### Table 5.5 Park Locations Alternatives for OR-RAMP - PARKLOCATIONALTS.CSV

| Name    | Units/Description    |
|-------------|-----------------------------------------------------|
| A    | Alternative number    |
| MGRA    | MAZ    |
| PARKAREA    | Park area type, which is set to 4 for all zones    |

### Table 5.6 Destination Choice Alternatives for OR-RAMP - DESTINATIONCHOICEALTERNATIVES.CSV

| Name    | Units/Description    |
|---------|-----------------------|
| A    | Alternative number for the CT-RAMP destination choice models.  This is an index to the list of zones, i.e. from 1 to the max number of zones    |
| MGRA    | MAZ    |
| DEST    | TAZ    |

### Table 5.7 Sample of Alternatives TAZ Distances Alternatives for OR-RAMP - SOATAZDISTALTERNATIVES.CSV

| Name    | Units/Description    |
|---------|-----------------------|
| A    | Alternative number    |
| DEST    | TAZ    |

### Table 5.8 Park Location Sampling Alternatives for OR-RAMP - PARKLOCATIONSAMPLEALTS.CSV

| Name    | Units/Description    |
|---------|-----------------------|
| A    | Alternative number    |
| MGRA    | MAZ    |

## CVM and External Model

The CVM and SWIM external model both output OMX trip matrices for import into VISUM for eventual assignment on the TAZ network.  The output matrices are listed below.

### Table 5.9 CVM Outputs

| File    | Description    | Input/Output    |
|-------------------------|------------------------------------------------------------------------------------|-----------------|
| outputs/cvmTrips.omx    | Trip matrices by type and time period   CAR, SU, MU   EV1, EA, AM, MD, PM, EV2     | Output    |

### Table 5.10 Swim External Model Outputs

| File    | Description    | Input/Output    |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------|-----------------|
| outputs/externalOD.omx    | Trips matrices by purpose and time period   hbw, hbcoll, hbsch, hbo, hbr, hbs, nhbnw, nhbw, truck   EV1, EA, AM, MD, PM, EV2    | Output    |

## Skims

SOABM produces multiple types of network LOS indicators, often called skim matrices.  The following skims are output.  

### Table 5.11 TAP Skim Matrices - TAP_SKIM_[TOD] _SET[SETID].OMX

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

### Table 5.12 MAZ TO MAZ Distances (BIKE and WALK) - MAZ2MAZ_<BIKE|WALK>.CSV

| Name    | Units/Description    |
|--------------|------------------------------|
| OMAZ    | Origin MAZ    |
| DMAZ    | Destination MAZ    |
| DISTMILES    | Network distance in miles    |

### Table 5.13 TAP to MAZ Distances (BIKE and WALK) - TAP2MAZ_<BIKE|WALK>.CSV

| Name    | Units/Description    |
|--------------|------------------------------|
| TAP    | TAP ID    |
| MAZ    | MAZ ID    |
| DISTMILES    | Network distance in miles    |

### Table 5.14 TAZ to NEAR TAPS Impedances for DRIVE TRANSIT - DRIVE_TAZ_TAP.CSV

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

### Table 5.15 TAZ Skim Matrices - TAZ_SKIM_<DSEG> _<TOD>.OMX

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

### Table 5.16 TAZ Skim Definitions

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
AddVal1 = Length * (Toll_PrTSys(<DSEG>) > 0)
AddVal2 = Length * (T0_PrTSys(HOV2|HOV2Toll) < 99999 & T0_PrTSys(SOV) >= 99999) 
AddVal3 = Length * (T0_PrTSys(HOV3|HOV3Toll) < 99999 & T0_PrTSys(SOV) >= 99999)
Note AddVal1,2,3 are used for internal calculations and should not be used by the user
       |


