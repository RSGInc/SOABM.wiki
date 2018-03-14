## Creating and Running a new Scenario

To create and run a new model scenario (run), do the following:  
1. On initial checkout, expand the dependencies.zip to a folder called dependencies. This includes installs of Java, Python, and R.  Every scenario is contained within its own folder, with a unique name. The folder name is the same as the scenario name. The dependencies folder must be next to the scenario folder since it is referenced in the RunModel.bat via ..\dependencies.
2. If running the population synthesizer, then create a new DB in SQL Server and run the procedure.  It only needs to be run once for each land use scenario.
3. Ensure all required inputs are in the inputs folder.
4. Edit the necessary input files for the scenario:
   1. Network – If there are network revisions for the scenario, edit the SOABM.ver file in VISUM before running the scenario.  
   2. TAZ land use data – If there are population, employment, or other TAZ related revisions, edit the zones or mainzones in the SOABM.ver file before running the scenario. VISUM zones are TAZs and VISUM mainzones are MAZs. TAPs are stops in VISUM.
   3. Model setup – If desired, set the number of feedback iterations and the OR-RAMP household sample rate in the RunModel.bat file.
5. Open a DOS command prompt in the scenario folder via Shift + Right click then Open Command Window Here
6. As shown in [RunModel.bat](Other#runmodelbat), type RunModel.bat in the DOS window to run the model. 
 
### RunModel.bat
![](wiki_images/figure25.jpg)

8. The model runtime depends on the number of machine processors, the household sample rate, and the number of overall model feedback loops. The initial network build and skimming steps take about 1 hour, a 100% run of CT-RAMP takes about 45 minutes, and assignment/skimming takes about 30 minutes. As a result, a 3 feedback loop model run takes about 5 hours (1 hr + 45min + 30 min + 45min + 30 min + 45min + 30min). 

## Model Logging/Trace Results

CT-RAMP writes a series of log files to the logs folder during a model run.  These log files are extremely useful for understanding the model as well as for debugging a model run. The key log files in the logs folder are:

* event.log - the main overall process log file
* event_hh.log - the household data manager 
* event_mtx.log - the matrix data manager
* event-nodeX.log - each remote node if applicable
* There are also model component specific log files such as event-ao.log for the auto ownership model.

In addition to writing log files, CT-RAMP can trace model calculations for a user specified household.  To trace results for household 2949465 for example, set the following in the orramp.properties file:

Debug.Trace.HouseholdIdList = 2949465

This tells CT-RAMP to write out all calculations for every person in household 2949465, including the results of the UEC calculations for each model.  

[Household Trace Results](#household-trace-results) below contains a sample of the household trace results. The first screenshot shows a sample of the trace results for the relevant chooser - person number 1 in the traced household.  As is shown below in the first image, key attributes of the household and person are traced such as:

* hhIncomeInDollars - household income
* hhSize – household size
* hhWorkers - number of workers
* homeTaz - home TAZ
* persAge - person age

As is shown in the second image, which is the auto ownership model trace for household 2949465, the value of the coefficient for each alternative times the value of each expression is logged.  The dimensions of this output are:

* The header contains the household ID traced - HHID_2949465
* The 111 expression rows by five alternatives (0, 1, 2, 3, 4+ autos) correspond with the expressions and alternatives in the auto ownership UEC file
* Each row is an expression and each column is the coefficient times the value for the alternative

### Household Trace Results
![](wiki_images/figure26.jpg)

[Go to Top](Other#creating-and-running-a-new-scenario)

## Network Revisions and Maintenance

This section describes how to code the SOABM network for new scenarios.  An overview of the usage of VISUM network objects in SOABM is presented in Section [Networks and Zones](Outputs#network-and-zone-data). The SOABM version file is using the following VISUM network objects. This section assumes familiarity with highway and transit network modeling in VISUM. For more information on VISUM, refer to VISUM’s HTML Help, which is available via Help + HTML Help.  

### Non-Motorized Network

The non-motorized network is managed in the VISUM network as well. The Bike and Walk transport systems are used for generating bike and walk network impedances. The TransitWalk transport system is used for walk access to transit.  

In order to code a link for walk, set the TSysSet to include Walk. The walk distance and time between MAZs is calculated using link length at the user-defined walk speed.  

In order to code a link for bike, set the TSysSet to include Bike. The bike distance and time between MAZs is calculated using link length at the user-defined bike speed.

Walk access/egress to transit is modeled with the TransitWalk transport system, which is available to the Transit mode when generating skims and assigning trips.  Since skimming and assignment is done from TAP to TAP, the actual walk access/egress transit connectors are quite short. These short connectors are created from each TAP zone centroid, which started as a StopArea centroid, to each StopArea’s network access node.  These connectors are automatically created by the skimming and assignment procedures and the travel time is calculated using the user defined walk speed.  

The transit skimming and assignment procedures are set to force boarding/alighting at connected nodes in order to prevent walking directly to other TAPs.  To allow transferring between stops, the user can open links for TransitWalk.  These links need to be connected to StopArea network access nodes.

### Issues to be Aware of When Editing the Network

Unlike a traditional trip-based model, which has one zone system, the SOABM has three zone systems. Since VISUM’s network data model only supports one zone system for skimming and assignment, the VISUM Zones need to be changed on-the-fly from TAZs to MAZs or TAPs. This means that each version file created during the model run may have a different set of zones and connectors depending on the purpose. Thus, it is important to always start with the input master version file when making editing since it contains all three zone systems. The VISUM Zones are TAZs, the VISUM MainZones are MAZs, and the VISUM StopAreas are TAPs.

After editing the auto or non-motorized network, it is a good idea to check network connectivity. To do so, run the following steps:

1. Go to Calculate + Network Check
2. Unclick all the procedure except for Check network consistency between “All zones” for each transport system edited
3. Run the procedure
4. Click the ! to review the errors (i.e. OD pairs that are not connected)
5. Close Calculate + Network Check
6. Go To Graphics + Shortest Path Search ([Network Shortest Path Search Check](Other#network-shortest-path-search-check))
7. Try to find a shortest path for the transport system edited for an OD pair that is not connected.  Use distance for walk and bike and t0 for auto modes.
8. Work from the origin zone or destination zone toward the other end of the trip to find the unconnected links, turns, or nodes.
9. Repair the connection and repeat until all OD pairs are connected.

### Network Shortest Path Search Check
![](wiki_images/figure27.jpg)

Transit line run and dwell times are set using congested link travel times. In cases where auto assignment is not possible, line route travel time based on auto assignment time is also not possible. In this case, such as transit lines with dedicated right-of-way (i.e. links), run and dwell time must be set manually for the line route. To check, or set, the transit route run and dwell times, do the following:

1. Set Lines as the active network objects
2. Switch the dialog to Line Routes and double click the line route of interest
3. Switch to the Items and time profiles tab as shown in [Line Route Run and Dwell Times](Other#line-route-run-and-dwell-times) below.  
4. Make sure the Board, Alight, Stop time, and Run time values are as expected. It is important to do this after the Set Run and Dwell Times procedure is run by the TAP skimming and assignment procedures since it updates these values.  

### Line Route Run and Dwell Times
![](wiki_images/figure28.jpg)

When editing bike and walk paths, it is important to add nodes at various points along the paths in order to eventually get the MAZ connectors that are likely desired.  MAZ connectors are built on-the-fly (as described earlier) to available nearby nodes, and if bike or walk paths are not broken-up into a series of links, then there are few nodes for the destination connector node. 

[Go to Top](Other#creating-and-running-a-new-scenario)