The SWIM external model, based on the [Oregon statewide integrated model](https://github.com/tlumip/tlumip/wiki), runs select link analysis in the SWIM assignment at each SOABM external station in order to build traversal matrices by mode and time-of-day for the SOABM external flows.  See the SWIM [SL](https://github.com/tlumip/tlumip/wiki/SL) module for more information. 

(@Alex add model steps)

## Inputs: 
  - swimControls.RData - R data object of various SWIM external model settings  
  - select_link_1_2010_outputs.zip - [SL outputs](https://github.com/tlumip/tlumip/wiki/SL#outputs) 
  - SWIM_JEMnR_TAZ_CW.csv - SWIM to local zone crosswalk
  - SelectLinks.csv - SWIM select link file with count data appended
  - maz_data_export.csv - MAZ data export by VISUM for CT-RAMP
  - TOD_Periods.csv - CVM Time-of-day periods
  - 2010 - Year

## Outputs
  - externalOD_ZnZnTdMd.RData - Trip tables by time-of-day and purpose for debugging
  - externalOD.omx - External trip table for assignment

2018-10-01