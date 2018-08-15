## Model Flow

The SOABM is run via the [RunModel.bat DOS batch file](https://github.com/RSGInc/SOABM/blob/master/template/RunModel.bat).  The model system has been developed as a ‘turnkey’ system; the user has only to code the model inputs and run the model through the batch file. It will run all model components, iterate the system, and write all outputs. The batch file performs the following sequential steps:

0. Set properties and empty outputs folder
1. Build networks for skimming in VISUM + Python for TAZs, then MAZs, and then TAPs
2. Create skims using TomTom speeds in VISUM + Python for TAZs, then MAZs, and then TAPs
3. Runs the zone checker program to set sequential MAZ numbers in the synthetic household file
4. Run the commercial vehicle model and external model in R
5. Start a feedback loop up to max iterations

   1. Run OR-RAMP ABM in Java
   2. Build TAZ and TAP trip demand matrices for assignment in Python
   3. Create skims and assignments using congested speeds in VISUM + Python for TAZs and then TAPs
   4. Check for completion and repeat feedback loop if needed

The subsequent sections describe these steps in detail.

## Step 0 – Set Properties and Empty Outputs Folder

Before running any modeling procedures, software paths and scenario properties are set for the model run. These settings are automatically determined in the latest version of the script and are logged to the console.  This allows a model setup (i.e. scenario) to be easily copied from one scenario to another, and from one machine to another.  The outputs folder and the subfolders are emptied to ensure model steps do not run with old input files.

## Step 1 – Build Networks for Skimming
 
The first step in the model process is to build the TAZ, TAP, and MAZ networks for skimming based on the input master [VISUM version file – SOABM.ver](https://github.com/RSGInc/SOABMTest/tree/master/inputs).

### TAZ Network

The first network created is the TAZ network, which is used for auto skims. This network is created using the taz_initial entry point in the [SOABM.py Python script](https://github.com/RSGInc/SOABM/blob/master/template/scripts/SOABM.py). The taz_initial call of the script does the following:
1) Starts VISUM via the Python win32 COM server
2) Loads the inputs/SOABM.ver master version file
3) Codes TAZs connectors. Coding TAZ connectors starts by finding all candidate nodes, which are network nodes that serve arterial and collector link facility types (see [Link Attributes](Inputs#link-attributes)). Next, the procedure creates a TAZ connector for up to the four closest candidate nodes and calculates the travel time at 25 mph. The final step is to go back through the set of connectors generated and remove any that are too close to one another. Connectors are deemed too close if their network nodes are within 500 feet of one another. This procedure generated a reasonable set of TAZ connectors that ODOT further edited. As a result of the manual revisions to the connectors, the codeTAZConnectors() function that implements this step is currently commented out in the script.
4) Save the version file for TAZ skimming to [outputs\networks\taz_skim_initial.ver](https://github.com/RSGInc/SOABM/tree/master/template/outputs/networks)
5) Closes VISUM

### TAP Network

The second network created is the TAP network, which is used for transit skims from boarding TAP through any potential transfer TAPs, to alighting TAP. This network is created using the _tap_initial_ entry point in the SOABM.py Python script. The tap_initial call of the script does the following:

1) Starts VISUM via the Python win32 COM server
2) Loads the inputs/SOABM.ver master version file
3) Assigns VISUM stops areas (TAPs) to transit access nodes so trips can get from TAPs to the network. The results are essentially transit access connectors. The procedure selects all candidate network nodes (all links except for freeways and ramps) and then assigns each stop area to the closest candidate node by setting the StopArea’s NodeNo attribute.  
4) Switches the VISUM Zone objects from TAZs to TAPs.  The initial SOABM version file has Zones coded as TAZs and transit stop areas coded as TAPs. In order to generate TAP to TAP skims, the procedure deletes the TAZ zones and creates TAP zones. Each stop area X and Y is used to create a new zone X and Y centroid. Then a zone connector is created to the previously defined transit access node. The travel time is calculated at 3 mph.  
5) Save the version file for TAP skimming to outputs\networks\tap_skim_initial.ver
6) Creates the TAP lines file – outputs\skims\tapLines.csv.  The [TAP lines file](Outputs#tap-lines-csv-file-for-or-ramp---taplinescsv) contains a list of the line routes served at each TAP (stop area). This file is used by CT-RAMP to trim the available set of boarding and alighting stops to consider when doing transit virtual path building.  Only stops that are further away and serve new lines are considered when building walk-transit paths. 
7) Creates the fare matrix – outputs\skims\fare.omx. Fares are modeled as TAP to TAP OD and assigned using the StopArea FAREZONE attribute and the input [fares.csv file](https://github.com/RSGInc/SOABMTest/tree/master/inputs). Each StopArea is coded as either Grants Pass or Rogue Valley. The fares.csv file includes fares by OD in the form of FROMFAREZONE, TOFAREZONE, and FARE.  
8) Closes VISUM

### MAZ Network

The third network created is the MAZ network, which is used to calculate non-motorized times and distances, including access and egress walking times between MAZs and boarding\alighting TAPs, and walk\bike times between close MAZs. Drive times to TAPs are calculated after TAZ skims are created in the next model step. This network is created using the maz_initial entry point in the SOABM.py Python script. The maz_initial call of the script does the following:

1) Starts VISUM via the Python win32 COM server
2) Loads the inputs/SOABM.ver master version file
3) Assigns VISUM stops areas (TAPs) to transit access nodes so trips can get from TAPs to the network. The results are essentially transit access connectors. The procedure selects all candidate network nodes (all links except for freeways and ramps) and then assigns each stop area to the closest candidate node by setting the StopArea’s NodeNo attribute. This is required for creating the MAZ to TAP walk access distance files.  
4) Switches the VISUM Zone objects from TAZs to MAZs. The initial SOABM version file has Zones coded as TAZs and Mainzones coded as MAZs. In order to generate MAZ to MAZ/TAP distances, the procedure deletes the TAZ zones and creates MAZ zones.  Each mainzone X and Y is used to create a new zone X and Y centroid. Then up to four zone connectors are created to the closest candidate nodes. Candidate nodes are only local and collector facility type links. Finally, all mainzone user-defined attributes are copied over to the zone attributes, including the zone polygons as well-known-text ([WKT](https://en.wikipedia.org/wiki/Well-known_text)).  
5) Calculates CT-RAMP MAZ density measures as zone attributes. The attributes are: 

   1. DUDEN – total MAZ households / total MAZ acres within a ½ mile of each MAZ centroid
   2. EMPDEN – total MAZ employment / total MAZ acres within a ½ mile of each MAZ centroid
   3. TOTINT – total intersections within a ½ mile of each MAZ centroid
   4. POPDEN – total MAZ population / total MAZ acres within a ½ mile of each MAZ centroid
   5. RETDEN – total MAZ retail employment / total MAZ acres within a ½ mile of each MAZ centroid

6) Sets the SEQMAZ attribute as 1 to the number of MAZs since this is required for CT-RAMP
7) Save the version file for MAZ skimming to outputs\networks\maz_skim_initial.ver
8) Creates the CT-RAMP sub-model destination alternative files in the output folder.   

   1. ParkLocationAlts.csv – Alt, MAZ, ParkArea type (see [Park Location Alternatives](Outputs#park-locations-alternatives-for-or-ramp---parklocationaltscsv))
   2. DestinationChoiceAlternatives.csv -  Alt, MAZ, TAZ (see [Destination Choice Alternatives](Outputs#destination-choice-alternatives-for-or-ramp---destinationchoicealternativescsv))
   3. SoaTazDistAlternatives.csv – Alt, TAZ (see [Sample of Alternatives](Outputs#sample-of-alternatives-taz-distances-alternatives-for-or-ramp---soatazdistalternativescsv))
   4. ParkLocationSampleAlts.csv – Alt, MAZ (see [Park Location Sampling](Outputs#park-location-sampling-alternatives-for-or-ramp---parklocationsamplealtscsv))

9) Writes the MAZ land use data output file to inputs\maz_data_export.csv.  This is the key land use input file to CT-RAMP and contains the fields in [MAZ Data File Export](Outputs#maz-data-file-export-from-visum--inputsmaz_data_exportcsv).
10) Closes VISUM

[Go to Top](Model-Steps#model-flow)

## Step 2 – Create Skims Using TomTom Speeds

The next step in the model is to create skims using the TomTom link speed data.  As shown in [TomTom Data Integration](#tomtom-data-integration) below, the VISUM master version file includes TomTom link speeds by time-of-day (TOD).

### TomTom Data Integration
![](wiki_images/figure4.jpg)

### TAZ SKIMS

The first set of skims created are the TAZ (auto) skims. The TAZ skims are created by calling the taz_skim_speed entry point in the SOABM.py Python script. The taz_skim_speed call of the script does the following by time-of-day:

1) Starts VISUM via the Python win32 COM server
2) Loads the outputs/networks/taz_skim_initial.ver version file
3) Loads and run the TAZ skimming procedures stored in config/visum/taz_skim_[TOD]_speed.par. The procedures do the following:

   1. Set time-of-day link number of lanes based on the generic number of lanes
   2. Set time-of-day link capacity based on number of lanes (LANES_[TOD], capacity per lane (LANECAP), and time-of-day (NETWORK\TOD_FACTOR_[TOD])
   3. Saves V0PrT to FFSPEED so it can be used in subsequent iterations of skimming.
   4. Set the time-of-day link speed [TOD]_SPEED using the [linkSpeeds.csv input file](https://github.com/RSGInc/SOABMTest/tree/master/inputs), which looks up a time-of-day speed based on link PLANNO (facility type), SPEED (free flow speed), and TOD (time-of-day).
   5. Calculates and output skims in OMX format, as defined in [TAZ Skim Matrices](Outputs#taz-skim-matrices---taz_skim_dseg-_todomx).  
   6. The procedures define the link generalized cost by demand segment and volume-delay functions under Calculate + Procedures + General Procedure Settings + PrT Settings + Impedance & Volume-delay functions as:
      * GenCost = 1 * Tcur_PrTSys([DSEG]) + (3600/[VOT]) * Toll_PrTSys([DSEG])
      * VOT = Value-of-time, currently $25/hour; The value is coded as 144 since 3600/25 = 144.
      * VDF = BPR(0.2, 10); connectors have fixed travel times

4) Save the version file, which includes the skims, to outputs\networks\taz_skim_[TOD] _speed.ver
5) Creates the TAZ to TAP drive access time information for drive transit impedance. The procedure gets the SOV time, distance, and toll skims, as well as the list of TAPs with CANPNR=1 (true). It then assigns each TAP centroid to the nearest TAZ centroid. This information is written to the outputs/skims/tap_data.csv file required by CT-RAMP. The final step is to loop through all TAZs and TAPs with CANPNR=1 and write data for the interchanges that are within the max distance. The procedure has a different max distance by transit sub-mode, which is currently set to 4 miles for local bus.  The results are written to outputs/skims/drive_taz_tap.csv. See [Taps Input File](Outputs#taps-input-file-for-or-ramp---tap_datacsv) and [TAZ to near TAPs](Outputs#taz-to-near-taps-impedances-for-drive-transit---drive_taz_tapcsv) for more information on the output files.
6) Closes VISUM

### MAZ SKIMS

The second set of “skims” created are the MAZ (non-motorized) skims. The MAZ skims are created by calling the maz_skim entry point in the SOABM.py Python script. The maz_skim call of the script does the following for bike and then for walk:

1) Starts VISUM via the Python win32 COM server
2) Loads the outputs/networks/maz_skim_initial.ver version file
3) Creates the MAZ to TAP output files – outputs/skims/tap2maz_[walk|bike].csv (see [TAP to MAZ DIstances](Outputs#tap-to-maz-distances-bike-and-walk---tap2maz_bikewalkcsv)). The procedure loops by TAP node and runs the VISUM Isochrone procedure to code the travel distance from the TAP node to all network elements (including MAZ centroids). The setting by mode are:

   1. Walk - 3 mph and 2 miles max
   2. Bike – 10 mph and 5 miles max 

4) Loads and run the MAZ to MAZ skimming procedures stored in [config/visum/maz_skim_[walk|bike].par](https://github.com/RSGInc/SOABM/tree/master/template/config/visum). The output distance skim is stored in the version file. The walk network is all links with walk in the TSysSet. The bike network is all links with bike in the TSysSet.
5) Creates the nearby MAZ file by looping through cells in the MAZ to MAZ skim matrix and writing to the output CSV file all OD pairs less than the maximum distances. The output file is outputs/skims/maz2maz_[walk|bike].csv (as defined in [MAZ to MAZ Distances](Outputs#maz-to-maz-distances-bike-and-walk---maz2maz_bikewalkcsv)).
6) Save the version [file], which includes the swalkkims, to outputs\networks\maz_skim_[walk|bike].ver
7) Closes VISUM

### TAP SKIMS

The third set of skims created are the TAP (transit stop-to-stop) skims. The TAP skims are created by calling the tap_skim_speed entry point in the SOABM.py Python script. The tap_skim_speed call of the script does the following by time-of-day and skim set:

1) Starts VISUM via the Python win32 COM server
2) Loads the outputs/networks/taz-skim-[TOD]_speed.ver version file and writes the link speeds to a CSV file for updating the transit run times - outputs/networks/taz-skim-[TOD]-speed_linkspeeds.csv. The link speed used in the VCur_PrTSys(HOV3Toll) attribute (see [TAZ Assignment Speeds](Outputs#taz-assignment-speeds-for-transit-assignment---taz_skim_tod-_speed_linkspeedscsv)).
3) Loads the outputs/networks/tap_skim_initial.ver version file and loads the link speeds written out earlier into the link V0PrT attribute in order to set the transit runtimes as a function of the highway congested link times.  
4) Loads and runs the [config/visum/tap_skim_speed_[TOD].par procedure file](https://github.com/RSGInc/SOABM/tree/master/template/config/visum) to calculate the transit run and dwell times and skims. The transit run and dwell time functions, plus the path-finding settings are below:

   1. Link runtime for freeways = tCur / 0.9 
   2. Link runtime for other facilities = tCur / 0.75
   3. Node dwell time = 120 seconds per mile traveled
   4. Path finding choice using ‘optimal strategies’
   5. Path finding weights for set 1 = IVT=1, WLK=2, OWT=2, TWT=2, NTR=10min
   6. Path finding weights for set 2 = IVT=1, WLK=2, OWT=2, TWT=2, NTR=20min
   7. Path finding weights for set 3 = IVT=1, WLK=2, OWT=2, TWT=2, NTR=20min (same as set2 for now)
   8. Headway attribute = LineRoute\[TOD]_HEADWAY (seconds)
   9. Transit walk links are permitted and max walk time is set to 30 minutes 
   10. Uses 0.0001 for one OD pair in order to trick VISUM to run assignment and skimming

5) Writes the skims to OMX files using the config/visum/tap_skim_[TOD]_set[SETID].par file. The skims are defined in [TAP Skim Matrices](Outputs#tap-skim-matrices---tap_skim_tod-_setsetidomx).
6) Save the version file, which includes the skims, to outputs/networks/tap_skim_[TOD]_speed_set[SETID].ver
7) Updates the fare matrix created in the skimming procedure (which is 0) with the custom fare matrix created earlier – outputs\skims\fare.omx
8) Revises skims across skim sets with duplicate levels-of-service in order to avoid CT-RAMP seeing duplicate service.  This is done by setting all skims to 0 if the total time in an OD pair (IVT+OWT+TWT+WKT) is the same across skim sets.  This is done only in the OMX files and not in the skims in the VISUM version files.
9) Closes VISUM

[Go to Top](Model-Steps#model-flow)

## Step 3 – Run The Zone Checker

The next step in the model is to run the zone checker and updater. This script is run via Python and is called by running the [scripts\zoneChecker.py script](https://github.com/RSGInc/SOABM/blob/master/template/scripts/zoneChecker.py). The script renumbers the synthetic household MAZs to sequential MAZs based on the MAZ data input file output by VISUM and checks to ensure that all households have a home MAZ that is also in the MAZ data file.

## Step 4 – Run The Commercial Vehicle Model

The next step in the model is to run the [commercial vehicle model](CVM) (CVM). The CVM model is run via RSCRIPT and is called by running the [scripts\cvm.R script](https://github.com/RSGInc/SOABM/blob/master/template/scripts/cvm.R). The CVM model input and output files are described in [CVM Outputs](Outputs#cvm-outputs). The CVM is a trip-based truck model that produces trips by car, single-unit truck, and multi-unit truck by time-of-day. For more information on the CVM, refer to the CVM model documentation.

## Step 5 – Run The External Model

The next step in the model is to run the SWIM [external model](external-model). The SWIM external model is run via RSCRIPT and is called by running the [scripts\externalModel_SWIM.R script](https://github.com/RSGInc/SOABM/blob/master/template/scripts/externalModel_SWIM.r). The SWIM external model input and output files are described in [Swim](Outputs#swim-external-model-outputs). The SWIM external model, based on the Oregon statewide integrated model runs select link analysis in the SWIM assignment at each SOABM external station in order to build traversal matrices by mode and time-of-day for the SOABM external flows (as shown for example in [Swim Flows](#swim-flows-entering-southern-oregon-at-station-1-i-5-north)). For more information on the SWIM external model, refer to the SWIM external model documentation.

### Swim Flows Entering Southern Oregon at Station 1 (I-5 NORTH)
![](wiki_images/figure5.jpg)

## Start Feedback Loop
 
This step starts the overall model feedback loop which runs up to iterations equal to %MAX_ITER%, set in Step 0. The feedback loop is used to equilibrate the person travel demand models and the network capacity models. First, the model generates estimates of person trips. The person trips and auxiliary trips (commercial trips and external trips) are then loaded onto the network. As a result, congestion occurs on select links and new OD travel times are calculated using the link volume-delay functions. After generating new travel time matrices, the person travel models are re-run and new destinations, modes, etc. are chosen and the trips re-loaded onto the network. This process is repeated until an acceptable level of convergence is achieved.

The model makes use of assignment warm starting in order to smooth convergence. The [VISUM highway assignment procedure files](https://github.com/RSGInc/SOABM/tree/master/template/config/visum) - config/visum/taz_skim_[TOD].par - are set to use the existing paths in the version file if available as the starting point for assignment.

[Go to Top](Model-Steps#model-flow)

## Step 6 – Run OR-RAMP ABM 

OR-RAMP, the Oregon DOT version of CT-RAMP, is run in this model step. The procedure starts by instantiating three Java processes:
1) Household data server to store all households and their persons, tours, and trips
2) Matrix data server to store all the TAZ and TAP matrices required for the model
3) The main model process that starts the model run, reads in the households, runs each household through the synthetic travel diary creation process, and then writes out tour and trip files for each household.

For SOABM, all three processes are run on the same machine.  OR-RAMP can be setup to run on multiple machines if required (i.e. faster runtimes and/or more RAM is required). 

The OR-RAMP model flow chart is shown in [OR-RAMP Model Flow](#or-ramp-model-flow).  The model starts with long-term and mobility choice models such as auto ownership and usual work and school location choice.  Next, the model simulates a typical day of travel for each individual in the region.  It starts with day pattern – whether a person stays at home on the simulation day, makes mandatory travel (work and/or school), and/or non-mandatory travel. For each type of travel, it then generates tours and assigns all the required attributes – purpose, destination, time-of-day, and mode.  After generating tours, each tour is processed to assign the number of stops along the tour, their purpose, location, and time-of-day.  These stops are then processed as trips to assign mode and parking location.  Finally, trips are aggregated into demand matrices for assignment at the TAZ and TAP level in VISUM.
Each model component is described briefly below.  

### OR-RAMP Model Flow
![](wiki_images/figure6.jpg)

1. Population Synthesis  

A synthetic population is created that samples households and persons from Census Public Use Microdata Sample (PUMS) or American Community Survey (ACS) data.  

2. Long-Term Models
   1. Usual Workplace/School Location Choice:  This model component chooses the usual workplace for each worker in the synthetic population, and the school location for each student.  

3. Medium-Term Mobility Models
   1. Free Parking Eligibility: This model component determines the free parking eligibility status of each worker who works in a parking-constrained area (a zone with daily parking costs).  The choices are fully reimbursed, partially reimbursed, or not reimbursed. Workers who are partially reimbursed draw the percent of daily parking reimbursement from a distribution.
   2. Car Ownership: This model component chooses the number of autos owned by each household.

4. Daily Models

   1. Coordinated Daily Activity Pattern Model: This model chooses the main activity\travel pattern for each household member. The alternatives are Mandatory (at least one work\school tour), Non-mandatory (no mandatory tours but at least one non-mandatory tour) or Stay-at-Home.  The model also predicts the presence or absence of fully-joint tours.
   2. Mandatory Tour Models
      1. Mandatory Tour Frequency Model: This model selects the number (1 or 2) and purpose of mandatory tours for each worker and student assigned a mandatory activity pattern from model 4.1.  
      2. Mandatory Tour Time-of-Day Choice Model:  This model schedules work and school tours into half-hourly time periods.
      3. Mandatory Tour Escort Model: This model determines whether school children are escorted to/from school, and if so, which adult household member escorts the child.  It generates escort tours for non-working adult chauffeurs and inserts a stop on tours for working adult chauffeurs.
      4. Mandatory Tour Mode Choice Model:  This model selects the tour mode for each work, university and school tour. 
	
   3. Joint Tours 
      1. Joint Tour Frequency Model:  This model determines the exact number (1 or 2) of joint tours, the purpose of each joint tour, and the composition (adults, children, mixed) of each joint tour.
      2. Joint Tour Person Participation Model:  This model determines whether each household member participates in each joint tour.
      3. Joint Tour Destination Choice Model: This model selects the primary destination zone for each joint tour.
      4. Joint Tour Time-of-Day Choice Model:  This model selects the outbound and return time period for each joint tour.
      5. Joint Tour Mode Choice Model:  This model selects the tour mode for each joint tour. 
   4. Individual Non-Mandatory Tours 
      1. Individual Non-mandatory Tour Frequency:  This model predicts the number (0-3+) and purpose of non-mandatory tours for each individual with either a mandatory or non-mandatory daily activity pattern.
      2. Individual Non-Mandatory Tour Destination Choice Model: This model selects the primary destination zone for each individual non-mandatory tour.
      3. Individual Non-Mandatory Tour Time-of-Day Choice Model:  This model selects the outbound and return time period for each individual non-mandatory tour.
      4. Individual Non-Mandatory Tour Mode Choice Model:  This model selects the tour mode for each individual non-mandatory tour.
   5. At-Work Sub-Tour Models
      1. At-Work Sub-Tour Frequency Model:  This model selects the number (0-2) and purpose of at-work sub-tours (tours that begin and end at the workplace) for each work tour generated in model 4.2.1.
      2. At-Work Sub-Tour Time-of-Day Choice Model:  This model selects the outbound and return time period for each at-work sub-tour.
      3. At-Work Sub-Tour Mode Choice Model:  This model selects the tour mode for each at-work sub-tour. 
      4. At-Work Sub-Tour Destination Choice Model: This model selects the primary destination zone for each at-work sub-tour. The primary destination is the ‘main’ destination of the tour.
5. Tour level:
 
   1. Stop Frequency Model:  Predicts number of outbound (0-4) and inbound (0-4) stops on each tour
   2. Stop Purpose Model: Predicts purpose of each intermediate stop on tour.  Intermediate stops are stops that are made on the tour between the tour origin (home or work) and the tour primary destination.
   3. Stop Location Choice Model:  Predicts zone for each secondary stop on tour
   4. Stop Departure Time Choice Model:  Predicts half-hour departure time period for each intermediate stop
6. Trip level:
   1. Trip Mode Choice Model:  Predicts mode of each trip on each tour
   2. Trip assignment:  Assignment of trips to network (VISUM)
7. Emissions Calculator (not implemented):
   1. VMT Allocation Model:  Predicts vehicle-miles of travel on each household vehicle 
 
As shown in [OR-RAMP Travel Demand Model Software Components](#or-ramp-travel-demand-model-software-components), the CT-RAMP software for the microsimulation components of the model relies on the Common Modeling Framework (CMF), a collection of Java libraries specifically designed for the implementation of disaggregate travel demand models. The OR-RAMP ABM utilizes the CT-RAMP Java package, which contains model logic, choice model structure, and model flow, while utility equations and model inputs and outputs specific to OR-RAMP are contained in Utility Expression Calculator (UEC) [files](https://github.com/RSGInc/SOABM/tree/master/template/uec). These Excel-based files open up the models so the model parameters (in particular, all coefficients of choice utilities for each variable), input filenames with all population, employment, land-use, and level-of-service data, etc. can be easily accessed which helps prevent errors and makes the model equations more accessible. The CT-RAMP package is in the ABM setup.

### OR-RAMP Travel Demand Model Software Components
![](wiki_images/figure7.jpg)

[OR-RAMP Properties File](Inputs#or-ramp-properties-file) presents the properties in the OR-RAMP properties file.  The following are the key inputs to model:
* [MAZ data](Outputs#network-and-zone-data) – inputs/maz_data_export.csv
* [Population synthesizer households](Inputs#popsyn-households) – inputs/households.csv
* [Population synthesizer persons](Inputs#popsyn-persons) – inputs/persons_sorted_uni.csv
* [TAZ skims by mode and period](Outputs#taz-skim-matrices---taz_skim_dseg-_todomx) – outputs/skims/taz_skim_[MODE]_[TOD].omx
* [TAP skims by period and set ID](Outputs#tap-skim-matrices---tap_skim_tod-_setsetidomx) – outputs/skims/tap_skim_[TOD]_set[SETID].omx
* [MAZ to MAZ distance by non-motorized mode](Outputs#maz-to-maz-distances-bike-and-walk---maz2maz_bikewalkcsv) – outputs/skims/maz2maz_[walk|bike].csv
* [TAP to MAZ distance by non-motorized mode](Outputs#tap-to-maz-distances-bike-and-walk---tap2maz_bikewalkcsv) – outputs/skims/tap2maz_[walk|bike].csv
* [Drive TAZ to TAP impedances for transit auto access/egress](Outputs#taz-to-near-taps-impedances-for-drive-transit---drive_taz_tapcsv) – outputs/skims/drive_taz_tap.csv
* [Model parameters/coefficients](Inputs#uec-files-1) – uec/*.*

The key outputs of OR-RAMP are:
* [Individual tour file (one record per individual tour)](Outputs#individual-tours-file---indivtourdata_iterationcsv) - outputs/other/indivTourData_[iteration].csv
* [Individual trip file (one record per individual trip)](Outputs#individual-trips-file---indivtripdata_iterationcsv) - outputs/other/indivTripData_[iteration].csv
* [Joint tour file  (one record per joint tour, including all participants)](Outputs#joint-tours-file---jointtourdata_iterationcsv)- outputs/other/jointTourData_[iteration].csv
* [Joint trip file (one record per joint trip, including all participants)](Outputs#joint-trips-file---jointtripdata_iterationcsv)- outputs/other/jointTripData_[iteration].csv

[Go to Top](Model-Steps#model-flow)

## Step 7 – Build Trip Demand Matrices
 
After running the microsimulation person travel models, the trips output need to be aggregated to demand matrices for assignment in VISUM. This is done with the build_trip_matrices entry point in the SOABM.py Python script. The procedure has two steps:
1. build CT-RAMP TAZ and TAP matrices
2. load the CT-RAMP matrices + the CVM and external matrices into VISUM

The following trip matrices by mode and time period are created from the CT-RAMP trips:

* outputs\trips\ctrampTazTrips.omx
  * SOV_[TOD]
  * SOVToll_[TOD]
  * HOV2_[TOD]
  * HOV2Toll_[TOD]
  * HOV3_[TOD]
  * HOV3Toll_[TOD]
* outputs\trips\ctrampTapTrips.omx
  * Set1_[TOD]
  * Set2_[TOD]
  * Set3_[TOD]

The person trips are converted to vehicle trips using an assumed occupancy of 2 for HOV2 and 3.33 for HOV3+. If a trip selected a different parking zone from its destination zone (in the constrained parking areas only), then trip destination is changed to the parking destination in the trip matrix. For escort trips, any case where the driver person number is equal to the escort person number, the trip is converted to one vehicle trip with an occupancy equal to the occupancy for the mode. For park and ride and kiss and ride trips, an auto trip from the MAZ to the TAP is added into the auto trip matrices as well (SOV for park and ride and HOV2 for kiss and ride).  The matrices are scaled by the household sample rate at this point in the model to ensure the number of trips is consistent with the link capacities when calculating congested travel times. For example, if a 50% sample of households is run, then each trip generated by CT-RAMP is multiplied by 2.  
When loading the matrices into VISUM for assignment, the demand matrices are aggregated as follows:

* SOV (matrix 100) = cvm_car + ext_hbw + ext_nhbnw + ext_hbo + ext_hbcoll + ext_hbr + ext_hbs + ext_hbsch + ext_nhbw + ct_sov
* HOV2hov2 (matrix 101) = ct_hov2
* HOV3 (matrix 102) = ct_hov3
* Truck (matrix 103) = cvm_su + cvm_mu + ext_truck
* SOVToll (matrix 104) = ct_sovtoll
* HOV2Toll (matrix 105) = ct_hov2toll
* HOV3Toll (matrix 106) = ct_hov3toll
* Transit (matrix 107) = ct_transit #each transit set is in a different version file
where,
  * ct = CT-RAMP
  * cvm = commercial vehicle model
  * ext = external model

[Go to Top](Model-Steps#model-flow)

## Step 8 – Create Skims and Assignments Using Congested Speeds

The next step in the model is to assign the trip demand matrices to the network and to re-generate the TAZ and TAP skims as a function of congestion. The resident, commercial, and external trips generated in previous step are already in VISUM at this point, so this step essentially loads the previously created VISUM skimming version files and run different skimming and assignment procedures that use congested travel times instead of travel times calculated from TomTom speeds.  The MAZ level network impedances remained unchanged because they are a function of shortest path network distances.  This step is split into two entry points in the SOABM.py Python script: _taz_skim_ and _tap_skim_.

### TAZ Skims

The TAZ skims are created by calling the taz_skim entry point in the SOABM.py Python script. The taz_skim call of the script does the following by time-of-day:

7) Starts VISUM via the Python win32 COM server
8) Loads the outputs/networks/taz_skim_[TOD]_speed.ver version file created earlier
9) Loads and run the TAZ skimming procedures stored in config/visum/taz_skim_[TOD].par.  The procedures do the following:
   1. Set time-of-day link number of lanes based on the generic number of lanes
   2. Set time-of-day link capacity based on number of lanes (LANES_[TOD], capacity per lane (LANECAP), and time-of-day (NETWORK\TOD_FACTOR_[TOD])
   3. Set link speed using FFSPEED set earlier as V0PrT
   4. Runs equilibrium assignment with a relative gap of 10-4, 100 iterations, and warm starting
   5. Calculates and output skims in OMX format, as defined in [TAZ Skims Matrices](Outputs#taz-skim-matrices---taz_skim_dseg-_todomx).  
   6. The settings are the same as the previous skimming procedures
10) Save the version file, which includes the skims and assignment paths, to outputs\networks\taz_skim_[TOD] _speed.ver
11) Creates the same TAZ to TAP drive access time information file as before
12) Closes VISUM

### TAP SKIMS
The TAP skims are created by calling the tap_skim entry point in the SOABM.py Python script.  The tap_skim call of the script does the following by time-of-day and skim set:

10) Starts VISUM via the Python win32 COM server
11) Loads the outputs/networks/taz-skim-[TOD]-speed.ver version file and writes the link speeds to a CSV file for updating the transit run times - outputs/networks/taz-skim-[TOD]-speed-linkspeeds.csv. The link speed used in the VCur_PrTSys(HOV3Toll) attribute (see [TAZ Assignment Speeds](Outputs#taz-assignment-speeds-for-transit-assignment---taz-skim-tod-_speed-linkspeedscsv)).
12) Loads the outputs/networks/tap_skim_initial_speed_set[SETID].ver version file created earlier and loads the link speeds written out earlier into the link V0PrT attribute in order to set the transit runtimes as a function of the highway congested link times.
13) Loads and runs the config/visum/tap_skim_[TOD].par procedure file to calculate the transit run and dwell times and skims using the same function as before.  This time it assigns trips as opposed to using a very small number of trips for one OD pair.
14) Writes the skims to OMX files using the [config/visum/tap_skim_[TOD]_set[SETID].par file](https://github.com/RSGInc/SOABM/tree/master/template/config/visum). The skims are defined in [Tap Skim Matrices](Outputs#tap-skim-matrices---tap_skim_tod-_setsetidomx).
15) Save the version file, which includes the skims, to outputs/networks/tap_skim_[TOD]_speed_set[SETID].ver
16) Revises skims across skim sets that have duplicate levels-of-service like before.
17) Closes VISUM

## Step 9 – Check for Completion
 
The final step is to check for model completion.  If the max number of overall model iterations (loops) has not been completed, then the model returns to the start of the feedback loop, runs CT-RAMP with the new set of skim matrices and then runs assignment and skimming as well.  Once the max number of iterations has been completed, then model run is finished.

[Go to Top](Model-Steps#model-flow)