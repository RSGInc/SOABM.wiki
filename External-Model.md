The SWIM external model, based on the [Oregon statewide integrated model](https://github.com/tlumip/tlumip/wiki), runs select link analysis in the SWIM assignment at each SOABM external station in order to build traversal matrices by mode and time-of-day for the SOABM external flows.  See the SWIM [SL](https://github.com/tlumip/tlumip/wiki/SL) module for more information. 

(@Alex add model steps)

## Inputs: 
  - [SL outputs](https://github.com/tlumip/tlumip/wiki/SL#outputs) (select_link_1_2010_outputs.zip)
  - SWIM to local zone crosswalk (SWIM_JEMnR_TAZ_CW.csv)
  - SWIM select link file with count data (SelectLinks.csv)
  - MAZ data (maz_data_export.csv)
  - Time-of-day persiods (cvm/TOD_Periods.csv)
  - Year (2010)

## Outputs
  - Edited externals table for debugging (selectLinks_Report.csv)
  - Trip tables by time-of-day and purpose for debugging (externalOD_ZnZnTdMd.RData)
  - External trip table for assignment (externalOD.omx) 