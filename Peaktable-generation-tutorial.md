### Overview

For data analysis, FERMO needs pre-processed LC-MS/MS data in form of a peak table.

Below, you can find instructions on how to generate the peak table using MZmine3. 


***


### Quickstart: MZmine3 peak table export for FERMO

**For a more extensive description, see below**

Prepare the peak table by processing the LC-MS/MS data with MZmine3. Export the peak table via **'Feature list methods'** → **'Export feature list'** → **'Export molecular networking files (e.g., GNPS, FBMN, IIMN, MetGem)'** (previously called *GNPS - feature based molecular networking*). Settings can be left default except for: **'Filter rows: ALL'**, **'Feature intensity: Height'**, **'CSV export: COMPREHENSIVE'**.

<img src='https://user-images.githubusercontent.com/95709447/232190932-0a4d4f07-6de6-49dd-86b9-eb021a2609cc.png' alt="peaktable_export" width='600'>


***


### MZmine3 data pre-processing: step-by-step guide

**Disclaimer: MZmine3 is under active development. This guide is only a minimal working example for data preparation, intended for inexperienced users. This guide was last updated for MZmine 3.4. and may lag behind the most recent version of MZmine3. Please refer to the [MZmine3 Documentation](https://mzmine.github.io/mzmine_documentation/index.html) for more thorough guides and descriptions.**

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

[[https://github.com/mmzdouc/FERMO/blob/main/wiki_assets/mzmine3_chrom_building.png|alt=mzmine3_chrom_building.png]]

<img src='https://user-images.githubusercontent.com/95709447/232187582-19e6ffc1-6f7d-48dc-a260-8249a85e70ae.png' alt="mzmine3_chrom_building" width='600'>

7. **Resolve** extracted ion chromatograms into individual peaks (split up): **'Feature detection'** → **'chromatogram resolving'** → **'Baseline resolver'**, with default settings except **'Feature lists: all feature lists'**, **'MS/MS scan pairing: ticked'**, **'Min peak height: see explanation below'**; **'Peak duration range: see explanation below'**; **'Baseline level: see explanation below'**; **'Min # of data points: see explanation below'**. The parameter **'Min peak height'** sets the minimal height/intensity a peak must reach to be considered signal and not noise, and has to be determined by looking at the data. A pragmatic way to do this is to take the average height of a number of low-intensity peaks with nice (gaussian) peak shapes. The parameter **'Peak duration range'** depends on the LC method and the column used, and can be estimated by looking at a peak corresponding to a known compound. The parameter **'Baseline level'** is the absolute cutoff below which all data points are deleted and on which a 'new' x-axis is drawn. The **'Min # of data points'** sets the minimum number of consecutive mass signals a peak is allowed to have. This needs to be a minimum of 3 (start, maximum, stop), but should ideally be higher, and needs to be assessed by looking at the number of scans in the peak of a known compound.

![mzmine3_baseline_cutoff](https://user-images.githubusercontent.com/95709447/219876849-c4719d8b-6819-4448-88c2-bb5abb36cefb.png)

<img src='https://user-images.githubusercontent.com/95709447/219876849-c4719d8b-6819-4448-88c2-bb5abb36cefb.png' alt="mzmine3_baseline_cutoff" width='600'>

8. **Collapse** isotopic peaks resulting from the same molecule: **'Feature list methods'** → **'Isotopes'** → **'13C isotope filter'**, with default parameter settings except **'Feature lists: all feature lists'**, **'m/z tolerance: see explanation below'**, **'Retention time tolerance:  see explanation below'**. The **m/z tolerance** and the **retention time tolerance** can be set relatively strict, since the values are coming from a single LC-MS/MS run and should be fairly uniform.

[[https://github.com/mmzdouc/FERMO/blob/main/wiki_assets/mzmine3_13Cdeiso.png|alt=mzmine3_13Cdeiso.png]]

<img src='https://user-images.githubusercontent.com/95709447/232187570-79223b95-8971-45f7-a463-c9698e2f24c3.png' alt="mzmine3_13Cdeiso" width='600'>

9. **Align** peaks across samples: **'Feature list methods'** → **'Alignment'** → **'Join aligner'**, with default parameter settings except **'m/z tolerance: see explanation below'**; **'Weight for m/z: see explanation below'**; **'Retention time tolerance: see explanation below'**; **'Weight for RT: see explanation below'**. Here, features across the different sample feature lists are combined into a single feature list. For the parameters **'m/z tolerance'** and **'Retention time tolerance'**, the settings are dependent on how different the mass precision and the retention time variation of the individual samples are from each other. If they have been analyzed as part of the same batch, retention time drift and mass drift should be relatively similar. If samples were part of different batches, retention time drift and mass drift can lead to bigger differences, and therefore require larger tolerances. Similarly, for **'Weight for m/z'** and **'Weight for RT'** values should be adjusted dependent on aforementioned sample similarity. If no weight preference should be given, both values can be set to **50**. 

[[https://github.com/mmzdouc/FERMO/blob/main/wiki_assets/mzmine3_join_aligner.png|alt=mzmine3_join_aligner.png]]

<img src='https://user-images.githubusercontent.com/95709447/232187586-bd01d7b9-590d-4e8c-868f-d0dd23fedfd9.png' alt="mzmine3_join_aligner" width='600'>

10. **Filter** the peak list: **'Feature list methods'** → **'Feature list filtering'**. The filters can be applied upon individual preferences, but we suggest to use **'Feature List Row Filter'** and set a filter on the retention time window, so that the solvent peak at the beginning of the instrument run is removed. Also, we suggest to remove the wash step at the end of the LC gradient. In this case, the field **'Never remove feature with MS2 scan'** must not be ticked. While both the initial solvent peak and the wash step *may* contain valuable signals, they are also a common source of artifact signals. 

11. **Export** the peak table for analysis with FERMO:  **'Feature list methods'** → **'Export feature list'** → **'GNPS - feature based molecular networking'** and default settings except for **'Filter rows: ALL'**, **'Feature intensity: Peak height'**, **'CSV export: ALL'**. Save the files to a folder of your choice.

<img src='https://user-images.githubusercontent.com/95709447/232187602-4dbd672f-d402-4bb6-ad90-598ef1dd7907.png' alt="peaktable_export" width='600'>


12. The peak table export leads to three files. Only two of them are used for the further analysis: the peak table, which is a file ending with **'_quant_full.csv'**, and the file containing the MS/MS data, ending with **'.mgf'**. The third file, which ends in '_quant.csv', only contains limited information and is not used further. If the file ending in **'_quant_full.csv'** is missing, verify if the file export in MZmine3 was performed with the setting **'CSV export: ALL'**.
