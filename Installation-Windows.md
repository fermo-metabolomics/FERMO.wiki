### Overview

This page describes the step-by-step installation of FERMO on Windows.

**Note: to update FERMO, simply download and install the newest version.**

### Step-by-step installation

1. Download FERMO to an easily accessible location with write permissions, such as the Downloads folder or the Desktop. This can be done by simply downloading the repository as ZIP-compressed folder from the GitHub page (via the green "Code" button on the top right side of this page -> "Download ZIP"). Unpack the package, for example by using [7-Zip ](https://www.7-zip.org/). Alternatively, clone this repository.

2. Download the latest Miniconda3 version from the [Conda website](https://docs.conda.io/en/latest/miniconda.html) and install it with default settings. Details on the installation procedure can be found in [this Guide.](https://docs.conda.io/projects/conda/en/latest/user-guide/install/windows.html) Anaconda can also be used, but its installation requires substantially more disk space. If Miniconda or Anaconda were already installed before, please **update** to the latest version, to prevent errors during the installation. Of note, other package managers may be used, but have not been tested.

3. Once Miniconda3/Anaconda3 is installed/updated, there are two options to run FERMO. The easiest way is to double-click the startup script `FERMO_START_WINDOWS.bat` in the FERMO directory. This script will start FERMO, create a package management environment, download and install all dependencies, and open a browser window where FERMO will already be running. 

4. After use, close the command line window in which FERMO runs, or terminate execution of the program by hitting `ctrl+c`.

5. To start FERMO the next time, simply double-click the startup script `FERMO_START_WINDOWS.bat` again.

### Installation failed: manual installation and start

If the script was not able to install and/or start FERMO, it might be because Miniconda3/Anaconda3 was installed on another drive than `C:`. Other commonly observed errors and their solutions are described in the [FAQs.](https://github.com/mmzdouc/FERMO/wiki/FAQ). Perform the following steps to install and start FERMO manually (under the assumption that Conda was installed successfully):

1. Open the **Anaconda Prompt** from the Windows Start menu. Perform the following steps in the Anaconda prompt command line window.

2. Navigate to the previously downloaded and unpacked FERMO directory, changing directories with the command `cd` and showing the contents of the current directory with the command `dir`. This must also be done every time FERMO is started.

3. In the FERMO directory, create a Conda virtual environment by entering the command `conda create --name FERMO python=3.8`. This must be done only the first time FERMO is run.

4. Activate the newly created virtual environment by entering the command `conda activate FERMO`. The prefix of the command prompt should switch to `(FERMO)`, to indicate the change in environment. This must be done every time FERMO is started.

5. In the FERMO directory, install the dependencies by running the command `pip install -e .` (take care to also copy the trailing dot).

6. Start FERMO with the command `python ./src/fermo/app.py`. After a few seconds, a browser window will automatically open, running FERMO on the local IP address `127.0.0.1:8050`.

7. After use, close the command line window in which FERMO runs, or terminate execution of the program by hitting `ctrl+c`.

If you are not able to run FERMO despite these steps, please file a [GitHub Issue](https://github.com/mmzdouc/FERMO/issues) - we are happy to help.