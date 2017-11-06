## 4.6  |	MAJOR UNIVERSITY MODEL PARKING LOTS (OPTIONAL)

If UniversityParkingLotChoiceModel.RunModel is set to true in the OR-RAMP properties, then the major university parking lot choice model will be run.  The model only works if the MAZ data has square footage of major university space and the person file indicates which students are major university students. Note that in case this feature of the model is used, the enrollment should be zero for any MAZs that make up the major university, since the attraction of students to the university is controlled by the major university indicator field in the synthetic population person file rather than enrollment at the university. Also required is an input csv file containing number of spaces by MAZ and space type along with terminal times from the center of the lot to the edge. Informal lots are on-street spaces in non-university zones, to allow parking in a nearby neighborhood.   

The model will choose a parking lot MAZ for each worker and student who travel to any of the university zones (the MAZs with university square footage) for work or university tours by auto tour mode. It will insert the parking lot as the first and last on-campus stop on their tour, which will be identified by a “Parking” purpose in the trip output file for the lot location. The model will also output a parking demand file (property Results.universityParkingDataFile) and an unmet demand file containing demand for parking that cannot be accommodated by available parking supply (UniversityParkingLotChoiceModel.UnmetParkingDemand.file).

TABLE 4.13 PARKING LOTS FOR MAJOR UNIVERSITIES 

| Field     | Description     | Example     |
|-----------------|--------------------------------------------|-----------------|
| MAZ    | Park MAZ    | 813    |
| informalLot    | Is informal lot    | 0 or 1    |
| spaceType    | 0=faculty\staff, 1=students, 2=visitors    | 0, 1, or 2    |
| Spaces    | Number of parking spaces    | 100    |
| terminalTime    | Terminal time    | 1.5 minutes     |


