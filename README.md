# EE418 – Predicting ciprofloxacin resistance in *E. coli* from resistance genes

EE418 Introduction to Machine Learning, IUS, Fall 2026.
Team: Abdalkarim M.S. Alaraj, Hamza Hubanic, Amar Leka, Muhammed Maglic.

## Task
Binary classification: given the genes and mutations found in an *E. coli* genome, is the isolate **resistant (1)** or **susceptible (0)** to ciprofloxacin?

## Data
- Source: NCBI Pathogen Detection, Isolates Browser (`data/isolates.csv`, downloaded 30 Oct 2026).
- Subset: **Walter Reed Army Medical Center** only (BioProject PRJNA809394). One major hospital, all clinical, human patients, 2019–2020, mostly urine.
- 2,067 isolates with a clear R/S ciprofloxacin result (347 resistant, 16.8%). 9 intermediate results were dropped.
- Features: 254 genes/mutations (all that appear at least once in this subset), coded 0/1.
- Split: one stratified 80/20 train/test split (seed 42). Train 1,653, test 414. **The test set is used only once, at the end.**

## Repo layout
- Notebooks at the root, one per step (and later one per model/person).
- `data/`: all tables (raw `isolates.csv` and everything the notebooks save).
- `figures/`: all plots.

## Notebooks (run in order)
| Notebook | What it does | Output |
|---|---|---|
| `01_data_preparation.ipynb` | load and repair the file, filter, labels, 0/1 gene table, split | `data/cipro_genes.csv`, `data/cipro_meta.csv` |
| `02_eda.ipynb` | class balance, gene frequency, genes vs resistance (train only) | `figures/eda_*.png` |
| `03_feature_selection.ipynb` | chi2, mutual information, L1, RF importance compared inside CV (train only) | `data/fs_cv_results.csv`, `data/selected_genes_cipro_chi2_k20.csv`, `figures/fs_f1_vs_k.png` |

The output tables are already in `data/`, so the model notebooks can start from them directly.

## Loading the data in a new notebook
```python
import pandas as pd
data = pd.read_csv("data/cipro_genes.csv")
train, test = data[data.split == "train"], data[data.split == "test"]
gene_cols = data.columns[3:]
X_train, y_train = train[gene_cols], train["resistant"]
```
Feature selection must stay **inside** the CV pipeline (see the end of notebook 03). Don't train on the saved gene list.

## Running
Paths in the notebooks are relative to the repo root (`data/...`, `figures/...`).
- **Jupyter:** needs pandas, numpy, scikit-learn and matplotlib. Start Jupyter in the repo folder and open the notebooks.
- **Colab:** in the first cell run
  ```
  !git clone https://github.com/kareem-m-alaraj/ecoli-amr-prediction.git
  %cd ecoli-amr-prediction
  ```

## Decisions so far
- One institution (professor's advice); multi-study testing is left out of this course's scope.
- Ciprofloxacin first; ceftriaxone and amoxicillin-clavulanate later if time allows.
- Stratified holdout + stratified CV on the train part.
- Feature selection: chi-square, k = 20 (the most stable method; all methods score about the same).
