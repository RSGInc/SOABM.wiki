## TAP NETWORK
The second network created is the TAP network, which is used for transit skims from boarding TAP through any potential transfer TAPs, to alighting TAP.  This network is created using the tap_initial entry point in the SOABM.py Python script.  The tap_initial call of the script does the following:
1)	Starts VISUM via the Python win32 COM server
2)	Loads the inputs/SOABM.ver master version file
3)	Assigns VISUM stops areas (TAPs) to transit access nodes so trips can get from TAPs to the network.  These are essentially transit access connectors.  The procedure gets all candidate network nodes (all links except for freeways and ramps) and then assigns each stop area to the closest candidate node.  
4)	Switches the VISUM Zone objects from TAZs to TAPs.  The initial SOABM version file has Zones coded as TAZs and transit stop areas coded as TAPs.  In order to generate TAP to TAP skims, the procedure deletes the TAZ zones and creates TAP zones.  Each stop area X and Y is used to create a new zone X and Y centroid.  Then a zone connector is created to the previously defined transit access node.  The travel time is calculated at 3mph.  
5)	Save the version file for TAP skimming to outputs\tap_skim_initial.ver
6)	Creates the TAP lines file – outputs\tapLines.csv.  The TAP lines file (Table 5.4) contains a list of the line routes served at each TAP (stop area).  This file is used by CT-RAMP to trim the available set of boarding and alighting stops to consider when doing transit virtual path building.  Only stops that are further away and serve new lines are considered when building paths. 
7)	Creates the fare matrix – outputs\fare.omx.  Fares are modeled as TAP to TAP OD and assigned using the nearest fare district centroid.  The fare district centroids were placed so all Grants Pass OD pairs were assigned the Grants Pass fare, while all Rogue Valley OD pairs were assigned the Rogue Valley fare.  The fare district centroids are below:
   1. Grants Pass, 100 cents, x=548578, y=263859
   1. Rogue Valley, 200 cents, x=670480, y=226394
8)	Closes VISUM
