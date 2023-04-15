### Overview

**FERMO** integrates LC-MS/MS data with biological metadata. More precisely, it requires:
- **positive acquisition mode**
- **untargeted**
- **high resolution**
- **data-dependend acquisition**
- **liquid chromatography tandem mass spectrometry  data**.

### Input Files

FERMO performs the analysis with following input files:
- **Mandatory** files for analysis:
    - a peak table in MZmine 3 'quant_full.csv' format (tested with MZmine3 versions **3.0.0 - 3.4.16**)
    - the accompanying .mgf-file
- **Optional** files for analysis:
    - a .csv file containing **group metadata information**
    - a .csv file containing **quantitative biological data** information
    - a .mgf file containing a targeted **spectral library**

Example files can be found in the `example_data` folder on the FERMO GitHub page. 

Instructions for the generation of the analysis files, as well as the required format, can be found in the [user guides on input data formats](https://github.com/mmzdouc/FERMO/wiki/Input-data-formats) in the FERMO GitHub Wiki.
