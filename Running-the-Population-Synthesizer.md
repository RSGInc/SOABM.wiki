### Introduction to Population Synthesis

The population synthesizer software [PopulationSim](https://rsginc.github.io/populationsim/) is used to generate a synthetic population for SOABM. You should review the PopulationSim wiki before attempting to modify or use the tool. 

PopulationSim for SOABM has been set up to use the following constraints:

 - Meta: 
   - Number of Persons by Age Group (0-5, 6-12, 13-15, 16-17, 18-24, 25-34, 35-44, 45-54, 55-64, 65-74, 75-84, 85+)
   - Number of Persons by Occupation Category (1, 2, 3, 4, 5, 6, as defined in the table [Occupation Categories in Synthetic Population](Running-the-population-synthesizer#occupation-categories-in-synthetic-population)
 - TAZ: 
   - Households by Income in $2010 ($0-$15k, $15k-$25k, $25k-$35k,$25k-$50k,$50k-$75k,$75k-$100k,$100k-$150k,$150k+) 
   - Households by Household Size (1,2,3,4+)
   - Households by Workers per Household (0,1,2,3+)
   - Households by Presence of Children (Without, With)
 - MAZ: 
   - Total Households
   - Households by type (Single Family, Multi-Family, Mobile Home, Duplex)

### Occupation Categories in Synthetic Population

| Number | Description                                     | Census 2-digit SOC Occupation Codes     |
|--------|-------------------------------------------------|-----------------------------------------|
| 1      | Management, Business, Science, and Arts         | 11, 13, 15, 17, 19, 27, 39              |
| 2      | White Collar Service Occupations                | 21, 23, 25, 29, 31                      |
| 3      | Blue Collar Service Occupations                 | 33, 35, 37                              |
| 4      | Sales and Office Support                        | 41, 43                                  |
| 5      | Natural Resources, Construction, and Maintenance| 45, 47, 49                              |
| 6      | Production, Transportation, and Material Moving | 51, 53, 55                              |
| 7      | Health                                          | 29, 31                                  |

 
For future year scenarios, or scenarios in which the number of households needs to be changed for a significant portion of the region, all controls will need to be updated. For land-use scenarios in which households in only a few MAZs or TAZs need to be changed (e.g. traffic impact studies), the tool can be run in RePopulate mode.

### Creating a New Synthetic Population

In order to create an entirely new synthetic population, you must first update the data in the PopulationSim control files with new control totals. Note that each control, for each level of geography, must be consistent. In other words, total households at the TAZ level for any given control should match total households specified for all MAZs with the TAZ. Population controls should also be consistent with each other, and with household controls. For example, the total number of persons by age should be consistent with the total number of persons across all TAZs implied by the households by size distribution. The total persons by occupation should be consistent with the total implied workers by the Households by Workers Per Household distribution. Also, the controls on Households by Workers Per Household and Persons by Occupation should be consistent with the total employment in the input MAZ file for the given scenario. Either the workers per job ratio should be held constant from the base year or there should be a good reason why it would be different.

TODO: ALEX ADD TEXT DESCRIBING HOW POPULATIONSIM IS TO BE RUN FOR SOABM

### Update the Synthetic Population for a Subset of MAZs

To update the synthetic population for a subset of MAZs without changing the synthetic population in the rest of the region, use the RePopulate feature of PopulationSim. This feature does not require that you respecify all of the controls used to generate the initial synthetic population. You only need to specify new controls at the MAZ level. You can use total households, households by type, or any other control, though different controls from the ones used in the creation of the initial synthetic population will require more coding. Please review the PopulationSim page and test dataset for more information on use of this feature.
 
