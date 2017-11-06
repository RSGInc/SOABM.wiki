## 5.1  |	NETWORK AND ZONE DATA

A number of initial output files are created before running OR-RAMP.  These output files are illustrated in the following tables.

TABLE 5.1 MAZ DATA FILE EXPORT FROM VISUM – INPUTS\MAZ_DATA_EXPORT.CSV

| Name | Description |
|----------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| SEQMAZ | MAZ number for CT-RAMP.  From 1 to N (number of MAZs) |
| NO | VISUM zone number |
| TAZID | TAZ number |
| DISTNAME | District name |
| COUNTY | County |
| HH | Number of households |
| SF_HH | Number of single family   households |
| DUPLEX_HH | Number of duplex households |
| MF_HH | Number of multifamily   households |
| MH_HH | Number of mobile home   households |
| EMP_CONSTR | Construction |
| EMP_WHOLE | Wholesale Trade |
| EMP_RETAIL | Retail Trade |
| EMP_SPORT | Sporting Goods, Hobby, Musical   Instruments and Book stores |
| EMP_ACCFD | Accommodation and Food   Services |
| EMP_AGR | Agriculture, Forestry, Fishing   and Hunting |
| EMP_MIN | Mining, Quarrying, and Oil and   Gas Extraction |
| EMP_UTIL | Utilities |
| EMP_FOOD | Food Manufacturing |
| EMP_WOOD | Wood Product Manufacturing |
| EMP_METAL | Primary Metal Manufacturing |
| EMP_TRANS | Transportation  |
| EMP_POSTAL | Postal Service |
| EMP_INFO | Information |
| EMP_FINANC | Finance and Insurance |
| EMP_REALES | Real Estate and Rental and   Leasing |
| EMP_PROF | Professional, Scientific, and   Technical Services  |
| EMP_MGMT | Management of Companies and   Enterprises |
| EMP_ADMIN | Administrative and Support and   Waste Management |
| EMP_EDUC | Educational Services |
| EMP_HEALTH | Health Care and Social   Assistance |
| EMP_ARTS | Arts, Entertainment, and   Recreation |
| EMP_OTHER | Other Services (except Public   Administration) Religious |
| EMP_PUBADM | Public Administration |
| EMP_TOTAL | Total employment |
| ENROLLK_8 | Grade School K-8 enrollment |
| ENROLL9_12 | Grade School 9-12 enrollment |
| ENROLLCOLL | Major College enrollment |
| ENROLLCOOT | Other College enrollment |
| ENROLLADSC | Adult School enrollment |
| universitySqFtClass | University square footage   classrooms |
| universitySqFtOffice | University square footage   office  |
| universitySqFtRec | University square footage   recreation |
| ECH_DIST | Elementary school district |
| HCH_DIST | High school district |
| HOTELRMTOT | Total number of hotel rooms |
| PARKAREA | Parking model code: |
|  | 1 - Trips with destinations in this MAZ may choose to park in a different   MAZ, parking charges apply (downtown) |
|  | 2 - Trips with destinations in parkarea 1 may choose to park in this MAZ,   parking charges might apply (quarter mile buffer around downtown) |
|  | 3 - Only trips with destinations in this MAZ may park here, parking   charges apply (outside downtown paid parking, only show cost no capacity   issue) |
|  | 4 - Only trips with destinations in this MAZ may park here, parking   charges do not apply (outside downtown, free parking) |
| HSTALLSOTH | Number of stalls allowing   hourly parking for trips with destinations in other MAZs |
| HSTALLSSAM | Number of stalls allowing   hourly parking for trips with destinations in the same MAZ |
| HPARKCOST | Average cost of parking for   one hour in hourly stalls in this MAZ, dollars |
| NUMFREEHRS | Number of hours of free   parking allowed before parking charges begin in hourly stalls |
| DSTALLSOTH | Stalls allowing daily parking   for trips with destinations in other MAZs |
| DSTALLSSAM | Stalls allowing daily parking   for trips with destinations in the same MAZ |
| DPARKCOST | Average cost of parking for   one day in daily stalls, dollars |
| MSTALLSOTH | Stalls allowing monthly   parking for trips with destinations in other MAZs |
| MSTALLSSAM | Stalls allowing monthly   parking for trips with destinations in the same MAZ |
| MPARKCOST | Average cost of parking for   one day in monthly stalls, amortized over 22 workdays, dollars |
| HHS | Average household size in the   MAZ |
| POP | Total population |
| HHP | Total household population   (exclude GQ pop) |
| HH_GQ_CIV | GQ civilian (half-way houses   and other similar group quarters not associated with military housing,   on-campus housing, or fraternities/sororities) |
| HH_GQ_MIL | GQ military (includes military   group quarters housing) |
| HH_GQ_UNIV | GQ University students   (on-campus or off-campus dormitories, fraternities, and sororities) |
| WRK_EXT_PR | Probability of working outside   the region |
| SCHDIST_NA | School district name |
| SCHDIST | School district code |
| HH_1 | Number of 1 person household |
| HH_2 | Number of 2 persons household |
| HH_3 | Number of 3 persons household |
| HH_4 | Number of 4+ persons household |
| DUDEN | Dwelling unit density within ½   mile |
| EMPDEN | Employment density within ½   mile |
| TOTINT | Intersection count within ½   mile |
| POPDEN | Population density |
| RETDEN | Retail employment density   within ½ mile |
| TERMTIME | Terminal time |
| PARKACRES | Park acres |

TABLE 5.2 TAZ ASSIGNMENT SPEEDS FOR TRANSIT ASSIGNMENT - TAZ_SKIM_<TOD> _SPEED_LINKSPEEDS.CSV

| Name    | Units/Description    |
|-------------|-----------------------------------------|
| FROMNODE    | Link from node no    |
| TONODE    | Link to node no    |
| V0PRT    | Free flow speed for transit runtimes    |

TABLE 5.3 TAPS INPUT FILE FOR OR-RAMP - TAP_DATA.CSV

| Field    | Description    |
|-------------|----------------------------------------------|
| TAP    | TAP ID    |
| TAP    | TAP’s TAZ    |
| LOTID    | Parking lot ID    |
| CAPACITY    | Parking lot capacity (currently set to 1)    |

TABLE 5.4 TAP LINES CSV FILE FOR OR-RAMP - TAPLINES.CSV

| Name    | Units/Description    |
|----------|-----------------------------------------|
| TAP    | TAP number    |
| LINES    | Space delimited list of lines served    |

TABLE 5.5 PARK LOCATIONS ALTERNATIVES FOR OR-RAMP - PARKLOCATIONALTS.CSV

| Name    | Units/Description    |
|-------------|-----------------------------------------------------|
| A    | Alternative number    |
| MGRA    | MAZ    |
| PARKAREA    | Park area type (all set to 4 for the time being)    |

TABLE 5.6 DESTINATION CHOICE ALTERNATIVES FOR OR-RAMP - DESTINATIONCHOICEALTERNATIVES.CSV

| Name    | Units/Description    |
|---------|-----------------------|
| A    | Alternative number    |
| MGRA    | MAZ    |
| DEST    | TAZ    |

TABLE 5.7 SAMPLE OF ALTERNATIVES TAZ DISTANCES ALTERNATIVES FOR OR-RAMP - SOATAZDISTALTERNATIVES.CSV

| Name    | Units/Description    |
|---------|-----------------------|
| A    | Alternative number    |
| DEST    | TAZ    |

TABLE 5.8 PARK LOCATION SAMPLING ALTERNATIVES FOR OR-RAMP - PARKLOCATIONSAMPLEALTS.CSV

| Name    | Units/Description    |
|---------|-----------------------|
| A    | Alternative number    |
| MGRA    | MAZ    |


