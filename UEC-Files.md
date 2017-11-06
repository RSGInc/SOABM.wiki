## 4.5  |	UEC FILES 

The utility expression files (UEC) listed in Table 4.12 are required by CT-RAMP and are stored in the UEC folder.  The open source Utility Expression Calculator (UEC) Java package originally written by Parsons Brinckerhoff locates input variables and specify utility equations that describe each discrete choice model. The input variables and specifications are defined and stored in a Microsoft Excel workbook. The use of Excel greatly enhances the flexibility and transparency of the model system -- utility coefficients, model structures, etc, can be edited via Excel (rather than via difficult to follow text files or source code).  An example UEC is shown in Figure 17.

![](wiki_images/figure17.jpg)
FIGURE 17 - UEC EXAMPLE

Each UEC workbook (i.e. Excel file) consists of at least two worksheets. One must be the UEC DataSheet, which defines the input files used in the utility expressions, including zonal (vector) data and level-of-service "skims" (matrix data). The second, third, fourth, etc. page specifies one or more multinomial or nested logit models via a unique UEC UtilitySheet. The UtilitySheet consists of three sections, as follows:
1. The first section specifies the nesting structure of the logit model -- if omitted, a multinomial structure is assumed;
2. Next, variable names, or tokens, are defined for use in subsequent (moving down rows) utility equations; and,
3. The final section defines the utility terms, typically a variable and a coefficient for each of the logit model's alternatives. 

The CT-RAMP Java code controls model flow, handles output files (e.g., trip tables, tour records), facilitates debugging, and allows for the UECs to access variables stored in memory (e.g., the results from upstream logit models).
The basic steps required to use the UEC Java package are to instantiate the UEC object and to then solve the UEC object -- the solve method returns an array of utilities. An example UEC instantiation is as follows:

_// create a UEC for an example mode choice model_
_String controlExcelFile = "ExampleModeChoice.xls"_
_int dataSheetIndex = 0;_
_int utilitySheetIndex = 1;_
_HashMap rbHashMap = ResourceUtil.changeResourceBundleIntoHashMap(resourceBundle);_
_UtilityExpressionCalculator exampleUec = new UtilityExpressionCalculator(new File(controlExcelFile), utilitySheetIndex, dataSheetIndex, rbHashMap,ExampleModeChoiceDMU;_

The UEC constructor call will read all of the data defined in the DataSheet into working memory and check the syntax on the UtilitySheet for consistency. Errors will cause the program to terminate; error details will be written to the log file. The last argument in the Utility Expression Calculator constructor is a reference to a decision-making unit (DMU) class. 
The DMU is the interface between the utility expressions specified in the UtilitySheet and variables expected to be stored in memory (i.e. because they were created from upstream model results or require complex calculations outside the easy functionality of the UEC). So-called DMU variables are specified in the UtilitySheet with the @ symbol. For example, "@autos" may refer to an automobile ownership market segment. Each @ variable specified in the UtilitySheet must have a corresponding getter method in the DMU class. To carry this example through, an @autos reference in the UtilitySheet of the ExampleModeChoice.xls control file requires a public getAutos() method to be a part of the ExampleModeChoiceDMU class.
The resource bundle Hash Map must identify variables that are defined in the UEC DataSheet with the % symbol. For example, if the DataSheet references the property "%Project.Directory%", the resource bundle must include a string defining the variable "Project.Directory". (This is a typical implementation of a Java properties or resource bundle file). The above code example demonstrates how a resource bundle file can be translated into a Hash Map for use in the Utility Expression Calculator object.
To solve the UEC for a given decision making unit (which may be a zone pair, a traveler, or a group of travelers), the UEC solve method can be implemented as follows:

_// use the UEC class to compute logit model utilities_
_IndexValues indexValues = new IndexValues();_
_indexValues.setOriginLocation(origin);_
_indexValues.setDestinationLocation(destination);_
_exampleModeChoiceDMU.setPersonDetails(person);_
_double[] exampleModeChoiceUtilities = exampleUec.solve(indexValues, exampleModeChoiceDMU, availFlag);_

In this example, the origin and destination of the traveler are being set in the Index Values object, which contains the index values used in the zone- and matrix-file indexing described in the UtilitySheet page. The person attributes are being set in the DMU object, which is an instance of the ExampleModeChoiceDMU class described above. The last argument is a boolean array (availFlag) which lets the solve method know which of the alternatives should be solved for; the availability flags can be used to speed up calculations but are not strictly necessary. The availability flag array is dimensioned by the number of alternatives and can be set to all true as a default.

The UEC solve method returns an array of doubles dimensioned to the number of alternatives specified in the UtilitySheet. The array contains the sumproduct of each of the formulas and coefficients for each alternative, which is the utility for each alternative. This array can then be used with a logit model object to first compute alternative probabilities and then simulate choices.
For more a more thorough review of the UECs, refer to MTC’s excellent travel model wiki (http://analytics.mtc.ca.gov/foswiki/Main/UtilityExpressionCalculator)

TABLE 4.12 UEC FILES 

| Module | File | Purpose  |
|----------------------------------------|------------------------------------------------------------------|-------------------------------------------------------------------------------|
| Accessibility | Acc_alts.csv                                                     | Accessibilities alternatives |
| Accessibility | Accessibilities.xls                                              | Accessibilities model |
| Accessibility | Accessibilities_DC.xls                                           | Accessibilities destination choice model |
| At-work (4.5.1) | AtWorkSubtourFrequency.xls                                       | At work sub tour frequencies model |
| AO (2.1, 3.2) | AutoOwnership.xls                                                | Auto ownership model |
| Skimming (6.3) | AutoSkims.xls                                                    | Auto skims lookup UEC |
| Best Transit Path (6.3) | BestTransitPathUtility.xls                                       | Best transit path utility model |
| CDAP (4.1) | CoordinatedDailyActivityPattern.xls                              | CDAP model |
| Tour TOD (4.2.2, 4.5.2, 4.3.4, 4.4.3) | DepartureTimeAndDurationAlternatives.csv                         | Departure time and duration alternatives |
| DC (4.5.4, 4.3.3, 4.4.2) | DestinationChoiceAlternativeSample.xls                           | Destination choice alternatives sample model |
| Skimming (6.3) | DriveTransitWalkSkims.xls                                        | Drive transit walk skims lookup UEC |
| Non-mand freq (4.4.1) | IndividualNonMandatoryTourFrequencyAlternatives.csv              | Individual non mandatory tour frequency alternatives |
| Non-mand freq (4.4.1) | IndividualNonMandatoryTourFrequencyExtensionProbabilities_p1.csv | Individual non mandatory tour frequency extension probabilities lookup   file |
| JTF (4.3.1) | JointAlternatives.csv                                            | Joint tour alternatives |
| JTF (4.3.1) | JointTourFrequency.xls                                           | Joint tour frequency model |
| University tour DC (4.2) | MajorUniversityStudentTourDestinationChoice.xls | Major university student tour destination choice model |
| Accessibility | MandatoryAccess.xls                                              | Mandatory accessibilities model |
| MTF (4.2.1) | MandatoryTourFrequency.xls                                       | Mandatory tour frequency model |
| Non-mand freq (4.4.1) | NonMandatoryIndividualTourFrequency.xls                          | Non mandatory individual tour frequency model |
| Non-mandatory destination (4.4.2) | NonMandatoryTlcAlternatives.csv                                  | Non mandatory TLC alternatives |
| Free parking (3.1) | ParkingProvision.xls                                             | Free parking model |
| Parking location (6.2) | ParkLocationAlts.csv                                             | Parking location alternatives |
| Parking location (6.2) | ParkLocationChoice.xls                                           | Parking location choice model |
| Parking location (6.2) | ParkLocationSampleAlts.csv                                       | Parking location alternatives |
| School escorting | SchoolEscorting.xls | School escorting model |
| School escorting | SchoolEscortingAlts.csv | School escorting alternatives |
| Stop location (5.3) | SlcAlternatives.csv                                              | Stop location choice alternatives |
| Stop location (5.3) | SlcSoaDistanceUtility.xls                                        | Stop location choice sample of alternatives distance utility model |
| Stop location (5.3) | SlcSoaSize.xls                                                   | Stop location choice sample of alternatives size terms |
| Stop departure (5.4) | StopDepartArriveProportions.csv                                  | Stop departure and arrival proportions lookup file |
| Stop frequency (5.4) | StopFrequency.xls                                                | Stop frequency model |
| Stop location (5.3) | StopLocationChoice.xls                                           | Stop location choice model |
| Stop purpose (5.2) | StopPurposeLookupProportions.csv                                 | Stop purpose lookup proportions lookup file |
| TAZ distances | TazDistance.xls                                                  | TAZ distance lookup UEC |
| DC (4.5.4, 4.3.3, 4.4.2) | TourDcSoaDistance.xls                                            | Tour destination choice sample of alternatives distance model |
| DC (4.5.4, 4.3.3, 4.4.2) | TourDcSoaDistanceNoSchoolSize.xls  | Tour destination choice sample of alternatives distance  for school purposes |
| Tour TOD (4.2.2, 4.5.2, 4.3.4, 4.4.3) | TourDepartureAndDuration.xls  | Tour departure and duration model |
| DC (4.5.4, 4.3.3, 4.4.2) | TourDestinationChoice.xls  | Tour destination choice model |
| Tour mode (4.2.4, 4.5.3, 4.3.5, 4.4.4) | TourModeChoice.xls  | Tour mode choice model |
| Transponder | TransponderOwnership.xls  | Transponder ownership model |
| Trip mode (6.1) | TripModeChoice.xls  | Trip mode choice model |
| Skimming (6.3) | WalkTransitDriveSkims.xls  | Walk transit drive skim lookup UEC |
| Skimming (6.3) | WalkTransitWalkSkims.xls | Walk transit walk skim lookup UEC |


