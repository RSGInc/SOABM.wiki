

## 2.3  |  TEMPLATE MODEL SETUP

The template model setup is maintained here: https://github.com/RSGInc/SOABM and contains seven subfolders, as shown in Figure 3.  In addition, the template model directory contains the RunModel.bat file that is used to launch a full model run.  

FIGURE 3 - TEMPLATE MODEL DIRECTORY
![](wiki_images/figure3.jpg)

To setup a new scenario, check out the repository to your local machine using Git.  Instructions for downloading and setting up the template scenario are included with the download.  On initial checkout, expand the dependencies.zip to a folder called dependencies.  This includes installs of Java, Python, and R.  Every scenario is contained within its own folder, with a unique name. The folder name is the same as the scenario name. The dependencies folder must be next to the scenario folder since it is referenced in the RunModel.bat via ..\dependencies.
For privacy reasons, the repository does not include the input files.  Make sure to copy a set of inputs to the inputs folder before running the model.
If the amount of RAM or the number of processing threads for CT-RAMP needs to be updated (because the population increased or the run machine changed) then the following settings should be reviewed:
* application\runHhMgr.cmd, the -Xmx10000m setting specifies how much RAM is allocated to the household data manager
* application\runMtxMgr.cmd, the -Xmx10g setting specifies how much RAM is allocated to the matrix data manager
* application\runORRAMP.cmd, the –Xmx40g setting specifies how much RAM is allocated to the main process
* config\jppf-clientLocal.properties, the jppf.local.execution.threads = 10 setting specifies how many threads are allocated to CT-RAMP

## 2.4  |  RUNNING THE MODEL

To run the model, open a DOS command window in the scenario folder and run RunModel.bat.  The DOS bat file now determines the machine IP address and knows the location of the included Java, Python, and R installs in order to automatically configure the model setup.
