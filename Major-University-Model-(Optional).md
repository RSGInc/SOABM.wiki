If UniversityParkingLotChoiceModel.RunModel is set to true in the (OR-RAMP properties)[https://github.com/RSGInc/SOABM/blob/master/template/config/orramp.properties], then the major university parking lot choice model will be run. The model only works if the MAZ data has square footage of major university space and the person file indicates which students are major university students. Note that in case this feature of the model is used, the enrollment should be zero for any MAZs that make up the major university, since the attraction of students to the university is controlled by the major university indicator field in the synthetic population person file rather than enrollment at the university. Also required is an input csv file containing number of spaces by MAZ and space type along with terminal times from the center of the lot to the edge. Informal lots are on-street spaces in non-university zones, to allow parking in a nearby neighborhood.   This file is currently titled Uni_Parking_Capacity.csv and is stored in the "inputs" directory (the specific file name and path is set as UniversityParkingLotChoiceModel.ParkingLots.file in the (properties file)[https://github.com/RSGInc/SOABM/blob/master/template/config/orramp.properties]).  Below is a description and example of the file:

### Uni_Parking_Capacity.csv Example

| MAZ | informalLot | spaceType | spaces | terminalTime |
|-----|-------------|-----------|--------|--------------|
| 813 | 0           | 0         | 0      | 0.5          |
| 813 | 0           | 1         | 0      | 0.5          |
| 813 | 0           | 2         | 3000   | 0.5          |
| 859 | 0           | 0         | 100    | 1.5          |
| 859 | 0           | 1         | 100    | 1.5          |

### Parking Lots for Major Universities 

| Field     | Description     | Example     |
|-----------------|--------------------------------------------|-----------------|
| MAZ    | Park MAZ    | 813    |
| informalLot    | Is informal lot    | 0 or 1    |
| spaceType    | 0=faculty\staff, 1=students, 2=visitors    | 0, 1, or 2    |
| Spaces    | Number of parking spaces    | 100    |
| terminalTime    | Terminal time    | 1.5 minutes     |

The model will choose a parking lot MAZ for each worker and student who travel to any of the university zones (the MAZs with (university square footage)[Networks-and-Zone-Data#mainzone-maz-attributes]) for work or university tours by auto tour mode. It will insert the parking lot as the first and last on-campus stop on their tour, which will be identified by a “Parking” purpose in the trip output file for the lot location. The model will also output a parking demand file (property Results.universityParkingDataFile)[https://github.com/RSGInc/SOABM/blob/master/template/config/orramp.properties] and an unmet demand file containing demand for parking that cannot be accommodated by available parking supply (UniversityParkingLotChoiceModel.UnmetParkingDemand.file)[https://github.com/RSGInc/SOABM/blob/master/template/config/orramp.properties].

## Additional Instruction Needed

A note that the university model is not fully implemented or tested in SOABM.  There are a handful of other (properties)[https://github.com/RSGInc/SOABM/blob/master/template/config/orramp.properties] and settings that will need to be reviewed and documented here prior to use.  This page is a place holder for the full set of University Model instructions that will ultimately need to be developed prior to use of this feature.
