## Background

The general population is focused on allocating household and person records to housing units.  The group quarters process is focused on allocating group quarters persons to group quarters units.  There was desire to also locate traveling public at hotel and park (camping) locations that neither the general population or the group quarters population would be appropriate for.  Therefore, a separate process was established to locate visitors that do not reside in the model area to zones within the model area.

Originally, the approach planned to use the PopulationSim tool, similar to how the general population and group quarters populations are generated.  However, after testing and development with the tool, the approach of using the PopulationSim tool failed for a handful of reasons:
  1.  There were only several thousand visiting parties (households) specified.  As opposed to using the local PUMAs as the population seed, the visitor methodology assumes that the households from the remainder of the state of Oregon (as a proxy for the remainder of the world) are used as the seed for the visiting population.  This created an integerization issue for the PopulationSim tool.  There are tens of thousands of PUMS records for the state of Oregon, but only several thousand records needed in the final synthetic population solution.  This created a situation where many of the adjusted PUMS record weights dropped below 1.0, giving the integerization  process a condition that was not anticipated, and that the tool did not handle well.
  2.  Very little demographic information could be found on Oregon visitors.  The information basically boiled down to the number of traveling visitors by lodging type, and average party size by lodging type.  These two pieces of information help provide an estimate of the number of traveling parties (households) and the number of total travelers (persons) by lodging (location) type.
  3.  Any households allocated by PopulationSim, needed to be heavily altered after the tool was run.  This was necessary because it is assumed that travelers don't go to school, so all attributes related to being a student needed to be cleared.  Additionally, only travelers on business are assumed to have an occupation.  So all travelers (persons) not traveling on business needed to have their attributes related to working status and employment be cleared.  This leaves only a select few attributes from the original PUMS records intact (true), so the value of using a tool like PopulationSim to allocated PUMS records to zones becomes greatly reduced and questionable.

Because of these reasons a custom series of steps was developed to allocated visitors to zones.  These steps are described further in the following section.

## Methodology

As described above, the PopulationSim tool was not well suited to allocated household and person records to zones for the visiting population.  Therefore, a custom series of steps coded in R was developed to generate the visiting population.  While this is intended to be a generic methodology that could be applied to any region, the following walk through uses examples from the process and data used for the Southern Oregon area to help describe the overall process and methodology.

The methodology has two key steps.  Step 1 is determining the number of visiting parties by zone and by lodging type based on available data, and step 2 is allocating and then altering PUMS records to MAZs to align with zonal party totals and average traveling party size (number of persons) by lodging type.

### Total Visiting Parties by Zone by Lodging Type

The following information was obtained about visitors to Oregon.  The information that was gathered was:
  - a report on "Oregon Travel Impacts" by Dean Runyan Associates, provided to ODOT by [Travel Oregon](https://traveloregon.com/), and
  - hotel room and Recreational Vehicle (RV) unit counts by MAZ provided by local RVMPO staff and guidance.

Additionally, national level lodging trends were obtained from the American Hotels and Lodging Association[(AHLA)](https://www.ahla.com/).

Using that information a number of controls can be calculated after a handful of assumptions are applied.  The process uses the following steps:
  - Based on review of national reports and discussions, a vacancy rate of 70% is assumed for all hotel and RV units, meaning that no hotel or RV park is assumed to be at full capacity on an average weekday (the time period of the model).  Therefore the MAZ level hotel and RV unit totals are multiplied by 0.7 and rounded to a whole value initially.  These serve as the total number of visiting parties by hotel and RV unit by MAZ.
  - The Dean Runyan report provides overnight estimates of the travelers percentage split (persons, not "households" or traveling parties) by "Hotel, Motel, STVR", "Private Home", and "Other Overnight".  "Hotel, Motel, STVR" is reported as 30.6% of the total travelers for Southern Oregon.  This category is assumed to be equal to the travelers in hotel and RV units identified at the MAZ level.  Average party size by each of these categories is also provided.  Therefore, populated hotel and RV units (70% of inventory) are multiplied by the average party size (2.4) to get the total number of travelers in Hotels and RVs for the Southern Oregon area.  This total is divided by .306 (30.6%) to get the total number of travelers for the region.
  - The remaining travelers ("Private Home" and "Other Overnight") are assumed to be located (staying overnight) at home locations.  So that number of total traveling parties (which is determined by taking total travelers times the percentage in each grouping), divided by the average party size (2.5 and 3.4 respectively) and then allocated to household locations evenly across all households in the region.

These steps provide the total zonal level controls by Hotel, RV, Household - Private home, and Household - Other.  In the next step PUMS records are allocated to each zone separately for each of these four types.

### Allocating and Altering PUMS Records by MAZ by Lodging Type
