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
The template model setup is maintained [here](https://github.com/RSGInc/SOABM) and contains seven subfolders, as shown in [Template Model Directory](#template-model-directory).  In addition, the template model directory contains the [RunModel.bat file](https://github.com/RSGInc/SOABM/blob/master/template/RunModel.bat) that is used to launch a full model run.  

### Template Model Directory
![](wiki_images/figure3.jpg)
 
To setup a new scenario, check out the repository to your local machine using Git. Instructions for downloading and setting up the template scenario are included in the [quick start page](Quick-Start-Guide).  

If the amount of RAM or the number of processing threads for CT-RAMP needs to be updated (because the population increased or the run machine changed) then the following settings should be reviewed:
* application\runHhMgr.cmd – near the bottom of the [script](https://github.com/RSGInc/SOABM/blob/master/template/application/runHhMgr.cmd), the START … -Xmx10000m setting specifies how much RAM is allocated to the household data manager
* application\runMtxMgr.cmd – near the bottom of the [script](https://github.com/RSGInc/SOABM/blob/master/template/application/runMtxMgr.cmd), the START … the -Xmx10g setting specifies how much RAM is allocated to the matrix data manager
* application\runORRAMP.cmd – near the bottom of the [script](https://github.com/RSGInc/SOABM/blob/master/template/application/runORRAMP.cmd), the java … the –Xmx40g setting specifies how much RAM is allocated to the main process
* config\jppf-clientLocal.properties – at the bottom of the [file](https://github.com/RSGInc/SOABM/blob/master/template/config/jppf-clientLocal.properties), the jppf.local.execution.threads = 10 setting specifies how many threads are allocated to CT-RAMP.

[Go to Top](Hardware-and-Software-Setup#hardware-requirements)