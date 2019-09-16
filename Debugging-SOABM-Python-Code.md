The following steps allow you to interactively debug the SOABM Python program with Visual Studio Community (free) edition.

  - Setup
    - Install [Anaconda Python](https://www.anaconda.com/distribution/) to get the [Spyder IDE](https://www.spyder-ide.org/).
    - Open Spyder.
    - If needed, make sure to create a Python 2.7 environment using [Anaconda Navigator](https://docs.anaconda.com/anaconda/navigator/getting-started/) since SOABM uses Python 2.  The Python interpreter being used is set via Tools + Preferences + Python interpreter.
    - Open the SOABM.py Python script for your scenario.
    - Go to Run + Configuration Per File menu option:
      - Set the working directory to the template folder (i.e. the same place as RunModel.bat).
      - Add a command line option for the SOABM runmode to debug.  For example, type *taz_initial* in this setting in order to debug this step of the SOABM Python program.
**Not clear if the instructions are saying to type "taz_inital" in the field for "command line options".  It would help to have a little more hand holding, like - check the "command line options" setting and provide the section of the code that you are planning to debug.  I'm not sure if that's what is being suggested, which is why I am hoping this can be made a little clearer.**
  - Debugger
    - Set a breakpoint for when you debug the program.  Select a line in the source code to pause execution via Debug + Set/clear breakpoint (or F12).  The print line in the startVisum() method is a good starting point.
    - Click Debug + Debug to start the program.
    - Click Debug + Continue to continue to your breakpoint.  The debugger should highlight the line with the breakpoint and print some info to the console.
    - Click Debug + Step return to execute the next line, which is to load the version file.
    - Next explore the Variable explorer or execute Python commands via the console as needed to debug the issue.
    - If you need to start over, restart the Python session via Consoles + Restart kernel.
  - Further information on debugging with Spyder is [here](https://docs.spyder-ide.org/debugging.html).

The following steps allow you to interactively debug the SOABM Python program with Spyder, included with Anaconda Python.

  - Setup
    - Install [Anaconda Python](https://www.anaconda.com/distribution/) to get the [Spyder IDE](https://www.spyder-ide.org/).
    - Open Spyder.
    - If needed, make sure to create a Python 2.7 environment using [Anaconda Navigator](https://docs.anaconda.com/anaconda/navigator/getting-started/) since SOABM uses Python 2.  The Python interpreter being used is set via Tools + Preferences + Python interpreter.
    - Open the SOABM.py Python script for your scenario.
    - Go to Run + Configuration Per File menu option:
      - Set the working directory to the template folder (i.e. the same place as RunModel.bat).
      - Add a command line option for the SOABM runmode to debug.  For example, type *taz_initial* in this setting in order to debug this step of the SOABM Python program.
**Not clear if the instructions are saying to type "taz_inital" in the field for "command line options".  It would help to have a little more hand holding, like - check the "command line options" setting and provide the section of the code that you are planning to debug.  I'm not sure if that's what is being suggested, which is why I am hoping this can be made a little clearer.**
  - Debugger
    - Set a breakpoint for when you debug the program.  Select a line in the source code to pause execution via Debug + Set/clear breakpoint (or F12).  The print line in the startVisum() method is a good starting point.
    - Click Debug + Debug to start the program.
    - Click Debug + Continue to continue to your breakpoint.  The debugger should highlight the line with the breakpoint and print some info to the console.
    - Click Debug + Step return to execute the next line, which is to load the version file.
    - Next explore the Variable explorer or execute Python commands via the console as needed to debug the issue.
    - If you need to start over, restart the Python session via Consoles + Restart kernel.
  - Further information on debugging with Spyder is [here](https://docs.spyder-ide.org/debugging.html).