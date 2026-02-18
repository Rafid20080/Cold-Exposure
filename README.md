# Cold-Exposure
A Wearable BCI-XR System for Adjunctive Therapy in Substance Use Disorder Rehabilitation: Collective Neurophysiological Synchrony During Cold Exposure
# Cocaine Buzzkill: A Wearable BCI-XR System for Adjunctive Therapy

[![IEEE CBMS 2026](https://img.shields.io/badge/IEEE-CBMS%202026-blue)](https://www.cbms2026.org/)
[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

This repository contains the complete simulation and analysis code for the manuscript **"A Wearable BCI-XR System for Adjunctive Therapy in Substance Use Disorder Rehabilitation: Collective Neurophysiological Synchrony During Cold Exposure"**, submitted to the IEEE International Symposium on Computer-Based Medical Systems (CBMS 2026).

The code performs a comprehensive analysis of multi-participant Muse EEG datasets collected during cold exposure sessions. It generates the key publication-ready figures presented in the manuscript, including inter-brain correlation heatmaps, raw EEG traces, and beta power dynamics.

## 📁 Repository Structure


cocaine-buzzkill/
├── README.md # This file
├── requirements.txt # Python package dependencies
├── environment.yml # Conda environment specification
├── LICENSE # MIT License file
├── .gitignore # Files to ignore in git
│
├── code/ # All analysis scripts
│ ├── main_analysis.py # Main script to run the complete analysis
│ ├── config.py # Configuration file with dataset paths
│ ├── figure_1_correlation_heatmap.py
│ ├── figure_2_raw_eeg_traces.py
│ ├── figure_3_beta_power.py
│ └── utils.py # Helper functions for data loading & processing
│
├── figs/ # Generated figures (created by scripts)
│ ├── Figure_1_Correlation_Heatmap.pdf
│ ├── Figure_2_Raw_EEG_Traces.pdf
│ ├── Figure_3_Beta_Power.pdf
│ ├── Figure_4_Alpha_Distribution.pdf
│ ├── Figure_5_Beta_Power_Duplicate.pdf
│ ├── Figure_6_Data_Quality.pdf
│ └── 2026-02-09/ # Dataset-specific outputs
│ ├── correlation_matrix_2026-02-09.csv
│ ├── p_values_2026-02-09.csv
│ └── summary_2026-02-09.csv
│
└── data/ # Instructions for obtaining data (not included)
└── README.md





## 📊 Dataset

The complete dataset used in this study is publicly available at:  
**[http://wearcam.org/cocaine/](http://wearcam.org/cocaine/)**

It contains four pilot datasets collected in January-February 2026:
- **January 31, 2026**: 7 participants
- **February 4, 2026**: 3 participants
- **February 9, 2026**: 9 participants (primary analysis dataset)
- **February 11, 2026**: 5 participants

**Important**: The data files are not included in this repository due to size. You must download them from the link above and place them in the appropriate local directory as configured in `code/config.py`.



# In code/config.py
downloads_path = os.path.join(os.path.expanduser("~"), "Downloads")
feb9_path = os.path.join(downloads_path, "muse_snow_data_20260209")
feb11_path = os.path.join(downloads_path, "muse_snow_data_20260211", "muse_snow_data_20260211")
jan31_path = os.path.join(downloads_path, "drive-download-20260131T160801Z-3-001")
feb4_path = os.path.join(downloads_path, "data_2026_02_04")




## Additional Files to Create

### 1. `requirements.txt`

```txt
pandas>=1.5.0
numpy>=1.23.0
matplotlib>=3.5.0
seaborn>=0.12.0
scipy>=1.9.0
jupyter>=1.0.0
ipykernel>=6.0.0
spyder-kernels>=3.1.0
pillow>=9.5.0



name: cbms2026
channels:
  - conda-forge
  - defaults
dependencies:
  - python=3.9
  - pandas>=1.5.0
  - numpy>=1.23.0
  - matplotlib>=3.5.0
  - seaborn>=0.12.0
  - scipy>=1.9.0
  - jupyter>=1.0.0
  - ipykernel>=6.0.0
  - spyder-kernels>=3.1.0
  - pillow>=9.5.0
  - pip
  - pip:
    - -r requirements.txt




# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
env/
venv/
ENV/
env.bak/
venv.bak/
pythonenv*

# Jupyter Notebook
.ipynb_checkpoints
*.ipynb

# Spyder
.spyderproject
.spyproject
.ropeproject

# Data files (exclude large data)
*.csv
*.zip
*.h5
*.hdf5

# Figures (optional - uncomment if you don't want to commit figures)
# figs/*.pdf
# figs/*.png

# OS files
.DS_Store
Thumbs.db





# Dataset Information

The complete dataset used in this study is **not included** in this repository due to size limitations.

## Download Instructions

1. Go to: [http://wearcam.org/cocaine/](http://wearcam.org/cocaine/)
2. Download the following zip files:
   - `muse_snow_data_20260209.zip` (February 9 dataset - 9 participants)
   - `muse_snow_data_20260211.zip` (February 11 dataset - 5 participants)
   - `drive-download-20260131T160801Z-3-001.zip` (January 31 dataset - 7 participants)
   - `data_2026_02_04.zip` (February 4 dataset - 3 participants)

## Extraction

Extract the zip files to a location on your computer and update the paths in `code/config.py` accordingly.

## Expected Structure

After extraction, your directory should look like:





