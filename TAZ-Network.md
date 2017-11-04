### TAZ NETWORK
The first network created is the TAZ network, which is used for auto skims.  This network is created using the taz_initial entry point in the SOABM.py Python script.  The taz_initial call of the script does the following:
1)	Starts VISUM via the Python win32 COM server
2)	Loads the inputs/SOABM.ver master version file
3)	Codes TAZs connectors (which is currently turned off).  Coding TAZ connectors starts by finding all candidate nodes, which are network nodes that serve arterial and collector link facility types (see Table 4.1).  Next, the procedure creates a TAZ connector for up to the four closest candidate nodes and calculates the travel time at 25 mph.  The final step is to go back through the set of connectors generated and remove any that are too close to one another.  Connectors are deemed too close if their network nodes are within 500 feet of one another.  This procedure generated a reasonable set of TAZ connectors that ODOT further edited.
4)	Save the version file for TAZ skimming to outputs\taz_skim_initial.ver
5)	Closes VISUM
