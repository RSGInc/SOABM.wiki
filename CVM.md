# Oregon Commercial Vehicle Model (CVM)

The CVM is a 3-step (generation, distribution and time-of-day choice) model.  Trip generation is achieved by cross-multiplying the production and attraction factors by the corresponding employment values for each TAZ. The distribution of trips between zone pairs is achieved through iterative application of the Gravity model.  In the final step of this model, trips are allocated based on the time-of-day distributions given in the input files. The user can specify time-period specific global adjustments factors for the CVM model. These global adjustments are applied to the final CVM trip tables for each mode (Car, SU-Truck and MU-Truck) and time-period. If no adjustments are needed, then these factors should be set to one for all TOD. The inputs are described below and the output files are described in [CVM Outputs](https://github.com/RSGInc/SOABM/wiki/Model-Outputs#cvm-outputs).

## Inputs

The following table lists all the inputs required for running the CVM model.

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

## Production Rates 

The following tables lists the Work and Non-Work production rates used in the SOABM CVM model.


