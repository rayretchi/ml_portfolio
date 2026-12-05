# Machine Learning Portfolio

A collection of machine learning projects written in Python, with an emphasis on understanding the algorithms and on rigorous evaluation rather than only calling high-level libraries.

**Author:** Rayane Ahmed Ouamer.

## Repository structure

```
.
├── models_from_scratch/     # classical models implemented with NumPy
│   ├── linear_regression/
│   ├── lasso_regression/
│   ├── logistic_regression/
│   ├── knn/
│   ├── linear_svm/
│   └── arbres_aleatoires/   # CART + bagging + random feature selection
├── projects/                # end-to-end applied projects
│   ├── diabetes_classification/
│   └── fake_news_classification/
├── academic/                # applied machine learning case studies
│   ├── kmeans_clustering/
│   ├── maximum_likelihood_digits/
│   ├── naive_bayes_spam/
│   └── knn_logistic_regression/
└── data/                    # datasets that are not versioned (see data/README.md)
```

## What each part demonstrates

### From-scratch models

Each implementation is compared with scikit-learn on the same train/test split:

- **Linear regression** — normal equations and gradient descent, exact coefficient match.
- **Lasso regression** — coordinate descent with soft-thresholding, sparsity path.
- **Logistic regression** — gradient ascent on the log-likelihood, sigmoid and decision boundary.
- **k-NN** — distance-based classification, choice of `k`, comparison with scikit-learn.
- **Linear SVM** — hinge loss and sub-gradient descent.
- **Random forest** — CART trees, bootstrap aggregation and random feature selection, compared with scikit-learn.

### Applied projects

- **Diabetes classification** — leakage-free pipeline (`SimpleImputer` + `StandardScaler`), stratified cross-validation, grid search, ROC-AUC, model selection on validation AUC and a held-out test set.
- **Fake news classification** — LIAR dataset, TF-IDF features, linear baselines with balanced class weights, macro-F1 model selection and an error analysis.

### Academic case studies

- **k-means clustering** — grid vs geographic initialisation, within-cluster dispersion.
- **Maximum likelihood** — Gaussian and Bernoulli models on USPS digit images, confusion matrices.
- **Naive Bayes spam filtering** — Laplace smoothing, log-probabilities, evaluation on a held-out set.
- **k-NN and logistic regression** — effect of `k`, standardisation, simple and multiple logistic regression.

## Results at a glance

| Project | Dataset | Main result |
|---|---|---|
| Linear regression | Advertising | test R² = 0.819, identical to scikit-learn |
| Lasso regression | Advertising | test R² = 0.805 (α = 0.5), exact coefficient match |
| Logistic regression | Pima diabetes | accuracy = 0.706, F1 = 0.602 |
| k-NN | Iris | best k = 7, accuracy = 0.967 |
| Linear SVM | Sonar | accuracy = 0.756 |
| Random forest | Wine quality (binary) | accuracy = 0.788, macro F1 = 0.788 |
| Diabetes pipeline | Pima diabetes | test accuracy = 0.708, ROC-AUC = 0.805 |
| Fake news (LIAR) | LIAR | test accuracy = 0.611, macro F1 = 0.607, ROC-AUC = 0.651 |
| Naive Bayes | SMS spam | test accuracy = 0.970 |
| Maximum likelihood | USPS digits | Gaussian = 0.800, Bernoulli = 0.854 |
| k-means | Paris POIs | geographic dispersion 0.635 vs grid 0.880 |

## Datasets

Most datasets are small public datasets included in the corresponding project folder. The LIAR dataset is not versioned; download the three TSV files from the official repository and place them in `data/liar/`:

- <https://github.com/tfs4/liar_dataset>

The original synthetic `fake_news_dataset.csv` is kept locally but ignored by Git; the current fake-news project uses LIAR instead.

## How to run

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
jupyter notebook
```

Each notebook is self-contained and can be executed from its own directory. The notebooks were executed with Python 3.13, scikit-learn 1.9, pandas 3.0 and NumPy 2.3.

## Notes

- These projects are educational and are not production systems.
- The applied projects use scikit-learn for pipelines and evaluation; the goal is a sound methodology, not reimplementing every utility.
- The from-scratch models are validated against scikit-learn to check that the implementations are correct.
