## MAZ SKIMS

The second set of “skims” created are the MAZ (non-motorized) skims.   The MAZ skims are created by calling the maz_skim entry point in the SOABM.py Python script.  The maz_skim call of the script does the following for bike and then for walk:
1) Starts VISUM via the Python win32 COM server
2) Loads the outputs/maz_skim_initial.ver version file
3) Creates the MAZ to TAP output files – outputs/tap2maz_<walk|bike>.csv (see Table 5.13).  The procedure loops by TAP node and runs the VISUM Isochrone procedure to code the travel distance from the TAP node to all network elements (including MAZ centroids).  The setting by mode are:
   1. Walk - 4 mph and 2 miles max
   1. Bike – 10 mph and 5 miles max 
4) Loads and run the MAZ to MAZ skimming procedures stored in config/visum/maz_skim_<walk|bike>.par. The output distance skim is stored in the version file.  The walk network is all links with walk in the TSysSet.  The bike network is all links with bike in the TSysSet.
5) Creates the nearby MAZ file by looping through cells in the MAZ to MAZ skim matrix and writing to the output CSV file all OD pairs less than the maximum distances.  The output file is outputs/maz2maz_<walk|bike>.csv (as defined in ).
6) Save the version file, which includes the skims, to outputs\maz_skim_<walk|bike>.ver
7) Closes VISUM
