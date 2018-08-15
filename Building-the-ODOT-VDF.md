## Custom VDF
The volume-delay function (VDF) is a link-based function that consists of both a mid-block and an intersection component, and is used to calculate travel time within a static equilibrium traffic assignment model. It was originally developed for use in the Pima Association of Governments (PAG) travel model, and subsequently adopted by San Diego Association of Governments (SANDAG) and Anchorage Metropolitan Area Transportation Study (AMATS). 

The functional form of the equation is shown below. The intersection component is only active when the B-node of the link is controlled by a traffic signal, stop sign, roundabout, or ramp meter. Otherwise the intersection component adds no delay. The VDF results in travel times that increase monotonically with respect to volume. Capacities are based on link and intersection characteristics but do not consider volumes on upstream links or opposing volumes. 

![](wiki_images/odot_vdf.jpg)

## Building the ODOT VDF

  - Download Visual Studio Community 2017
  - Download the Desktop Development with C++ Workload if needed (for building Windows desktop C++ applications)
  - Open the UserDefVDF.sln
  - Set the solution configuration to "Release" and the platform to "x64"
  - Go to Build + Rebuild Solution
  - The output VisumVDF_ODOTVDFx64.dll DLL should be in x64/release folder
  - Copy the DLL to the VISUM project directories user defined DLLs folder:
```    
C:\Users\<me>\AppData\Roaming\PTV Vision\PTV Visum 16\UserVDF-DLLs
```
  - Copy the VisumVDF_ODOTVDFx64.bmp function image for the VISUM VDF dialog to the same folder
  - Confirm the DLL in VISUM via Calculate + Procedures + General Procedure Settings + PrT Settings + VDF and click Create.  Select the ODOTVDF (user-defined).
