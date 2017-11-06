## 4.4  |  OR-RAMP PROPERTIES FILE

OR-RAMP is controlled by a Java properties file.  The table below identifies, describes, and provides an example for each of the variables expected to be in the properties file.  After initially configuring the travel model, only a handful of these properties will be modified for a typical scenario analysis. The primary use for many of the properties is to facilitate software execution when calibrating the travel model and/or to locate and fix errors. Comments preceded with a pound (#) sign are ignored when reading in the properties file. 

TABLE 4.11 OR-RAMP PROPERTIES FILE 

| Module | Property  | Data Type  | Example  | Purpose  |
|------------------------------------------------------------------------|-------------------------------------------------------------------|------------|----------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Cluster properties: HH manager | RunModel.HouseholdServerAddress | String | 156.75.49.78 | household server address; set automatically by RunModel.bat |
| Cluster properties: HH manager | RunModel.HouseholdServerPort | Integer | 1117 | household server port number |
| Cluster properties: Matrix server | RunModel.MatrixServerAddress | String | 156.75.49.78 | matrix server address; set automatically by RunModel.bat |
| Cluster properties: Matrix server | RunModel.MatrixServerPort | Integer | 1191 | matrix server port number |
|  |  |  |  |  |
| Logging and debugging | Trace  | Boolean | FALSE | True or False whether to trace zones |
| Logging and debugging | Trace.otaz  | Integer | 1638 | Specify which origin taz to trace |
| Logging and debugging | Trace.dtaz  | Integer | 2447 | Specify which destination taz to trace |
| Logging and debugging | Seek  | Boolean | FALSE | True or False whether to seek households |
| Logging and debugging | Process.Debug.HHs.Only  | Boolean | FALSE | True of False whether to debug households |
| Logging and debugging | Debug.Trace.HouseholdIdList | String | 566425 | Specify which household IDs to trace |
| Logging and debugging | run.this.household.only | String | 566425 | Specify that this household ID only will be run through the model |
| Logging and debugging: Tour mode choice   (4.2.4, 4.5.3, 4.3.5, 4.4.4) | TourModeChoice.Save.UtilsAndProbs  | Boolean | TRUE | Save utilities and probabilities in tour mode choice output files |
|  |  |  |  |  |
| Path properties | Project.Directory | String | %project.folder% | File locations specified in the properties file as well as the UEC   DataSheet pages are expressed as relative to this location. |
| Path properties | generic.path | String | %project.folder% | Generic path location |
| Path properties | scenario.path | String | %project.folder% | Scenario location |
| Path properties | skims.path | String | %project.folder%/outputs | Location of skims |
| Path properties | uec.path | String | %project.folder%/uec/ | Location of UECs |
|  |  |  |  |  |
| Scenario properties | mgra.socec.file  | String | /inputs/maz_data_export.csv | location of MAZ land use file |
| Scenario properties: University Model | MajorUniversity.referenceMaz | Integer | 813 | Southern Oregon University MAZ |
| Scenario properties: Trip table creation | occ3plus.purpose.Work  | Float | 3.5 | Specify 3+ occupancy multiplier for trip table creation for Work Purpose |
| Scenario properties: Trip table creation | occ3plus.purpose.University  | Float | 3.5 | Specify 3+ occupancy multiplier for trip table creation for University   Purpose |
| Scenario properties: Trip table creation | occ3plus.purpose.School  | Float | 3.5 | Specify 3+ occupancy multiplier for trip table creation for School   Purpose |
| Scenario properties: Trip table creation | occ3plus.purpose.Escort  | Float | 3.5 | Specify 3+ occupancy multiplier for trip table creation for Escort   Purpose |
| Scenario properties: Trip table creation | occ3plus.purpose.Shop  | Float | 3.5 | Specify 3+ occupancy multiplier for trip table creation for Shop Purpose |
| Scenario properties: Trip table creation | occ3plus.purpose.Maintenance  | Float | 3.5 | Specify 3+ occupancy multiplier for trip table creation for Maintenance   Purpose |
| Scenario properties: Trip table creation | occ3plus.purpose.EatingOut  | Float | 3.5 | Specify 3+ occupancy multiplier for trip table creation for Eating Out   Purpose |
| Scenario properties: Trip table creation | occ3plus.purpose.Visiting  | Float | 3.5 | Specify 3+ occupancy multiplier for trip table creation for Visiting   Purpose |
| Scenario properties: Trip table creation | occ3plus.purpose.Discretionary  | Float | 3.5 | Specify 3+ occupancy multiplier for trip table creation for Discretionary   Purpose |
| Scenario properties: Trip table creation | occ3plus.purpose.WorkBased  | Float | 3.5 | Specify 3+ occupancy multiplier for trip table creation for At-Work Sub   Tour Purpose |
| Scenario properties | aoc.fuel  | Double | 13.5 | Fuel cost per mile |
| Scenario properties | aoc.maintenance | Double | 6.3 | Maintenance cost per mile |
| Scenario Properties: HH Manager | HouseholdManager.MinValueOfTime | Float | 1 | Distributed person VOT settings |
| Scenario Properties: HH Manager | HouseholdManager.MaxValueOfTime  | Float | 50 | Distributed person VOT settings |
| Scenario Properties: HH Manager | HouseholdManager.MeanValueOfTime.Values  | String | 6.01, 8.81, 10.44, 12.86 | Distributed person VOT settings |
| Scenario Properties: HH Manager | HouseholdManager.MeanValueOfTime.Income.Limits  | String | 30000, 60000, 100000 | Distributed person VOT settings |
| Scenario Properties: HH Manager | HouseholdManager.Mean.ValueOfTime.Multiplier.Mu | Float | 0.684 | Distributed person VOT settings |
| Scenario Properties: HH Manager | HouseholdManager.ValueOfTime.Lognormal.Sigma  | Float | 0.87 | Distributed person VOT settings |
| Scenario Properties: HH Manager | HouseholdManager.HH.ValueOfTime.Multiplier.Under18 | Float | 0.66667 | Distributed person VOT settings |
| Scenario Properties: HH Manager | HouseholdManager.MinValueOfTime | Float | 1 | Distributed person VOT settings |
| Scenario properties | mgra.useExternals | Boolean | FALSE | Use externals for MGRA |
|  |  |  |  |  |
| Core model run properties | Model.Random.Seed  | Integer | 1 | Starting value for model random seed number (added to household IDs to   create unique random number for each household) |
| Core model run: Accessibility | acc.read.input.file  | Boolean | FALSE | Read the accessibilities as input instead of running the module |
| Core model run: JPPF | distributed.task.packet.size  | Integer | 200 | JPPF distributed task packet size |
| Core model run: HH Manager | RunModel.RestartWithHhServer  | String | none | model can be restarted with certain files already generated…..values   include 'none' (run whole model), 'uwsl', 'ao', 'stf' |
| Core model run: Pre AO (2.1) | RunModel.PreAutoOwnership  | Boolean | TRUE | True or False whether to run this model component |
| Core model run: Work/school location   (2.2) | RunModel.UsualWorkAndSchoolLocationChoice  | Boolean | TRUE | True or False whether to run this model component |
| Core model run: Final AO (3.2) | RunModel.AutoOwnership  | Boolean | TRUE | True or False whether to run this model component |
| Core model run: Transponder Choice | RunModel.TransponderChoice  | Boolean | TRUE | True or False whether to run this model component |
| Core model run: Free parking | RunModel.FreeParking  | Boolean | TRUE | True or False whether to run this model component |
| Core   model run: CDAP (4.1) | RunModel.CoordinatedDailyActivityPattern  | Boolean | TRUE | True or False whether to   run this model component |
| Core   model run: MTF (4.2.1) | RunModel.IndividualMandatoryTourFrequency  | Boolean | TRUE | True or False whether to   run this model component |
| Core   model run: Mandatory tourmode (4.2.4) | RunModel.MandatoryTourModeChoice  | Boolean | TRUE | True or False whether to   run this model component |
| Core   model run: Mandatory TOD (4.2.2) | RunModel.MandatoryTourDepartureTimeAndDuration  | Boolean | TRUE | True or False whether to   run this model component |
| Core model run: JTF (4.3.1) | RunModel.JointTourFrequency  | Boolean | TRUE | True or False whether to run this model component |
| Core model run: Joint destination (4.3.3) | RunModel.JointTourLocationChoice  | Boolean | TRUE | True or False whether to run this model component |
| Core model run: Joint TOD (4.3.4) | RunModel.JointTourDepartureTimeAndDuration  | Boolean | TRUE | True or False whether to run this model component |
| Core model run: Joint mode (4.3.5) | RunModel.JointTourModeChoice  | Boolean | TRUE | True or False whether to run this model component |
| Core model run: Indi non-mand freq   (4.4.1) | RunModel.IndividualNonMandatoryTourFrequency  | Boolean | TRUE | True or False whether to run this model component |
| Core model run: Indi non-mand destination   (4.4.2) | RunModel.IndividualNonMandatoryTourLocationChoice  | Boolean | TRUE | True or False whether to run this model component |
| Core model run: Indi non-mand TOD (4.4.3) | RunModel.IndividualNonMandatoryTourDepartureTimeAndDuration  | Boolean | TRUE | True or False whether to run this model component |
| Core model run: Indi non-mand mode   (4.4.4) | RunModel.IndividualNonMandatoryTourModeChoice  | Boolean | TRUE | True or False whether to run this model component |
| Core model run: Atwork freq (4.5.1) | RunModel.AtWorkSubTourFrequency  | Boolean | TRUE | True or False whether to run this model component |
| Core model run: Atwork destination   (4.5.4) | RunModel.AtWorkSubTourLocationChoice  | Boolean | TRUE | True or False whether to run this model component |
| Core model run: Atwork TOD (4.5.2) | RunModel.AtWorkSubTourDepartureTimeAndDuration  | Boolean | TRUE | True or False whether to run this model component |
| Core model run: Atwork mode (4.5.3) | RunModel.AtWorkSubTourModeChoice  | Boolean | TRUE | True or False whether to run this model component |
| Core model run: Stop freq (5.1) | RunModel.StopFrequency  | Boolean | TRUE | True or False whether to run this model component |
| Core model run: Stop freq (5.3) | RunModel.StopLocation  | Boolean | TRUE | True or False whether to run this model component |
|  |  |  |  |  |
| Core model run: Usual workplace/school   (2.2) | uwsl.use.new.soa  | Boolean | FALSE | true or false whether to use new soa for the work/school DC model |
| Core model run: Non-mandatory destination   (4.3.3, 4.4.2) | nmdc.use.new.soa  | Boolean | FALSE | true or false whether to use new soa for the non-mandatory DC models |
| Core model run: Stop location (5.3) | slc.use.new.soa  | Boolean | FALSE | true or false whether to use new soa for the stop location chocie models |
| Core model run: Usual workplace/school   (2.2) | uwsl.run.workLocChoice  | Boolean | TRUE | True or False whether to run this model component |
| Core model run: Usual workplace/school   (2.2) | uwsl.run.schoolLocChoice  | Boolean | TRUE | True or False whether to run this model component |
| Core model run: Usual workplace/school   (2.2) | uwsl.write.results  | Boolean | TRUE | True of False whether to write out usual work and school location results |
| Core model run: Usual workplace/school   (2.2) | uwsl.ShadowPricing.Work.MaximumIterations  | Integer | 1 | maximum number of iterations for work shadow price |
| Core model run: Usual workplace/school   (2.2) | uwsl.ShadowPricing.School.MaximumIterations  | Integer | 1 | maximum number of iterations for school shadow price |
| Core model run: Usual workplace/school   (2.2) | uwsl.ShadowPricing.OutputFile  | String | output/ShadowPricingOutput.csv | output file name for shadow price |
| Core model run: Matrix manager | RunModel.Clear.MatrixMgr.At.Start | Boolean | FALSE | Clear matrix manager at the start of run? |
|  |  |  |  |  |
| Input properties | maz.tap.tapLines | String | outputs/tapLines.csv | TAP lines file |
| Input properties | maz.tap.distance.file | String | outputs/tap2maz_Walk.csv | TAP to MAZ distances file |
| Input properties | maz.maz.distance.file | String | outputs/maz2maz_Walk.csv | MAZ to MAZ walk distances file |
| Input properties | maz.maz.bike.distance.file | String | outputs/maz2maz_Bike.csv | MAZ to MAZ bike distances file |
| Input properties: Population synthesis   (1) | PopulationSynthesizer.InputToCTRAMP.HouseholdFile  | String | input/households.csv | location of popsyn households file |
| Input properties: Population synthesis   (1) | PopulationSynthesizer.InputToCTRAMP.PersonFile  | String | input/persons.csv | location of popsyn persons file |
|  |  |  |  |  |
| Output properties | Results.WriteDataToFiles | Boolean | TRUE | write data to files? |
| Output properties | Results.HouseholdDataFile  | String | output/householdData.csv | output name of household data file |
| Output properties | Results.PersonDataFile  | String | output/personData.csv | output name of person data file |
| Output properties | Results.IndivTourDataFile  | String | output/indivTourData.csv | output name of individual tour data file |
| Output properties | Results.JointTourDataFile  | String | output/jointTourData.csv | output name of joint tour data file |
| Output properties | Results.IndivTripDataFile  | String | output/indivTripData.csv | output name of individual trip data file |
| Output properties | Results.JointTripDataFile  | String | output/jointTripData.csv | output name of joint trip data file |
| Output properties | Results.CBDFile  | String | output/cbdParking.csv | output name of CBD parking file |
| Output properties | Results.PNRFile  | String | output/pnrParking.csv | output name of PNR parking file |
| Output properties | Results.WriteDataToDatabase  | Boolean | FALSE | write data to a database (does not currently work) |
| Output properties | Results.HouseholdTable  | String | household_data | output name of household data file in database |
| Output properties | Results.PersonTable  | String | person_data | output name of person data file in database |
| Output properties | Results.IndivTourTable  | String | indiv_tour_data | output name of individual tour data file in database |
| Output properties | Results.JointTourTable  | String | joint_tour_data | output name of joint tour data file in database |
| Output properties | Results.IndivTripTable  | String | indiv_trip_data | output name of individual trip data file in database |
| Output properties | Results.JointTripTable  | String | joint_trip_data | output name of joint trip data file in database |
| Output properties | Results.AutoTripMatrix  | String | output/autoTrips | output name of auto trip matrix |
| Output properties | Results.TranTripMatrix  | String | output/tranTrips | output name of transit trip matrix |
| Output properties | Results.NMotTripMatrix  | String | output/nmotTrips | output name of non-motorized trip matrix |
| Output properties | Results.OthrTripMatrix  | String | output/othrTrips | output name of other modes trip matrix |
| Output properties | Results.PNRFile  | String | output/PNRByTAP_Vehicles.csv | output name of PNR by TAP Vehicle Trip file |
| Output properties | Results.CBDFile  | String | output/CBDByMGRA_Vehicles.csv | output name of CBD by MGRA Vehicle Trip file |
| Output properties: AO (3.2) | Results.AutoOwnership | String | output/aoResults.csv | auto ownership output file name and location |
| Output properties: AO (3.2) | read.pre.ao.results | Boolean | FALSE | read in the old pre-auto ownership results file |
| Output properties: AO (3.2) | read.pre.ao.filename | String | output/aoResults_pre.csv | pre auto ownership output file nAme and location |
| Output properties: Work/school location   (2.2) | Results.UsualWorkAndSchoolLocationChoice | String | output/wsLocResults.csv | usual work and school location output file name and location |
| Output properties: Work/school location   (2.2) | read.uwsl.results | Boolean | FALSE | Read in the old uwsl results? |
| Output properties: Work/school location   (2.2) | read.uwsl.filename | String | output/wsLocResults_1.csv | old uwsl result file name and location to read in |
| Output properties: Work/school location   (2.2) | workSchoolSegments.definitions | String | workSchoolSegments.definitions | Work school segment definitions file |
|  |  |  |  |  |
| Core model UECs: Accessibility | acc.uec.file  | String | %project.folder%/uec/Accessibilities.xls | Accessibilities.xls location |
| Core model UECs: Accessibility | acc.data.page  | Integer | 0 | Accessibilities data page |
| Core model UECs: Accessibility | acc.transit.offpeak.page  | Integer | 1 | Accessibilities offpeak page |
| Core model UECs: Accessibility | acc.transit.peak.page  | Integer | 2 | Accessibilities peak page |
| Core model UECs: Accessibility | acc.transit.walkaccess.page  | Integer | 3 | Accessibilities walk access page |
| Core model UECs: Accessibility | acc.transit.driveaccess.page  | Integer | 4 | Accessibilities drive access page |
| Core model UECs: Accessibility | acc.sov.offpeak.page  | Integer | 5 | Accessibilities SOV offpeak |
| Core model UECs: Accessibility | acc.sov.peak.page  | Integer | 6 | Accessibilities SOV peak |
| Core model UECs: Accessibility | acc.hov.offpeak.page  | Integer | 7 | Accessibilities HOV offpeak |
| Core model UECs: Accessibility | acc.hov.peak.page  | Integer | 8 | Accessibilities HOV peak |
| Core model UECs: Accessibility | acc.nonmotorized.page  | Integer | 9 | Accessibilities non-motorized |
| Core model UECs: Accessibility | acc.constants.page  | Integer | 10 | Accessibilities constants |
| Core model UECs: Accessibility | acc.sizeTerm.page  | Integer | 11 | Accessibilities size terms |
| Core model UECs: Accessibility | acc.schoolSizeTerm.page  | Integer | 12 | Accessibilities school size terms |
| Core model UECs: Accessibility | acc.workerSizeTerm.page  | Integer | 13 | Accessibilities worker size terms |
| Core model UECs: Accessibility | acc.dcUtility.uec.file  | String | %project.folder%/uec/Accessibilities_DC.xls | Accessibilities_DC.xls location |
| Core model UECs: Accessibility | acc.dcUtility.data.page  | Integer | 0 | DC Accessibilities data page |
| Core model UECs: Accessibility | acc.dcUtility.page  | Integer | 1 | DC Accessibilities utility page |
| Core model UECs: Accessibility | accessibility.alts.file  | String | Acc_alts.csv | Accessibilities alternatives |
| Core model UECs: Accessibility | acc.output.file  | String | input/accessibilities.csv | Accessibilities.csv location |
| Core model UECs: Accessibility | acc.mandatory.uec.file  | String | %project.folder%/uec/MandatoryAccess.xls | MandatoryAccess.xls location |
| Core model UECs: Accessibility | acc.mandatory.data.page  | Integer | 0 | Mandatory Access data page |
| Core model UECs: Accessibility | acc.mandatory.auto.page  | Integer | 1 | Mandatory Access auto page |
| Core model UECs: Accessibility | acc.mandatory.autoLogsum.page  | Integer | 2 | Mandatory Access autoLogsum page |
| Core model UECs: Accessibility | acc.mandatory.bestWalkTransit.page  | Integer | 3 | Mandatory Access best Walk Transit page |
| Core model UECs: Accessibility | acc.mandatory.bestDriveTransit.page  | Integer | 4 | Mandatory Access best Drive Transit page |
| Core model UECs: Accessibility | acc.mandatory.transitLogsum.page  | Integer | 5 | Mandatory Access transit logsum page |
| Core model UECs: Accessibility |  |  |  |  |
| Core model UECs: Accessibility | acc.jppf | Boolean | FALSE | Run Accessibilities calculation with JPPF |
| Core model UECs: Accessibility | acc.without.jppf.numThreads | Boolean | FALSE | Run Accessibilities calculation with JPPF |
| Core model UECs: Accessibility | acc.destination.sampleRate | Double | 1 | Sample destinations to improve runtimes |
| Core model UECs: Accessibility | acc.jppf.packet.size | Integer | 100 | Accessibilities calculation with JPPF packet size (zone) |
| Core model UECs: AO (3.2) | ao.uec.file  | String | AutoOwnership.xls | File name of auto ownership UEC |
| Core model UECs: AO (3.2) | ao.data.page  | Integer | 0 | Auto ownership UEC data page |
| Core model UECs: AO (3.2) | ao.model.page  | Integer | 1 | Auto ownership UEC utility page |
| Core model UECs: Work/school location   (2.2) | uwsl.dc.uec.file  | String | TourDestinationChoice.xls | File Name of Tour Destination Choice UEC |
| Core model UECs: Work/school location   (2.2) | uwsl.dc2.uec.file  | String | TourDestinationChoice2.xls | File Name of Tour Destination Choice 2 UEC |
| Core model UECs: Work/school location   (2.2) | uwsl.soa.uec.file  | String | DestinationChoiceAlternativeSample.xls | File Name of Destination Choice Alternative Sample UEC |
| Core model UECs: Work/school location   (2.2) | uwsl.soa.alts.file  | String | DestinationChoiceAlternatives.csv | File name of the alternatives (MGRAs) available to the destination choice   models (part of the model design; this should not be changed) |
| Core model UECs: Work/school location   (2.2) | uwsl.work.soa.SampleSize  | Integer | 30 | Sample size of Work Destination Choice |
| Core model UECs: Work/school location   (2.2) | uwsl.school.soa.SampleSize  | Integer | 30 | Sample size of School Destination Choice |
| Core model UECs: Work/school location   (2.2) | work.soa.uec.file  | String | TourDcSoaDistance.xls | File Name of Tour Distance DC SOA UEC for Work Purpose, includes TAZ Size   in the expressions |
| Core model UECs: Work/school location   (2.2) | work.soa.uec.data  | Integer | 0 | Work Tour Distance SOA UEC data page |
| Core model UECs: Work/school location   (2.2) | work.soa.uec.model  | Integer | 1 | Work Tour Distance SOA UEC utility page |
| Core model UECs: Work/school location   (2.2) | univ.soa.uec.file  | String | TourDcSoaDistanceNoSchoolSize.xls | File Name of Tour Distance DC SOA UEC for School Purpose; school purposes   do not include TAZ Size in the expressions so that the utilities can be   stored as exponentiated distance utility matrices for university, and then   multiplied by the university segment size terms |
| Core model UECs: Work/school location   (2.2) | univ.soa.uec.data  | Integer | 0 | University Tour Distance SOA UEC data page |
| Core model UECs: Work/school location   (2.2) | univ.soa.uec.model  | Integer | 1 | University Tour Distance SOA UEC utility page |
| Core model UECs: Work/school location   (2.2) | hs.soa.uec.file  | String | TourDcSoaDistanceNoSchoolSize.xls | File Name of Tour Distance DC SOA UEC for School Purpose; school purposes   do not include TAZ Size in the expressions so that the utilities can be   stored as exponentiated distance utility matrices for high school, and then   multiplied by the high school segment size terms |
| Core model UECs: Work/school location   (2.2) | hs.soa.uec.data  | Integer | 0 | High School Tour Distance SOA UEC data page |
| Core model UECs: Work/school location   (2.2) | hs.soa.uec.model  | Integer | 2 | High School Tour Distance SOA UEC utility page |
| Core model UECs: Work/school location   (2.2) | gs.soa.uec.file  | String | TourDcSoaDistanceNoSchoolSize.xls | File Name of Tour Distance DC SOA UEC for School Purpose; school purposes   do not include TAZ Size in the expressions so that the utilities can be   stored as exponentiated distance utility matrices for grade school, and then   multiplied by the grade school segment size terms |
| Core model UECs: Work/school location   (2.2) | gs.soa.uec.data  | Integer | 0 | Grade School Tour Distance SOA UEC data page |
| Core model UECs: Work/school location   (2.2) | gs.soa.uec.model  | Integer | 3 | Grade School Tour Distance SOA UEC utility page |
| Core model UECs: Work/school location   (2.2) | ps.soa.uec.file  | String | TourDcSoaDistanceNoSchoolSize.xls | File Name of Tour Distance DC SOA UEC for School Purpose; school purposes   do not include TAZ Size in the expressions so that the utilities can be   stored as exponentiated distance utility matrices for preschool, and then   multiplied by the preschool segment size terms |
| Core model UECs: Work/school location   (2.2) | ps.soa.uec.data  | Integer | 0 | Preschool Tour Distance SOA UEC data page |
| Core model UECs: Work/school location   (2.2) | ps.soa.uec.model  | Integer | 4 | Prescehool Tour Distance SOA UEC utility page |
|  |  |  |  |  |
| Core model UECs: Work/school location   (2.2) | UsualWorkLocationChoice.ShadowPrice.Input.File  | String | input/ShadowPricingOutput_work_39.csv | File Name Work Location shadow price |
| Core model UECs: Work/school location   (2.2) | UsualSchoolLocationChoice.ShadowPrice.Input.File  | String | input/ShadowPricingOutput_school_19.csv | File Name School Location shadow price |
|  |  |  |  |  |
| Core model UECs: Transponder choice | tc.choice.avgtts.file  | String | input/tc_avgtt.csv | File name of average travel times for transponder ownership |
| Core model UECs: Transponder choice | tc.uec.file  | String | TransponderOwnership.xls | File name of transponder ownership UEC |
| Core model UECs: Transponder choice | tc.data.page  | Integer | 0 | Transponder ownership UEC data page |
| Core model UECs: Transponder choice | tc.model.page  | Integer | 1 | Transponder ownership UEC utility page |
| Core model UECs: Free parking choice |  |  |  |  |
| Core model UECs: Free parking choice | fp.uec.file  | String | ParkingProvision.xls | File name of parking provision UEC |
| Core model UECs: Free parking choice | fp.data.page  | Integer | 0 | Parking Provision UEC data page |
| Core model UECs: Free parking choice | fp.model.page  | Integer | 1 | Parking Provision UEC utility page |
|  |  |  |  |  |
| Core model UECs: CDAP (4.1) | cdap.uec.file  | String | CoordinatedDailyActivityPattern.xls | File name of CDAP UEC |
| Core model UECs: CDAP (4.1) | cdap.data.page  | Integer | 0 | CDAP UEC data page |
| Core model UECs: CDAP (4.1) | cdap.one.person.page  | Integer | 1 | CDAP UEC utility for one person page |
| Core model UECs: CDAP (4.1) | cdap.two.person.page  | Integer | 2 | CDAP UEC utility for 2 persons page |
| Core model UECs: CDAP (4.1) | cdap.three.person.page  | Integer | 3 | CDAP UEC utility for 3 persons page |
| Core model UECs: CDAP (4.1) | cdap.all.person.page  | Integer | 4 | CDAP UEC utility for All member interation page |
| Core model UECs: CDAP (4.1) | cdap.joint.page  | Integer | 5 | CDAP UEC utility for joint tours page |
| Core model UECs: MTF (4.2.1) | imtf.uec.file  | String | MandatoryTourFrequency.xls | File name of Mandatory tour frequency UEC |
| Core model UECs: MTF (4.2.1) | imtf.data.page  | Integer | 0 | Mandatory tour frequency UEC data page |
| Core model UECs: MTF (4.2.1) | imtf.model.page  | Integer | 1 | mandatory tour frequency UEC utility page |
| Core model UECs: non-mand tour DC (4.3.3,   4.4.2, 4.5.4) | nonSchool.soa.uec.file  | String | TourDcSoaDistance.xls | File Name of Tour Distance DC SOA UEC for Non Work/School Purposes,   includes TAZ Size in the expressions |
| Core model UECs: non-mand tour DC (4.3.3,   4.4.2, 4.5.4) | escort.soa.uec.data  | Integer | 0 | Escort Tour Distance SOA UEC data page |
| Core model UECs: non-mand tour DC   sampling (4.3.3, 4.4.2, 4.5.4) | escort.soa.uec.model  | Integer | 2 | Escort Tour Distance SOA UEC utility page |
| Core model UECs: non-mand tour DC   sampling (4.3.3, 4.4.2, 4.5.4) | other.nonman.soa.uec.data  | Integer | 0 | Other Non-mandatory Tour Distance SOA UEC data page |
| Core model UECs: non-mand tour DC   sampling (4.3.3, 4.4.2, 4.5.4) | other.nonman.soa.uec.model  | Integer | 3 | Other Non-mandatory Tour Distance SOA UEC utility page |
| Core model UECs: non-mand tour DC   sampling (4.3.3, 4.4.2, 4.5.4) | atwork.soa.uec.data  | Integer | 0 | At-Work Sub-Tour Distance SOA UEC data page |
| Core model UECs: non-mand tour DC   sampling (4.3.3, 4.4.2, 4.5.4) | atwork.soa.uec.model  | Integer | 4 | At-Work Sub-Tour Distance SOA UEC utility page |
| Core model UECs: non-mand tour DC   sampling (4.3.3, 4.4.2, 4.5.4) | soa.taz.dist.alts.file  | String | SoaTazDistAlts.csv | File name of Sample of Alternatives of TAZs |
| Core model UECs: non-mand tour DC   sampling (4.3.3, 4.4.2, 4.5.4) |  |  |  |  |
| Core model UECs: non-mand tour DC   sampling (4.3.3, 4.4.2, 4.5.4) | nmdc.dist.alts.file  | String | NonMandatoryTlcAlternatives.csv | File name of non-mandatory tour alternatives |
| Core model UECs: non-mand tour DC   sampling (4.3.3, 4.4.2, 4.5.4) | nmdc.soa.alts.file  | String | DestinationChoiceAlternatives.csv | File name of the alternatives (MGRAs) available to the destination choice   models (part of the model design; this should not be changed) |
| Core model UECs: non-mand tour DC   sampling (4.3.3, 4.4.2, 4.5.4) | nmdc.soa.SampleSize  | Integer | 30 | Sample size of non-mandatory Destination choice |
| Core model UECs: non-mand tour DC (4.3.3,   4.4.2, 4.5.4) | nmdc.uec.file2  | String | TourDestinationChoice2.xls | File Name of Tour Destination Choice 2 UEC |
| Core model UECs: non-mand tour DC (4.3.3,   4.4.2, 4.5.4) | nmdc.uec.file  | String | TourDestinationChoice.xls | File Name of Tour Destination Choice UEC |
| Core model UECs: non-mand tour DC (4.3.3,   4.4.2, 4.5.4) | nmdc.data.page  | Integer | 0 | Non-mandatory Tour DC UEC data page |
| Core model UECs: non-mand tour DC (4.3.3,   4.4.2, 4.5.4) | nmdc.escort.model.page  | Integer | 7 | Escort Tour Destination Choice UEC utility page |
| Core model UECs: non-mand tour DC (4.3.3,   4.4.2, 4.5.4) | nmdc.shop.model.page  | Integer | 8 | Shop Tour Destination Choice UEC utility page |
| Core model UECs: non-mand tour DC (4.3.3,   4.4.2, 4.5.4) | nmdc.maint.model.page  | Integer | 9 | Maintenance Tour Destination Choice UEC utility page |
| Core model UECs: non-mand tour DC (4.3.3,   4.4.2, 4.5.4) | nmdc.eat.model.page  | Integer | 10 | Eating Out Tour Destination Choice UEC utility page |
| Core model UECs: non-mand tour DC (4.3.3,   4.4.2, 4.5.4) | nmdc.visit.model.page  | Integer | 11 | Visiting Tour Destination Choice UEC utility page |
| Core model UECs: non-mand tour DC (4.3.3,   4.4.2, 4.5.4) | nmdc.discr.model.page  | Integer | 12 | Discretionary Tour Destination Choice UEC utility page |
| Core model UECs: non-mand tour DC (4.3.3,   4.4.2, 4.5.4) | nmdc.atwork.model.page  | Integer | 13 | At-Work Sub-Tour Destination Choice UEC utility page |
| Core model UECs: non-mand tour DC (4.3.3,   4.4.2, 4.5.4) | nmdc.soa.uec.file  | String | DestinationChoiceAlternativeSample.xls | File Name of Destination Choice Alternative Sample UEC |
| Core model UECs: non-mand tour DC (4.3.3,   4.4.2, 4.5.4) | nmdc.soa.data.page  | Integer | 0 | Non-mandatory TOUR SOA UEC data page |
| Core model UECs: non-mand tour DC (4.3.3,   4.4.2, 4.5.4) | nmdc.soa.escort.model.page  | Integer | 6 | Escort TOUR SOA UEC utility page |
| Core model UECs: non-mand tour DC (4.3.3,   4.4.2, 4.5.4) | nmdc.soa.shop.model.page  | Integer | 7 | Shop TOUR SOA UEC utility page |
| Core model UECs: non-mand tour DC (4.3.3,   4.4.2, 4.5.4) | nmdc.soa.maint.model.page  | Integer | 7 | Maintenance TOUR SOA UEC utility page |
| Core model UECs: non-mand tour DC (4.3.3,   4.4.2, 4.5.4) | nmdc.soa.eat.model.page  | Integer | 7 | Eating Out TOUR SOA UEC utility page |
| Core model UECs: non-mand tour DC (4.3.3,   4.4.2, 4.5.4) | nmdc.soa.visit.model.page  | Integer | 7 | Visiting TOUR SOA UEC utility page |
| Core model UECs: non-mand tour DC (4.3.3,   4.4.2, 4.5.4) | nmdc.soa.discr.model.page  | Integer | 7 | Discretionary TOUR SOA UEC utility page |
| Core model UECs: non-mand tour DC (4.3.3,   4.4.2, 4.5.4) | nmdc.soa.atwork.model.page  | Integer | 8 | At-Work Sub-Tour SOA UEC utility page |
|  |  |  |  |  |
| Core model UECs: Tour mode (4.2.4, 4.5.3,   4.3.5, 4.4.4) | tourModeChoice.uec.file  | String | TourModeChoice.xls | File name of Tour Mode choice UEC |
| Core model UECs: Tour mode (4.2.4, 4.5.3,   4.3.5, 4.4.4) | tourModeChoice.maint.model.page  | Integer | 4 | Maintenance Tour Mode Choice UEC utility page |
| Core model UECs: Tour mode (4.2.4, 4.5.3,   4.3.5, 4.4.4) | tourModeChoice.discr.model.page  | Integer | 5 | Discretionary Tour Mode Choice UEC utility page |
| Core model UECs: Tour mode (4.2.4, 4.5.3,   4.3.5, 4.4.4) | tourModeChoice.atwork.model.page  | Integer | 6 | At-Work Sub-Tour Mode Choice UEC utility page |
|  |  |  |  |  |
| Core model UECs: TOD (4.2.2, 4.5.2,   4.3.4, 4.4.3) | departTime.uec.file  | String | TourDepartureAndDuration.xls | File name of Tour TOD Choice UEC |
| Core model UECs: TOD (4.2.2, 4.5.2,   4.3.4, 4.4.3) | departTime.data.page  | Integer | 0 | Tour TOD Choice UEC data page |
| Core model UECs: TOD (4.2.2, 4.5.2,   4.3.4, 4.4.3) | departTime.work.page  | Integer | 1 | Work Tour TOD Choice UEC utility page |
| Core model UECs: TOD (4.2.2, 4.5.2,   4.3.4, 4.4.3) | departTime.univ.page  | Integer | 2 | University Tour TOD Choice UEC utility page |
| Core model UECs: TOD (4.2.2, 4.5.2,   4.3.4, 4.4.3) | departTime.school.page  | Integer | 3 | School Tour TOD Choice UEC utility page |
| Core model UECs: TOD (4.2.2, 4.5.2,   4.3.4, 4.4.3) | departTime.escort.page  | Integer | 4 | Escort Tour TOD Choice UEC utility page |
| Core model UECs: TOD (4.2.2, 4.5.2,   4.3.4, 4.4.3) | departTime.shop.page  | Integer | 5 | Shop Tour TOD Choice UEC utility page |
| Core model UECs: TOD (4.2.2, 4.5.2,   4.3.4, 4.4.3) | departTime.maint.page  | Integer | 6 | Maintenance Tour TOD Choice UEC utility page |
| Core model UECs: TOD (4.2.2, 4.5.2,   4.3.4, 4.4.3) | departTime.eat.page  | Integer | 7 | Eating Out Tour TOD Choice UEC utility page |
| Core model UECs: TOD (4.2.2, 4.5.2,   4.3.4, 4.4.3) | departTime.visit.page  | Integer | 8 | Visiting Tour TOD Choice UEC utility page |
| Core model UECs: TOD (4.2.2, 4.5.2,   4.3.4, 4.4.3) | departTime.discr.page  | Integer | 9 | Discretionary Tour TOD Choice UEC utility page |
| Core model UECs: TOD (4.2.2, 4.5.2,   4.3.4, 4.4.3) | departTime.atwork.page  | Integer | 10 | At-Work Sub-Tour TOD Choice UEC utility page |
| Core model UECs: TOD (4.2.2, 4.5.2,   4.3.4, 4.4.3) | departTime.alts.file  | String | DepartureTimeAndDurationAlternatives.csv | File name of Departure time and duration alternatives |
| Core model UECs: JTF (4.3.1) | jtfcp.uec.file  | String | JointTourFrequency.xls | File name of Joint Tour Frequency UEC |
| Core model UECs: JTF (4.3.1) | jtfcp.alternatives.file  | String | JointAlternatives.csv | File name of joint tour alternatives by purpose and party composition   combinations |
| Core model UECs: JTF (4.3.1) | jtfcp.data.page  | Integer | 0 | Joint Tour Frequency UEC data page |
| Core model UECs: JTF (4.3.1) | jtfcp.freq.comp.page  | Integer | 1 | Joint Tour Frequency UEC utility composition page |
| Core model UECs: JTF (4.3.1) | jtfcp.participate.page  | Integer | 2 | Joint Tour Frequency UEC utility participation page |
| Core model UECs: non-mand freq (4.4.1) | inmtf.uec.file  | String | NonMandatoryIndividualTourFrequency.xls | File name of Individual non-mandatory tour frequency UEC |
| Core model UECs: non-mand freq (4.4.1) | inmtf.FrequencyExtension.ProbabilityFile  | String | IndividualNonMandatoryTourFrequencyExtensionProbabilities_p1.csv | File name of Individual non-mandatory tour frequency extension   probabilities |
| Core model UECs: non-mand freq (4.4.1) | IndividualNonMandatoryTourFrequency.AlternativesList.InputFile  | String | IndividualNonMandatoryTourFrequencyAlternatives.csv | File name of individual non-mandatory tour frequency alternatives   (combinations) |
| Core model UECs: non-mand freq (4.4.1) | inmtf.data.page  | Integer | 0 | Individual Non-mandatory tour frequency UEC data page |
| Core model UECs: non-mand freq (4.4.1) | inmtf.perstype1.page  | Integer | 1 | Individual Non-mandatory tour frequency UEC utility for Full time workers   page |
| Core model UECs: non-mand freq (4.4.1) | inmtf.perstype2.page  | Integer | 2 | Individual Non-mandatory tour frequency UEC utility for Part time workers   page |
| Core model UECs: non-mand freq (4.4.1) | inmtf.perstype3.page  | Integer | 3 | Individual Non-mandatory tour frequency UEC utility for University   students page |
| Core model UECs: non-mand freq (4.4.1) | inmtf.perstype4.page  | Integer | 4 | Individual Non-mandatory tour frequency UEC utility for Non-workers page |
| Core model UECs: non-mand freq (4.4.1) | inmtf.perstype5.page  | Integer | 5 | Individual Non-mandatory tour frequency UEC utility for Retirees page |
| Core model UECs: non-mand freq (4.4.1) | inmtf.perstype6.page  | Integer | 6 | Individual Non-mandatory tour frequency UEC utility for Driving students   page |
| Core model UECs: non-mand freq (4.4.1) | inmtf.perstype7.page  | Integer | 7 | Individual Non-mandatory tour frequency UEC utility for Pre-driving   students page |
| Core model UECs: non-mand freq (4.4.1) | inmtf.perstype8.page  | Integer | 8 | Individual Non-mandatory tour frequency UEC utility for Preschool   students page |
| Core model UECs: at-work subtour freq   (4.5.1) | awtf.uec.file  |  | AtWorkSubtourFrequency.xls | File name of at-work sub-tour frequency UEC |
| Core model UECs: at-work subtour freq   (4.5.1) | awtf.data.page  | Integer | 0 | At-Work Sub-Tour Frequency UEC Data page |
| Core model UECs: at-work subtour freq   (4.5.1) | awtf.model.page  | Integer | 1 | At-Work Sub-Tour Frequency UEC Utility page |
| Core model UECs: Stop freq (5.1) | stf.uec.file  | String | StopFrequency.xls | File name of Stop Frequency UEC |
| Core model UECs: Stop freq (5.1) | stf.purposeLookup.proportions  | String | StopPurposeLookupProportions.csv | File name of Stop Purpose Lookup proportions |
| Core model UECs: Stop freq (5.1) | stf.data.page  | Integer | 0 | Stop Frequency UEC data page |
| Core model UECs: Stop freq (5.1) | stf.work.page  | Integer | 1 | Stop Frequency for Work Tour UEC utility page |
| Core model UECs: Stop freq (5.1) | stf.univ.page  | Integer | 2 | Stop Frequency for University Tour UEC utility page |
| Core model UECs: Stop freq (5.1) | stf.school.page  | Integer | 3 | Stop Frequency for School Tour UEC utility page |
| Core model UECs: Stop freq (5.1) | stf.escort.page  | Integer | 4 | Stop Frequency for Escort Tour UEC utility page |
| Core model UECs: Stop freq (5.1) | stf.shop.page  | Integer | 5 | Stop Frequency for Shop Tour UEC utility page |
| Core model UECs: Stop freq (5.1) | stf.maint.page  | Integer | 6 | Stop Frequency for Maintenance Tour UEC utility page |
| Core model UECs: Stop freq (5.1) | stf.eat.page  | Integer | 7 | Stop Frequency for Eating Out Tour UEC utility page |
| Core model UECs: Stop freq (5.1) | stf.visit.page  | Integer | 8 | Stop Frequency for Visiting Tour UEC utility page |
| Core model UECs: Stop freq (5.1) | stf.discr.page  | Integer | 9 | Stop Frequency for Discretionary Tour UEC utility page |
| Core model UECs: Stop freq (5.1) | stf.subtour.page  | Integer | 10 | Stop Frequency for At-Work Sub-Tour UEC utility page |
| Core model UECs: Stop location (5.3) | slc.uec.file  | String | StopLocationChoice.xls | File Name of Stop Location Choice UEC |
| Core model UECs: Stop location (5.3) | slc.uec.data.page  | Integer | 0 | Stop Location Choice UEC data page |
| Core model UECs: Stop location (5.3) | slc.mandatory.uec.model.page  | Integer | 1 | Stop Location Choice for Mandatory Tours UEC utility page |
| Core model UECs: Stop location (5.3) | slc.maintenance.uec.model.page  | Integer | 2 | Stop Location Choice for Maintenance Tours UEC utility page |
| Core model UECs: Stop location (5.3) | slc.discretionary.uec.model.page  | Integer | 3 | Stop Location Choice for Discretionary Tours UEC utility page |
| Core model UECs: Stop location (5.3) | slc.alts.file  | String | SlcAlternatives.csv | File name of stop location choice alternatives |
| Core model UECs: Stop location (5.3) | slc.soa.alts.file  | String | DestinationChoiceAlternatives.csv | File name of the alternatives (MGRAs) available to the destination choice   models (part of the model design; this should not be changed) |
| Core model UECs: Stop location (5.3) | auto.slc.soa.distance.uec.file  | String | SlcSoaDistanceUtility.xls | File name of Stop Location Sample of Alternatives Choice UEC for   tourmodes other than walk or bike - for transit, availability of stop for   transit is set in java code |
| Core model UECs: Stop location (5.3) | auto.slc.soa.distance.data.page  | Integer | 0 | Stop Location SOA Choice UEC data page |
| Core model UECs: Stop location (5.3) | auto.slc.soa.distance.model.page  | Integer | 1 | Stop Location SOA Choice UEC utility page |
| Core model UECs: Stop location (5.3) | slc.soa.size.uec.file  | String | SlcSoaSize.xls | File Name of Stop Location Choice Size Terms UEC |
| Core model UECs: Stop location (5.3) | slc.soa.size.uec.data.page  | Integer | 0 | Stop Location Choice Size terms UEC data page |
| Core model UECs: Stop location (5.3) | slc.soa.size.uec.model.page  | Integer | 1 | Stop Location Choice Size terms UEC utility page |
| Core model UECs: Stop departure (5.4) | stop.depart.arrive.proportions  | String | StopDepartArriveProportions.csv | File name of Stop Location Time of Day proportions |
| Core model UECs: Trip mode (6.1) | tripModeChoice.uec.file  | String | TripModeChoice.xls | File name of Trip mode choice UEC |
| Core model UECs: Parking location choice | plc.uec.file  | String | ParkLocationChoice.xls | File name of Parking Location Choice UEC |
| Core model UECs: Parking location choice | plc.uec.data.page  | Integer | 0 | Parking Location Choice UEC data page |
| Core model UECs: Parking location choice | plc.uec.model.page  | Integer | 1 | Parking Location Choice UEC utility page |
| Core model UECs: Parking location choice | plc.alts.corresp.file  | String | ParkLocationAlts.csv | File name of parking location alternatives (MAZs) |
| Core model UECs: Parking location choice | plc.alts.file  | String | ParkLocationSampleAlts.csv | File name of parking location sample of alternatives |
| Core model UECs: Parking location choice | mgra.avg.cost.output.file  | String | mgraParkingCost.csv | File name of average parking costs by MAZ |
| Core model UECs: Parking location choice | mgra.avg.cost.trace.zone | Integer | 1814 | MAZ parking cost trace zone |
| Core model UECs: Parking location choice | mgra.max.parking.distance | Integer | 0.75 | Max parking walk distance |
| Core model UECs: Parking location choice | mgra.avg.cost.dist.coeff.work  | Float | -8.6 | Parking location model coefficient for walking distance to destination   for Work purpose |
| Core model UECs: Parking location choice | mgra.avg.cost.dist.coeff.other  | Float | -4.9 | Parking location model coefficient for walking distance to destination   for other purposes |
| Core model UECs: Parking location choice | park.cost.reimb.mean  | Float | -0.05 | Parking location model mean parking cost reimbursement |
| Core model UECs: Parking location choice | park.cost.reimb.std.dev  | Float | 0.54 | Parking location model standard deviation for parking cost reimbursement |
| Core model UECs: Transit path finder | utility.bestTransitPath.uec.file  | String | BestTransitPathUtility.xls | File name of best transit path UEC |
| Core model UECs: Transit path finder | utility.bestTransitPath.data.page  | Integer | 0 | Best Transit Path UEC data page |
| Core model UECs: Transit path finder | utility.bestTransitPath.tapToTap.page  | Integer | 1 | Best Transit Path UEC for TAP to TAP utility page |
| Core model UECs: Transit path finder | utility.bestTransitPath.walkAccess.page  | Integer | 2 | Best Transit Path UEC for Walk Access to Transit utility page |
| Core model UECs: Transit path finder | utility.bestTransitPath.driveAccess.page  | Integer | 3 | Best Transit Path UEC for Drive Access to Transit utility page |
| Core model UECs: Transit path finder | utility.bestTransitPath.walkEgress.page  | Integer | 4 | Best Transit Path UEC for Walk Egress to Transit utility page |
| Core model UECs: Transit path finder | utility.bestTransitPath.driveEgress.page  | Integer | 5 | Best Transit Path UEC for Drive Egress to Transit utility page |
| Core model UECs: Auto skimming | skims.auto.uec.file  | String | AutoSkims.xls | File name of Auto Skims UEC |
| Core model UECs: Auto skimming | skims.auto.data.page  | Integer | 0 | Auto Skims data page |
| Core model UECs: Auto skimming | skims.auto.ea.page  | Integer | 1 | Auto skims Early AM utility page |
| Core model UECs: Auto skimming | skims.auto.am.page  | Integer | 2 | Auto skims AM utility page |
| Core model UECs: Auto skimming | skims.auto.md.page  | Integer | 3 | Auto skims MD utility page |
| Core model UECs: Auto skimming | skims.auto.pm.page  | Integer | 4 | Auto skims PM utility page |
| Core model UECs: Auto skimming | skims.auto.ev.page  | Integer | 5 | Auto skims Evening utility page |
| Core model UECs: TAZ distances | taz.distance.uec.file  | String | tazDistance.xls | File name of TAZ Distance UEC |
| Core model UECs: TAZ distances | taz.distance.data.page  | Integer | 0 | TAZ Distance UEC data page |
| Core model UECs: TAZ distances | taz.od.distance.ea.page  | Integer | 1 | TAZ Distance UEC Early AM utility page |
| Core model UECs: TAZ distances | taz.od.distance.am.page  | Integer | 2 | TAZ Distance UEC AM utility page |
| Core model UECs: TAZ distances | taz.od.distance.md.page  | Integer | 3 | TAZ Distance UEC MD utility page |
| Core model UECs: TAZ distances | taz.od.distance.pm.page  | Integer | 4 | TAZ Distance UEC PM utility page |
| Core model UECs: TAZ distances | taz.od.distance.ev.page  | Integer | 5 | TAZ Distance UEC Evening utility page |
| Core model UECs: Transit skimming | skim.walk.transit.walk.uec.file  | String | WalkTransitWalkSkims.xls | File name of Walk Transit Walk Skims UEC |
| Core model UECs: Transit skimming | skim.walk.transit.walk.data.page  | Integer | 0 | Walk Transit Walk Skims UEC data page |
| Core model UECs: Transit skimming | skim.walk.transit.walk.skim.page  | Integer | 1 | Walk Transit Walk Skims UEC skims page |
| Core model UECs: Transit skimming | skim.walk.transit.walk.sets | Integer | 3 | Walk Transit Walk Skims sets |
| Core model UECs: Transit skimming | skim.walk.transit.walk.skims | Integer | 12 | Walk Transit Walk Skims number of skims |
| Core model UECs: Transit skimming | skim.walk.transit.drive.uec.file  | String | WalkTransitDriveSkims.xls | File name of Walk Transit drive Skims UEC |
| Core model UECs: Transit skimming | skim.walk.transit.drive.data.page  | Integer | 0 | Walk Transit drive Skims UEC data page |
| Core model UECs: Transit skimming | skim.walk.transit.drive.skim.page  | Integer | 1 | Walk Transit drive Skims UEC skims page |
| Core model UECs: Transit skimming | skim.walk.transit.drive.sets | Integer | 3 | Walk Transit drive Skims sets |
| Core model UECs: Transit skimming | skim.walk.transit.drive.skims | Integer | 12 | Walk Transit drive Skims number of skims |
| Core model UECs: Transit skimming | skim.drive.transit.walk.uec.file  | String | DriveTransitWalkSkims.xls | File name of Drive Transit walk Skims UEC |
| Core model UECs: Transit skimming | skim.drive.transit.walk.data.page  | Integer | 0 | Drive Transit walk Skims UEC data page |
| Core model UECs: Transit skimming | skim.drive.transit.walk.skim.page  | Integer | 1 | Drive Transit walk Skims UEC skims page |
| Core model UECs: Transit skimming | skim.drive.transit.walk.sets | Integer | 3 | Drive Transit walk Skims sets |
| Core model UECs: Transit skimming | skim.drive.transit.walk.skims | Integer | 12 | Walk Transit drive Skims number of skims |
| Core model UECs: University tour DC | majorUniversityStudent.tour.destination.uec.filename  | String |  MajorUniversityStudentTourDestinationChoice.xls | UEC |
| Core model UECs: University tour DC | majorUniversityStudent.tour.destination.data.sheet  | Integer | 0 | Data page |
| Core model UECs: University tour DC | majorUniversityStudent.tour.destination.model.sheet  | Integer | 1 | Mode page |
| Core model UECs: University tour DC | majorUniversityStudent.tour.destination.size.sheet  | Integer | 2 | Size terms page |
| Core model UECs: University tour DC | majorUniversityStudent.tour.destination.RNG.offset  | Integer | 234234 | Random number offset |
| Core model UECs: School escorting | school.escort.uec.filename  | String |  SchoolEscorting.xls | UEC |
| Core model UECs: School escorting | school.escort.alts.file  | String |  SchoolEscortingAlts.csv | UEC alts |
| Core model UECs: School escorting | school.escort.data.sheet  | Integer | 0 | Data page |
| Core model UECs: School escorting | school.escort.outbound.model.sheet  | Integer | 1 | Mode page |
| Core model UECs: School escorting | school.escort.inbound.conditonal.model.sheet  | Integer | 2 | Mode page |
| Core model UECs: School escorting | school.escort.outbound.conditonal.model.sheet  | Integer | 3 | Mode page |
| Core model UECs: School escorting | school.escort.RNG.offset  | Integer | 384571483 | Random number offset |
| Core model UECs: University ParkingLot   Choice | UniversityParkingLotChoiceModel.RunModel  | Boolean |  false | Run model  |
| Core model UECs: University ParkingLot   Choice | UniversityParkingLotChoiceModel.UnmetParkingDemand.file  | String |  %project.folder%/outputs/UnmetParkingDemand.csv | Unmet demand output file |
| Core model UECs: University ParkingLot   Choice | UniversityParkingLotChoiceModel.RNG.offset  | Integer | 219421 | RNG offset |
| Core model UECs: University ParkingLot   Choice | UniversityParkingLotChoiceModel.ParkingLots.file  | String |  %project.folder%/inputs/Uni_Parking_Capacity.csv | Parkings lots input file |
| Core model UECs: University ParkingLot   Choice | UniversityParkingLotChoiceModel.TransitConstant  | Float | -0.1 | Transit constant |
| Core model UECs: University ParkingLot   Choice | UniversityParkingLotChoiceModel.SimulationModel  | Boolean |  true | use simulation model |
| Core model UECs: University ParkingLot   Choice | UniversityParkingLotChoiceModel.Util_LD  | Integer | 1 | utility term |
| Core model UECs: University ParkingLot   Choice | UniversityParkingLotChoiceModel.IVTCoefficient  | Float | -0.0424 | IVT coefficient |
| Core model UECs: University ParkingLot   Choice | UniversityParkingLotChoiceModel.ParkingPriceDampingFactor  | Integer | 1 | damping factor |
| Core model UECs: University ParkingLot   Choice | UniversityParkingLotChoiceModel.InformalParkingConstant  | Array |  -1.1,-0.1,0 | informal parking constant faculty\staff, students, and visitors |
| Core model UECs: University ParkingLot   Choice | UniversityParkingLotChoiceModel.SpaceTypesConstants.facultyStaff  | Array |  0,-3.0,-5.0 | space type constants faculty\staff, students, and visitors |
| Core model UECs: University ParkingLot   Choice | UniversityParkingLotChoiceModel.SpaceTypesConstants.student  | Array |  -999,0,-5.0 | space type constants faculty\staff, students, and visitors |
| Core model UECs: University ParkingLot   Choice | UniversityParkingLotChoiceModel.SpaceTypesConstants.visitor  | Array |  -999,-999,0 | space type constants faculty\staff, students, and visitors |
| Core model UECs: University ParkingLot   Choice | Results.UniversityParkingDataFile  | String | /outputs/universityParkingData.csv | Output parking file location |
|  |  |  |  |  |
| Best transit path: Data files | tap.data.file  | String |  outputs/tap_data.csv | TAP data file |
| Best transit path: Data files | tap.data.tap.column  | String |  tap |  tap field |
| Best transit path: Data files | tap.data.taz.column  | String |  taz |  taz field |
| Best transit path: Data files | tap.data.lotid.column  | String |  lotid |  lotid field |
| Best transit path: Data files | tap.data.capacity.column  | String |  capacity |  capacity field |
| Best transit path: Data files | taz.tap.access.file  | String |  /outputs/drive_taz_tap.csv | Drive times taz to tap file |
| Best transit path: Data files | taz.tap.access.ftaz.column  | String |  FTAZ |  FTAZ field |
| Best transit path: Data files | taz.tap.access.mode.column  | String |  MODE |  MODE field |
| Best transit path: Data files | taz.tap.access.period.column  | String |  PERIOD |  PERIOD field |
| Best transit path: Data files | taz.tap.access.ttap.column  | String |  TTAP |  TTAP field |
| Best transit path: Data files | taz.tap.access.tmaz.column  | String |  TMAZ |  TMAZ field |
| Best transit path: Data files | taz.tap.access.ttaz.column  | String |  TTAZ |  TTAZ field |
| Best transit path: Data files | taz.tap.access.dtime.column  | String |  DTIME |  DTIME field |
| Best transit path: Data files | taz.tap.access.ddist.column  | String |  DDIST |  DDIST field |
| Best transit path: Data files | taz.tap.access.dtoll.column  | String |  DTOLL |  DTOLL field |
| Best transit path: Data files | taz.tap.access.wdist.column  | String |  WDIST |  WDIST field |
|  |  |  |  |  |
| Summit properties | summit.output.directory  | String | output/ | File location for Summit output |
| Summit properties | summit.purpose.Work  | Integer | 1 | Specify code for Work Purpose |
| Summit properties | summit.purpose.University  | Integer | 2 | Specify code for University Purpose |
| Summit properties | summit.purpose.School  | Integer | 3 | Specify code for School Purpose |
| Summit properties | summit.purpose.Escort  | Integer | 4 | Specify code for Escort Purpose |
| Summit properties | summit.purpose.Shop  | Integer | 4 | Specify code for Shop Purpose |
| Summit properties | summit.purpose.Maintenance  | Integer | 4 | Specify code for Maintenance Purpose |
| Summit properties | summit.purpose.EatingOut  | Integer | 5 | Specify code for Eating out Purpose |
| Summit properties | summit.purpose.Visiting  | Integer | 5 | Specify code for Visiting Purpose |
| Summit properties | summit.purpose.Discretionary  | Integer | 5 | Specify code for Discretionary Purpose |
| Summit properties | summit.purpose.WorkBased  | Integer | 6 | Specify code for At-Work Sub Tour Purpose |
| Summit properties | summit.filename.1  | String | Work | Specify file name for Work Purpose |
| Summit properties | summit.filename.2  | String | University | Specify file name for University Purpose |
| Summit properties | summit.filename.3  | String | School | Specify file name for School Purpose |
| Summit properties | summit.filename.4  | String | Maintenance | Specify file name for Maintenance Purpose |
| Summit properties | summit.filename.5  | String | Discretionary | Specify file name for Discretionary Purpose |
| Summit properties | summit.filename.6  | String | Workbased | Specify file name for At-Work Sub tour Purpose |
| Summit properties | summit.ivt.file.1  | Float | -0.016 | Specify in-vehicle time coefficient for Work Purpose |
| Summit properties | summit.ivt.file.2  | Float | -0.016 | Specify in-vehicle time coefficient for University Purpose |
| Summit properties | summit.ivt.file.3  | Float | -0.01 | Specify in-vehicle time coefficient for School Purpose |
| Summit properties | summit.ivt.file.4  | Float | -0.017 | Specify in-vehicle time coefficient for Maintenance Purpose |
| Summit properties | summit.ivt.file.5  | Float | -0.015 | Specify in-vehicle time coefficient for Discretionary Purpose |
| Summit properties | summit.ivt.file.6  | Float | -0.032 | Specify in-vehicle time coefficient for At-work Sub tour Purpose |
| Summit properties | summit.modes  | Integer | 26 | Specify number of modes in the model |
| Summit properties | summit.mode.array  | String | 0,0,0,0,0,0,0,0,0, 0, 1, 1, 1, 1, 1, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 0 | Specify mode array; 0 for auto modes/school bus mode, 1 for walk transit,   2 for drive transit modes |
| Summit properties | summit.upperEA  | Integer | 3 | Specify upper limit code for Early AM time period |
| Summit properties | summit.upperAM  | Integer | 9 | Specify upper limit code for AM time period |
| Summit properties | summit.upperMD  | Integer | 22 | Specify upper limit code for Midday time period |
| Summit properties | summit.upperPM  | Integer | 29 | Specify upper limit code for PM time period |
|  |  |  |  |  |
| Miscellaneous | taz.data.file | String | /inputs/taz_data.csv | TAZ data input file |
| Miscellaneous | taz.data.taz.column | String | TAZ | TAZ column |
| Miscellaneous | taz.data.avgttd.column | String | AVGTTS | Average travel time to toll facility |
| Miscellaneous | taz.data.dist.column | String | DIST | Average distance to toll facility |
| Miscellaneous | taz.data.pctdetour.column | String | PCTDETOUR | Percent detour to toll facility |
| Miscellaneous | taz.data.terminal.column | String | TERMINALTIME | Terminal time to toll facility |