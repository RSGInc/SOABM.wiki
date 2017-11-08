## Model Flow

The SOABM is run via the RunModel.bat DOS batch file.  The model system has been developed as a ‘turnkey’ system; the user has only to code the model inputs and run the model through the batch file. It will run all model components, iterate the system, and write all outputs. The batch file performs the following sequential steps:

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

## STEP 0 – Set Properties and Empty Outputs Folder

Before running any modeling procedures, software paths and scenario properties are set for the model run. These settings are automatically determined in the latest version of the script and are logged to the console.  This allows a model setup (i.e. scenario) to be easily copied from one scenario to another, and from one machine to another.  The outputs folder and the subfolders are emptied to ensure model steps do not run with old input files.

## STEP 1 – Build Networks for Skimming
 
The first step in the model process is to build the TAZ, TAP, and MAZ networks for skimming based on the input master VISUM version – SOABM.ver.

### TAZ Network

The first network created is the TAZ network, which is used for auto skims.  This network is created using the taz_initial entry point in the SOABM.py Python script.  The taz_initial call of the script does the following:
1) Starts VISUM via the Python win32 COM server
2) Loads the inputs/SOABM.ver master version file
3) Codes TAZs connectors.  Coding TAZ connectors starts by finding all candidate nodes, which are network nodes that serve arterial and collector link facility types (see Table 4.1).  Next, the procedure creates a TAZ connector for up to the four closest candidate nodes and calculates the travel time at 25 mph.  The final step is to go back through the set of connectors generated and remove any that are too close to one another.  Connectors are deemed too close if their network nodes are within 500 feet of one another.  This procedure generated a reasonable set of TAZ connectors that ODOT further edited.  As a result of the manual revisions to the connectors, the codeTAZConnectors() function that implements this step is currently commented out in the script.
4) Save the version file for TAZ skimming to outputs\networks\taz_skim_initial.ver
5) Closes VISUM

### TAP Network

The second network created is the TAP network, which is used for transit skims from boarding TAP through any potential transfer TAPs, to alighting TAP.  This network is created using the _tap_initial_ entry point in the SOABM.py Python script.  The tap_initial call of the script does the following:

1) Starts VISUM via the Python win32 COM server
2) Loads the inputs/SOABM.ver master version file
3) Assigns VISUM stops areas (TAPs) to transit access nodes so trips can get from TAPs to the network.  The results are essentially transit access connectors.  The procedure selects all candidate network nodes (all links except for freeways and ramps) and then assigns each stop area to the closest candidate node by setting the StopArea’s NodeNo attribute.  
4) Switches the VISUM Zone objects from TAZs to TAPs.  The initial SOABM version file has Zones coded as TAZs and transit stop areas coded as TAPs.  In order to generate TAP to TAP skims, the procedure deletes the TAZ zones and creates TAP zones. Each stop area X and Y is used to create a new zone X and Y centroid.  Then a zone connector is created to the previously defined transit access node.  The travel time is calculated at 3mph.  
5) Save the version file for TAP skimming to outputs\networks\tap_skim_initial.ver
6) Creates the TAP lines file – outputs\skims\tapLines.csv.  The TAP lines file (Table 5.4) contains a list of the line routes served at each TAP (stop area).  This file is used by CT-RAMP to trim the available set of boarding and alighting stops to consider when doing transit virtual path building.  Only stops that are further away and serve new lines are considered when building walk-transit paths. 
7) Creates the fare matrix – outputs\skims\fare.omx.  Fares are modeled as TAP to TAP OD and assigned using the StopArea FAREZONE attribute and the input fares.csv file.  Each StopArea is coded as either Grants Pass or Rogue Valley.  The fares.csv file includes fares by OD in the form of FROMFAREZONE, TOFAREZONE, and FARE.  
8) Closes VISUM

### MAZ Network

The third network created is the MAZ network, which is used to calculate non-motorized times and distances, including access and egress walking times between MAZs and boarding\alighting TAPs, and walk\bike times between close MAZs.  Drive times to TAPs are calculated after TAZ skims are created in the next model step.  This network is created using the maz_initial entry point in the SOABM.py Python script.  The maz_initial call of the script does the following:

1) Starts VISUM via the Python win32 COM server
2) Loads the inputs/SOABM.ver master version file
3) Assigns VISUM stops areas (TAPs) to transit access nodes so trips can get from TAPs to the network.  The results are essentially transit access connectors.  The procedure selects all candidate network nodes (all links except for freeways and ramps) and then assigns each stop area to the closest candidate node by setting the StopArea’s NodeNo attribute.  This is required for creating the MAZ to TAP walk access distance files.  
4) Switches the VISUM Zone objects from TAZs to MAZs.  The initial SOABM version file has Zones coded as TAZs and Mainzones coded as MAZs.  In order to generate MAZ to MAZ/TAP distances, the procedure deletes the TAZ zones and creates MAZ zones.  Each mainzone X and Y is used to create a new zone X and Y centroid.  Then up to four zone connectors are created to the closest candidate nodes.  Candidate nodes are only local and collector facility type links.  Finally, all mainzone user-defined attributes are copied over to the zone attributes, including the zone polygons as well-known-text  ([WKT](https://en.wikipedia.org/wiki/Well-known_text)).  
5) Calculates CT-RAMP MAZ density measures as zone attributes.  The attributes are: 

   1. DUDEN – total MAZ households / total MAZ acres within a ½ mile of each MAZ centroid
   2. EMPDEN – total MAZ employment / total MAZ acres within a ½ mile of each MAZ centroid
   3. TOTINT – total intersections within a ½ mile of each MAZ centroid
   4. POPDEN – total MAZ population / total MAZ acres within a ½ mile of each MAZ centroid
   5. RETDEN – total MAZ retail employment / total MAZ acres within a ½ mile of each MAZ centroid

6) Sets the SEQMAZ attribute as 1 to the number of MAZs since this is required for CT-RAMP
7) Save the version file for MAZ skimming to outputs\networks\maz_skim_initial.ver
8) Creates the CT-RAMP sub-model destination alternative files in the output folder.   

   1. ParkLocationAlts.csv – Alt, MAZ, ParkArea type (see [Table]() 5.5)
   2. DestinationChoiceAlternatives.csv -  Alt, MAZ, TAZ (see [Table]() 5.6)
   3. SoaTazDistAlternatives.csv – Alt, TAZ (see [Table]() 5.7)
   4. ParkLocationSampleAlts.csv – Alt, MAZ (see [Table]() 5.8)

9) Writes the MAZ land use data output file to inputs\maz_data_export.csv.  This is the key land use input file to CT-RAMP and contains the fields in Table 5.1.
10) Closes VISUM

