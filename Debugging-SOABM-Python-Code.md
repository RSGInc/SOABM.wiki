The following steps allow you to interactively debug the SOABM Python program with Visual Studio Community (free) edition.

  - Setup
    - Install [Visual Studio Community Edition](https://visualstudio.microsoft.com/vs/features/python/).  Make sure to install the Python development version/package.
    - Open Visual Studio.
    - Go to File + New Project + and select Python + New Application.  Go ahead and create the project in the default location.  
    - Go to View + Solution Explorer, then right click on Python Environments and select View all Python environments
    - Scroll to the bottom of the list of configured environments and click "+ Custom..."
    - Name the environment, PythonSOABM, and specify the path to the dependencies Python27 install.  Do this basically three times - the root Python install folder, the path to python.exe, and the path to pythonw.exe
    - Go to View + Solution Explorer, then right click on Python Environments and select Add/remove Python environments and select PythonSOABM
  - Project Debugging Setup
    - Right click on the Python application in the Solutions Explorer and select Add and then Existing Item.  Browse to and select SOABM.py script in order to add it to the project.
    - Once added to the project, right click and select Set as Startup File
    - Go to Project + Properties:
      - Under General, set the working directory to the template folder (i.e. the same place as RunModel.bat).
      - Under Debug, add a script arguments for the SOABM runmode to debug.  For example, type *taz_initial* in this setting in order to debug this step of the SOABM Python program.
  - Debugger
    - Set a breakpoint for when you debug the program.  Select a line in the source code and click on the left grey area to set a red breakpoint.  The print line in the startVisum() method is a good starting point.
    - Go to Debug + Start Debugging to start the program.  The debugger should highlight the line with the breakpoint and print some info to the console.
    - Go to Debug + Step Over to execute the next line, which is to load the version file.
    - Next explore variables with the Locals Window or execute Python commands via Tools + Python + Python Debug Interactive console.
    - If you need to start over, go to Debug + Stop Debugging.
  - Further information on debugging Python with Visual Studio is [here](https://docs.microsoft.com/en-us/visualstudio/python/debugging-python-in-visual-studio?view=vs-2019).

The following steps allow you to interactively debug the SOABM Python program with Spyder, included with Anaconda Python.

  - Setup
    - Install [Anaconda Python](https://www.anaconda.com/distribution/) to get the [Spyder IDE](https://www.spyder-ide.org/).
    - Open Spyder.
    - If needed, make sure to create a Python 2.7 environment using [Anaconda Navigator](https://docs.anaconda.com/anaconda/navigator/getting-started/) since SOABM uses Python 2.  The Python interpreter being used is set via Tools + Preferences + Python interpreter.
    - Open the SOABM.py Python script for your scenario.
    - Go to Run + Configuration Per File menu option:
      - Set the working directory to the template folder (i.e. the same place as RunModel.bat).
      - Add a command line option for the SOABM runmode to debug.  For example, type *taz_initial* in this setting in order to debug this step of the SOABM Python program.
  - Debugger
    - Set a breakpoint for when you debug the program.  Select a line in the source code to pause execution via Debug + Set/clear breakpoint (or F12).  The print line in the startVisum() method is a good starting point.
    - Click Debug + Debug to start the program.
    - Click Debug + Continue to continue to your breakpoint.  The debugger should highlight the line with the breakpoint and print some info to the console.
    - Click Debug + Step return to execute the next line, which is to load the version file.
    - Next explore the Variable explorer or execute Python commands via the console as needed to debug the issue.
    - If you need to start over, restart the Python session via Consoles + Restart kernel.
  - Further information on debugging with Spyder is [here](https://docs.spyder-ide.org/debugging.html).