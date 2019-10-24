## Input Checker Tool


### Background

An ABM's performance is highly correlated to the quality and accuracy of its inputs. A problem in an input can affect the accuracy of the ABM outputs or can result in a run time or logical error during the model run. ABMs have a very complex design and uses various software (Visum, Python, Java, R, etc.) for different sub-modules. As a result, debugging an input related error can be a time-consuming and cumbersome process. Therefore, data must be prepared with utmost care to resolve most issues before starting the model run. However, even with the best of QA/QC efforts, it is not always possible to keep the input data 100% error-free. Specifically, with frequent input updates to run future year scenarios, sensitivity testing and software updates, the task of performing QA/QC checks on inputs becomes even more difficult. In this context, a process to automate the QA/QC checks on model inputs is highly desirable. The Input Checker Tool was developed with this goal in mind. The following sections give details of the setup and application of this tool.

### Input Checker Implementation

The Input Checker Tool (inputChecker) was implemented in Python and makes heavy use of the [pandas](http://pandas.pydata.org) and [numpy](http://www.numpy.org) packages. The main inputs to inputChecker are a list of ABM input tables, a list of QA/QC checks to be performed on these input tables and the actual ABM inputs in CSV format. All CSV inputs are read as pandas data tables. The input checks are specified as Pandas expressions. The inputChecker solves these pandas expressions that operate on the input pandas data tables. The inputChecker goes through the list of all input checks and generates a LOG file summarizing the results of all input checks. 

The inputChecker directory structure is shown below, followed by description of each element.

![](wiki_images/InputCheckerDirectoryStructure.jpg)

The elements of the inputChecker setup are described in the table below:

| Directory/File         | Description                                                            |
|------------------------|------------------------------------------------------------------------|
| config directory       | Contains list of inputs (inputs_list.csv), list of checks (inputs_checks.csv) and a settings file (settings.csv) |
| inputs directory       | All the inputs specified in the inputs list are exported or copied to this directory |
| logs directory         | The Log and summary files from different runs are outputted to this directory |
| scripts directory      | Contains the main inputChecker Python script (inputChecker.py) |
| RunInputChecker.bat    | The batch file to run inputChecker |

The [RunInputChecker.bat DOS batch file](https://github.com/RSGInc/SOABM/blob/master/template/inputChecker/RunInputChecker.bat) is called by the [RunModel.bat DOS batch file](https://github.com/RSGInc/SOABM/blob/master/template/RunModel.bat) to run the inputChecker at the beginning of each SOABM run. The user can also launch the inputChecker independently by simply double-clicking the [RunInputChecker.bat DOS batch file](https://github.com/RSGInc/SOABM/blob/master/template/inputChecker/RunInputChecker.bat). However, the inputChecker working directory must be inside the SOABM working directory to read inputs from the appropriate input sub-directories. 

### Process Overview

An inputChecker run includes the following steps:

#### 1. Read Inputs:
The inputChecker first reads all the inputs specified in the list of inputs from the `inputChecker/inputs` directory. After assembling all inputs in the `inputChecker/inputs` directory, all the inputs are loaded as pandas data-frames. 

#### 2. Run Checks
Next, the list of input checks is read. The inputChecker loops through the list of input checks and evaluates the checks. The result of each check is sent to the logging module. The user must specify the severity level of each check as - Fatal, Logical or Warning. 

#### 3. Run Self Diagnostics 
Besides the checks specified by the user, the inputChecker also performs self-diagnostics to check for missing values in inputs. The severity level for the automated missing value checks is set via the `config/settings.csv` file.

#### 4. Generate LOG File and Return Error Status
The final step is to generate the inputChecker log file. The inputChecker log includes results of all checks. The checks that failed are moved up in order of the severity-level specified for the test. A summary of inputChecker results is also generated to be read by the [RunModel.bat DOS batch file](https://github.com/RSGInc/SOABM/blob/master/template/RunModel.bat) to generate a reminder message for the user at the end of the SOABM run. An appropriate exit code is returned depending on the outcome of the inputChecker run. The table below describes the various outcomes and the associated exit codes:

| inputChecker End State                                            | Exit Code |
|-------------------------------------------------------------------|-----------|
| inputChecker ran successfully with no fatal checks fails          |     0     |
| inputChecker did not run successfully due to errors               |     1     |
| inputChecker ran successfully with at least one fatal check fails |     2     |

With a return code of 0, the [RunModel.bat DOS batch file](https://github.com/RSGInc/SOABM/blob/master/template/RunModel.bat) resumes the SOABM run. A reminder message is generated at the end to check the inputChecker log file. In case the inputChecker errors out, the model run is aborted. If the inputChecker completes with at least one fatal check fails, the [RunModel.bat DOS batch file](https://github.com/RSGInc/SOABM/blob/master/template/RunModel.bat) aborts the SOABM run and user is directed to check the inputChecker log file.

### Configuring Input Checker

Configuring inputChecker involves specifying inputs and checks. This section describes the configuration details of the two settings file - `config/inputs_list.csv` and `config/inputs_checks.csv`.

#### Specifying inputs
Inputs on which QA/QC checks are to be performed are specified in the `config/inputs_list.csv` file. Each row in `inputs_list.csv` represents an ABM input. The attributes that user must specify for each input are described in the table below:
 
| Attribute         | Description                                                            |
|-------------------|------------------------------------------------------------------------|
| Table             | The name of the input table. The inputs are loaded into inputChecker memory as data-frames under this name. For CSV inputs, this must match the CSV file name. |
| Directory         | The location of the CSV input file - SOABM `inputs` directory or SOABM `uec` directory |
| Visum_Object      | The name of the Visum Object whose attributes must be exported. Must be specified as 'NA' for CSV inputs |
| Input_ID_Column   | The name of the unique ID column. inputChecker creates an ID column by specified name if the column is missing from the input table |
| Fields            | The list of attributes to be exported from the Visum network object. All the fields are read for CSV inputs |
| Column_Map        | A column name can be specified is some columns must be renamed for easy reference |
| Input_Description | The description of the input file. Copied to log file |

All the inputs must be in CSV format. Some ABM inputs may not be available in CSV format. Specifically, network related inputs are usually embedded in a transportation modeling software database. For the Visum-based SOABM, the Visum version file, `SOABM.ver`, contains the multiple zone systems, all zonal attributes, the highway network, and the transit network. The `export_csv` module of inputChecker loads the `SOABM.ver` file and exports the specified network inputs to `inputChecker/inputs` directory in CSV format. The attributes of the specified Visum network objects are exported in CSV format in the `inputChecker/inputs` directory. The inputChecker assumes that the `SOABM.ver` file exists within the `input` sub-directory of the SOABM working directory. The user must specify each input either as a Visum object (e.g., Visum.Net.Links) or a csv file in the `inputs` or `uec`  sub-directories. The non-CSV inputs are copied from the specified sub-directory to the `inputChecker/inputs` directory. Columns are renamed as per user specification and an ID column is generated if not specified.

*The user has an option to comment out inputs that should not to be loaded. To comment out a line in `inputs_list.csv`, add a "#" in front of the table name. All inputs whose table name starts with a "#" are ignored by inputChecker*

#### Specifying checks
The QA/QC checks to be performed on the ABM inputs are specified in the `config/checks_list.csv` file. Each row in `checks_list.csv` represents a specific operation to be performed on a specific input listed in `inputs_list.csv`. The operations are evaluated in the same order as they are listed in `inputs_list.csv`. Each operation can be classified as a `Test` or `Calculation`. For `Test` operations, the pandas expression is evaluated and the result is sent to the logging module of inputChecker for logging. For `Calculation` operations, the pandas expression is evaluated and the result is stored as a Python object to be referenced by subsequent operations. The table below describes the various tokens that user must specify for each `Test` or `Calculation` operation:

| Attribute         | Description                                                            |
|-------------------|------------------------------------------------------------------------|
| Test              | The name of the QA/QC check. The check results are referenced using this name in the log file. For `calculation` operations, this becomes the name of the resulting object |
| Input_Table       | The name of the input table on which the check is to be performed. This name must match the name specified under the `Table` token in `inputs_list` |
| ID_Column         | The unique ID column name. This must match the name specified under the `Input_ID_Column` token in `inputs_list` |
| Severity          | The severity level of the test - Fatal, Logical or Warning |
| Type              | The type of operation - `Test` or `Calculation` |
| Expression        | The pandas expression to be evaluated |
| Test_Vals         | A list of values on which the test needs to be repeated |
| Report-Statistic  | Any additional statistics from the test that must be reported to the log file |
| Test_Description  | The description of the check that is being performed |

Each `Test` expression must evaluate to a single logical value (`TRUE` or `FALSE`) or a vector of logical values. The length of the vector must be equal to the length of the input on which the check was performed. The `Calculation` expression can evaluate to any Python data type to be used by a sub-sequent expression. The success or failure of a check is decided based on the test result. In case of a single result, the check fails if the result is `FALSE`. In case of a vector result, the test is declared as failed if any value is `FALSE`. Therefore, the checks must be designed to evaluate to `TRUE` if there are no problems in the input data.


##### Types of tests


single result
vector result

##### Writing expressions



### Analyzing Input Checker Log
The output from inputChecker is a log file. The log file can be opened using any text editor. 


#### Organization


#### Check result


#### Summary file


### SOABM Input Checks
The purpose of input checks is to ensure that the SOABM inputs would not cause an error in the model run and result in meaningful outputs from the model. This is ensured by generally checking for the following:

* Input variables must pass certain boundary checks based on pre-defined values or ranges for those variables. Any values outside these boundaries or pre-defined values would cause a run-time error in the SOABM run.
* Input variables must make logical sense. Illogical inputs would not result in meaningful outputs.
* Inputs must be reasonably consistent with each other.
* Missing values must be eliminated and coded appropriately.











