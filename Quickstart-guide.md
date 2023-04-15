### Overview

This guide describes the essential steps to process and analyze data with FERMO. The data used in this guide was described in the article [**Mitja M. Zdouc et al. FERMO: a Dashboard for Streamlined Rationalized Prioritization of Molecular Features from Mass Spectrometry Data. bioRxiv (2022)**](https://doi.org/10.1101/2022.12.21.521422).

The example data can be found in the **'example_data'** folder on the [*FERMO GitHub page*](https://github.com/mmzdouc/FERMO).


#### Terminology

- **Sample**: a contiguous instrument run containing **MS1** (surveying) scans and or **MS2** (collision cell) scans. 
- **Molecular feature**: an LC-MS extracted ion chromatogram (EIC) peak with specific attributes (e.g. mass-to-charge-ratio *m/z*, retention time *RT*, ...). 
- **Peak table**: a table summarizing detected molecular features across samples.

### Step-by-Step Guide

1. Start FERMO, following the instructions in the installation guide in the [FERMO Wiki](https://github.com/mmzdouc/FERMO/wiki/Home/).

2. On the landing page, select the **Processing mode**.

<img src='https://user-images.githubusercontent.com/95709447/232226993-3f7b38a8-e1cc-4228-b213-e5b7eb707a35.png' alt="landing_page" width='800'>

3. On the **Processing mode** page, load the files by clicking on the respective buttons: 
    - *Load peak table* -> **"case_study_peak_table_quant_full.csv"**
    - *Load the MS/MS file* -> **"case_study_MSMS.mgf"**
    - *Specify format of quantitative biological data* -> **"Percentage-like"**
    - *Load quantitative biological data* -> **"case_study_bioactivity.csv"**
    - *Load group metadata table* -> **"case_study_group_metadata.csv"**
    - *Load spectral library* -> **"case_study_spectral_library.mgf"**

<img src='https://user-images.githubusercontent.com/95709447/232227210-5d16906e-56e2-4cca-bec3-b6844c743d17.png' alt="processing_page" width='800'>

4. (Optional) on the **Processing mode** page, set the "MS2Query" parameter on the right-hand side to "ON".

5. Start FERMO by clicking the **'Start FERMO'** button at the bottom of the page. Processing will take a few minutes. If MS2Query annotation was selected, library files are automatically downloaded from [Zenodo](https://zenodo.org/record/6997924) . Due to their size, this can take a while. Once processing is finished, the dashboard will load automatically. 

6. The dashboard is organized into six fields:
    - **Sample Information Tables (A)**
    - **Sample Chromatogram Overview (B)**
    - **Molecular Feature Information Table (C)**
    - **Cytoscape Spectral Similarity Networking (D)**
    - **Sample Chromatograms (E)**
    - **Filter and Export Panel**

<img src='https://user-images.githubusercontent.com/95709447/232230218-2bb3202f-d7f4-483f-8aec-c22001a431a2.png' alt="panel_overview" width='800'>

7. To display a specific sample, click on one of the rows in the **Sample Information Tables (A)**. This triggers the update of the **Sample Chromatogram Overview (B)**, which displays the molecular features detected in the sample. Hovering over a molecular feature presents general information. A click on a molecular feature focuses it, which triggers an update of the **Molecular Feature Information Table (C)**, the **Cytoscape Spectral Similarity Networking (D)**, and the **Sample Chromatograms (E)**.

<img src='https://user-images.githubusercontent.com/95709447/232227857-fbf3659a-5898-4463-a515-e6a36ee6cbff.png' alt="overview_table" width='450'>
<br/>
<img src='https://user-images.githubusercontent.com/95709447/232227850-a64b7704-5703-47f3-80c6-20a31e68d0ea.png' alt="main_chromatogram" width='800'>


8. In the **Molecular Feature Information Table (C)**, all information about the focused molecular feature is displayed. This includes its general attributes, its calculated scores, its annotations, and information about its similarity network.

<img src='https://user-images.githubusercontent.com/95709447/232227832-9ed79c18-66a6-4335-a98f-f2bbd87af6a3.png' alt="feature_info_table" width='300'>

9. In the **Sample Chromatograms (E)** view, the distribution of the focused molecular feature across samples is displayed, which can be used to determine the sample most suitable for further exploration (e.g. chromatographic isolation). 

<img src='https://user-images.githubusercontent.com/95709447/232227830-0a6bd0c1-db31-4d9a-b360-0b1e253d9f46.png' alt="sample_chrom" width='300'>

10. The **Cytoscape Spectral Similarity Networking (D)** shows the relationship between molecular features, based on similarity of their MS/MS spectra. Clicking nodes or edges triggers the **node information table** or **edge information table**, respectively, which are below the network view.

<img src='https://user-images.githubusercontent.com/95709447/232227836-88c5eb4a-1ae7-4ff1-aac8-7106f5b4bb41.png' alt="mol_networking" width='600'>

11. In the **Filter and Export Panel**, different filters can be set that change the current selection of molecular features. For example, to find all molecular features annotated as *siomycin*, enter "siomycin" into the "Annotation search" field and press enter. Filters can be also combined with each other, to generate more complex selection conditions.

<img src='https://user-images.githubusercontent.com/95709447/232227834-bfb140dd-f42b-48a1-98dd-65a10c8acb0a.png' alt="filter_export" width='300'>
