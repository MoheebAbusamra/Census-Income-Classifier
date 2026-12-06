# Census-Income Classifier

Machine Learning Assignment 2: an imbalanced classification project.

**Question:** does an adult in the US earn **more than $50,000 a year**? About 8.6% of adults do, so the classes are imbalanced (about 10.6 to 1).

**Data:** US Census Bureau, Current Population Survey 1994–1995 (UCI *Census-Income (KDD)*). We use the train file only: 199,523 people, 40 features plus a sampling weight and the target. Column meanings are in [Column-Guide.md](Column-Guide.md).

## Repository

```
Census-Income-Classifier/
├── Census_Income_Classification.ipynb   # the project notebook
├── data/
│   └── census-income.data.gz            # Census train file, compressed (GitHub limits files to 100 MB)
├── README.md
└── Column-Guide.md                       # what every column means and what happens to it
```

pandas reads the `.gz` file directly, so there's no need to unzip it.

## How to run

```
pip install numpy pandas matplotlib seaborn scikit-learn
jupyter notebook Census_Income_Classification.ipynb
```

Run all cells from the top. Tested with Python 3.13, pandas 3.0 and scikit-learn 1.9.

## Progress

| Section | Content | Task | Status |
|---|---|---|---|
| 1 | Data: load, stratified split, cleaning with evidence (rules A–F) | 1 | ✅ |
| 2 | Data description: feature types, missing values, outliers, target | 1 | ✅ |
| 3 | Clustering: KMeans segments as a candidate feature | 2 | ✅ |
| 4 | Base models (LR, DT, SVM) and the accuracy trap | 3, 7 | ⏳ |
| 5 | Imbalance handling | 6 | ⏳ |
| 6 | Feature selection and tuning | 3, 4 | ⏳ |
| 7 | Ensembles (Bagging, Random Forest, AdaBoost, Stacking) | 3, 4 | ⏳ |
| 8 | Bias and variance | 5 | ⏳ |
| 9 | Test results | 6, 7 | ⏳ |

## Key facts so far

- **Split:** stratified 80/20 on the train file; the official test file is never used. Every decision uses the training part only.
- **After cleaning:** 114,753 training rows and 28,778 test rows, **21 features** (8 numeric, 12 categorical, 1 binary), 8.63% positive.
- **Missing values:** `country_self` 2.07%, `hispanic_origin` 0.47%. "Not in universe" means "doesn't apply", not missing.
- **Duplicates are kept:** they are different people with identical answers, not repeated records.
- **Clustering:** 6 KMeans segments with high-income rates from 0.7% (not working) to 33% (capital gains).

## Source

Census-Income (KDD) [Dataset]. (2000). UCI Machine Learning Repository. https://doi.org/10.24432/C5N30T
