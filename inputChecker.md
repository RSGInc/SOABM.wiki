## Input Checker Tool


### Background

An ABM's performance is highly correlated to the quality and accuracy of its inputs. A problem in an input can affect the accuracy of the ABM outputs or can result in a run time or logical error during the model run. ABMs have a very complex design and uses various software (Visum, Python, Java, R, etc.) for different sub-modules. As a result, debugging an input related error can be a time-consuming and cumbersome process. Therefore, data must be prepared with utmost care to resolve most issues before starting the model run. However, even with the best of QA/QC efforts, it is not always possible to keep the input data 100% error-free. Specifically, with frequent input updates to run future year scenarios, sensitivity testing and software updates, the task of performing QA/QC checks on inputs becomes even more difficult. In this context, a process to automate the QA/QC checks on model inputs is highly desirable. The Input Checker Tool was developed with this goal in mind. The following sections give details of the setup and application of this tool.

### Input Checker Setup

The Input Checker Tool (inputChecker) was implemented in Python and makes heavy use of the [pandas](http://pandas.pydata.org) and [numpy](http://www.numpy.org) packages. The main inputs to inputChecker are a list of inputs, all inputs in CSV format and a list of QA/QC checks to be performed on these inputs. The inputs and checks list are also in CSV format. Some ABM inputs may not be available in CSV format. Specifically, network related inputs are usually embedded within a transportation modeling software database. For the Visum-based SOABM, the Visum master version file, `SOABM.ver`, contains the multiple zone systems, all zonal attributes, the highway network, and the transit network. The `export_csv` module of inputChecker exports network inputs from the modeling software database in CSV format. For SOABM, the `export_csv` module exports the network inputs from the `SOABM.ver` file in CSV format.

All inputs CSVs are read as pandas data tables. The input checks are specified as Pandas expressions. The inputChecker solves these pandas expressions that operate on the input pandas data tables. The inputChecker goes through the list of all input checks and generates a LOG file summarizing the results of all input checks. Below is the directory structure of the Input Checker Tool:

The primary input to SOABM is the SOABM.ver Visum master version file. This file contains the multiple zone systems, all zonal attributes, the highway network, and the transit network. The inputs in the inputChecker can be specified as a CSV file or a Visum object inside the SOABM.ver file.

![](wiki_images/InputCheckerDirectoryStructure.jpg)

The elements of the inputChecker setup are described in the table below:

| Directory/File         | Description                                                            |
|------------------------|------------------------------------------------------------------------|
| config directory       | Contains list of inputs (inputs_list.csv), list of checks (inputs_checks.csv) and settings file (settings.csv) |
| inputs directory       | All the inputs specified in the inputs list are exported to this directory |
| logs directory         | The Log and summary files from different runs are outputted to this directory |
| scripts directory      | Contains the main inputChecker Python script |
| RunInputChecker.bat    | The main batch file to run the inputChecker |

The [RunInputChecker.bat DOS batch file](https://github.com/RSGInc/SOABM/blob/master/template/inputChecker/RunInputChecker.bat) is called by the [RunModel.bat DOS batch file](https://github.com/RSGInc/SOABM/blob/master/template/RunModel.bat) to run the inputChecker at the beginning of each SOABM run. The user can also launch the inputChecker independently by simply double-clicking the [RunInputChecker.bat DOS batch file](https://github.com/RSGInc/SOABM/blob/master/template/inputChecker/RunInputChecker.bat). However, the inputChecker working directory must be inside the SOABM working directory. A full inputChecker run includes following steps:

#### 1. Read Inputs:
The inputChecker first reads all the inputs specified in the list of inputs. The master SOABM version file (SOABM.ver) is loaded to export objects specified  in the inputs list. The network attributes of the specified Visum objects are exported in CSV format in the inputChecker/inputs directory. A copy of the CSV inputs are also stored in the inputChecker/inputs directory. Once all the inputs have been copied to the inputChecker/inputs directory, all the inputs are loaded as Pandas data-frames. Columns are renamed as per user specification and ID columns are generated if not specified.

#### 2. Run Checks
Next, the list of input checks is read. The inputChecker loops through the list of input checks and evaluates the checks. The result of each check is sent to to the logging module. The user must specify the severity level of each check as - Fatal, Logical or Warning.

#### 3. Run Self Diagnostics 
Besides the checks specified by the user, the inputChecker also performs self-diagnostics to check for missing values in inputs.

#### 4. Generate LOG File and Return Error Status
The final step is to generate the inputChecker log file. The inputChecker log includes results of all checks. The checks that failed are moved up in order of the severity-level specified for the test. A summary of inputChecker results is also generated to be read by the [RunModel.bat DOS batch file](https://github.com/RSGInc/SOABM/blob/master/template/RunModel.bat) to generate a reminder message for the user at the end of the SOABM run. An appropriate exit code is returned depending on the outcome of the inputChecker run. The table below describes the various outcomes and the associated exit codes:

| inputChecker End State                                            | Exit Code |
|-------------------------------------------------------------------|-----------|
| inputChecker ran successfully with no fatal checks fails          |     0     |
| inputChecker did not run successfully due to errors               |     1     |
| inputChecker ran successfully with at least one fatal check fails |     2     |

With a return code of 0, the [RunModel.bat DOS batch file](https://github.com/RSGInc/SOABM/blob/master/template/RunModel.bat) resumes the SOABM run. A reminder message is generated at the end to check the inputChecker log file. In case the inputChecker errors out, the model run is aborted. If the inputChecker completes with at least one fatal check fails, the [RunModel.bat DOS batch file](https://github.com/RSGInc/SOABM/blob/master/template/RunModel.bat) aborts the SOABM run and user is directed to check the inputChecker log file.

### Configuring Input Checker

Configuring inputChecker involves specifying inputs and checks. This section describes the configuration details of the two settings file - inputs list and checks list.

#### Specifying inputs
Inputs to be checked by the inputChecker are specified in the config/inputs_list.csv file. Each row in inputs_list represents an input. The inputChecker assumes that the SOABM.ver file exists in the SOABM "inputs" directory and loads the version file after starting Visum. The user can specify inputs as a network object in the SOABM.ver file or a csv file in the inputs directory. The user can also specify csv files in the SOABM "uec" directory. The other attributes that the user must specify for each input are described in the table below:
 
| Attribute         | Description                                                            |
|-------------------|------------------------------------------------------------------------|
| Table             | The name of the input table. The inputs are loaded into inputChecker memory as data-frames under this name. For CSV inputs, this must match the CSV file name. |
| Directory         | The location of the CSV input file - SOABM 'inputs' directory or SOABM 'uec' directory |
| Visum_Object      | The name of the Visum Object whose attributes must be exported. Must be specified as 'NA' for CSV inputs |
| Input_ID_Column   | The name of the unique ID column. inputChecker creates an ID column by specified name if the column is missing from the input table |
| Fields            | The list of attributes to be exported from the Visum network object. All the fields are read for CSV inputs |
| Column_Map        | A column name can be specified is some columns must be renamed for easy reference |
| Input_Description | The description of the input file |


#### Specifying checks



### Analyzing Input Checker Log
The output from inputChecker is a log file. The log file can be opened using any text editor. 



### SOABM Input Checks
The purpose of input checks is to ensure that the SOABM inputs would not cause an error in the model run and result in meaningful outputs from the model. This is ensured by generally checking for the following:

* Input variables must pass certain boundary checks based on pre-defined values or ranges for those variables. Any values outside these boundaries or pre-defined values would cause a run-time error in the SOABM run.
* Input variables must make logical sense. Illogical inputs would not result in meaningful outputs.
* Inputs must be reasonably consistent with each other.
* Missing values must be eliminated and coded appropriately.











