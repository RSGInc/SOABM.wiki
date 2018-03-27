The SOABM is a collection of travel modeling components.  The core components of the system are:
  - OR-RAMP – ODOT’s version of the CT-RAMP family of ABMs for modeling resident travel.
  - VISUM and Python – Zone and network data management, as well as network skimming and assignment procedures.
  - Commercial vehicle model – ODOT’s trip-based commercial vehicle model implemented in R.
  - External model – ODOT’s external travel model based on select link analysis flows from SWIM at each SOABM external station location.

The model system is run from a DOS batch program, RunModel.bat

## System Requirements
The current version of the model requires a computer with a 64-bit Windows. The computer should have 40 GB+ RAM, and at least 100 GB of free space on the model hard drive.

The current version of the model also requires that [Visum 16](http://vision-traffic.ptvgroup.com/en-us/products/ptv-visum/) is installed.  The user will need to install a licensed version of this software prior to running the model.

## Model Setup

First, download the model program files. The model program files are stored on github. The first step is to clone the github repository [SOABMTest](https://github.com/RSGInc/SOABM) to the machine that they want to run the model on.
In order to do this, the user must have [`git-lfs`](https://git-lfs.github.com) installed first. 

```
# with git-lfs installed, open a dos prompt, navigate to a directory, and type:
git clone https://username:password@github.com/rsginc/SOABM

```
In the SOABM directory, there should be a ~625MB dependencies.zip file. This zipped folder has all of the required programs to run the model (Java and Python) other than VISUM. If this file does not exist or is smaller than 600MB, git lfs is probably not working correctly on your machine. 
If this is the case, you can directly download [`dependencies.zip`](https://brokenlink) into the SOABM folder.

In addition to the dependencies.zip file, the SOABM repository contains a template folder with a number of subdirectories. This directory structure is used by the model. Some of the subdirectories are empty, and will get populated as the model runs. Other subdirectories have files in them that are used by the model. SOABM also includes a source subdirectory, which contains Java source code for the CT-RAMP model and the volume-delay function used in the model. The source files are not required for running the model; only the dependencies.zip file and the template directory from the SOABM directory are required.

Next, download the SOABMTest repository from [`here`](https://brokenlink) or from [`github`](https://github.com/RSGInc/SOABMTest). The SOABMTest directory has all base-year inputs for the model (synthetic population, a VISUM version file, and other inputs).

The github repository uses [`git-lfs`](https://git-lfs.github.com) as well.

```
# with git-lfs installed, type:
git clone https://username:password@github.com/rsginc/SOABMTest
```

## Setup 
On initial checkout/download, the user will need to:
  
  - Create a scenario folder with a scenario specific name, such as "NoBuild2040" 
  - Expand SOABM\dependencies.zip into a directory at the same level as the scenario folder since it will be used by multiple scenarios.
  - Copy the SOABM\Template folder contents to the scenario folder.
  - Copy the SOABMTest\inputs folder to the inputs folder in the new scenario folder.  Or use your own inputs.



## File Structure
The installed model has a general file structure as shown below (all paths relative to the installation location):

```
root/dependencies/
  jdk1.8.0_111/ – Java install
  Python27/ – Python install
  R-3.3.1/ – R install
root/scenario_name/
  RunModel.bat – overall model run script
  application/ – DOS batch files, Java ORRAMP jar file, HDF5 DLLs for OMX
  config/ – ORRAMP properties file, ORRAMP JPPF config files
    cvm/ – CVM model parameters
    visum/ – skimming procedure files
  inputs/ – Popsyn files, VISUM scenario version file, external model files, etc.
  logs/ – ORRAMP output log files
  outputs/ – all model outputs – skims, trip lists, matrices, etc.
  scripts/ – VISUM skimming, OMX reader/writer, external model, CVM
  uec/ – ORRAMP utility expression calculator (UEC) model parameter files
```

Every scenario is contained within its own folder. The dependencies folder must be next to the 
scenario folder since it is referenced in the RunModel.bat via `..\dependencies`.

## Running the Model

Make sure to edit any inputs in the inputs folder if needed. Open a DOS command window in the scenario folder and run RunModel.bat.  

[Go to Top](#template-and-source-files)