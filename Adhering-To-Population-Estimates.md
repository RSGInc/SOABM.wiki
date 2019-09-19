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

There are several controls related to population that are used in generating the synthetic population for the ABM.  However, OAR 660 only specifies that published population forecasts by jurisdiction need to be used.  Since the PopulationSim tool is designed to take a variety of control information, and PRC provides county level projections of population by age and gender, which are two important aspects to creating a realistic synthetic population for the region.  Therefore the guidance captured here, is that population by jurisdiction, age, and gender should be used in developing the controls related to population.  This is done at two levels of geography.  At the UGB level, PRC provides UGB specific population numbers by 5-year intervals (which can be interpolated as needed).  These are the controls which are required to be met.  In testing with PopulationSim, ODOT determined that it was not very effective to simply control on the number of people alone; the tool reacts better to specific types of people (fields in the dataset, besides just the count of records).  So gender information (male / female splits available at a county level) were applied to split the total population by UGB into Male and Female population by UGB, resulting in a UGB level control similar to the example below.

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

At the county level PRC also provides population by age by forecast year.  This information is used to tabulate persons by PUMA by Age group as another population control.  These two population controls (at the PUMA and UGB) level make up the population controls provided to the PopulationSim tool for the ABM.

| PUMA | AGE1 | AGE2  | AGE3 | AGE4 | AGE5  | AGE6  | AGE7  | AGE8  | AGE9  | AGE10 | AGE11 | AGE12 |
|------|------|-------|------|------|-------|-------|-------|-------|-------|-------|-------|-------|
| 800  | 4515 | 5898  | 2609 | 1699 | 4993  | 7133  | 8137  | 10721 | 12702 | 11257 | 8640  | 5181  |
| 901  | 8239 | 10383 | 4573 | 3051 | 10074 | 14268 | 14875 | 18328 | 19268 | 16385 | 12328 | 7731  |
| 902  | 7219 | 9097  | 4006 | 2674 | 8826  | 12502 | 13033 | 16059 | 16883 | 14357 | 10802 | 6774  |

### Generate Group Quarters Population

The population controls above are provided by PRC as a total permanent population including both group quarters (non-institutionalize) and the general population.  The controls do not apply to either GQ or GP individually, and it is very difficult accounting exercise and not advised to run GQ and GP together.  Therefore, the next step after generating the controls is to generate the group quarters synthetic population record.  Which is basically just a listing of persons by MAZ for the region.  Given the limited number of controls, these population estimates are achieved nearly perfectly, the output is then used to inform the next step of revising the population controls for the general population PopulationSim run.

### Create Revised Population Controls

With a solution from the Group Quarters run, the exact number of GQ persons by UGB and gender, along with PUMA and age can be easily tabulated.  This tabulation can then be subtracted from the overall population controls developed from PRC to create new control totals for just the general population.  See example r script below. 

```r
# script to tabulate GQ output and subract it from total population controls for the GP run

# read GQ output
gqPer <- read.csv("PopSim_GQ_SOABM_2017/output/synthetic_persons.csv",as.is=T)

# read CW (to UGB)
cw <- read.csv("geo_cross_walk.csv",row.names=1,as.is=T)

# add UGB to gq
gqPer$UGB <- cw[as.character(gqPer$MAZ),"UGB_NAME"]

# tabulate ugb totals
ugbGQ <- table(gqPer$UGB, c("MALE","FEMALE")[gqPer$SEX])

# tabulate puma totals
pumaGQ <- table(gqPer$PUMA,cut(gqPer$AGEP,breaks=c(-1,5,12,15,17,24,34,44,54,64,74,84,99999),labels=paste0("AGE",1:12)))

# read in the Full Controls
ugb <- read.csv("ugbData.csv",as.is=T)
puma <- read.csv("metaData.csv",as.is=T)

# write out updated controls for just the general population (minus the GQ)
ugbOut <- ugb
ugbOut[ugb$UGB_NAME %in% rownames(ugbGQ),c("MALE","FEMALE")] <- ugb[ugb$UGB_NAME %in% rownames(ugbGQ),c("MALE","FEMALE")] - ugbGQ[ugb[ugb$UGB_NAME %in% rownames(ugbGQ),"UGB_NAME"],c("MALE","FEMALE")]
write.csv(ugbOut, "Populationsim_SOABM_GP_UGB/data/ugbData.csv",row.names=F) 

pumaOut <- puma
rownames(pumaOut) <- puma$PUMA
pumaOut[rownames(pumaGQ), colnames(pumaGQ)] <- pumaOut[rownames(pumaGQ), colnames(pumaGQ)] - pumaGQ
write.csv(pumaOut, "Populationsim_SOABM_GP_UGB/data/metaData.csv",row.names=F) 
```

### Generate the General Population

With population controls for just the general population, the general population Population Synthesis can now be run.  In ODOT's experience the household controls at the MAZ and TAZ level are developed without including GQ, so there should be not reason to revisit those.  But it is important to verify that the household controls for the general population were indeed developed without including the group quarter units / population.

### Verify Population Controls have been Met

After the general population synthesis is complete, the resulting synthetic population output for either the total population (GQ + GP), or just the GP portion (since the GQ population was removed in an assumed error proof way through code) needs to be compared against the PRC UGB controls.  ODOT has specified that the PopulationSim output must be within 5% of the total populataion control at the UGB level.  The following is example code that can be used to verify that this has been met.

```r
# First read persons output
per <- read.csv("output/synthetic_persons.csv",as.is=T)

# read the ugb totals that need to be achieved
ugb <- read.csv("data/ugbData.csv",as.is=T,row.names=1)
# Add total population column
ugb$Total <- ugb$MALE + ugb$FEMALE

# read in crosswalk table
cw <- read.csv("data/geo_cross_walk.csv",as.is=T,row.names=1)

# add UGB field to the persons record
per$UGB <- cw[as.character(per$MAZ),"UGB_NAME"]
perUGB <-table(per$UGB)

# plot result
png("PRC_UGB_Compare.png")

par(mar=c(7,4,4,2)+0.1)
plot(ugb$Total, main="Comparison of PRC UGB Population Controls vs Results", ylab="Total Population", xlab="",axes=F, ylim=range(ugb$Total)+(c(-.1,.1)*max(ugb$Total)))
box()
axis(1,1:nrow(ugb),rownames(ugb), las=2)
axis(2)
arrows(1:nrow(ugb),ugb$Total,1:nrow(ugb),perUGB[rownames(ugb)], col="red",angle=90, length=nrow(ugb)/100)
text(1:nrow(ugb),((perUGB[rownames(ugb)]+ugb$Total)/2)+ifelse(abs(perUGB[rownames(ugb)]-ugb$Total)<5000,5000,0),round(perUGB[rownames(ugb)]-ugb$Total))
text(1:nrow(ugb),((perUGB[rownames(ugb)]+ugb$Total)/2)-5000,paste0(round(100*(perUGB[rownames(ugb)]-ugb$Total)/ugb$Total),"%"))
dev.off()

# analytics if there are issues 
# comparing assumed UGB average household size by UGB from the population control versus the average household size from the TAZ level control.

hhUGB <-tapply(per$household_id,per$UGB, function(x) length(unique(x)))
perUGB/hhUGB

# read in taz data
taz <- read.csv("data/tazData.csv",as.is=T,row.names=1)
tazUGBcw <- tapply(cw$UGB_NAME, cw$TAZ, unique)
Check <- unlist(lapply(tazUGBcw,length))
if(length(Check[Check>1])) print(paste("The following TAZs have more than one UGB", paste(Check[Check>1], collapse=", ")))
taz$UGB <- tazUGBcw[rownames(taz)]

HHs <- tapply(rowSums(taz[,paste0("HHSIZE",1:4)]),taz$UGB,sum)

ugb$HHs <- HHs[rownames(ugb)]
ugb$avgHHsize <-  ugb$Total/ugb$HHs 

HHs <- tapply(rowSums(sweep(taz[,paste0("HHSIZE",1:4)],2,c(1:3,4.5),"*")),taz$UGB,sum)/HHs

ugb$TAZinputAvgHHsize <- HHs[rownames(ugb)]

write.csv(ugb,"Ugb_HHsize_Analysis.csv")
```

### Generate the Visitor Population

There is a detailed process to create the [visitor population](Visitor-Population).  

### Combine GQ, GP, and Visitor Populations

