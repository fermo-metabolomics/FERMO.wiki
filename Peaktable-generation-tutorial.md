### Overview

FERMO needs pre-processed LC-MS/MS data in form of a peak table for data analysis.

Below, you can find instructions on how to generate the peak table using MZmine3. 


***


### Quickstart: MZmine3 peak table export for FERMO

**For a more extensive description, see below**

1. Prepare the peak table by processing the LC-MS/MS data with MZmine3. **For a more extensive description, see below**
2. Export the peak table via **'Feature list methods'** → **'Export feature list'** → **'Export molecular networking files (e.g., GNPS, FBMN, IIMN, MetGem)'** (previously called *GNPS - feature based molecular networking*) Settings can be left default except for:
    - **'Filter rows: ALL'**;
    - **'Feature intensity: Height'**;
    - **'CSV export: COMPREHENSIVE'**;

<img src='https://user-images.githubusercontent.com/95709447/232190932-0a4d4f07-6de6-49dd-86b9-eb021a2609cc.png' alt="peaktable_export" width='600'>


***


### MZmine3 data pre-processing: step-by-step guide

**Disclaimer 1: The *Processing Wizard* is now available for MZmine3, which can set up a workflow in only a few clicks. Go check it out in the [MZmine3 Documentation](https://mzmine.github.io/mzmine_documentation/wizard.html).** 

**Disclaimer 2: This step-by-step guide is only a minimal working example for data preparation, intended for inexperienced users. This guide was last updated for MZmine 3.4. and may lag behind the most recent version of MZmine3. Please refer to the [MZmine3 Documentation](https://mzmine.github.io/mzmine_documentation/index.html)or the [Youtube Tutorial](https://www.youtube.com/watch?v=hk7WeXibReg) for more thorough guides and descriptions.**

1. **Download** and install the newest version of [MZmine3](http://mzmine.github.io/). 

2. (Optional) **convert** LC-MS/MS data into a format compatible with MZmine3, such as .mzXML or .mzML. An excellent tutorial on LC-MS/MS data conversion can be found in the [GNPS documentation](https://ccms-ucsd.github.io/GNPSDocumentation/fileconversion/). Data conversion can be done in different ways:
    - Use the **msConvert** program of the [**ProteoWizard** suite](https://proteowizard.sourceforge.io/). 
    - Use the [online conversion tool](https://gnps-quickstart.ucsd.edu/conversion) on the GNPS website. 

3. **Import** LC-MS/MS data into MZmine3 by going to **'Raw data methods'** → **'Raw data import'** and clicking on the import button respective to the data format at hand (e.g. **.mzML**).

4. **Detect** the MS1 datapoints: **'Raw data methods'** → **'Mass detection'** → **'Mass detection'**, with default settings except: 
    - **'Raw data files: All raw data files'**;
    - **'Scans: MS level 1'**; 
    - **'Mass detector: Centroid'**;
    - **'Noise Level: ~1E2 (qToF) or ~1E4 (orbitrap)'** (instrument-specific: check the data in live preview, set the value so that the instrument noise is cut off ("cut the grass"); 

<img src='https://user-images.githubusercontent.com/95709447/232187590-72a35a9a-7cb6-4be4-b261-0136952d21ab.png' alt="mzmine3_ms1_detection" width='600'>

5. **Detect** the MS/MS datapoints: **'Raw data methods'** → **'Mass detection'** → **'Mass detection'**, with default settings except for:
    - **'Raw data files: All raw data files'**;
    - **'Scans: MS level 2'**;
    - **'Mass detector: Centroid'**;
    - **'Noise Level: ~1E1'** (usually lower than MS1 → check the live preview and 'cut the grass');

<img src='https://user-images.githubusercontent.com/95709447/232187596-b5f40ef5-57eb-4375-8a3a-61047d1664d7.png' alt="mzmine3_ms2_detection" width='600'>

6. **Create** time/signal intensity traces (**EIC**, Extracted Ion Chromatograms): **'Feature detection'** → **'LC-MS'** → **'ADAP chromatogram builder'**. Use default settings except:
    - **'Raw data files: All raw data files'**;
    - **'Scans: MS level 1'**;
    - **'Min group size in # of scans: ~7'** (minimum number of consecutive scans a signal must appear in to be considered an EIC trace);
    - **'Group intensity threshold: ~5E2 (qtof), ~5E4 (orbitrap)'** (minimum intensity of a signal to be considered member of a group);
    - **'Min highest intensity : ~1E3 (qtof), ~1E5 (orbitrap)'** (minimum intensity of signal to start a new EIC);
    - **'Scan to scan accuracy: ~10 ppm (qtof), ~5 ppm (orbitrap)'** (expected mass deviation tolerance expected between scans);

<img src='https://user-images.githubusercontent.com/95709447/232187582-19e6ffc1-6f7d-48dc-a260-8249a85e70ae.png' alt="mzmine3_chrom_building" width='600'>

7. **Resolve** EICs into individual peaks (split up): **'Feature detection'** → **'chromatogram resolving'** → **'Baseline resolver'**, with default settings except:
   - **'Feature lists: all feature lists'**;
   - **'MS/MS scan pairing: ticked'**;
   - **'Min peak height: ~2E3 (qtof) ~2E5 (orbitrap)'** (minimal height/intensity a peak must reach to be considered signal and not noise);
   - **'Peak duration range: data-dependent'** (needs to be determined from data - how long is an average peak in minutes?);
   - **'Baseline level: data-dependent'** (new x-axis to resolve peaks - use the live preview);
   - **'Min # of data points: >=3'** (minimum of consecutive mass signals to draw a peak - must be a least 3, depends on scan rate of MS1);

<img src='https://user-images.githubusercontent.com/95709447/219876849-c4719d8b-6819-4448-88c2-bb5abb36cefb.png' alt="mzmine3_baseline_cutoff" width='600'>

8. **Collapse** isotopic peaks resulting from the same molecule: **'Feature list methods'** → **'Isotopes'** → **'13C isotope filter'**, with default parameter settings except:
   - **'Feature lists: all feature lists'**;
   - **'m/z tolerance: ~10 ppm (qtof), ~5ppm (orbitrap)'**;
   - **'Retention time tolerance: data-dependent** (dependent on lenth of LC-MS run); 

<img src='https://user-images.githubusercontent.com/95709447/232187570-79223b95-8971-45f7-a463-c9698e2f24c3.png' alt="mzmine3_13Cdeiso" width='600'>

9. **Align** peaks across samples and combine into a single feature list: **'Feature list methods'** → **'Alignment'** → **'Join aligner'**, with default parameter settings except:
   - **'m/z tolerance: ~20 ppm (qtof), ~10 ppm (orbitrap)'** (strongly depends on mass accuracy and resolution);
   - **'Weight for m/z: ~50'** (weight depends on mass resolution);
   - **'Retention time tolerance: data-dependent'** (depends on length of LC-MS run and on retention time drift between samples);
   - **'Weight for RT: ~50'** (weight depends on retention time reproducibility between samples);

<img src='https://user-images.githubusercontent.com/95709447/232187586-bd01d7b9-590d-4e8c-868f-d0dd23fedfd9.png' alt="mzmine3_join_aligner" width='600'>

10. **Filter** the peak list: **'Feature list methods'** → **'Feature list filtering'**: 
    - **'Feature List Row Filter: e.g. 1-20 (min)'** (filter out solvent peak at start of run and the wash step at the end of run);
    - **'Never remove feature with MS2 scan': unticked** (must be unticked to be able to remove undesired peaks with MS/MS);

11. Export the peak table via **'Feature list methods'** → **'Export feature list'** → **'Export molecular networking files (e.g., GNPS, FBMN, IIMN, MetGem)'** (previously called *GNPS - feature based molecular networking*). Settings can be left default except for:
    - **'Filter rows: ALL'**;
    - **'Feature intensity: Height'**;
    - **'CSV export: COMPREHENSIVE'**;

<img src='https://user-images.githubusercontent.com/95709447/232190932-0a4d4f07-6de6-49dd-86b9-eb021a2609cc.png' alt="peaktable_export" width='600'>

12. After exporting, make sure that the created peaktable ends with **"quant_full.csv"**. If not, the **'CSV export: COMPREHENSIVE'** parameter in the previous step was not set correctly. 