# Oregon Commercial Vehicle Model (CVM)

The CVM is a 3-step (generation, distribution and time-of-day choice) model.  Trip generation is achieved by cross-multiplying the production and attraction factors by the corresponding employment values for each TAZ. The distribution of trips between zone pairs is achieved through iterative application of the Gravity model.  In the final step of this model, trips are allocated based on the time-of-day distributions given in the input files.

## Inputs

| Parameter                 | Description                           | Sample Value                                                                                                 |
|---------------------------|---------------------------------------|-------------------------|
| tazFileName               | TAZ data w/  employment data          | inputs/cvm/TAZ.csv                                                                                           |
| nonWorkProductionFileName | Production rates for non-work trips   | inputs/cvm/nonWorkProd_IntraTrips.csv                                                                       |
| workProductionFileName    | Production rates for work trips       | inputs/cvm/workProd_IntraTrips.csv                                                                          |
| nonWorkAttractionFileName | Attraction rates for non-work trips   | inputs/cvm/nonWorkAttr.csv                                                                                  |
| workAttractionFileName    | Attraction rates for work trips       | inputs/cvm/workAttr.csv                                                                                     |
| nonWorkFrictionFileName   | Non-work friction factor params       | inputs/cvm/nonWorkFriction.csv                                                                              |
| workFrictionFileName      | Work friction factor parameters       | inputs/cvm/workFriction.csv                                                                                 |
| skimFileName              | R file with the distance/time skim    | inputs/RData/ivTimepeakdriveAlone.Rdata
| timeSkimNum                | skim matrix number                   | 2                                                                                  
| carTODFileName	    | TOD distribution of car trips	    | inputs/cvm/TOD_Car.csv  
| suTODFileName             | TOD distribution of single-unit trips | inputs/cvm/TOD_SUTruck.csv                                                                                 
| muTODFileName             | TOD distribution of multi-unit trips  | inputs/cvm/TOD_MUTruck.csv                                                                                 
| balance_iter              | Maximum # of iterations in trip balancing  | 5                                                                                 

## Outputs 

| Parameter | Description                                  | Sample Value |
|-----------|----------------------------------------------|--------------|
| carOut    | Prefix of car trip table files to be created | CAR        |
| suOut     | Prefix of single-unit trip table files       | SU        |
| muOut     | Prefix of multi-unit trip table files        | MU        |
| omxFileName | OMX trip table file        | outputs/trips/cvmTrips.omx         |

2018-10-01