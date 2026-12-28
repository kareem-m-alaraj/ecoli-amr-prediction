# EE418 – Predicting cefazolin resistance in *E. coli* from resistance genes

EE418 Introduction to Machine Learning, IUS, Fall 2026.
Team: Abdalkarim M.S. Alaraj, Hamza Hubanic, Amar Leka, Muhammed Maglic.

## Task
Binary classification: given the genes and mutations found in an *E. coli* genome, is the isolate **resistant (1)** or **susceptible (0)** to cefazolin?

**Short answer.** On the held-out test set, a rule found by searching ~7,700 candidate gene rules
inside cross-validation reaches F1 0.800 and the best model (an MLP) reaches 0.813 — a difference
this test set cannot resolve (McNemar mid-p = 0.77). The rule makes **no false-positive calls at
all** (precision 1.000 on 314 susceptible isolates). The models earn their place on the clinically
costly error: they cut the very major error rate from 0.333 to as low as 0.174, at the price of
some false alarms. See [Main result](#main-result-held-out-test-set).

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

## How to reproduce
`requirements.txt` pins the versions every committed output was produced with.
**The canonical run is a native Windows venv on Python 3.12.10** (Windows 11): all 12 notebooks
were re-executed top to bottom in that one environment, so the numbers in `data/`, `figures/` and
every notebook's stored output come from a single stack. Earlier runs were spread over several
machines and two scikit-learn minor versions; gradient boosting and SVM hyperparameter selection
are not reproducible across those, which is why a few numbers moved when the run was unified.

Windows (PowerShell) - the canonical setup:
```powershell
py -3.12 -m venv .venv-ee418
.venv-ee418\Scripts\Activate.ps1
pip install -r requirements.txt
```

WSL / Linux works too, but has not been re-verified since the pinned run:
```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Then run the notebooks **from the repo root**, in order. They resolve `data/` and `figures/`
relative to the working directory, so running them from another folder will not find the data:

```
for nb in 01_data_preparation 02_eda 03_feature_selection 04_baselines_logreg 05_trees \
          12_rule_vs_model_comparison 06_boosting_svm_mlp 07_knn_nb 09_interpretation \
          10_pca_clustering 11_other_drugs 08_final_test; do
  jupyter nbconvert --to notebook --execute --inplace $nb.ipynb || break
done
```

Note the order: **12 runs before 11** (11 reads the summary 12 writes), and **08 runs last**
(it reads the four cefazolin CV tables). Or open them in Jupyter with `jupyter lab` and run each
top to bottom in that order. A full pass is roughly 2-3 hours, most of it notebooks 06, 12 and 11. On the pinned run notebook 11
took 25 min (ampicillin 18.0, TMP-SMX 7.1, both printed by the notebook) and notebook 12's per-drug
times sum to 39 min.

In Colab, run the commented first cell of any notebook to clone the repo and install
`imbalanced-learn`, `xgboost` and (for notebook 09) `shap`.
On a small machine, cap the thread count before starting Jupyter:
- PowerShell: `$env:OMP_NUM_THREADS=1; $env:OPENBLAS_NUM_THREADS=1; $env:MKL_NUM_THREADS=1`
- bash: `export OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 MKL_NUM_THREADS=1`

On Windows, if scikit-learn fails to import with a blocked-DLL error, Smart App Control is on;
turn it off or use WSL.

## Notebooks

Run them in this order. It is filename order **except that 12 comes before 11**, because 11
reads the screen summary that 12 writes.

| # | Notebook | Owner | What it does | Output | Rough time |
|---|---|---|---|---|---|
| 1 | `01_data_preparation.ipynb` | shared | load and repair the file, filter, labels, 0/1 gene table, split | `data/cefazolin_genes.csv`, `data/cefazolin_meta.csv` | ~1 min |
| 2 | `02_eda.ipynb` | shared | class balance, gene frequency, beta-lactam gene groups, genes vs resistance (train only) | `figures/eda_*.png` | ~1 min |
| 3 | `03_feature_selection.ipynb` | shared | chi2, mutual information, L1, RF importance compared inside CV, scored with LogReg / RandomForest / MLP (train only) | `data/fs_cv_results.csv`, `data/selected_genes_cefazolin_chi2_k30.csv`, `figures/fs_f1_vs_k.png` | ~10-15 min |
| 4 | `04_baselines_logreg.ipynb` | Abdalkarim | dummy (most_frequent + stratified), two hand-written rules, the searched rule, logistic regression (plain / balanced / SMOTEN) | `data/cv_baselines_logreg.csv` | ~5-10 min |
| 5 | `05_trees.ipynb` | Amar | decision tree and random forest, three imbalance settings each, tuned | `data/cv_trees.csv` | ~10-20 min |
| 6 | `12_rule_vs_model_comparison.ipynb` | Abdalkarim | screening pass: the corrected rule search vs LogReg / RandomForest / GradientBoosting (one default configuration each) across all 13 drugs with enough R and S. Not the detailed comparison: for cefazolin cite notebooks 04-08, not this notebook's cefazolin row | `data/cv_drug_comparison.csv`, `data/drug_comparison_summary.csv` | ~20-40 min |
| 7 | `06_boosting_svm_mlp.ipynb` | Hamza | gradient boosting, XGBoost, SVM, MLP, tuned; plus a profile-grouped CV sensitivity check | `data/cv_boosting_svm_mlp.csv`, `figures/boosting_svm_mlp_f1_vme.png` | ~30-60 min |
| 8 | `07_knn_nb.ipynb` | Muhammed | k-NN and Bernoulli naive Bayes, tuned; train-vs-validation curves | `data/cv_knn_nb.csv`, `figures/knn_nb_train_vs_validation.png` | ~10-20 min |
| 9 | `09_interpretation.ipynb` | Amar | impurity, permutation and SHAP importance for the tree models; do the top genes match the biology | `figures/shap_summary_rf.png` | ~10-20 min |
| 10 | `10_pca_clustering.ipynb` | Hamza | PCA and k-means on the gene profiles; do unsupervised clusters line up with resistance | `figures/pca_*.png` | ~5 min |
| 11 | `11_other_drugs.ipynb` | Abdalkarim | ampicillin and TMP-SMX through the full tuned pipeline, to see if the cefazolin conclusion generalises | `data/cv_other_drugs.csv`, `data/error_floor_by_drug.csv`, `figures/other_drugs_f1_vme.png` | ~25-30 min |
| 12 | `08_final_test.ipynb` | Abdalkarim | **the held-out test set, opened once**: 16 pre-committed configurations, bootstrap CIs, McNemar, profile-overlap split | `data/test_results.csv`, `figures/final_test_*.png` | ~5-10 min |

The output tables are already in `data/`, so a model notebook can start from them directly
without re-running the earlier ones.

## Main result (held-out test set)

From `08_final_test.ipynb`: 383 isolates, 69 resistant, used once. Point estimate with a 95%
bootstrap confidence interval. VME = very major error (a resistant isolate called susceptible),
ME = major error (a susceptible isolate called resistant); lower is better for both.

| configuration | test F1 | precision | test VME | test ME | CV F1 |
|---|---|---|---|---|---|
| Dummy (stratified) | 0.135 [0.061, 0.216] | 0.141 | 0.870 | 0.175 | 0.174 |
| Rule A, hand-written | 0.698 [0.592, 0.789] | **1.000** | 0.464 | 0.000 | 0.661 |
| **Best searched rule** | **0.800 [0.710, 0.869]** | **1.000** | 0.333 | **0.000** | 0.728 |
| **MLP none** (best model) | **0.813 [0.729, 0.884]** | 0.926 | 0.275 | 0.013 | 0.759 |
| Random Forest class_weight | 0.800 [0.719, 0.866] | 0.789 | 0.188 | 0.048 | 0.745 |
| SVM class_weight | 0.797 [0.718, 0.863] | 0.770 | **0.174** | 0.054 | 0.733 |
| XGBoost class_weight | 0.789 [0.713, 0.857] | 0.767 | 0.188 | 0.054 | 0.745 |
| LogReg plain | 0.776 [0.679, 0.852] | 0.957 | 0.348 | 0.006 | 0.754 |
| Decision Tree none | 0.764 [0.672, 0.846] | 0.870 | 0.319 | 0.022 | 0.733 |
| BernoulliNB SMOTEN | 0.690 [0.622, 0.764] | 0.586 | **0.159** | 0.131 | 0.658 |

**The searched rule and the best model cannot be told apart on this test set.** The MLP reaches
F1 0.813 against the rule's 0.800; they agree on 371 of 383 isolates, and of the 12 they disagree
on the rule is right on 6 and the model on 6 (McNemar mid-p = 0.77). The models' real advantage is
on very major error: `SVM class_weight` cuts VME from 0.333 to 0.174 while keeping F1, at the cost
of calling about 17 susceptible isolates resistant. Which approach is "better" depends entirely on
which metric you name.

**The searched rule made no false-positive call at all: precision exactly 1.000, 0 of 314
susceptible test isolates called resistant** (bootstrap CI [1.000, 1.000]). Rule A does the same.
Every model trades some of that away — the MLP calls 4 susceptible isolates resistant and
`XGBoost class_weight` calls 17. This is the one unqualified result in the table.

**The rule's advantage does not come from genotype overlap.** On the 97 test isolates whose exact
genotype never appeared in training, the rule scores F1 0.833 [0.698, 0.943] and the MLP
0.776 [0.625, 0.902]; on the 286 familiar-profile isolates it is 0.776 vs 0.838. If anything the
rule holds up at least as well on unseen genotypes, but those two intervals overlap across almost
their whole range, so 97 isolates cannot establish that as a result.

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

## Decisions so far
- One institution (professor's advice); multi-study testing is left out of this course's scope.
- Cefazolin first; the ciprofloxacin files (`data/cipro_*.csv`, `data/selected_genes_cipro_chi2_k20.csv`)
  are kept from the earlier run and are not used by any notebook.
- Stratified holdout + stratified CV on the train part.
- Feature selection: chi2, k = 30 (chosen from notebook 03's CV output, see the decision note there).
  k = 50 scores the same within one sd on all three evaluators, but the k = 30 gene list is the more stable
  one across folds (chi2 Jaccard 0.93 at k = 30 vs 0.82 at k = 50; exact values in `data/fs_stability.csv`),
  and the list is what we interpret.
  k = all is run everywhere as a sensitivity check and is consistently better by about 0.015 F1,
  always inside one sd; k = 30 buys a stable, interpretable list for that price.

## Limitations
- **Tuning bias.** Hyperparameters were chosen with `GridSearchCV` on the whole training split and
  the winning configuration was then cross-validated on that same split (notebooks 04-07 and 11),
  so every model's cross-validation score carries a small upward selection bias, as does reporting
  the best of several imbalance settings per model. The searched-rule baseline carries no such
  bias, because a fresh rule is selected inside each fold and scored only on that fold's held-out
  isolates. Both biases favour the models over the rule, so the finding that no model clearly beats
  the rule holds despite them. The test evaluation in notebook 08 is free of this asymmetry.
- **Repeated strains.** 74.7% of test isolates share their exact gene profile with a training
  isolate, because the isolates come from one hospital over two years. A profile-grouped
  cross-validation (notebook 06) lowers F1 by 0.011-0.049, so the stratified estimate is mildly
  optimistic for a genuinely new strain and about right for the next isolate at this hospital.
  Notebook 08 splits the test set both ways.
- **One institution.** Nothing here shows whether these rules or models transfer to another
  hospital; this dataset cannot answer that.
- **No threshold tuning.** Every model predicts at its default 0.5 cut and the rule has no
  threshold, so VME and ME would both move if a threshold were chosen for clinical cost.
- **Error floor.** 32 training gene profiles carry both labels and cover 609 of 1,531 training
  rows, so part of the error cannot be removed by any presence/absence model.
- **Two searched-rule numbers.** Notebook 04 reports F1 0.728 for cefazolin and notebook 12's
  cross-drug row reports 0.721. These are different quantities, not a better and a worse search:
  notebook 12 rebuilds the gene table per drug from `isolates.csv`, so its gene columns and family
  predicates are built over a different column set. Cite notebook 04 (and 08) for cefazolin.
