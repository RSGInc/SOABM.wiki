7.0	MODEL LOGGING/TRACE RESULTS
CT-RAMP writes a series of log files to the logs folder during a model run.  These log files are extremely useful for understanding the model as well as for debugging a model run.  The key log files in the logs folder are:
• event.log - the main overall process log file
• event_hh.log - the household data manager 
• event_mtx.log - the matrix data manager
• event-nodeX.log - each remote node if applicable
• There are also model component specific log files such as event-ao.log for the auto ownership model.

In addition to writing log files, CT-RAMP can trace model calculations for a user specified household.  To trace results for household 2949465 for example, set the following in the orramp.properties file:

Debug.Trace.HouseholdIdList = 2949465

This tells CT-RAMP to write out all calculations for every person in household 2949465, including the results of the UEC calculations for each model.  

Figure 26 below contains a sample of the household trace results.  The first screenshot shows a sample of the trace results for the relevant chooser - person number 1 in the traced household.  As is shown below in the first image, key attributes of the household and person are traced such as:
• hhIncomeInDollars - household income
• hhSize – household size
• hhWorkers - number of workers
• homeTaz - home TAZ
• persAge - person age

As is shown in the second image, which is the auto ownership model trace for household 2949465, the value of the coefficient for each alternative times the value of each expression is logged.  The dimensions of this output are:
• The header contains the household ID traced - HHID_2949465
• The 111 expression rows by five alternatives (0, 1, 2, 3, 4+ autos) correspond with the expressions and alternatives in the auto ownership UEC file
• Each row is an expression and each column is the coefficient times the value for the alternative

![](wiki_images/figure26.jpg)
FIGURE 26 - HOUSEHOLD TRACE RESULTS


