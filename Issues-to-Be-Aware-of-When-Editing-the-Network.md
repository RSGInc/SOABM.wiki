12.1  |	ISSUES TO BE AWARE OF WHEN EDITING THE NETWORK
Unlike a traditional trip-based model, which has one zone system, the SOABM has three zone systems.  Since VISUM’s network data model only supports one zone system for skimming and assignment, the VISUM Zones need to be changed on-the-fly from TAZs to MAZs or TAPs.  This means that each version file created during the model run may have a different set of zones and connectors depending on the purpose.  Thus, it is important to always start with the input master version file when making editing since it contains all three zone systems.  The VISUM Zones are TAZs, the VISUM MainZones are MAZs, and the VISUM StopAreas are TAPs.
After editing the auto or non-motorized network, it is a good idea to check network connectivity.  To do so, run the following steps:
1. Go to Calculate + Network Check
2. Unclick all the procedure except for Check network consistency between “All zones” for each transport system edited
3. Run the procedure
4. Click the ! to review the errors (i.e. OD pairs that are not connected)
5. Close Calculate + Network Check
6. Go To Graphics + Shortest Path Search (Figure 27)
7. Try to find a shortest path for the transport system edited for an OD pair that is not connected.  Use distance for walk and bike and t0 for auto modes.
8. Work from the origin zone or destination zone toward the other end of the trip to find the unconnected links, turns, or nodes.
9. Repair the connection and repeat until all OD pairs are connected.

![](wiki_images/figure27.jpg)
FIGURE 27 – NETWORK SHORTEST PATH SEARCH CHECK

Transit line run and dwell times are set using congested link travel times.  In cases where auto assignment is not possible, line route travel time based on auto assignment time is also not possible.  In this case, such as transit lines with dedicated right-of-way (i.e. links), run and dwell time must be set manually for the line route.  To check, or set, the transit route run and dwell times, do the following:

1. Set Lines as the active network objects
2. Switch the dialog to Line Routes and double click the line route of interest
3. Switch to the Items and time profiles tab as shown in Figure 28 below.  
4. Make sure the Board, Alight, Stop time, and Run time values are as expected.  It is important to do this after the Set Run and Dwell Times procedure is run by the TAP skimming and assignment procedures since it updates these values.  

![](wiki_images/figure28.jpg)
FIGURE 28 – NETWORK SHORTEST PATH SEARCH CHECK

When editing bike and walk paths, it is important to add nodes at various points along the paths in order to eventually get the MAZ connectors that are likely desired.  MAZ connectors are built on-the-fly (as described earlier) to available nearby nodes, and if bike or walk paths are not broken-up into a series of links, then there are few nodes for the destination connector node.  
