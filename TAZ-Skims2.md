## TAZ SKIMS

The TAZ skims are created by calling the _taz_skim_ entry point in the SOABM.py Python script.  The taz_skim call of the script does the following by time-of-day:

7) Starts VISUM via the Python win32 COM server
8) Loads the outputs/taz_skim_<TOD>_speed.ver version file created earlier
9) Loads and run the TAZ skimming procedures stored in config/visum/taz_skim_<TOD>.par.  The procedures do the following:
  9) a. Set time-of-day link number of lanes based on the generic number of lanes
  9) b. Set time-of-day link capacity based on number of lanes (LANES_<TOD>, capacity per lane (LANECAP), and time-of-day (NETWORK\TOD_FACTOR_<TOD>)
  * c. Set link speed using SPEED user-defined attribute (i.e. free flow speed)
  * d. Runs equilibrium assignment with a relative gap of 10-4, 100 iterations, and warm starting
  * e. Calculates and output skims in OMX format, as defined in Table 5.15.  
  * f. The settings are the same as the previous skimming procedures
10) Save the version file, which includes the skims and assignment paths, to outputs\taz_skim_<TOD> _speed.ver
11) Creates the same TAZ to TAP drive access time information file as before
12) Closes VISUM
