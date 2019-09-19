## Introduction

In the state of Oregon OAR Chapter 660 Division 32, [Population Forecasts](https://secure.sos.state.or.us/oard/displayDivisionRules.action?selectedDivision=3082), identifies that the [Population Research Center's](https://www.pdx.edu/prc/home) population forecasts (out of Portland State University) need to be used in most transportation planning related efforts.  Therefore an important part of developing the ABM's synthetic population input is ensuring that the synthetic population adhere to the PRC Population forecasts and estimates to the extent possible.

As is summarized on the [population synthesizer page](Running-the-Population-Synthesizer), the ABM's total synthetic population is made up of:
  - The General Population (GP),
  - The Group Quarters (GQ) Population, and
  - A Visitor Population.

As is document on [PRC's page](https://www.pdx.edu/prc/news/psu-report-new-residents-continue-drive-oregon%E2%80%99s-population-growth):

"PSU’s Population Research Center produces annual population estimates for Oregon and its counties and incorporated cities using the most recent available data. These estimates are based on fluctuations in the numbers of housing units, **persons residing in group quarter facilities**, births and deaths, students enrolled in public school, persons employed, Medicare enrollees, State and Federal tax exemptions, Oregon driver license holders as well as counts in other administrative data that are symptomatic of population change."

Therefore, the PRC population totals by jurisdiction include both the general population and group quarters, but not the visitor population.  This definition is important.  GP and GQ are developed separately, but work must be done to ensure that their population totals by region align with the PRC values.  To do this the following work flow for developing a complete synthetic population input for the ABM has been specified.

##  Population Synthesis Development Work Flow

Here is the quick overview work flow for developing the ABM's synthetic population:

  1. Develop the Population controls (from PRC) by jurisdiction by gender by age and PUMA.
  2. Generate the Group Quarters Population
  3. Create a new set of General Population controls where GQ totals have been removed
  4. Generate the General Population process
  5. Verify that the population controls were met within a set tolerance (currently ODOT has specified that the GP output must be within 5% of the population totals by jurisdiction)
  6. Generate the Visitor Population based on General Population inputs (can be done out of order)
  7. Combine GQ, GP, and visitor populations for the complete input to the ABM.
 
Each of these steps is described in greater detail below.

### Develop Population Controls

There are several controls related to population that are used in generating the synthetic population for the ABM.  However, OAR 660 only specifies that published population forecasts by jurisdiction need to be used.  Since the PopulationSim tool is designed to take a variety of control information, and PRC provides county level projections of population by age and gender, two important aspects to creating a realistic synthetic population for the region.  Therefore the guidance captured here, is that population by jurisdiction, age, and gender should be used in developing the controls related to population.  This is done at two levels of geography.  At the UGB level, PRC provides UGB specific population numbers by 5-year intervals (which can be interpolated as needed).  These are the controls which are required to be met.  In testing with PopulationSim, ODOT determined that it was not very effective to simply ask for a number of people, the tool reacted better to specific types of people (fields in the dataset, besides just the count of records).  So gender information (male / female splits available at a county level) were applied to split the total population by UGB into Male and Female population by UGB, resulting in a UGB level control similar to the example below.

| UGB_NAME      | UGB | MALE  | FEMALE |
|---------------|-----|-------|--------|
| Ashland       | 1   | 11478 | 12139  |
| Central Point | 2   | 13876 | 14677  |
| Eagle Point   | 3   | 7083  | 7492   |
| Gold Hill     | 4   | 677   | 715    |
| Jacksonville  | 5   | 2095  | 2216   |
| Medford       | 6   | 53921 | 57029  |
| Phoenix       | 7   | 2946  | 3117   |
| Rogue River   | 8   | 1711  | 1810   |
| Talent        | 10  | 4156  | 4395   |
| Jackson Co    | 11  | 29258 | 30944  |
| Grants Pass   | 12  | 26390 | 27438  |
| Josephine Co  | 13  | 14540 | 15118  |


### Generate Group Quarters Population


### Create Revised Population Controls


### Generate the General Population


### Verify Population Controls have been Met


### Generate the Visitor Population


### Combine GQ, GP, and Visitor Populations

