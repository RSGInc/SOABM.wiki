The following steps allow you to interactively debug the SOABM Python programs.

  - Setup
    - Install [Anaconda Python](https://www.anaconda.com/distribution/) to get the [Spyder IDE](https://www.spyder-ide.org/).
    - Open Spyder.
    - Open the SOABM.py Python script for your scenario.
    - Go to Run + Configuration Per File menu option:
      - Set the working directory to the template folder (i.e. the same place as RunModel.bat).
      - Set a command line option for the SOABM runmode to debug, such as *taz_initial*.
  - Debugger
    - Set a breakpoint for when you debug the program.  Select a line in the source code to pause execution via Debug + Set/clear breakpoint.  The print line in the startVisum() method is a good starting point.
    - Click Debug + Debug to start the program.
    - Click Debug + Continue to continue to your breakpoint.  The debugger should highlight the line with the breakpoint and print some info to the console.
    - Click Debug + Step return to execute the next line, which is to load the version file.
    - Next explore the Variable explorer or execute Python commands via the console as needed to debug the issue.
    - If you need to start over, restart the Python session via Consoles + Restart kernel.
  - Further information on debugging with Spyder is [here](https://docs.spyder-ide.org/debugging.html).