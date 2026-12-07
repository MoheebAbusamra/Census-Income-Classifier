<div align="center">

<img src="assets/banner.svg" alt="Census Income Classifier: a robot scanning a crowd for the 1 in 12 high earners" width="100%">

<br>

![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![imbalanced-learn](https://img.shields.io/badge/imbalanced--learn-pipeline-7B61FF?style=for-the-badge)
![mlxtend](https://img.shields.io/badge/mlxtend-SFS%20%7C%20bias--variance-2EA44F?style=for-the-badge)
![MLflow](https://img.shields.io/badge/MLflow-tracked-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

**Only 8.6% of US adults in the 1994-95 Census survey earn more than $50k.**<br>
This project finds them, and judges every model by **what its mistakes cost**, not by accuracy.

[The problem](#the-problem) · [Pipeline](#the-pipeline) · [Models](#the-models) · [Results](#results) · [Insights](#what-the-project-shows) · [Run it](#run-it-yourself)

</div>

---

<a id="at-a-glance"></a>

## <img src="assets/icons/bolt.svg" width="26" height="26" alt=""> At a glance

| | |
|---|---|
| <img src="assets/icons/trophy.svg" width="20" height="20" alt=""> **Best model** | SVM (RBF kernel), 10 features, random undersampling 1 : 2 |
| <img src="assets/icons/users.svg" width="20" height="20" alt=""> **High earners found** | **75%** of them on unseen data (recall 0.747) |
| <img src="assets/icons/target.svg" width="20" height="20" alt=""> **Contacts that hit** | **44%** (precision 0.442), about 5× the 8.6% base rate |
| <img src="assets/icons/coins.svg" width="20" height="20" alt=""> **Cost of mistakes** | **−56%** vs contacting nobody, **−79%** vs contacting everyone |
| <img src="assets/icons/trend.svg" width="20" height="20" alt=""> **Ranking quality** | ROC-AUC 0.916, PR-AUC 0.622 (random guessing: 0.086) |
| <img src="assets/icons/equal.svg" width="20" height="20" alt=""> **Honest note** | SVM, Stacking and AdaBoost are practically tied (within 2%). SVM won by a rule fixed *before* the test. |

---

<a id="the-problem"></a>

## <img src="assets/icons/crosshair.svg" width="26" height="26" alt=""> The problem

Imagine a bank that wants to offer a premium product to high earners. It has census-style information about people (age, education, job, weeks worked, investment income…) and must decide **whom to contact**.

- **The classes are imbalanced:** only about 1 adult in 12 earns more than $50k. A "model" that says *nobody* is a high earner is right 91.4% of the time, and is completely useless.
- **The two mistakes don't cost the same.** A missed high earner (a lost sale) is assumed to cost **5×** a wasted contact. So every model is judged by **cost = 5 × missed + 1 × false alarm**, ranked by **PR-AUC**, and accuracy is only a warning sign.

---

<a id="the-pipeline"></a>

## <img src="assets/icons/workflow.svg" width="26" height="26" alt=""> The pipeline

<img src="assets/pipeline.svg" alt="The seven stages: raw data, clean, cluster, balance, tune and select, ensemble, cut-off and test" width="100%">

| # | Stage | What happens | Why |
|:-:|---|---|---|
| 1 | **Split** | Stratified 80 / 20 split of the official *train* file (the official test file is never used). | Every decision is made on the training part; the test part is touched **once**, at the end. |
| 2 | **Clean** | Adults only, drop columns recorded in only one survey year, near-constant columns and redundant pairs (Cramér's V / correlation ≥ 0.7). Every rule is backed by evidence. | 40 raw features → **21** clean ones, no leakage. |
| 3 | **Cluster** | KMeans (k = 6, chosen by silhouette) on the numeric features gives a `segment` feature: *capital gains, capital losses, dividends, salaried, hourly paid, not working*. | The segments' high-income rates range from 0.7% to 33%, and all three models later **chose** this feature. |
| 4 | **Balance** | Class weights, random undersampling and SMOTE-NC compared inside the pipeline, on training folds only. | **Undersampling 1 : 2** gave the lowest cost for every model (up to −36%). |
| 5 | **Tune & select** | Grid search → forward / backward feature selection (SFS / SBS, one-standard-error rule) → grid search again. Validation and learning curves for every model. | Each model gets the settings *and* the features that suit it. Every run is logged to **MLflow**. |
| 6 | **Ensemble** | Bagging, Random Forest, AdaBoost and Stacking, built from the tuned models and tuned again. A bias-variance decomposition shows *why* they help. | Averaging removed about **96%** of a single tree's variance. |
| 7 | **Cut-off & test** | Each model's cheapest cut-off is found on out-of-fold scores, the winner is fixed, and then all 7 models are scored on the test part once. | The test confirms the choice instead of making it. |

---

<a id="the-models"></a>

## <img src="assets/icons/robot.svg" width="26" height="26" alt=""> The models

**Three base models**, each tuned and given its own features:

| Model | How it decides | Tuned settings | Features | PR-AUC (CV) |
|---|---|---|:-:|:-:|
| **Logistic Regression** | Weighted sum of the features → S-curve → probability | C = 10, L1 penalty | 12 | 0.600 |
| **Decision Tree** | A chain of yes/no questions | entropy, no depth limit, ≥ 50 people per leaf | 10 | 0.560 |
| **SVM** (`SVC`, RBF) | The widest-margin curved boundary between the classes | C = 10, gamma = 0.01 | 10 | 0.608 |

**Four ensembles** built on top of them:

<img src="assets/ensemble.svg" alt="Four robot panels explaining Bagging, Random Forest, AdaBoost and Stacking" width="100%">

---

<a id="results"></a>

## <img src="assets/icons/chart.svg" width="26" height="26" alt=""> Results

<img src="assets/results.svg" alt="Test cost by model: SVM 5,468 is the lowest; the dummy has the highest accuracy but costs 12,375" width="100%">

<details>
<summary><b>Full test table (tuned cut-off)</b></summary>

<br>

| Model | PR-AUC | ROC-AUC | Recall | Precision | Accuracy | Cost |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| <img src="assets/icons/star.svg" width="16" height="16" alt=""> **SVM** | 0.622 | 0.916 | 0.747 | 0.442 | 0.897 | **5,468** |
| Stacking | 0.632 | **0.924** | 0.731 | 0.457 | 0.902 | 5,475 |
| AdaBoost | **0.637** | 0.923 | 0.724 | 0.455 | 0.902 | 5,567 |
| Random Forest | 0.624 | 0.922 | 0.709 | **0.465** | **0.905** | 5,618 |
| Logistic Regression | 0.603 | 0.922 | **0.761** | 0.412 | 0.886 | 5,648 |
| Bagging | 0.610 | 0.917 | 0.728 | 0.429 | 0.893 | 5,767 |
| Decision Tree | 0.574 | 0.909 | 0.685 | 0.445 | 0.899 | 6,015 |
| *Contact nobody (dummy)* | n/a | n/a | 0.000 | n/a | 0.914 | 12,375 |
| *Contact everyone* | n/a | n/a | 1.000 | 0.086 | 0.086 | 26,303 |

The test scores are slightly **better** than the training part's out-of-fold scores for every model, so nothing was overfitted to the training part.

</details>

<details>
<summary><b>What if a missed high earner doesn't cost exactly 5×?</b></summary>

<br>

Only the cut-off is re-chosen (on the training part); the models stay the same.

| Cost ratio (miss : false alarm) | SVM cut-off | People contacted | Recall | Precision | Cheapest model on test |
|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 : 1 | 1.138 | 1,474 | 0.42 | 0.70 | AdaBoost |
| 2 : 1 | 0.709 | 2,252 | 0.55 | 0.61 | AdaBoost |
| 3 : 1 | 0.412 | 2,945 | 0.63 | 0.53 | Stacking |
| **5 : 1** | **0.007** | **4,181** | **0.75** | **0.44** | **SVM** |
| 10 : 1 | −0.574 | 6,509 | 0.86 | 0.33 | Stacking |

**Stacking is first or second at every ratio**, which makes it the safest choice when the real cost ratio is unknown.

</details>

---

<a id="what-the-project-shows"></a>

## <img src="assets/icons/bulb.svg" width="26" height="26" alt=""> What the project shows

1. **Handling the imbalance mattered more than the choice of model.** Undersampling cut the cost by up to 36%. Tuning, feature selection and ensembles then added at most about 0.015 PR-AUC to the strong models.
2. **Accuracy lies on imbalanced data.** The dummy that contacts nobody has the *highest* accuracy (91.4%) and finds nobody.
3. **Undersampling quietly moves the threshold.** With 1 : 2 undersampling, a score of 0.5 corresponds to a real chance of about 1/6, which is exactly the cost-optimal cut-off for a 5 : 1 cost. Tuning the cut-off confirmed the default rather than beating it. It pays off as soon as the ratio changes (−37% at 1 : 1).
4. **Ensembles fix variance, not bias.** Bagging removed about 96% of the tree's variance. Logistic Regression has almost no variance to remove, so its limit is its straight-line boundary.
5. **Unsupervised features can help supervised models.** The KMeans `segment` (the kind of income a person has) was chosen by all three models' feature selection.
6. **Leaves beat depth for trees.** Requiring ≥ 50 people per leaf took the tree from PR-AUC 0.242 to 0.560; a depth limit wasn't even needed.

---

<a id="run-it-yourself"></a>

## <img src="assets/icons/terminal.svg" width="26" height="26" alt=""> Run it yourself

```bash
git clone https://github.com/MoheebAbusamra/Census-Income-Classifier.git
cd Census-Income-Classifier
pip install -r requirements.txt
jupyter notebook Census_Income_Classification.ipynb
```

- Run all cells from the top. The data (`data/census-income.data.gz`) is read directly by pandas, with no unzipping needed.
- Tuning, feature selection and Stacking train many SVMs, so the full notebook takes a while on a laptop CPU.
- **Experiment tracking:** every grid-search run is logged to a local `mlruns/` folder (git-ignored). To browse it:

  ```bash
  mlflow ui --backend-store-uri ./mlruns
  ```

  If MLflow refuses the local file store, set `MLFLOW_ALLOW_FILE_STORE=true` first, as the notebook does.

---

<a id="repository"></a>

## <img src="assets/icons/folder.svg" width="26" height="26" alt=""> Repository

```
Census-Income-Classifier/
├── Census_Income_Classification.ipynb   # the whole project, sections 1 to 9
├── Column-Guide.md                      # all 42 columns: meaning, kept or removed, and why
├── data/
│   └── census-income.data.gz            # the Census train file, compressed
├── assets/                              # README graphics
├── requirements.txt
└── README.md
```

---

<a id="limitations"></a>

## <img src="assets/icons/alert.svg" width="26" height="26" alt=""> Limitations

- **Old data:** 1994-95 incomes. The project demonstrates the *method*, not a model for today.
- **The 5 : 1 cost is an assumption.** The cost-ratio check shows how the choices shift with it.
- **Grid edges:** SVM's C = 10 and AdaBoost's best settings are the largest values tried; they were capped for run time.
- **SVM's features were selected on a 20,000-row sample**, for run time.
- **Scores are rankings, not probabilities:** undersampling inflates them (0.5 ≈ a real chance of 0.17). They would need recalibrating before being used as probabilities.
- **A noise floor:** identical profiles sometimes have different incomes, so part of the error can't be removed by any model.

---

<a id="data-and-credits"></a>

## <img src="assets/icons/book.svg" width="26" height="26" alt=""> Data &amp; credits

**Census-Income (KDD)** [Dataset]. (2000). UCI Machine Learning Repository. https://doi.org/10.24432/C5N30T<br>
US Census Bureau Current Population Survey, 1994 and 1995. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

<div align="center">
<sub>Built with scikit-learn, imbalanced-learn, mlxtend and MLflow · graphics hand-made in SVG <img src="assets/icons/robot.svg" width="16" height="16" alt=""></sub>
</div>
