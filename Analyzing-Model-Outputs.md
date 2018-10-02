There are a large number of model outputs produced by the SOABM, described [here](model-outputs). These include the following:

 - Loaded auto networks: Volumes and travel times on auto network links by time of day.
 - Transit boarding summaries: 
 - Auto Skims: Travel times, distances, and costs between each TAZ pair by auto mode and time of day.
 - Transit Skims: Travel times and costs between each TAP pair by transit skim set and time of day.
 - CT-RAMP outputs: The results of CT-RAMP models including household and person level choices, and lists of tours and trips.
 - Trip tables: Trip tables containing aggregate (IE/EI,EE, and Commercial Vehicle) and CT-RAMP results.
 - Log files: CT-RAMP report files that can be used for debugging in case of model crashes.
  
In addition to these outputs, SOABM includes a Activity-based Model Visualization Tool that can be used to view CT-RAMP outputs and compare them to either base-year observed data or compare results to other scenarios.

BINNY ADD DESCRIPTION OF HOW TO SET UP TOOL AND WHERE TO FIND THE HTML FILE.

To view the results, open the output HTML file with Google Chrome or Internet Explorer. When the tool is open, the Welcome Page appears:

![](wiki_images/ABMVIZLandingPage.JPG)

The menu at the top of the screen can be used to select different summaries from the model outputs. Click on "Overview" to see a summary of model results including total households, population, tours, trips, stops, and implied VMT. Note: you may need to adjust the size of the window to fit your screen, by holding down the control key and using the mouse wheel.

![](wiki_images/ABMVIZOverviewPage.JPG)

Long-term model results including auto ownership model results, work from home percentages, and mandatory tour trip length frequencies can be viewed by clicking "Long Term" from the top menu. Other pages available from the Long-Term pull-down menu show district level flows and average trip lengths. Make sure to select purposes and markets of interest from the pull-down menus on each page before viewing results.

![](wiki_images/ABMVIZLongTerm.JPG)

Tour level results are avaialble from the Tour-Level menu. These include daily activity pattern model results, number of mandatory and non-mandatory tours, escort tours, tours by time-of-day and tours by mode.

![](wiki_images/ABMVIZTourLevel.JPG)

Trip level results include stop frequency and purpose distributions, stops by time-of-day, and trips by mode. Shown below are stop departure and arrival time distributions.

![](wiki_images/ABMVIZStopTOD.JPG)

Assignment results include plots of loaded volumes versus either traffic counts (for comparisons to observed data) or to comparison scenario volumes. Daily and time-of-day summaries are available, as well as gap statistics and VMT comparisons.

![](wiki_images/ABMVIZAutoAssign.JPG)

The tool also shows comparisons of commercial vehicle and external aggregate model results (not shown here).

Some common checks to perform after a new model run include:

  1. If the MAZ data file was changed without changing the synthetic population, total resident model tours and trips will probably not change much. However, trip lengths, trips by time-of-day, trips by mode, VMT and assignment results may change. Are these changes consistent with the MAZ data changes?
  2. If the network was changed, are the changes in link volumes and/or transit boardings consistent with the network change?
  3. If the synthetic population changed, are the total households and persons on the overview page consistent with the intended synthetic population change? Are the changes in total tours and trips consistent with the change in households and persons?   

2018-10-01
