# Smart Health Systems (Omdena School)

Notebooks from my first Omdena School class, Smart Health Systems: ECG signal processing, heart rate variability (HRV) analysis and heartbeat classification in Python.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

## About

I took my first Omdena class for 5 weeks, including weekly tasks. This repository holds the project notebooks from that class. They work with electrocardiogram (ECG) data from PhysioNet and with a pre-processed MIT-BIH heartbeat dataset.

## Repository at a glance

| | |
|---|---|
| Created | November 13, 2021 |
| Last commit | December 10, 2021 |
| Commits | 4 |
| Main language | Jupyter Notebook (Python) |
| Status | Archived learning project, no longer maintained |

## What's inside

| Notebook | What it does |
|---|---|
| `SMART_HEALTH_SYSTEMS_PROJECT_II.ipynb` | **Project II** (Armielyn C. Obinguar and Akil): heartbeat type classification on the MIT-BIH train/test CSVs. It explores the class imbalance between beat types, then trains and compares logistic regression, SVMs (RBF and linear kernels) and a random forest using confusion matrices, classification reports and F1-scores. It ends with feature identification using recursive feature elimination (RFECV). |
| `Machine_Learning_Smart_Health_System_Armielyn_C_Obinguar.ipynb` | Downloads the PhysioNet **Apnea-ECG** database with `wfdb` and plots signal segments for each record. It detects R-peaks with BioSPPy, plots heart rate with `wfdb.processing`, computes RR intervals, removes ectopic beats and derives time-domain HRV features with `hrv-analysis` (mean NN, heart rate, SDNN, RMSSD and others). It finishes with one-sample t-tests over a table of HRV features (`MLSH.csv`) and an "Independent test" section. |
| `Project_3_Armielyn.ipynb` | Short start of a third project. It downloads the PhysioNet **INCART** 12-lead arrhythmia database and writes a helper that reads each patient's disease category, age and sex from the record header comments. |

**Note:** The CSV inputs (`mitbih_train.csv`, `mitbih_test.csv`, `MLSH.csv`) are not included in the repository. The PhysioNet records are downloaded by the notebooks at run time.

## Topics covered

- Reading and plotting physiological signals with `wfdb` (PhysioNet WFDB format)
- R-peak detection and heart rate computation (BioSPPy, `wfdb.processing`), with NeuroKit2 and PeakUtils installed for Project 3
- Heart rate variability: ectopic beat removal, interpolation and time-domain features (`hrv-analysis`)
- Statistical testing with SciPy (one-sample t-tests)
- Imbalanced multi-class classification with scikit-learn: logistic regression, SVM, random forest, RFECV

## Getting started

The notebooks were written for a Colab or Jupyter environment and install some packages inline. To run them locally:

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn wfdb biosppy hrv-analysis neurokit2 peakutils
jupyter notebook
```

The PhysioNet databases download automatically. For Project II, supply the MIT-BIH heartbeat CSVs (`mitbih_train.csv` and `mitbih_test.csv`) in the working directory.

## Commit history

- **Nov 13, 2021:** Repository created; uploaded Project II and the README.
- **Dec 3, 2021:** Added the Apnea-ECG and HRV analysis notebook.
- **Dec 10, 2021:** Added the INCART notebook (Project 3).

## Author

Armielyn Obinguar ([@armlynobinguar](https://github.com/armlynobinguar))
