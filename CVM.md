# Oregon Commercial Vehicle Model (CVM)

The CVM is a 3-step (generation, distribution and time-of-day choice) model.  Trip generation is achieved by cross-multiplying the production and attraction factors by the corresponding employment values for each TAZ. The distribution of trips between zone pairs is achieved through iterative application of the Gravity model.  In the final step of this model, trips are allocated based on the time-of-day distributions given in the input files. The user can specify TOD-level global adjustments factors for the CVM model. These global adjustments are applied to the final CVM trip tables for each mode (Car, SU-Truck and MU-Truck) and TOD. If no adjustments are needed, then these factors should be set to one for all TOD.

## Inputs

The following table lists all the inputs required for the SOABM CVM model.

| Input                     | Description                                | Location                                 |
|---------------------------|--------------------------------------------|------------------------------------------|
| TAZ data file             | TAZ level employment data                  | inputs/maz_data_export.csv               |
| Non-Work Production Rates | Production rates for non-work trips        | config/cvm/nonWorkProd_IntraTrips.csv    |
| Work Production Rates     | Production rates for work trips            | config/cvm/workProd_IntraTrips.csv       |
| Non-Work Attraction Rates | Attraction rates for non-work trips        | config/cvm/nonWorkAttr.csv               |
| Work Attraction Rates     | Attraction rates for work trips            | config/cvm/workAttr.csv                  |
| Non-Work Friction Factors | Non-work friction factor parameters        | config/cvm/nonWorkFriction.csv           |
| Work Friction Factors     | Work friction factor parameters            | config/cvm/workFriction.csv              |
| Time Skim                 | R file with the distance/time skim         | outputs/skims/taz_skim_sov_pm.omx        |
| Time Skim Index           | Skim matrix number in OMX file             | 2                                        |
| TOD Specification         | Period thresholds and capacity factors     | config/cvm/TOD_Periods.csv               |
| Car TOD Factors	    | TOD distribution of car trips	         | config/cvm/TOD_Car.csv                   |
| SU Truck TOD Factors      | TOD distribution of single-unit trips      | config/cvm/TOD_SUTruck.csv               |
| MU Truck TOD Factors      | TOD distribution of multi-unit trips       | config/cvm/TOD_MUTruck.csv               |
| TOD Calibration Factors   | Global TOD-level adjustment factors        | config/cvm/TOD_CalibrationFactors.csv    |
| Number of Iterations      | Maximum # of iterations in trip balancing  | 5                                        |

## Outputs 

| Parameter | Description                                  | Sample Value |
|-----------|----------------------------------------------|--------------|
| carOut    | Prefix of car trip table files to be created | CAR        |
| suOut     | Prefix of single-unit trip table files       | SU        |
| muOut     | Prefix of multi-unit trip table files        | MU        |
| omxFileName | OMX trip table file        | outputs/trips/cvmTrips.omx         |
