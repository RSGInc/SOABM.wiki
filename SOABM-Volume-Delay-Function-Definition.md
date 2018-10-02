## VDF Background
The volume-delay function (VDF) is a link-based function that consists of both a mid-block and an intersection component, and is used to calculate travel time within a static equilibrium traffic assignment model. It was originally developed for use in the Pima Association of Governments (PAG) travel model, and subsequently adopted by San Diego Association of Governments (SANDAG) and Anchorage Metropolitan Area Transportation Study (AMATS). 

The functional form of the equation is shown below. The intersection component is only active when the To node of the link is controlled by a traffic signal, stop sign, roundabout, or ramp meter. Otherwise the intersection component adds no delay. The VDF results in travel times that increase monotonically with respect to volume. Capacities are based on link and intersection characteristics but do not consider volumes on upstream links or opposing volumes. 

![](wiki_images/odot_vdf.jpg)

where:
  - Tf is link congested travel time (minutes)
  - T0 is link free-flow travel time (minutes)
  - V is link volume
  - Cl is mid-link capacity
  - Ci is intersection capacity, which is a function of intersection geometry and g\c ratio for the approach
  - g/c is green time ratio for the approach for signalized intersections, or some factor representing the g/c ratio for other
  - c is the cycle length in minutes
  - P is a factor representing progression for coordinated signals, or lack of progression for uncoordinated signals
  - αl, βl, αi, βi are parameters calibrated to result in monotonically increasing congestion with respect to increases in volume for link (l) and intersection (i) components

## VDF Implementation
The required network variables for the VDF are calculated in the ```prepVDFData``` function of [SOABM.py]( https://github.com/RSGInc/SOABM/blob/master/template/scripts/SOABM.py).  The function starts by reading the ```inputs/vdf_lookup_table.csv```, which contains all the parameters for the VDF.  Next, the function gets all required link and node data, and then it loops through links and calculates all required fields.  The function saves the following user-defined link attributes for the custom VDF DLL to the current version file:
  - vdf_int_fc - intersecting functional class
  - vdf_rl - exclusive right lanes
  - vdf_tl - thru lanes
  - vdf_ll - exclusive left lanes
  - vdf_mid_link_cap - mid-link capacity
  - vdf_unc_sig_delay - uncongested signal delay
  - vdf_int_cap - intersection capacity
  - TYPENO - planNo

## Building the VDF

  - Download Visual Studio Community 2017
  - Download the Desktop Development with C++ Workload if needed (for building Windows desktop C++ applications)
  - Open the UserDefVDF.sln
  - Set the solution configuration to "Release" and the platform to "x64"
  - Go to Build + Rebuild Solution
  - The output VisumVDF_ODOTVDFx64.dll DLL should be in x64/release folder

## Runtime Setup
  - Copy the DLL to the VISUM project directories user defined DLLs folder:
```    
C:\Users\<me>\AppData\Roaming\PTV Vision\PTV Visum 16\UserVDF-DLLs
```
  - Copy the VisumVDF_ODOTVDFx64.bmp function image for the VISUM VDF dialog to the same folder
  - Confirm the DLL in VISUM via Calculate + Procedures + General Procedure Settings + PrT Settings + VDF and click Create.  Select the ODOTVDF (user-defined).
  - After confirming the DLL in VISUM, copy the the DLL and the function image to the template\application folder.
  - The RunModel.bat file copies the VisumVDF_ODOTVDFx64.dll DLL and the VisumVDF_ODOTVDFx64.bmp function image from the template\application directory to the user defined DLL folder in the AppData\Roaming folder of the current Windows session. This is to ensure that the model uses the correct VDF for each run for each user. 

2018-10-01