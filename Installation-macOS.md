### Overview

This page describes the step-by-step installation of FERMO on macOS.

**Note: to update FERMO, simply download and install the newest version.**

***
**ATTENTION: on machines with the M1 chip, FERMO has problems with running the `ms2query` annotation module. In command line mode, `ms2query` runs well even on machines with the M1. Therefore, this seems to be an issue with the `dash` framework FERMO uses. We hope to fix this issue in future releases of FERMO.**
***

### Step-by-step installation

1. Download FERMO to an easily accessible location with write permissions, such as the Downloads folder or the Desktop. This can be done by simply downloading the repository as ZIP-compressed folder from the GitHub page (via the green "Code" button on the top right side of this page -> "Download ZIP"). Unpack the package. Alternatively, clone this repository.

2. Download the latest Miniconda3 version from the [Conda website](https://docs.conda.io/en/latest/miniconda.html) and install it with default settings. Details on the installation procedure can be found in [this Guide.](https://docs.conda.io/projects/conda/en/latest/user-guide/install/macos.html) Anaconda can also be used, but its installation requires substantially more disk space. If Miniconda or Anaconda were already installed before, please **update** to the latest version, to prevent errors during the installation. Of note, other package managers may be used, but have not been tested with FERMO.

3. Once Miniconda3/Anaconda3 was installed/updated, close and re-open the terminal window to make changes take effect. The terminal prompt should now have the prefix `(base)`.

4. FERMO can be started in two ways. The easiest option is double-clicking the startup script `FERMO_START_macOS.sh`, which can be found in the FERMO directory. This script will start FERMO, create a conda environment, activate it, install all dependencies, and open a browser window where FERMO will already be running. However, sometimes, shell-scripts cannot be opened in the file explorer for security reasons. In this case, open a new terminal window, navigate to the FERMO directory, and execute the commands `chmod +x ./FERMO_START_macOS.sh` and `./FERMO_START_LINUX.sh`.

4. After use, close the command line window in which FERMO runs, or terminate execution of the program by hitting `ctrl+c`.

5. To start FERMO the next time, simply run the startup script `./FERMO_START_LINUX.sh` again. FERMO should then open in a few seconds.

### Installation failed: manual installation and start

Under certain circumstances, the startup script `./FERMO_START_macOS.sh` may not work as intended. Commonly observed errors and their solutions are described in the [FAQs](https://github.com/mmzdouc/FERMO/wiki/FAQ). Perform the following steps to install and start FERMO manually (under the assumption that Conda was installed successfully):

1. Open a new terminal window. Navigate to the previously downloaded and unpacked FERMO directory, using the `cd` ("change directory") and `ls` ("list directory") commands. This must be done every time FERMO is started.

2. In the FERMO directory, create a virtual environment by entering the command `conda create --name FERMO python=3.8`. This must be done only at the first start of FERMO.

3. Activate the newly created virtual environment by entering the command `conda activate FERMO`. The prefix of the command prompt should switch to `(FERMO)`, to indicate the change in environment. This must be done whenever FERMO is started.

4. In the FERMO directory, install the dependencies by running the command `pip install -e .` (take care to also copy the trailing dot).

5. To start FERMO, enter the command `python ./src/fermo/app.py`. After a few seconds, a browser window will automatically open, running FERMO on the local IP address `127.0.0.1:8050`.

6. After use, close the command line window in which FERMO runs, or terminate execution of the program by hitting `ctrl+c`.

If you are not able to run FERMO despite these steps, please file a [GitHub Issue](https://github.com/mmzdouc/FERMO/issues) - we are happy to help.