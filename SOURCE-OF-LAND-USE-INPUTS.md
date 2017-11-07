# 11.0	SOURCE OF LAND-USE INPUTS

This section documents the source of land-use inputs to be prepared for new deployments of OR-RAMP and alternative land-use scenarios for the Southern Oregon model. The following sections lists out the variables in the input file and describes how to develop each variable.
Zonal data is specified for a number of purposes, including:
* Constraints on the population synthesizer
* To calculate of density, 4D variables, and accessibility variables
* Describe the cost of parking considered by mode choice
* Used as size (attractiveness) terms in destination choice models

The OR-RAMP model requires zonal data specified at the MAZ level. Table 11.1 shows the fields in the MAZ data file and the source of each field. Most of the data in the file is assembled using outputs from the socio-economic forecast and Census data.

TABLE 11.1 MAZ INPUTS AND THEIR SOURCE

| Column | Description | Source |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| MAZ | MAZ Number |  |
| TAZ | TAZ Number |  |
| HH | Total number of occupied   housing unit | This set of data can be   obtained at Census Block level from Census or at MAZ/TAZ level from   socio-economic forecast. In case the data is obtained from the Census the   households needs to be allocate to the MAZ based on point-in-polygon approach   or proportionally distributed based on the overlapping area. |
| HH_SF | Number of occupied single-family households |  |
| HH_MF | Number of occupied multi-family households | Group quarters control totals can be derived from Census   non-institutionalized Group Quarters totals. However, they should be further   broken out into military, university, and other group quarters by obtaining   local land-use data.  |
| HH_MH | Number of occupied mobile-home households |  |
| HH_DUPLEX | Number of occupied duplex households | The University GQ population can be estimated based on the number of beds   in University dorms and fraternity/sorority houses, from local university   plans or discussions with university facilities department staff. |
| HH_GQ_CIV | GQ civilian (half-way houses   and other similar group quarters not associated with military housing,   on-campus housing, or fraternities/sororities) |  |
| HH_GQ_MIL | GQ military (includes military   group quarters housing) | Military group quarters can be obtained by discussions with local   military base housing officials. It is only necessary for regions with   significant military employment. |
| HH_GQ_UNIV | GQ University students   (on-campus or off-campus dormitories, fraternities, and sororities) |  |
| HHS | Average household size in the   MAZ |  |
| POP | Total population |  |
| HHP | Total household population   (exclude GQ pop) |  |
| EnrollGradeKto8 | Grade School K-8 enrollment | Enrollment data collected from   schools/major University. |
| EnrollGrade9to12 | Grade School 9-12 enrollment |  |
| collegeEnroll | Major College enrollment |  |
| otherCollegeEnroll | Other College enrollment |  |
| AdultSchEnrl | Adult School enrollment |  |
| ECH_DIST | Elementary school district | Point to polygon using MAZ   centroid layer and school district. |
| HCH_DIST | High school district |  |
| HotelRoomTotal | Total number of hotel rooms | Landuse/ Hotel inventory |
| WRK_EXT_PROB | Probability of working outside the region | Derived from SWIM model. A   single value of probability for the entire region or a measure for   district/county or any finer geography depending on availability. |
| universitySqFt | Number of square feet of major   university active space | Land-use data |

TABLE 1: MAZ INPUTS AND THEIR SOURCE [CONTINUED]

| Column | Description | NAICS  | Source |
|--------------|--------------------------------------------------------------|--------|---------------------------------------------------------------------------------------------------------|
| EMP_CONSTR | Construction | 23 | Number of employees working in the specified sector from SEC data or   another employment data source.  |
| EMP_WHOLE | Wholesale Trade | 42 |  |
| EMP_RETAIL | Retail Trade | 44 |  |
| EMP_SPORT | Sporting Goods, Hobby, Musical   Instruments and Book stores | 45 |  |
| EMP_ACCFD | Accommodation and Food   Services | 72 |  |
| EMP_AGR | Agriculture, Forestry, Fishing   and Hunting | 11 |  |
| EMP_MIN | Mining, Quarrying, and Oil and   Gas Extraction | 21 |  |
| EMP_UTIL | Utilities | 22 |  |
| EMP_FOOD | Food Manufacturing | 31 |  |
| EMP_WOOD | Wood Product Manufacturing | 32 |  |
| EMP_METAL | Primary Metal Manufacturing | 33 |  |
| EMP_TRANS | Transportation  | 48 |  |
| EMP_POSTAL | Postal Service | 49 |  |
| EMP_INFO | Information | 51 |  |
| EMP_FINANCE | Finance and Insurance | 52 |  |
| EMP_REALEST | Real Estate and Rental and   Leasing | 53 |  |
| EMP_PROF | Professional, Scientific, and   Technical Services  | 54 |  |
| EMP_MGMT | Management of Companies and   Enterprises | 55 |  |
| EMP_ADMIN | Administrative and Support and   Waste Management | 56 |  |
| EMP_EDUC | Educational Services | 61 |  |
| EMP_HEALTH | Health Care and Social   Assistance | 62 |  |
| EMP_ARTS | Arts, Entertainment, and   Recreation | 71 |  |
| EMP_OTHER | Other Services, Religious | 81 |  |
| EMP_PUBADMIN | Public Administration | 92 |  |
| EMP_TOTAL | Total employment |  |  |

TABLE 1: MAZ INPUTS AND THEIR SOURCE [CONTINUED]

| Column | Description | Source |
|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------|
| parkarea | Category determining   functionality of parking models –  | This data should be derived   from a Parking lot inventory |
|  | parkarea field codes: |  |
|  | 1.       Trips with destinations in this   MAZ may choose to park in a different MAZ, parking charges apply (downtown) |  |
|  | 2.       Trips with destinations in   parkarea 1 may choose to park in this MAZ, parking charges might apply   (quarter mile buffer around downtown) |  |
|  | 3.       Only trips with destinations in   this MAZ may park here, parking charges apply (outside downtown paid parking,   only show cost no capacity issue) |  |
|  | 4.       Only trips with destinations in   this MAZ may park here, parking charges do not apply (outside downtown, free   parking) |  |
| hstallsoth | Number of stalls allowing   hourly parking for trips with destinations in other MAZs |  |
| hstallssam | Number of stalls allowing   hourly parking for trips with destinations in the same MAZ |  |
| hparkcost | Average cost of parking for   one hour in hourly stalls in this MAZ, dollars |  |
| numfreehrs | Number of hours of free   parking allowed before parking charges begin in hourly stalls |  |
| dstallsoth | Stalls allowing daily parking   for trips with destinations in other MAZs |  |
| dstallssam | Stalls allowing daily parking   for trips with destinations in the same MAZ |  |
| dparkcost | Average cost of parking for   one day in daily stalls, dollars |  |
| mstallsoth | Stalls allowing monthly   parking for trips with destinations in other MAZs |  |
| mstallssam | Stalls allowing monthly   parking for trips with destinations in the same MAZ |  |
| mparkcost | Average cost of parking for   one day in monthly stalls, amortized over 22 workdays, dollars |  |
| INTER_HALFMI | Intersection count within ½   mile | Calculated internally by the   OR-RAMP |
| DU_DEN | Dwelling unit density within ½   mile |  |
| EmpDen | Employment density within ½   mile |  |
| PopDen | Population density |  |
| RetEmpDen | Retail employment density   within ½ mile |  |
| TotIntBin | Intersection count bin |  |
| EmpDenBin | Employment density bin |  |
| DuDenBin | Dwelling unit density bin |  |


