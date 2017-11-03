# 2.0	HARDWARE AND SOFTWARE SETUP

## 2.1  |  HARDWARE REQUIREMENTS

The SOABM can be run on a typical Windows 64-bit machine, with the following settings:
* At least 24GB of RAM is required to run the base year version of the model
* At least 4 processors – additional cores will reduce runtime
* At least 10GB of free storage – a single model run currently takes around 7GB

## 2.2  |  SOFTWARE REQUIREMENTS

The model is configured to run on Windows, and uses VISUM, Python, Java, R, and SQL Server.  To ease installation and setup, complete installations of Python, Java, and R are included in the model setup and are used when running the model.  Python is VISUM’s preferred scripting tool, Java is used for CT-RAMP, and R is used for the commercial vehicle model and external model.  The installations include the third-party libraries required as well.  
VISUM is a commercial transport modeling software package developed by PTV.  64bit VISUM 16 is required and the latest installer is available here: > http://cgi.ptvgroup.com/cgi-bin/en/traffic/visum_download.pl.  The free Microsoft SQL Server Express is required for the population synthesizer. Refer to the Population Synthesizer technical memo for detailed installation instruction.  When installing SQL Server Express, make sure to enable TCP/IP via Start + All Programs + SQL Server Configuration Manager, then SQL Server Network Configuration and then “Protocols” and then “TCP/IP” and set to enable.  This will ensure that the population synthesizer Java program can find the database.

