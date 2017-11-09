### Hardware Requirements

The SOABM can be run on a typical Windows 64-bit machine, with the following settings:
* At least 24GB of RAM is required to run the base year version of the model
* At least 4 processors – additional cores will reduce runtime
* At least 10GB of free storage – a single model run currently takes around 7GB

### Software Requirements
The model is configured to run on Windows, and uses VISUM, Python, Java, R, and SQL Server.  To ease installation and setup, complete installations of Python, Java, and R are included in the model setup and are used when running the model. 
 
* Python is VISUM’s preferred scripting tool, Java is used for CT-RAMP, and R is used for the commercial vehicle model and external model.  The installations include the third-party libraries required as well.  
* VISUM is a commercial transport modeling software package developed by PTV.  64bit VISUM 16 is required and the latest installer is available [here](http://cgi.ptvgroup.com/cgi-bin/en/traffic/visum_download.pl). 
* The free Microsoft SQL Server Express is required for the population synthesizer. 

Refer to the Population Synthesizer technical memo for detailed installation instruction.  When installing SQL Server Express, make sure to enable TCP/IP via Start + All Programs + SQL Server Configuration Manager, then SQL Server Network Configuration and then “Protocols” and then “TCP/IP” and set to enable.  This will ensure that the population synthesizer Java program can find the database.

### Template Model Setup
The template model setup is maintained [here](https://github.com/RSGInc/SOABM) and contains seven subfolders, as shown in [Template Model Directory](#template-model-directory).  In addition, the template model directory contains the RunModel.bat file that is used to launch a full model run.  

### Template Model Directory
![](wiki_images/figure3.jpg)
 
To setup a new scenario, check out the repository to your local machine using Git. Instructions for downloading and setting up the template scenario are included with the [download](Quick-Start-Guide).  On initial checkout, expand the dependencies.zip to a folder called dependencies.  This includes installs of Java, Python, and R.  Every scenario is contained within its own folder, with a unique name. The folder name is the same as the scenario name. The dependencies folder must be next to the scenario folder since it is referenced in the RunModel.bat via ..\dependencies.
For privacy reasons, the repository does not include the input files.  Make sure to copy a set of inputs to the inputs folder before running the model.
If the amount of RAM or the number of processing threads for CT-RAMP needs to be updated (because the population increased or the run machine changed) then the following settings should be reviewed:
* application\runHhMgr.cmd – near the bottom of the script, the START … -Xmx10000m setting specifies how much RAM is allocated to the household data manager
* application\runMtxMgr.cmd – near the bottom of the script, the START … the -Xmx10g setting specifies how much RAM is allocated to the matrix data manager
* application\runORRAMP.cmd – near the bottom of the script, the java … the –Xmx40g setting specifies how much RAM is allocated to the main process
* config\jppf-clientLocal.properties – at the bottom of the file, the jppf.local.execution.threads = 10 setting specifies how many threads are allocated to CT-RAMP

### Runnign the Model
To run the model, open a DOS command window in the scenario folder and run RunModel.bat.  The DOS bat file now determines the machine IP address and knows the location of the included Java, Python, and R installs in order to automatically configure the model setup.
