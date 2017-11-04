## TAP SKIMS

The third set of skims created are the TAP (transit stop-to-stop) skims.   The TAP skims are created by calling the  tap_skim_speed entry point in the SOABM.py Python script.  The tap_skim_speed call of the script does the following by time-of-day and skim set:
1) Starts VISUM via the Python win32 COM server
2) Loads the outputs/taz_skim_<TOD>_speed.ver version file and writes the link speeds to a CSV file for updating the transit run times - outputs/taz_skim_<TOD>_speed_linkspeeds.csv.  The link speed used in the VCur_PrTSys(HOV3Toll) attribute (see Table 5.2).
3) Loads the outputs/tap_skim_initial.ver version file and loads the link speeds written out earlier into the link V0PrT attribute in order to set the transit runtimes as a function of the highway congested link times.  
4) Loads and runs the config/visum/tap_skim_speed_<TOD>.par procedure file to calculate the transit run and dwell times and skims.  The transit run and dwell time functions, plus the path-finding settings are below:
   1. Link runtime for freeways = tCur / 0.9 
   1. Link runtime for other facilities = tCur / 0.75
   1. Node dwell time = 120 seconds per mile traveled
   1. Path finding choice using ‘optimal strategies’
   1. Path finding weights for set 1 = IVT=1, WLK=2, OWT=2, TWT=2, NTR=10min
   1. Path finding weights for set 2 = IVT=1, WLK=2, OWT=2, TWT=2, NTR=20min
   1. Path finding weights for set 3 = IVT=1, WLK=2, OWT=2, TWT=2, NTR=20min (same as set2 for now)
   1. Headway attribute = LineRoute\<TOD>_HEADWAY (seconds)
   1. Transit walk links are permitted and max walk time is set to 30 minutes 
   1. Uses 0.0001 for one OD pair in order to trick VISUM to run assignment and skimming
5) Writes the skims to OMX files using the config/visum/tap_skim_<TOD>_set<SETID>.par file.  The skims are defined in Table 5.11.
6) Save the version file, which includes the skims, to outputs/tap_skim_<TOD>_speed_set<SETID>.ver
7) Updates the fare matrix created in the skimming procedure (which is 0) with the custom fare matrix created earlier – outputs\fare.omx
8) Revises skims across skim sets with duplicate levels-of-service in order to avoid CT-RAMP seeing duplicate service.  This is done by setting all skims to 0 if the total time in an OD pair (IVT+OWT+TWT+WKT) is the same across skim sets.  This is done only in the OMX files and not in the skims in the VISUM version files.
9) Closes VISUM
