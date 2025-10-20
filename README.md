# Machine Learning for Intrusion Detection

Jupyter notebooks exploring supervised baselines across all datasets and anomaly detection specifically on NSL-KDD. Each notebook covers data loading, preprocessing, model training, and evaluation with clear explanations.

Included datasets:

- UNSW-NB15 - https://research.unsw.edu.au/projects/unsw-nb15-dataset
- NSL-KDD - https://www.unb.ca/cic/datasets/nsl.html
- CIC-IDS2017 - https://www.unb.ca/cic/datasets/ids-2017.html

Quick start:

1. Create and activate a Python 3.10+ environment.
2. Install dependencies:
   - `pip install -r requirements.txt`
3. Download the datasets from the links above and place the files in a local folder of your choice.
4. Open the notebooks in `notebooks/` and set `DATA_DIR` in the first cell to your local dataset folder.
5. Run the notebooks from top to bottom.

Notebook index:

- `00_Overview_Summary.ipynb` - High-level results and discussion.
- `01_UNSW_NB15_Baseline.ipynb` - Logistic Regression and RandomForest baselines.
- `02_NSL_KDD_Baseline.ipynb` - Logistic Regression and RandomForest baselines.
- `02b_NSL_KDD_Anomaly_Detection.ipynb` - Isolation Forest and One-Class SVM trained on normal-only data.
- `03_CICIDS2017_TimeSplit_Baseline.ipynb` - Time-based split baseline to avoid temporal leakage.

Ethics:

- Intrusion detection datasets may contain artifacts and biases; avoid over-claiming results.
- Prefer time-based splits for chronological data (e.g., CIC-IDS2017) and avoid target leakage.
