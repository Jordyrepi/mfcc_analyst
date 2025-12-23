# 🎧 MFCC Audio Feature Exploration

## 📌 Project Overview

**MFCC Audio Feature Exploration** is an audio analysis project designed to extract **Mel Frequency Cepstral Coefficients (MFCC)** from audio files and transform them into a structured numerical dataset. This processed data is ready for:

* Advanced Audio Analysis
* Machine Learning (Audio Classification)
* Speech & Sound Research
* Dataset Preparation for Deep Learning

This project is built with a step-by-step approach, making it beginner-friendly and optimized for **Jupyter Notebooks** within **Visual Studio Code**.

## 🎯 Project Goals

* Process audio files in a structured pipeline.
* Remove silence automatically from recordings.
* Segment long audio into fixed-duration clips.
* Extract MFCCs as representative numerical features.
* Export results to CSV for downstream tasks.
* Provide visualizations for data exploration.

## 📁 Project Structure

```text
mfcc_project/
│
├── data/                     # Input audio files (.wav, .mp3, etc.)
│
├── outputs/
│   ├── tables/               # Extracted MFCC features (CSV)
│   └── plots/                # MFCC & PCA visualizations
│
├── mfcc_exploration.ipynb    # Main Analysis Notebook
│
├── venv/                     # Python Virtual Environment
│
└── README.md                 # Project Documentation

```

## 🧰 Libraries Used & Their Purpose

| Library | Usage |
| --- | --- |
| **os** | File navigation and directory management. |
| **numpy** | Numerical operations and array manipulation. |
| **pandas** | Dataset management and CSV export. |
| **librosa** | Audio processing & MFCC extraction. |
| **matplotlib** | Plotting graphs and spectrograms. |
| **scikit-learn** | Data standardization and PCA reduction. |

## ⚙️ Environment Requirements

* **Python:** 3.10 – 3.12
* **Editor:** Visual Studio Code
* **Extensions:** Python, Jupyter

## 🚀 Mandatory Setup

### STEP 1 — Clone Repository

```bash
git clone https://github.com/username/mfcc_project.git
cd mfcc_project

```


### STEP 2 — Create Virtual Environment

```bash
python -m venv venv

```

### STEP 3 — Activate Virtual Environment

**Windows (PowerShell):**

```powershell
.\venv\Scripts\activate

```

*Once activated, your terminal should show `(venv)`.*

### STEP 4 — Upgrade pip

```bash
python -m pip install --upgrade pip

```

### STEP 5 — Install Required Libraries

```bash
pip install numpy pandas librosa matplotlib scikit-learn ipykernel

```

### STEP 6 — Register Kernel for Jupyter

```bash
python -m ipykernel install --user --name mfcc-venv --display-name "Python (mfcc-venv)"

```

### STEP 7 — Launch Notebook

1. Open `mfcc_exploration.ipynb` in VS Code.
2. When prompted for a Kernel, select **Python (mfcc-venv)**.

## 🧪 Mandatory Environment Test

Run this in the first cell of your notebook:

```python
import sys
print(sys.executable) # Should show 'mfcc_project\venv\'

import librosa, numpy, pandas, matplotlib
print("All imports OK 🎉")

```

## 🧠 Code Workflow Explanation

1. **Import Libraries:** Load all tools for audio, math, and plotting.
2. **Configuration:** Set directories and parameters (Sample Rate, Segment Duration).
3. **Discovery:** Scan `data/` folder for valid audio files.
4. **Loading:** Convert audio signals into numerical arrays.
5. **Trimming & Segmentation:** Remove silence and split audio into fixed segments.
6. **MFCC Extraction:** Calculate MFCCs to represent unique vocal characteristics.
7. **Feature Aggregation:** Compress raw MFCCs into **Mean** and **Standard Deviation**.
8. **Functionalization:** Wrap the process into a reusable extraction function.
9. **Batch Processing:** Automatically process all files in the dataset.
10. **Dataset Creation:** Merge all features into a master DataFrame.
11. **Export:** Save the final dataset to `outputs/tables/`.
12. **Visualizations:** Generate heatmaps, distribution plots, and **PCA (Principal Component Analysis)** for data exploration.

## 📊 Output Files

| File | Description |
| --- | --- |
| `mfcc_features.csv` | The final structured numerical dataset. |
| `mfcc_plot.png` | Heatmap visualization of an audio segment. |
| `pca_plot.png` | 2D visualization of data clusters. |

## 🔮 Future Work

* Developing an Audio Classification model.
* Implementing Speaker Recognition.
* Integrating Deep Learning (CNN/RNN).

## 🧑‍💻 Author

**Jordy Juniqno Grifith Repi**
Audio Feature Exploration Project
2025

---
