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
