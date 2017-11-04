## MAZ NETWORK
The third network created is the MAZ network, which is used to calculate non-motorized times and distances, including access and egress walking times between MAZs and boarding\alighting TAPs, and walk\bike times between close MAZs.  This network is created using the maz_initial entry point in the SOABM.py Python script.  The maz_initial call of the script does the following:
1) Starts VISUM via the Python win32 COM server
2) Loads the inputs/SOABM.ver master version file
3) Assigns VISUM stops areas (TAPs) to transit access nodes so trips can get from TAPs to the network.  These are essentially transit access connectors.  The procedure gets all candidate network nodes (all links except for freeways and ramps) and then assigns each stop area to the closest candidate node.  This is required for creating the MAZ to TAP walk access distance files.  
4) Switches the VISUM Zone objects from TAZs to MAZs.  The initial SOABM version file has Zones coded as TAZs and Mainzones coded as MAZs.  In order to generate MAZ to MAZ/TAP distances, the procedure deletes the TAZ zones and creates MAZ zones.  Each mainzone X and Y is used to create a new zone X and Y centroid.  Then up to four zone connectors are created to the closest candidate nodes.  Candidate nodes are only local and collector facility type links.  Finally, all mainzone user-defined attributes are copied over to the zone attributes, including the zone polygons as well-known-text  (WKT).  
5) Calculates CT-RAMP MAZ density measures as zone attributes.  The attributes are: 
   1. DUDEN – total MAZ households / total MAZ acres within a ½ mile of each MAZ centroid
   1. EMPDEN – total MAZ employment / total MAZ acres within a ½ mile of each MAZ centroid
   1. TOTINT – total intersections within a ½ mile of each MAZ centroid
   1. POPDEN – total MAZ population / total MAZ acres within a ½ mile of each MAZ centroid
   1. RETDEN – total MAZ retail employment / total MAZ acres within a ½ mile of each MAZ centroid
6) Save the version file for MAZ skimming to outputs\maz_skim_initial.ver
7) Creates the CT-RAMP sub-model destination alternative files in the output folder.   
   1. ParkLocationAlts.csv – Alt, MAZ, ParkArea type (see Table 5.5)
   1. DestinationChoiceAlternatives.csv -  Alt, MAZ, TAZ (see Table 5.6)
   1. SoaTazDistAlternatives.csv – Alt, TAZ (see Table 5.7)
   1. ParkLocationSampleAlts.csv – Alt, MAZ (see Table 5.8)
8) Writes the MAZ land use data output file to inputs\maz_data_export.csv.  This is the key land use input file to CT-RAMP and contains the fields in Table 5.1.
9) Closes VISUM
