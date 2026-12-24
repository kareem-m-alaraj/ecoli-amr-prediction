# EE418 – Predicting cefazolin resistance in *E. coli* from resistance genes

EE418 Introduction to Machine Learning, IUS, Fall 2026.
Team: Abdalkarim M.S. Alaraj, Hamza Hubanic, Amar Leka, Muhammed Maglic.

## Task
Binary classification: given the genes and mutations found in an *E. coli* genome, is the isolate **resistant (1)** or **susceptible (0)** to cefazolin?

## Data
- Source: NCBI Pathogen Detection, Isolates Browser (`data/isolates.csv`, downloaded 30 Oct 2026).
- Subset: **Walter Reed Army Medical Center** only (BioProject PRJNA809394). One major hospital, all clinical, human patients, 2019–2020, mostly urine.
- 1,914 isolates with a clear R/S cefazolin result (346 resistant, 18.1%). 162 intermediate results were dropped.
- Features: 244 genes/mutations (all that appear at least once in this subset), coded 0/1.
- Split: one stratified 80/20 train/test split (seed 42). Train 1,531 (277 resistant), test 383 (69 resistant). **The test set is used only once, at the end.**
- Known limit: only 640 distinct gene profiles for 1,914 isolates. 74.7% of test rows share a profile with a train row, and 32 train profiles hold both labels, covering 609 train rows (39.8%) — that is the dataset's error floor.

## Repo layout
- Notebooks at the root, one per step (and later one per model/person).
- `data/`: all tables (raw `isolates.csv` and everything the notebooks save).
- `figures/`: all plots.

## Running locally
The committed outputs were produced on WSL2 Ubuntu (Python 3.14) with the versions pinned in
`requirements.txt`. Native Windows works too. Set up a venv from the repo root:

Windows (PowerShell):
```powershell
py -3.14 -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

WSL / Linux:
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Then run the notebooks **from the repo root**, in order. They resolve `data/` and `figures/`
relative to the working directory, so running them from another folder will not find the data:

```
jupyter nbconvert --to notebook --execute --inplace 01_data_preparation.ipynb
jupyter nbconvert --to notebook --execute --inplace 02_eda.ipynb
jupyter nbconvert --to notebook --execute --inplace 03_feature_selection.ipynb
jupyter nbconvert --to notebook --execute --inplace 04_baselines_logreg.ipynb
jupyter nbconvert --to notebook --execute --inplace 12_rule_vs_model_comparison.ipynb
```

Or open them in Jupyter with `jupyter lab` and run each top to bottom.
Notebooks 04 and 12 are the slow ones (the in-fold rule search is a few minutes per drug).
On a small machine, cap the thread count before starting Jupyter:
- PowerShell: `$env:OMP_NUM_THREADS=1; $env:OPENBLAS_NUM_THREADS=1; $env:MKL_NUM_THREADS=1`
- bash: `export OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 MKL_NUM_THREADS=1`

On Windows, if scikit-learn fails to import with a blocked-DLL error, Smart App Control is on;
turn it off or use WSL.

## Notebooks (run in order)
| Notebook | What it does | Output |
|---|---|---|
| `01_data_preparation.ipynb` | load and repair the file, filter, labels, 0/1 gene table, split | `data/cefazolin_genes.csv`, `data/cefazolin_meta.csv` |
| `02_eda.ipynb` | class balance, gene frequency, beta-lactam gene groups, genes vs resistance (train only) | `figures/eda_*.png` |
| `03_feature_selection.ipynb` | chi2, mutual information, L1, RF importance compared inside CV, scored with LogReg / RandomForest / MLP (train only) | `data/fs_cv_results.csv`, `data/selected_genes_cefazolin_chi2_k30.csv`, `figures/fs_f1_vs_k.png` |
| `04_baselines_logreg.ipynb` | dummy (most_frequent + stratified), two hand-written rules, a searched best rule, logistic regression (plain / balanced / SMOTEN); F1, recall, precision, PR-AUC, ROC-AUC plus very major / major error rates | `data/cv_baselines_logreg.csv` |
| `12_rule_vs_model_comparison.ipynb` | screening pass: the corrected rule search vs LogReg / RandomForest / GradientBoosting (one default configuration each) across all 13 drugs with enough R and S (Walter Reed), to find where the rule baseline fails. Not the detailed model comparison: cefazolin's definitive results come from notebooks 04-07, cite those in the paper, not this notebook's cefazolin row | `data/cv_drug_comparison.csv`, `data/drug_comparison_summary.csv` |

The output tables are already in `data/`, so the model notebooks can start from them directly.

## Main cross-drug result
For 13 drugs with at least 30 isolates in both classes, the best rule found by search (nested
inside the CV folds) is compared with three models on the same folds. **No drug shows a model
beating the searched rule by more than one sd on F1**; the largest gaps are ampicillin (0.68 sd)
and cefazolin (0.64 sd), and the rule wins by more than one sd on trimethoprim-sulfamethoxazole.
On very major error the model is ahead by more than one sd on ampicillin and cefazolin only.
Six drugs are near-solved by one or two gene terms, e.g. `any(tet)` for tetracycline (F1 0.978).
See the conclusion in `12_rule_vs_model_comparison.ipynb` for the caveats. This is a screening
result with default model settings; for cefazolin, use the numbers from notebooks 04-07.

## Loading the data in a new notebook
```python
import pandas as pd
data = pd.read_csv("data/cefazolin_genes.csv")
train, test = data[data.split == "train"], data[data.split == "test"]
gene_cols = data.columns[3:]
X_train, y_train = train[gene_cols], train["resistant"]
```
Feature selection must stay **inside** the CV pipeline (see the end of notebook 03). Don't train on the saved gene list.

## Running
Paths in the notebooks are relative to the repo root (`data/...`, `figures/...`).
- **Jupyter:** needs pandas, numpy, scikit-learn, matplotlib and imbalanced-learn. Start Jupyter in the repo folder and open the notebooks.
- **Colab:** in the first cell run
  ```
  !git clone https://github.com/kareem-m-alaraj/ecoli-amr-prediction.git
  %cd ecoli-amr-prediction
  ```

## Decisions so far
- One institution (professor's advice); multi-study testing is left out of this course's scope.
- Cefazolin first; ciprofloxacin files are kept in `data/` from the earlier run.
- Stratified holdout + stratified CV on the train part.
- Feature selection: chi2, k = 30 (chosen from notebook 03's CV output, see the decision note there).
  k = 50 scores the same within one sd on all three evaluators, but the k = 30 gene list is the more stable
  one across folds (chi2 Jaccard 0.927 vs 0.818), and the list is what we interpret.
