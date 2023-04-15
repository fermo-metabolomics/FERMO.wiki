### Overview

This section serves as reference for frequently asked questions. The questions cover common installation problems, but also questions regarding interactions with the dashboard interface. If your question is not addressed here, please feel free to open a [new Issue on the GitHub page](https://github.com/mmzdouc/FERMO/issues). 

***

#### Dashboard: cytoscape plugin not working

- "In the dashboard view, the spectral similarity/molecular network is not shown when I click on a molecular feature. Why?"

There are two reasons why a click on a molecular feature does not trigger the spectral similarity network. A short warning message is displayed, informing about the reasons, which are explained in more detail below.

First, the molecular feature might not have any associated MS² spectrum, either because there was none attributed during pre-processing, or because the MS² spectrum was filtered due to poor quality. By default, a MS² spectrum must have a minimum of 8 fragments to be considered appropriate. If you want to keep low-quality MS² spectra, set the **'Minimal required number of fragments per MS² spectrum'** filter on the [Processing page](https://github.com/mmzdouc/FERMO/wiki/Pages-Processing-page) to a lower value (e.g. 0).

Second, the molecular feature might be part of a very large spectral similarity/molecular network (>250 nodes). Due to performance limitations of the cytoscape.js plugin, rendering of such large networks is disabled in FERMO. In any way, such networks are not very informative and can be better perceived by looking at the chromatogram view, which is always enabled.

***

#### Installation: problems with automatic startup script

- "I get a `ModuleNotFoudError` and FERMO won't start. How can I fix this?"

In some cases, the automatic startup script is unable to start FERMO. In the command line window, the following error-message can be observed:
```
Looking for miniconda3 in C:\Users\user1\ or anaconda3 in C:\Users\user1\ was successful. Proceeding ...
Attempting to activate conda environment FERMO
FERMO successfully activated.
Traceback (most recent call last):
  File "src\fermo\app.py", line 2, in <module>
    from dash import Dash, html, dcc, Input, Output, State, callback
ModuleNotFoundError: No module named 'dash'
Press any key to continue . . .
```
What happens is that the startup script finds a conda environment called `FERMO` and activates it, but the environment does not contain the required modules, leading to a `ModuleNotFoudError`. This could be due to an erroneous installation, or because an earlier version of FERMO was already installed before which did not include the missing dependencies. 

The easiest way to fix this problem is to open the startup script in a text editor (e.g. WordPad) and change the name of the environment from `FERMO` to something like `FERMO_vx.y.z` (where x.y.z is the version currently used). For `FERMO_START_WINDOWS.bat`, this would mean changing `FERMO_VER=FERMO` to `FERMO_VER=FERMO_vx.y.z`. For `FERMO_START_LINUX.sh`, this would mean changing `FERMO_VER="FERMO"` to `FERMO_VER="FERMO_vx.y.z"`. Executing the startup script will create a new environment and re-install the dependencies, fixing the error.  

***

#### Installation: package download/installation errors with pip

- "During installation of FERMO, I receive errors and the program does not start. How can I fix this?"

For the installation of FERMO, several dependencies need to be downloaded via the program `pip`. This process is automatized and usually works well. Under certain circumstances, errors can appear during installation, leading to `ModuleNotFoundError` errors. Sometimes, these errors arise due to package incompatibilities between existing and new packages, and have been mostly observed for the `Anaconda` packaging system. These errors are difficult to track down and reproduce. Usually, the only solution is to re-install Anaconda and/or update it to the newest version and try again with the installation. See also *"Installation: problems with automatic startup script"* here in the FAQs.

***

#### Installation: timeout errors with pip

- "During installation of FERMO, I get a `socket.timeout` error. What does that mean and how can I fix this?"

A `socket.timeout` error suggests an unstable internet connection during installation. To fix this problem and install the missing dependencies, simply execute `pip --timeout=100 install .` in the FERMO directory. This will attempt to reinstall FERMO with more flexible timeout settings, accommodating unstable connections.

#### Installation: startup-script cannot find conda installation on WINDOWS

***

- "I have Miniconda3/Anaconda3 installed on my WINDOWS computer, but the startup script cannot find it. What can I do?"

We recommend installing Miniconda/Anaconda with default settings. If settings were changed and Miniconda3/Anaconda3 was installed on another drive, the pre-defined paths in the `FERMO_START_WINDOWS.bat` script do not work anymore. The script checks for a conda installation in `C:\Users\your_username\miniconda3\` or `C:\Users\your_username\anaconda3\`. It is possible to  edit the `FERMO_START_WINDOWS.bat` file and adapt the path variables to your system setup ( `MINICONDAPATH` and `MINIENVPATH` for Miniconda3 or `ANACONDAPATH` and `ANAENVPATH` for Anaconda3). Alternatively, re-install Miniconda3/Anaconda3 and keep default installation settings.

***

#### Missing functionality

- "I would like to have a certain functionality which is missing in FERMO. What should I do?"

FERMO is still under active development. If you are missing a particular functionality, please feel free to open an [Issue on the GitHub page](https://github.com/mmzdouc/FERMO/issues), make a pull request, or contact the developers. We are happy to receive feedback.

***

#### Processing time

- "FERMO takes very long to process my files. Did it crash?"

For large peak tables, FERMO can calculate a long time, since all calculations are performed on the local computer. One way of checking if FERMO has crashed is to check the command line window that is opened when FERMO is started. The log messages can give an idea of which step is currently calculated. Depending on the calculation performance of the computer used, the size of the input data (number of molecular features in the peak table) and if molecular feature annotation is performed, the calculation can take some time. For a molecular feature table of 2000 molecular features, FERMO needs about 5 minutes to calculate the spectral similarity network, and another 120 minutes (4 second per molecular feature) for the annotation. This can be sped up by using a computer with higher performance, or by filtering out low-intensity molecular features using the **'Relative intensity filter'** on the [Processing page](https://github.com/mmzdouc/FERMO/wiki/Pages-Processing-page). If FERMO crashed unexpectedly, please feel free to open a [new Issue on the GitHub page](https://github.com/mmzdouc/FERMO/issues).