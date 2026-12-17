# Phishing Website Detection Using Machine Learning

A machine learning project focused on detecting **phishing websites** from structured website and URL-related features.

The project covers the full machine learning workflow, from dataset inspection and preprocessing to model comparison, feature engineering, hyperparameter tuning, feature selection, and deployment concepts.

## Project Goal

Phishing websites attempt to impersonate legitimate services in order to steal sensitive information such as usernames, passwords, and financial data.

The goal of this project is to build a supervised machine learning system that classifies websites as:

- **Phishing (`-1`)**
- **Legitimate (`1`)**

## Dataset

The project uses a phishing website dataset obtained from Kaggle. See [dataset provenance and redistribution caveats](data/README.md) before reusing or redistributing the CSVs. This project may be derived from the similarly structured UCI Phishing Websites benchmark, but an **identical-source match has not been independently established**.

- **11,054 website samples**
- **30 original website features**
- Numerical feature values encoded mainly as `-1`, `0`, and `1`
- **5,205 rows are duplicates** once `Index` is ignored; they are removed, leaving 5,849 samples
- Target column: `class`
- Identifier column `Index` was removed before model training

Examples of original features include URL length, HTTPS usage, subdomains, anchor URL behavior, website traffic, page rank, server form handler behavior, links in script tags, and domain-related indicators.

## Feature Engineering

Three additional features were created from the original website characteristics:

- **Suspicion Score**: counts the number of `-1` values
- **Safe Score**: counts the number of `1` values
- **Neutral Score**: counts the number of `0` values

The target column and the `Index` identifier are excluded from these calculations to prevent leakage.

## Machine Learning Models

Five models were evaluated:

- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- Isolation Forest

The models were evaluated using accuracy, precision, recall, F1-score, and confusion matrices.

## Results

All figures come from the notebook, after removing duplicate rows.

### Model comparison (5-fold cross-validation on training data)

| Model | Weighted F1 | Phishing recall |
|---|---:|---:|
| Random Forest | **0.944** | **0.938** |
| SVM | 0.939 | 0.927 |
| Logistic Regression | 0.923 | 0.916 |
| KNN | 0.921 | 0.934 |

### Tuned Random Forest (held-out test, 1,170 sites)

| Metric | Value |
|---|---:|
| Weighted F1 | 0.945 |
| Phishing precision | 0.950 |
| Phishing recall | 0.944 |

Confusion matrix, class order `[-1, 1]` (rows = actual):

```text
[[570,  34],
 [ 30, 536]]
```

34 of 604 phishing sites were missed.

With only the 15 most important features, weighted F1 is **0.941**. Isolation Forest, an unsupervised baseline, scores 0.447.

### Why these are lower than earlier versions

Earlier versions reported about 0.975 weighted F1. That run kept the duplicate rows, so identical samples appeared in both the training and the test set, which inflated the score.

## Repository Structure

```text
Phishing-Website-Detection-ML/
│
├── data/
│   ├── phishing.csv
│   ├── phishing_processed.csv
│   └── README.md
│
├── notebook/
│   └── Phishing_Website_Detection_Final.ipynb
│
├── results/
│   ├── FINAL_RESULTS.txt
│   ├── model_comparison.csv
│   ├── model_comparison.png
│   ├── tuned_random_forest_metrics.csv
│   ├── tuned_rf_confusion_matrix.png
│   ├── best_random_forest_parameters.json
│   ├── feature_importance.csv
│   ├── feature_importance_top15.png
│   ├── feature_selection_metrics.csv
│   └── selected_top15_features.txt
│
├── .gitignore
├── requirements.txt
├── tests/
│   └── test_repository.py
├── .github/workflows/
│   └── notebook-integrity.yml
└── README.md
```

## Tools and Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Google Colab

## Installation

Clone the repository:

```bash
git clone https://github.com/ahmedosama96ps-maker/Phishing-Website-Detection-ML.git
cd Phishing-Website-Detection-ML
```

Install the required libraries:

```bash
python -m pip install -r requirements.txt
```

## Running the Project

Open:

```text
notebook/Phishing_Website_Detection_Final.ipynb
```

Install JupyterLab or use another compatible notebook runner (for example `python -m pip install jupyterlab`). Run the notebook from top to bottom. This executes training and evaluation rather than relying on preprinted metrics.

The notebook performs the complete pipeline:

1. Loads and inspects the dataset
2. Removes the identifier column
3. Removes duplicate rows and creates engineered features
4. Explicitly defines `class` as the target
5. Performs a stratified 80/20 train-test split with random_state=42
6. Compares four supervised models with five-fold cross-validation on training data only
7. Tunes Random Forest with RandomizedSearchCV on training folds
8. Evaluates once on the held-out test set and reports phishing-specific recall
9. Selects features using training-derived importances, then evaluates a reduced model
10. Evaluates Isolation Forest separately as an unsupervised baseline

## Key Findings

- Removing duplicates matters: it lowers the tuned model's weighted F1 from about 0.975 to 0.945.
- Random Forest performed best in cross-validation, with SVM close behind.
- The 15-feature model is nearly as accurate as the full one.
- Isolation Forest performed poorly: this is a supervised classification problem, not anomaly detection.

## Real-World Deployment Concept

A trained phishing detection model could be integrated into:

- **Browser extensions** to analyze websites before users visit them
- **Email security systems** to inspect suspicious links
- **SIEM or IDS workflows** to enrich alerts with phishing predictions
- **Web APIs** that return phishing risk predictions to other applications

A production deployment would require a real-time feature extraction pipeline capable of generating the same features used during model training.

## Limitations

- Performance depends on the characteristics and age of the training dataset.
- Real phishing techniques evolve over time.
- The current project uses predefined structured features rather than analyzing raw webpage content directly.
- The model is currently evaluated offline and is not deployed in a live production environment.

## Future Work

Possible improvements include:

- Training on newer and more diverse phishing datasets
- Testing additional ensemble and boosting algorithms
- Adding URL lexical and domain intelligence features
- Building a real-time prediction API
- Integrating the model with a browser extension or SOC monitoring workflow
- Monitoring model performance over time to detect concept drift

## Conclusion

A tuned Random Forest reaches about **0.945 weighted F1** on de-duplicated data, and a 15-feature version stays close to it. Offline scores on one dataset do not show how the model would perform on new phishing sites.

## Reproducibility

- Running the notebook top to bottom regenerates everything in `results/`.
- The published figures were produced with the library versions pinned in `requirements.txt` on Python 3.13; other versions or hardware may give slightly different numbers.
- GitHub Actions checks the dataset schema, parses the notebook and fits a small smoke-test model. It does not reproduce the full results.
- The full and reduced models are compared on the same held-out set, so that comparison is exploratory.
- Dataset origin and redistribution rights are unconfirmed: see [data/README.md](data/README.md).
