6.0	CREATING AND RUNNING A NEW SCENARIO
To create and run a new model scenario (run), do the following:  
1. Check out the repository to your local machine using Git.  Instructions for downloading and setting up the template scenario are included with the download.
2. On initial checkout, expand the dependencies.zip to a folder called dependencies.  This includes installs of Java, Python, and R.  Every scenario is contained within its own folder, with a unique name. The folder name is the same as the scenario name. The dependencies folder must be next to the scenario folder since it is referenced in the RunModel.bat via ..\dependencies.
3. If running the population synthesizer, then create a new DB in SQL Server and run the procedure.  It only needs to be run once for each land use scenario.
4. Ensure all required inputs are in the inputs folder.
5. Edit the necessary input files for the scenario:
* * a. Network – If there are network revisions for the scenario, edit the SOABM.ver file in VISUM before running the scenario.  
* * b. TAZ land use data – If there are population, employment, or other TAZ related revisions, edit the zones or mainzones in the SOABM.ver file before running the scenario.  VISUM zones are TAZs and VISUM mainzones are MAZs.  TAPs are stops in VISUM.
* * c. Model setup – If desired, set the number of feedback iterations and the OR-RAMP household sample rate in the RunModel.bat file.
6. Open a DOS command prompt in the scenario folder via Shift + Right click then Open Command Window Here
7. As shown in Figure 25, type RunModel.bat in the DOS window to run the model.  The base year model runs takes about 2 hours.

![](wiki_images/figure25.jpg)
FIGURE 25 - RUNMODEL.BAT
