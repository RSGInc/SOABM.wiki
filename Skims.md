## 5.3  |	SKIMS

SOABM produces multiple types of network LOS indicators, often called skim matrices.  The following skims are output.  

TABLE 5.11 TAP SKIM MATRICES - TAP_SKIM_<TOD> _SET<SETID>.OMX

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

TABLE 5.12 MAZ TO MAZ DISTANCES (BIKE AND WALK) - MAZ2MAZ_<BIKE|WALK>.CSV

| Name    | Units/Description    |
|--------------|------------------------------|
| OMAZ    | Origin MAZ    |
| DMAZ    | Destination MAZ    |
| DISTMILES    | Network distance in miles    |

TABLE 5.13 TAP TO MAZ DISTANCES (BIKE AND WALK) - TAP2MAZ_<BIKE|WALK>.CSV

| Name    | Units/Description    |
|--------------|------------------------------|
| TAP    | TAP ID    |
| MAZ    | MAZ ID    |
| DISTMILES    | Network distance in miles    |

TABLE 5.14 TAZ TO NEAR TAPS IMPEDANCES FOR DRIVE TRANSIT - DRIVE_TAZ_TAP.CSV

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

TABLE 5.15 TAZ SKIM MATRICES - TAZ_SKIM_<DSEG> _<TOD>.OMX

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

TABLE 5.16 TAZ SKIM DEFINITIONS

| Skim    | Description    | Intrazonal    |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------|-------------------------|
| TT0    | Free flow travel time    | 0.5 * mean nearest 3    |
| TTC    | Congested travel time    | 0.5 * mean nearest 3    |
| DIS    | Trip distance    | 0.5 * mean nearest 3    |
| AD1    | Toll only distance*    | 0.5 * mean nearest 3    |
| AD2    | HOV2 only distance*    | 0.5 * mean nearest 3    |
| AD3    | HOV3 only distance*    | 0.5 * mean nearest 3    |
| TOL    | Toll    | 0.5 * mean nearest 3    |
| *Before skimming each demand segment,AddVal1 = Length * (Toll_PrTSys() > 0), AddVal2 = Length * (T0_PrTSys(HOV2/HOV2Toll) = 99999), AddVal3 = Length * (T0_PrTSys(HOV3/HOV3Toll) = 99999)       |

