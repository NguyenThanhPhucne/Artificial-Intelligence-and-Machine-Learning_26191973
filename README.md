# Multi-class Classification for Cloud Network Intrusion Detection on AWS Using CSE-CIC-IDS2018

This is my project for CMP6202 Artificial Intelligence and Machine Learning (Birmingham City University, 2026–27). I
train seven classifiers to label network flows as Benign, FTP-BruteForce or SSH-Bruteforce, using one day of the
CSE-CIC-IDS2018 dataset.

## Notebooks

Run them in this order. Each notebook uses files saved by the ones before it.

| Notebook | What it does | Raw files needed |
|---|---|---|
| `01_data_preparation.ipynb` | Loads the dataset, cleans it, removes duplicates and takes a 75,000-flow sample | `02-14-2018.csv` |
| `02_exploratory_analysis.ipynb` | Splits the data and explores the training set | none |
| `03_modelling.ipynb` | Builds the pipelines, compares and tunes seven models with cross-validation | none |
| `04_evaluation.ipynb` | Tests the models, runs the comparison experiments, tries an unseen day and compares the models | `02-14-2018.csv`, `02-15-2018.csv` |

## Data

The raw files are too big for GitHub (about 360 MB each), so download these two days yourself:

| Day | File on Kaggle | File on AWS | Used in |
|---|---|---|---|
| 14 February 2018 | `02-14-2018.csv` | `Wednesday-14-02-2018_TrafficForML_CICFlowMeter.csv` | Notebooks 01 and 04 |
| 15 February 2018 | `02-15-2018.csv` | `Thursday-15-02-2018_TrafficForML_CICFlowMeter.csv` | Notebook 04 |

- **Kaggle (the files I used):** *IDS 2018 Intrusion CSVs (CSE-CIC-IDS2018)*,
  <https://www.kaggle.com/datasets/solarmainframe/ids-intrusion-csv>. Download the two files from the list on that page.
- **AWS (the original source):** Registry of Open Data, <https://registry.opendata.aws/cse-cic-ids2018>. Rename the two
  files to the Kaggle names.

Put them here, with the Kaggle file names:

```
IDS 2018 Intrusion CSVs (CSE-CIC-IDS2018)/02-14-2018.csv
IDS 2018 Intrusion CSVs (CSE-CIC-IDS2018)/02-15-2018.csv
```

The cleaned 75,000-flow sample is already in `data/processed/`, so notebooks 02 and 03 run without the raw files.
Notebook 01 also reads `data/reference/cicflowmeter_features.csv`, which is in this repository.

### Licence and citation

- **Licence:** CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), as listed for the Kaggle mirror I used.
- **Citation:** the Canadian Institute for Cybersecurity asks that “any use or redistribution of the data must include a
  citation to the CSE-CIC-IDS2018 dataset and a link to this page in AWS”
  (<https://www.unb.ca/cic/datasets/ids-2018.html>, section 5). The AWS page is linked above.
- **My changes:** `data/processed/sample_75k_dedup.parquet` comes from `02-14-2018.csv`. I removed rows with Infinity,
  NaN or impossible negative values, removed duplicate and contradictory flows, and took a sample of 75,000 flows
  that keeps every FTP flow (seed 42). The counts are in `reports/tables/3_3_cleaning_stages.csv`.

> Sharafaldin, I., Lashkari, A.H. and Ghorbani, A.A. (2018) ‘Toward generating a new intrusion detection dataset and
> intrusion traffic characterization’, *Proceedings of the 4th International Conference on Information Systems Security
> and Privacy (ICISSP 2018)*. SciTePress, pp. 108–116. Available at: https://doi.org/10.5220/0006639801080116.

## Run on Google Colab

1. Upload this folder to Google Drive as `MyDrive/CMP6202_NIDS/Project/` and add the two raw files.
2. Open a notebook from Drive with Google Colab. If the folder is somewhere else, change the path in the first cell.
3. Run the first cell and allow Drive access, then run the other cells in order.
4. Run notebook 03 before notebook 04, because notebook 04 loads the models that notebook 03 saves.

To run the notebooks on a computer instead, replace the first code cell with `%cd ..`, so that they run from the project
folder.

The outputs saved in the notebooks and in `reports/` come from a run on Google Colab on 24 December 2026, with the
libraries that Colab already has. Every random step uses seed 42, but other library versions can choose different
settings and give slightly different scores. Timings change on every run.

## Folders

| Path | Content |
|---|---|
| `notebooks/` | The four notebooks |
| `data/processed/` | The cleaned 75,000-flow sample (Parquet) |
| `data/reference/` | Descriptions of the CICFlowMeter features |
| `models/` | Tuned models, saved by notebook 03 (not in this repository) |
| `reports/` | Figures (PNG) and result tables (CSV) saved by the notebooks |
