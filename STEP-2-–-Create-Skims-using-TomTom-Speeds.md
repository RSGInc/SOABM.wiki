## STEP 2 – Create Skims Using TOMTOM Speeds

The next step in the model is to create skims using the TomTom link speed data.  As shown in [Figure](# tomtom-data-integration) below, the VISUM master version file includes TomTom link speeds by time-of-day (TOD).

### TOMTOM Data Integration
![](wiki_images/figure4.jpg)

### TAZ SKIMS

The first set of skims created are the TAZ (auto) skims. The TAZ skims are created by calling the taz_skim_speed entry point in the SOABM.py Python script. The taz_skim_speed call of the script does the following by time-of-day:

1) Starts VISUM via the Python win32 COM server
2) Loads the outputs/networks/taz_skim_initial.ver version file
3) Loads and run the TAZ skimming procedures stored in config/visum/taz_skim_<TOD>_speed.par.  The procedures do the following:

   1. Set time-of-day link number of lanes based on the generic number of lanes
   2. Set time-of-day link capacity based on number of lanes (LANES_<TOD>, capacity per lane (LANECAP), and time-of-day (NETWORK\TOD_FACTOR_<TOD>)
   3. Saves V0PrT to FFSPEED so it can be used in subsequent iterations of skimming.
   4. Set the time-of-day link speed <TOD>_SPEED using the linkSpeeds.csv input file, which looks up a time-of-day speed based on link PLANNO (facility type), SPEED (free flow speed), and TOD (time-of-day).
   5. Calculates and output skims in OMX format, as defined in [Table]() 5.15.  
   6. The procedures define the link generalized cost by demand segment and volume-delay functions under Calculate + Procedures + General Procedure Settings + PrT Settings + Impedance & Volume-delay functions as:
GenCost = 1 * Tcur_PrTSys(<DSEG>) + (3600/<VOT>) * Toll_PrTSys(<DSEG>)
VOT = Value-of-time, currently $25/hour; The value is coded as 144 since 3600/25 = 144.
VDF = BPR(0.2, 10); connectors have fixed travel times

4) Save the version file, which includes the skims, to outputs\networks\taz_skim_<TOD> _speed.ver
5) Creates the TAZ to TAP drive access time information for drive transit impedance.  The procedure gets the SOV time, distance, and toll skims, as well as the list of TAPs with CANPNR=1 (true).  It then assigns each TAP centroid to the nearest TAZ centroid.  This information is written to the outputs/skims/tap_data.csv file required by CT-RAMP.  The final step is to loop through all TAZs and TAPs with CANPNR=1 and write data for the interchanges that are within the max distance.  The procedure has a different max distance by transit sub-mode, which is currently set to 4 miles for local bus.  The results are written to outputs/skims/drive_taz_tap.csv.  See [Table]() 5.3 and [Table]() 5.14 for more information on the output files.
6) Closes VISUM

### MAZ SKIMS

The second set of “skims” created are the MAZ (non-motorized) skims. The MAZ skims are created by calling the maz_skim entry point in the SOABM.py Python script.  The maz_skim call of the script does the following for bike and then for walk:

1) Starts VISUM via the Python win32 COM server
2) Loads the outputs/networks/maz_skim_initial.ver version file
3) Creates the MAZ to TAP output files – outputs/skims/tap2maz_<walk|bike>.csv (see [Table]() 5.13).  The procedure loops by TAP node and runs the VISUM Isochrone procedure to code the travel distance from the TAP node to all network elements (including MAZ centroids).  The setting by mode are:

   1. Walk - 3 mph and 2 miles max
   2. Bike – 10 mph and 5 miles max 

4) Loads and run the MAZ to MAZ skimming procedures stored in config/visum/maz_skim_<walk|bike>.par. The output distance skim is stored in the version file.  The walk network is all links with walk in the TSysSet.  The bike network is all links with bike in the TSysSet.
5) Creates the nearby MAZ file by looping through cells in the MAZ to MAZ skim matrix and writing to the output CSV file all OD pairs less than the maximum distances.  The output file is outputs/skims/maz2maz_<walk|bike>.csv (as defined in [Table]() 5.12).
6) Save the version file, which includes the swalkkims, to outputs\networks\maz_skim_<walk|bike>.ver
7) Closes VISUM

### TAP SKIMS

The third set of skims created are the TAP (transit stop-to-stop) skims. The TAP skims are created by calling the tap_skim_speed entry point in the SOABM.py Python script.  The tap_skim_speed call of the script does the following by time-of-day and skim set:

1) Starts VISUM via the Python win32 COM server
2) Loads the outputs/networks/taz_skim_<TOD>_speed.ver version file and writes the link speeds to a CSV file for updating the transit run times - outputs/networks/taz_skim_<TOD>_speed_linkspeeds.csv.  The link speed used in the VCur_PrTSys(HOV3Toll) attribute (see [Table]() 5.2).
3) Loads the outputs/networks//tap_skim_initial.ver version file and loads the link speeds written out earlier into the link V0PrT attribute in order to set the transit runtimes as a function of the highway congested link times.  
4) Loads and runs the config/visum/tap_skim_speed_<TOD>.par procedure file to calculate the transit run and dwell times and skims.  The transit run and dwell time functions, plus the path-finding settings are below:

   1. Link runtime for freeways = tCur / 0.9 
   2. Link runtime for other facilities = tCur / 0.75
   3. Node dwell time = 120 seconds per mile traveled
   4. Path finding choice using ‘optimal strategies’
   5. Path finding weights for set 1 = IVT=1, WLK=2, OWT=2, TWT=2, NTR=10min
   6. Path finding weights for set 2 = IVT=1, WLK=2, OWT=2, TWT=2, NTR=20min
   7. Path finding weights for set 3 = IVT=1, WLK=2, OWT=2, TWT=2, NTR=20min (same as set2 for now)
   8. Headway attribute = LineRoute\<TOD>_HEADWAY (seconds)
   9. Transit walk links are permitted and max walk time is set to 30 minutes 
   10. Uses 0.0001 for one OD pair in order to trick VISUM to run assignment and skimming

5) Writes the skims to OMX files using the config/visum/tap_skim_<TOD>_set<SETID>.par file. The skims are defined in [Table]() 5.11.
6) Save the version file, which includes the skims, to outputs/networks/tap_skim_<TOD>_speed_set<SETID>.ver
7) Updates the fare matrix created in the skimming procedure (which is 0) with the custom fare matrix created earlier – outputs\skims\fare.omx
8) Revises skims across skim sets with duplicate levels-of-service in order to avoid CT-RAMP seeing duplicate service.  This is done by setting all skims to 0 if the total time in an OD pair (IVT+OWT+TWT+WKT) is the same across skim sets.  This is done only in the OMX files and not in the skims in the VISUM version files.
9) Closes VISUM
