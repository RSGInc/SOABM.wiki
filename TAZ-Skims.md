### TAZ SKIMS

The first set of skims created are the TAZ (auto) skims.   The TAZ skims are created by calling the taz_skim_speed entry point in the SOABM.py Python script.  The taz_skim_speed call of the script does the following by time-of-day:
1) Starts VISUM via the Python win32 COM server
2) Loads the outputs/taz_skim_initial.ver version file
3) Loads and run the TAZ skimming procedures stored in config/visum/taz_skim_<TOD>_speed.par.  The procedures do the following:
   1. Set time-of-day link number of lanes based on the generic number of lanes
   1. Set time-of-day link capacity based on number of lanes (LANES_<TOD>, capacity per lane (LANECAP), and time-of-day (NETWORK\TOD_FACTOR_<TOD>)
   1. Set time-of-day link speed using <TOD>_SPEED
   1. Calculates and output skims in OMX format, as defined in Table 5.15.  
   1. The procedures define the link generalized cost by demand segment and volume-delay functions as follows:
      * GenCost = 1 * Tcur_PrTSys(<DSEG>) + (3600/<VOT>) * Toll_PrTSys(<DSEG>)
      * VOT = Value-of-time, currently set to $25/hour
      * VDF = BPR(0.2, 10); connectors have fixed travel times
4) Save the version file, which includes the skims, to outputs\taz_skim_<TOD> _speed.ver
5) Creates the TAZ to TAP drive access time information for drive transit impedance.  The procedure gets the SOV time, distance, and toll skims, as well as the list of TAPs with CANPNR=1 (true).  It then assigns each TAP centroid to the nearest TAZ centroid.  CT-RAMP requires a TAP input file (outputs/tap_data.csv), which it then writes out.  The final step is to loop through all TAZs and TAPs with CANPNR=1 and write data for the interchanges that are within the max distance.  The procedure has a different max distance by transit sub-mode, which is currently set to 4 miles for local bus.  The results are written to outputs/drive_taz_tap.csv.  See Table 5.3 and Table 5.14 for more information on the output files.
6) Closes VISUM
