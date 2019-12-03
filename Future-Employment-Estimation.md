# Introduction

For Oregon modeling work there is no official (mandated) source or control for total workers / employment for future years, as there is with [population](Future-Year-Population#introduction).  ODOT-TPAU staff have historically used a variety of methods to develop future year employment inputs to travel demand models.  In the past, trip-based model future employment development usually focused just on the employer side (employment), and typically did not include a detailed review / alignment with the number of workers (the household side).  The ABM requires a much stricter review / development process, where both the number of workers and the jobs (employment) need to be consider at the same time.  This additional level of detail requires an updated approach to building the future population.

Historically with trip-based model work, future employment was allocated at the TAZ level (using various methods) and then totaled up and compared to the population for reasonableness (one could think of this as a bottom up approach).  The ABM is approach with a top-down method.  Where overall job and worker totals for the region are established and then allocated down to the zones (in this case MAZs).  There is no required source of information to build the regional totals; ODOT-TPAU has opted to use the 10-year employment forecasts published by the [State of Oregon Employment Department (OED)](https://www.qualityinfo.org/projections#1) and then continue the 10 year growth assumptions linearly out to the model's future year.  ODOT's [Statewide Integrated Model (SWIM)](https://github.com/tlumip/tlumip/wiki) can also be used to assess future employment estimates.  In the case of SOABM, SWIM was reviewed, but ultimately the team decided to use OED's 10-year forecast as a more official and statewide consistent approach.  The use of that data to inform the future year employment development is further described in the steps below.

# Future Year Employment Development Steps

The overall steps to develop the future year employment and worker totals are as follows:
  - Download (obtain) OED 10 year forecasts for the area
  - Map ABM employment categories to OED employment categories and sum base (or existing) year ABM employment totals to the OED categories
  - Apply 10 year OED employment growth rates for the required number of years to reach the ABM future year to obtain future year employment totals.
  - Map ABM occupation categories to employment groups to growth works by occupation category in a similar fashion as employment (jobs) were grown.

Each of these steps is described in greater detail below.

## Obtain OED Forecast

The Oregon Employment Department provides 10 year employment forecasts for every economic region (clusters of counties) in Oregon.  At the time of this documentation the 2017-27 forecast for the Rouge Valley Area (which includes both Jackson and Josephine Counties) could be downloaded [here](https://www.qualityinfo.org/more-articles?assetPubId=101_INSTANCE_zzQVrB7aEq2k).
