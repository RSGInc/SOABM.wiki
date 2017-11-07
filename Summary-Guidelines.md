# **SOUTHERN OREGON ACTIVITY-BASED TRAVEL DEMAND MODEL**

## **USER GUIDE**

![](wiki_images/intro.JPG)

## **PREPARED FOR:**
### **OREGON DEPARTMENT OF TRANSPORTATION**

## **SUBMITTED BY:**
### **RSG**

## **IN COOPERATION WITH:**
### **PARSONS BRINCKERHOFF**



## ODOT Southern Oregon Activity Based Model (SOABM)

The SOABM is a collection of travel modeling components.  The core components of the system are:
  - OR-RAMP – ODOT’s version of the CT-RAMP family of ABMs for modeling resident travel.
  - VISUM + Python – Zone and network data management, as well as network skimming and assignment procedures.
  - Commercial vehicle model – ODOT’s trip-based commercial vehicle model implemented in R.
  - External model – ODOT’s external travel model based on select link analysis flows from SWIM at each SOABM external station location.
  - RunModel – A DOS batch program for running the overall model system.

## Template and Source Files
This repo includes the following resources:
  - source: Java source code and dependencies for building the AB demand model program
  - template: Template full model setup (except for inputs) for the Southern Oregon ABM
  - dependencies.zip: Complete Java, Python, and R installs for running the model

## Inputs / Tests
The complete set of inputs are stored [here](https://github.com/RSGInc/SOABMTest) in a private repository.

## Download Setup and Inputs
Check out this repository. This repository uses [`git-lfs`](https://git-lfs.github.com), which the user will need to install separately.

```
# with git-lfs installed
git clone https://username:password@github.com/rsginc/SOABM
```

Check out the [SOABMTest](https://github.com/RSGInc/SOABMTest) repository. This repository uses [`git-lfs`](https://git-lfs.github.com) as well.

```
# with git-lfs installed
git clone https://username:password@github.com/rsginc/SOABMTest
```

## Setup 
On initial checkout/download, the user will need to:
  
  - Create a scenario folder with a scenario specific name such as NoBuild2040 
  - Expand dependencies.zip, which includes versions of Java, Python, and R.  The downloaded file should be hundreds of MBs.  If not, git lfs is probably not working correctly on your machine.  The dependencies folder must be next to the scenario folder since it will be used by multiple scenarios.
  - Copy the Template folder contents to the scenario folder.
  - Copy the inputs from the SOABMTest repository to the inputs folder in the new scenario folder.  Or use your own inputs.

Ensure [Visum 16](http://vision-traffic.ptvgroup.com/en-us/products/ptv-visum/) is installed.  The user will need to install a licensed version of this software prior to running the model.

The current version of the model requires a computer with a 64-bit Windows. The computer should have 40 GB+ RAM, and at least 100 GB of free space on the model hard drive.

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

Every scenario is contained within its own folder.  The dependencies folder must be next to the 
scenario folder since it is referenced in the RunModel.bat via `..\dependencies`.

## Running the Model

Open a DOS command window in the scenario folder and run RunModel.bat.  Make sure to edit any inputs in the inputs folder if needed.