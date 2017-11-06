## 4.2  |	POPULATION SYNTHESIZER

The primary input for a scenario is the SOABM.ver VISUM master version file.  This file contains the multiple zone systems, all zonal attributes, the highway network, and the transit network.  The population synthesizer outputs the synthetic household and person files that are required for running the SOABM.  These tables are below.  The definitions for other PUMS variables can be found in the 2007-2011 ACS PUMS data dictionary (https://usa.ipums.org/usa/resources/codebooks/DataDict0711.pdf)

![](wiki_images/figure15.jpg)
FIGURE 15 - POPSYN HOUSEHOLDS FILE EXAMPLE

TABLE 4.7 POPSYN HOUSEHOLDS

| Field     | Description     | Key     |
|----------------|------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| tempId    | Unexpanded household ID    |  |
| REGION    | META Geography code in   which HH is located    |  |
| PUMA    | PUMA Geography code in   which HH is located    |         |
| taz    | HH TAZ    |         |
| maz    | HH MAZ; this will be   updated by the zoneChecker and the initial field will be copied to   maz_initial    |         |
| finalPumsId    | HH ID generated during   population synthesis    |         |
| finalweight    | HH weight generated during population synthesis    |  |
| serialno    | Unique housing PUMS   record identifier    |  |
| gqflag    | Dummy variable for gq population    | 0: general population   1: non-institutional gq population    |
| gqtype    | Type of GQ record    | 0: general population   1: university gq record (placeholder)   2: military gq record (placeholder)   4: other civilian non-institutional gq record    |
| htype    | Housing type    | 1: Single-family   2: Multi-family   3: Mobile-home   4: Duplex   999: GQ - Not applicable    |
| nwrkrs_esr    | Number of workers in the   household    |         |
| hhincAdj    | Household income adjusted   to 2010$s    |         |
| hhchild    |         | 1: No children   2: One or more children   999: GQ - Not applicable    |
| n    | Index of record within an   expanded household set. Ranges from 1 to finalweight    |         |
| hhid    | Unique household ID    |         |
| *    | Other PUMS HH fields    |         |

![](wiki_images/figure16.jpg)
FIGURE 16 - POPSYN PERSONS FILE EXAMPLE

TABLE 4.8 POPSYN PERSONS

| Field     | Description     |     Key     |
|----------------|-------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| tempId    | Unexpanded   household ID    |  |
| REGION    | META   Geography code in which HH is located    |  |
| PUMA    | PUMA   Geography code in which HH is located    |  |
| taz    | HH TAZ     |  |
| maz    | HH MAZ     |  |
| WGTP    | PUMS housing   weight    |         |
| finalPumsId    | Person   ID generated during population synthesis    |  |
| finalweight    | HH   weight generated during population synthesis    |  |
| serialno    | Unique   housing PUMS record identifier    |  |
| sporder    | Person   number within HH    |  |
| employed    | Is   person employed (based on ESR)    | 0: not employed   1: employed    |
| soc    | Unified   2 digit soc codes (derived from multi-year pums SOC codes)    |  |
| occp    | Occupation   code for this person    | 1: Management, Business, Science, and Arts   2: White Collar Service Occupations   3: Blue Collar Service Occupations   4: Sales and Office Support   5: Natural Resources, Construction, and Maintenance   6: Production, Transportation, and Material Moving   999: Not in labor force    |
| gqflag    | Dummy   variable for gq population    | 0: general population   1: non-institutional gq population    |
| gqtype    | Type of   GQ record    | 0:   general population   1: university gq record (placeholder)   2: military gq record (placeholder)   4: other civilian non-institutional gq record    |
| n    | Index   of record within an expanded household set. Ranges from 1 to finalweight    |  |
| perid    | Unique   person ID    |  |
| hhid    | Unique   household ID    |  |
| *    | Other   PUMS Person fields    |  |
| majoruni    | Major   university student required for major university model    | 0=no;   1=yes    |

