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
  4. Run the General Population process
  5. Verify that the population controls were met within a set tolerance (currently ODOT has specified that the GP output must be within 5% of the population totals by jurisdiction)
  6. Run the visitor Population based on General Population inputs (can be done out of order)
  7. Combine GQ, GP, and visitor populations for the complete input to the ABM.
 
Each of these steps is described in greater detail below

### Develop Population Controls