## 3.9  |	STEP 6 – RUN OR-RAMP ABM 

OR-RAMP, the Oregon DOT version of CT-RAMP, is run in this model step.  The procedure starts by instantiating three Java processes:
1) Household data server to store all households and their persons, tours, and trips
2) Matrix data server to store all the TAZ and TAP matrices required for the model
3) The main model process that starts the model run, reads in the households, runs each household through the synthetic travel diary creation process, and then writes out tour and trip files for each household.

For SOABM, all three processes are run on the same machine.  OR-RAMP can be setup to run on multiple machines if required (i.e. faster runtimes and/or more RAM is required).

The OR-RAMP model flow chart is shown in Figure 6. The model starts with long-term and mobility choice models such as auto ownership and usual work and school location choice.  Next, the model simulates a typical day of travel for each individual in the region.  It starts with day pattern – whether a person stays at home on the simulation day, makes mandatory travel (work and/or school), and/or non-mandatory travel.  For each type of travel, it then generates tours and 

![](wiki_images/figure6.jpg)
FIGURE 6 - OR-RAMP MODEL FLOW

assigns all the required attributes – purpose, destination, time-of-day, and mode.  After generating tours, each tour is processed to assign the number of stops along the tour, their purpose, location, and time-of-day.  These stops are then processed as trips to assign mode and parking location.  Finally, trips are aggregated into demand matrices for assignment at the TAZ and TAP level in VISUM. Each model component is described briefly below.  


