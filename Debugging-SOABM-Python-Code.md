It can useful to interactively debug the SOABM Python programs.  The following steps show you how to do exactly that.

  - Install [Anaconda Python](https://www.anaconda.com/distribution/)
  - Open [Spyder IDE](https://www.spyder-ide.org/), which is included with Anaconda Python
  - Open the main SOABM.py Python script
  - Go to Run + Configuration Per File 
  - Set the working directory to the template folder (i.e. the same place as RunModel.bat)
  - Set a command line option for the SOABM runmode, such as "taz_initial"
  - Set a breakpoint to enter the debugger.  Select the cursor at a line in the source code to pause execution via Debug + Set/clear breakpoint.  A line in the startVisum() method is a good starting point to test that the exercise is working.
  - Click Debug + Debug to start the program
  - Click Debug + Continue to continue to your breakpoint
  - If you need to start over, restart the Python session via Consoles + Restart kernel
  - Further information on debugging with Spyder is [here](https://docs.spyder-ide.org/debugging.html)