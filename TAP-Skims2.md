## TAP SKIMS

The TAP skims are created by calling the tap_skim entry point in the SOABM.py Python script.  The tap_skim call of the script does the following by time-of-day and skim set:

10) Starts VISUM via the Python win32 COM server

11) Loads the outputs/taz_skim _[TOD] _ speed.ver version file and writes the link speeds to a CSV file for updating the transit run times - outputs/taz_skim _[TOD] _ speed_linkspeeds.csv.  The link speed used in the VCur_PrTSys(HOV3Toll) attribute (see Table 5.2).
12) Loads the outputs/tap_skim_initial_speed_set[SETID].ver version file created earlier and loads the link speeds written out earlier into the link V0PrT attribute in order to set the transit runtimes as a function of the highway congested link times.
13) Loads and runs the config/visum/tap_skim_[TOD].par procedure file to calculate the transit run and dwell times and skims using the same function as before.  This time it assigns trips as opposed to using a very small number of trips for one OD pair.
14) Writes the skims to OMX files using the config/visum/tap_skim_[TOD]_set[SETID].par file.  The skims are defined in Table 5.11.
15) Save the version file, which includes the skims, to outputs/tap_skim_[TOD]_speed_set[SETID].ver
16) Revises skims across skim sets that have duplicate levels-of-service like before.
17) Closes VISUM
